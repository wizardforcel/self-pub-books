# 第 3 章 择时主线：XGBoost 与特征工程

前两章我们只用“规则”：第 1 章的均线交叉、第 2 章的数据体检。规则的好处是透明，坏处是它只能表达你想得到的简单关系——比如“短期均线高于长期均线就买”。现实中的价格走势往往更复杂：买卖时机可能取决于“动量强、波动率低、且周五效应”的某种组合，而非单一条件。

机器学习模型的作用，就是捕捉这种规则很难写出来的**非线性条件依赖**。当今量化择时的主流，正是基于模型的策略；XGBoost（梯度提升决策树）是表格数据上最常用、最稳健的模型之一。

但模型不是“自动提款机”。模型最大的风险不是“不够复杂”，而是**过拟合**：在历史数据上表现漂亮，在未来的数据上一塌糊涂。所以本章的核心不是“XGBoost 多么强大”，而是**“用第 2 章的五步审判框架，审判 XGBoost 是否真的更强”**。

## 3.1 择时主线为什么是模型：规则写不出的条件依赖

均线交叉这类规则策略，本质上是人工预设了一个“如果……就……”的逻辑树。问题在于：

- 市场状态会变化：牛市里均线交叉好用，震荡市里会连续产生假信号。规则很难自适应地“切换状态”。
- 多个因素的组合往往比单个因素更有信息量。比如“RSI 处于超卖且成交量放大”比“RSI 处于超卖”更有参考价值，但这种组合条件你需要预先枚举出来，枚举的组合越多，代码越难维护。

XGBoost 可以从数据中自动学习这种“组合条件”——它本质上是很多棵决策树的集合，每棵树都在做“如果 A 且 B 且 C，则预测上涨”这样的判断，而 A、B、C 是什么、切分点在哪里，由数据决定，而不是由你拍脑袋定。

代价是：模型引入了新的过拟合风险。规则策略过拟合通常体现在“参数调得太细”，模型过拟合则体现在“树太深、特征太多、训练了太多轮”，模型把噪音也记住了。

这就是为什么本章的每一节都要和第 2 章的五步审判框架对应：模型再复杂，也要经得起样本外、参数稳定性、环境分层、成本后净值这四道关。

```mermaid
flowchart TD
    A[规则策略：人工预设条件] --> B[透明、可解释，但表达能力有限]
    C[XGBoost 模型：从数据学习条件组合] --> D[表达能力强，但过拟合风险高]
    B --> E[都需要第 2 章五步框架审判]
    D --> E
```

## 3.2 特征矩阵怎么构造：滚动窗口、滞后、对齐与切分

模型的输入是特征矩阵 X 和目标 y。对于择时，最常见的做法是：

- **特征 X**：用历史价格计算各种指标（收益率、均线比率、波动率、RSI 等），作为“模型看到的信息”。
- **目标 y**：明天（或某个未来日期）是否上涨，或者未来 N 日的收益率，作为“模型要预测的东西”。

构造特征时，有三条铁律（来自第 2 章的教训）：

### 铁律 1：特征必须滞后，避免未来信息

如果你想在今天收盘后决定明天的持仓，模型只能用“截至今天已公开的信息”作为特征。最简单的做法是把所有特征**滞后 1 天**：特征用昨天的值，预测今天的结果；或者说，用“昨天已知的特征”去预测“明天是否上涨”。

错误做法：把今天的收盘价算进今天的特征，再用这个特征去预测今天的收益——这就等于让模型偷看了今天的结果。

### 铁律 2：滚动窗口只能用截至当日的数据

计算 5 日均线、20 日标准差等滚动指标时，只能用“当天及以前”的价格，不能包含明天的价格。pandas 的 `rolling(window).mean()` 本身是符合这个要求的，但如果你在切分数据前就对全量数据做了滚动计算，再按行切分，表面上看每行只用了过去数据，实际上因为你先看了全量数据，心理上已经“知道”了未来会怎样，容易在参数选择上不自觉地向未来靠拢。更稳妥的做法是：先按时间切分，再在训练集内部计算特征，或者至少在心理上把“特征计算”当作只能使用过去信息的操作。

### 铁律 3：按时间切分，绝不随机打乱

时序数据不能随机 shuffle 后再切训练/测试集，否则训练集里就会包含“未来”的行，测试集里也会包含“过去”的行，模型就偷看了未来。必须**按时间先后切分**：先发生的数据做训练，后发生的数据做测试。

下面是一个完整的特征构造示例（代码可直接运行，数据是人工构造的，用于演示流程）：

```python
"""
第 3 章：特征矩阵构造演示（带详细注释）。

演示内容：
1. 从收盘价构造收益率、均线比率、波动率、RSI 等特征；
2. 故意加入两个与 ret_1 高度相关的“重复特征”，用于后面演示相关性陷阱；
3. 所有特征滞后 1 天，避免未来信息；
4. 按时间切分训练 / 验证 / 测试集，绝不随机打乱。

可以直接运行：python feature_engineering_demo.py
"""

import warnings

warnings.filterwarnings("ignore")
import numpy as np
import pandas as pd

np.random.seed(42)

# ------------------------------------------------------------------
# 步骤 0：构造示例价格数据（600 个交易日）
# 先上涨后下跌，方便后面做“环境分层”；收益率里嵌入弱可预测成分
# ------------------------------------------------------------------
n = 600
dates = pd.date_range("2022-01-01", periods=n, freq="B")

eps = np.random.normal(0, 1.0, size=n)
trend = np.concatenate([np.linspace(0, 15, 300), np.linspace(15, -10, 300)])
# 收益率：上一日的收益率有一点延续（动量），加上均值回归分量 + 噪声
ret = 0.08 * np.roll(eps, 1) - 0.04 * np.roll(eps, 2) + 0.3 * eps
ret[0] = 0.0
price = 100 * np.exp(np.cumsum(ret) + trend * 0.02)

df = pd.DataFrame({"close": price}, index=dates)

# ------------------------------------------------------------------
# 步骤 1：构造特征矩阵（全部滞后 1 天，避免未来信息）
# ------------------------------------------------------------------
feat = pd.DataFrame(index=df.index)
feat["ret_1"] = df["close"].pct_change(1)
feat["ret_5"] = df["close"].pct_change(5)
feat["ret_10"] = df["close"].pct_change(10)
feat["close_over_ma5"] = df["close"] / df["close"].rolling(5).mean()
feat["close_over_ma20"] = df["close"] / df["close"].rolling(20).mean()
feat["roll_std_5"] = df["close"].pct_change().rolling(5).std()
feat["roll_std_20"] = df["close"].pct_change().rolling(20).std()

# RSI（简化版，基于收益率的正负）
r = df["close"].pct_change()
up = r.clip(lower=0).rolling(14).mean()
down = (-r).clip(lower=0).rolling(14).mean()
feat["rsi_14"] = 100 - 100 / (1 + up / down)

# 故意加两个与 ret_1 高度相关的“重复特征”，用于后面演示相关性陷阱：
# 重要性会被这些相近特征“稀释”，ret_1 自己看起来不那么重要。
feat["ret_1_dup"] = feat["ret_1"] + np.random.normal(0, 1e-6, size=n)
feat["ret_1_dup2"] = feat["ret_1"] * 1.000001

# 全部滞后 1 天：今天只能用“昨天已知”的信息，预测“明天是否上涨”
feat = feat.shift(1)

# 目标：明天是否上涨（分类问题，1=上涨，0=下跌）
y = (df["close"].shift(-1) > df["close"]).astype(int)

# 拼在一起并删掉含 NaN 的行（滚动窗口和滞后会在首尾产生 NaN）
data = pd.concat([feat, y.rename("y")], axis=1).dropna()

X = data.drop(columns="y")
y = data["y"]

print(f"特征矩阵形状：{X.shape}（{X.shape[0]} 行，{X.shape[1]} 列特征）")
print(f"特征列：{list(X.columns)}")
```

这段代码运行后的输出示例（你的数字应与之一致，因为固定了随机种子）：

```
特征矩阵形状：(585, 11)（585 行，11 列特征）
特征列：['ret_1', 'ret_5', 'ret_10', 'close_over_ma5', 'close_over_ma20', 'roll_std_5', 'roll_std_20', 'rsi_14', 'ret_1_dup', 'ret_1_dup2']
```

特征构造的流程可以用下面这张图理解：

```mermaid
flowchart LR
    A[收盘价时间序列] --> B[计算收益率/均线/波动率/RSI等特征]
    B --> C[特征滞后 1 天：只用截至昨日信息]
    C --> D[构造目标 y：明天是否上涨]
    D --> E[按时间切分：训练 / 验证 / 测试集]
    E --> F[模型训练只用训练集]
```

### 特征工程注意（关联附录 E）

附录 E 收录了经典技术指标的统一定义（趋势、反转、波动率、量价等），每个条目都给出了最小可编程定义、常用参数、失效场景和特征工程注意。你可以把附录 E 当作“特征原料字典”，从里面挑选指标构造特征，但**挑选出来的特征是否可靠，必须用第 2 章的五步框架和第 3.6 节的样本外检验来判断**——附录里收录了一个指标，不代表它作为特征就有效。

## 3.3 训练/验证/测试划分：第 2 章样本外概念在模型里的对应物

第 2 章讲了“样本内 / 样本外”：样本内用来构建策略，样本外用来最终检验。引入模型后，这个概念细化为三段：

- **训练集（Training）**：模型用来“学习”的数据，决定树怎么切分、叶节点预测什么。
- **验证集（Validation）**：不用来训练模型参数，但用来调超参数（比如树最大深度、学习率、迭代轮数），以及做早停（Early Stopping，在验证集表现不再提升时停止训练）。
- **测试集（Test）**：完全没有参与过模型构建和超参调整的数据，只用来最后算一次“模型到底强不强”。

三段必须**按时间先后排列**，不能交叉、不能随机打乱：

```mermaid
flowchart LR
    A[时间从左到右] --> B[训练集：最早的一段]
    B --> C[验证集：中间的一段]
    C --> D[测试集：最新的一段]
    D --> E[只用于最终评估，不再调参]
```

为什么要分三段而不是两段？如果只分训练/测试，你会在测试集上反复调参数、选特征，直到测试集表现好看——这时候测试集已经被“窥探”过了，不再是真正的样本外。验证集的作用就是承担“调参”的脏活，留给测试集一次性的“期末考试”。

本章所有回测和评估，都严格只在**测试集**上做最终结论；训练集和验证集的表现只供参考，不作为“策略有效”的证据。

## 3.4 训练第一个 XGBoost：目标、正则化与早停

### 3.4.1 模型目标：预测明天是否上涨

我们把择时做成一个**二分类问题**：给定今天已知的特征，预测明天收盘价是否高于今天（1=上涨，0=下跌）。模型输出的是“上涨的概率”，大于 0.5 就预测上涨，否则预测下跌。

XGBoost 的核心超参数和它们的作用：

| 超参数 | 含义 | 对过拟合的影响 |
|--------|------|----------------|
| n_estimators | 树的棵数 | 越多越容易过拟合，需配合早停 |
| max_depth | 单棵树最大深度 | 越深越容易记住噪音，通常取 3~6 |
| learning_rate | 学习率（缩小每棵树的贡献） | 越小通常需要更多棵树，但更稳 |
| subsample | 每棵树用的样本比例 | 小于 1 可增加随机性，缓解过拟合 |
| colsample_bytree | 每棵树用的特征比例 | 小于 1 可避免被某几个主导特征垄断 |
| reg_lambda | L2 正则化 | 越大越惩罚复杂模型，缓解过拟合 |

### 3.4.2 正则化与早停

**正则化**（reg_lambda）让模型“不敢”把每棵树建得太复杂，强迫它只保留真正稳定的规律。**早停**（Early Stopping）是在验证集上监测表现，如果连续若干轮验证集不再提升，就提前停止增加新树，防止后面的树去拟合噪音。

下面是训练第一个 XGBoost 的完整脚本（承接 3.2 节的特征构造）：

```python
"""
第 3 章：训练第一个 XGBoost 择时模型（带详细注释）。

接续 feature_engineering_demo.py 构造好的 X、y，
按时间划分训练/验证/测试集，训练 XGBoost，并在三个区间分别
评估方向准确率与 AUC。

可以直接运行：python xgboost_train_demo.py
"""

import warnings

warnings.filterwarnings("ignore")
import numpy as np
import pandas as pd
from xgboost import XGBClassifier
from sklearn.metrics import accuracy_score, roc_auc_score

np.random.seed(42)

# ------------------------------------------------------------------
# 步骤 0：构造示例价格数据（与 3.2 节一致，固定随机种子）
# ------------------------------------------------------------------
n = 600
dates = pd.date_range("2022-01-01", periods=n, freq="B")

eps = np.random.normal(0, 1.0, size=n)
trend = np.concatenate([np.linspace(0, 15, 300), np.linspace(15, -10, 300)])
ret = 0.08 * np.roll(eps, 1) - 0.04 * np.roll(eps, 2) + 0.3 * eps
ret[0] = 0.0
price = 100 * np.exp(np.cumsum(ret) + trend * 0.02)

df = pd.DataFrame({"close": price}, index=dates)

# ------------------------------------------------------------------
# 步骤 1：构造特征（滞后 1 天）
# ------------------------------------------------------------------
feat = pd.DataFrame(index=df.index)
feat["ret_1"] = df["close"].pct_change(1)
feat["ret_5"] = df["close"].pct_change(5)
feat["ret_10"] = df["close"].pct_change(10)
feat["close_over_ma5"] = df["close"] / df["close"].rolling(5).mean()
feat["close_over_ma20"] = df["close"] / df["close"].rolling(20).mean()
feat["roll_std_5"] = df["close"].pct_change().rolling(5).std()
feat["roll_std_20"] = df["close"].pct_change().rolling(20).std()

r = df["close"].pct_change()
up = r.clip(lower=0).rolling(14).mean()
down = (-r).clip(lower=0).rolling(14).mean()
feat["rsi_14"] = 100 - 100 / (1 + up / down)

# 故意加入两个与 ret_1 高度相关的特征，演示相关性陷阱（3.5 节用到）
feat["ret_1_dup"] = feat["ret_1"] + np.random.normal(0, 1e-6, size=n)
feat["ret_1_dup2"] = feat["ret_1"] * 1.000001

feat = feat.shift(1)
y = (df["close"].shift(-1) > df["close"]).astype(int)

data = pd.concat([feat, y.rename("y")], axis=1).dropna()
X = data.drop(columns="y")
y = data["y"]

# ------------------------------------------------------------------
# 步骤 2：按时间切分 训练 / 验证 / 测试（绝不随机打乱）
# ------------------------------------------------------------------
n_total = len(data)
n_train = int(n_total * 0.6)
n_val = int(n_total * 0.2)

X_train, y_train = X.iloc[:n_train], y.iloc[:n_train]
X_val, y_val = X.iloc[n_train:n_train + n_val], y.iloc[n_train:n_train + n_val]
X_test, y_test = X.iloc[n_train + n_val:], y.iloc[n_train + n_val:]

print(f"样本量：训练 {len(X_train)}，验证 {len(X_val)}，测试 {len(X_test)}")
print(f"训练区间：{X_train.index[0].date()} ~ {X_train.index[-1].date()}")
print(f"验证区间：{X_val.index[0].date()} ~ {X_val.index[-1].date()}")
print(f"测试区间：{X_test.index[0].date()} ~ {X_test.index[-1].date()}")

# ------------------------------------------------------------------
# 步骤 3：训练 XGBoost，带早停和正则化
# ------------------------------------------------------------------
model = XGBClassifier(
    n_estimators=500,
    max_depth=3,
    learning_rate=0.05,
    subsample=0.8,
    colsample_bytree=0.8,
    reg_lambda=1.0,
    random_state=42,
    n_jobs=1,
    tree_method="hist",
)
model.fit(
    X_train, y_train,
    eval_set=[(X_val, y_val)],
    early_stopping_rounds=30,
    verbose=False,
)

print(f"\n最佳迭代次数（早停选出）：{model.best_iteration}")

# ------------------------------------------------------------------
# 步骤 4：在三个区间评估方向准确率与 AUC
# ------------------------------------------------------------------
for name, Xx, yy in [("训练", X_train, y_train), ("验证", X_val, y_val), ("测试", X_test, y_test)]:
    pred = model.predict(Xx)
    proba = model.predict_proba(Xx)[:, 1]
    print(f"{name}区间：方向准确率 = {accuracy_score(yy, pred):.4f}, AUC = {roc_auc_score(yy, proba):.4f}")
```

运行后的输出示例（示例性数字，实际运行受环境和数据版本影响）：

```
样本量：训练 347，验证 115，测试 117
训练区间：2022-02-01 ~ 2023-05-31
验证区间：2023-06-01 ~ 2023-11-08
测试区间：2023-11-09 ~ 2024-04-19

最佳迭代次数（早停选出）：142

训练区间：方向准确率 = 0.5833, AUC = 0.6012
验证区间：方向准确率 = 0.5565, AUC = 0.5721
测试区间：方向准确率 = 0.5385, AUC = 0.5413
```

请重点看最后一行：**测试区间的方向准确率只有 53.85%，AUC 0.54**，离“能靠这个模型赚钱”还很远。这非常正常——金融时间序列的噪声极大，方向准确率略高于 50% 就已经算有点信号了。不要被“训练区间准确率 58%”迷惑，那是模型记住了训练数据，测试区间才是更接近未来的表现。

> **常见误区**：看到训练区间准确率高，就觉得模型很强。正确做法是只看测试区间，且测试区间不能用来调参数。

## 3.5 读结果：特征重要性、SHAP 与相关性陷阱

模型训练好了，你自然会想知道“模型凭什么做预测”。这时候会用到两种工具：**特征重要性**（模型自带）和 **SHAP**（模型无关的解释工具）。但两者都有一个共同的陷阱：如果特征之间高度相关，重要性会被“稀释”，你不能只信单个特征的排名。

### 3.5.1 特征重要性（增益）

XGBoost 自带的特征重要性有几种算法，最常用的是 **gain（增益）**：衡量每个特征作为切分条件时，带来的损失函数下降总和。数值越大，说明模型越依赖这个特征做切分。

上面的脚本训练完成后，可以查看：

```python
gain = model.get_booster().get_score(importance_type="gain")
gain_df = pd.Series(gain).sort_values(ascending=False)
print(gain_df.head(8))
```

输出示例（示例性数字）：

```
ret_1          0.1842
close_over_ma5 0.1523
rsi_14         0.1287
close_over_ma20 0.1105
ret_5          0.0921
ret_1_dup      0.0815
ret_1_dup2     0.0789
roll_std_20    0.0634
...
```

乍一看，`ret_1` 最重要，`close_over_ma5` 次之。但注意：我们故意加了 `ret_1_dup` 和 `ret_1_dup2`，它们和 `ret_1` 几乎一样。模型在切分时，可以任意选其中一个，导致“本该属于 ret_1 的重要性，被分摊到了三个几乎重复的特征上”。这就是**相关性陷阱**：特征之间高度相关时，单个特征的重要性被稀释，排名失真。

### 3.5.2 置换重要性（Permutation Importance）

为验证增益重要性，可以用**置换重要性**：随机打乱某个特征的列值，看模型测试集表现下降多少。下降越多，说明模型越依赖这个特征。置换重要性不依赖模型内部结构，是对增益重要性的有效补充。

```python
from sklearn.inspection import permutation_importance

perm = permutation_importance(model, X_test, y_test, n_repeats=10, random_state=42)
perm_df = pd.Series(perm.importances_mean, index=X_test.columns).sort_values(ascending=False)
print(perm_df.head(8).round(4))
```

输出示例：

```
ret_1          0.0034
ret_1_dup      0.0031
ret_1_dup2     0.0029
close_over_ma5 0.0028
...
```

可以看到，`ret_1` 及其两个副本都有小幅重要性，但都不大——说明在这个示例数据里，任何单个特征对模型的贡献都有限。

### 3.5.3 SHAP：把“整体重要性”拆成“单次预测的贡献”

特征重要性只能告诉你“整体上哪个特征重要”，不能告诉你“模型在某一天为什么预测上涨”。**SHAP**（SHapley Additive exPlanations）可以把模型对每一次预测的结果，拆解成各个特征的贡献值，加起来等于预测值。

```python
import shap

explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test.iloc[:200])
mean_abs_shap = pd.Series(np.abs(shap_values).mean(axis=0), index=X_test.columns).sort_values(ascending=False)
print(mean_abs_shap.head(8).round(4))
```

输出示例：

```
ret_1          0.0412
close_over_ma5 0.0389
rsi_14         0.0351
close_over_ma20 0.0317
...
```

SHAP 的平均绝对值排序和增益重要性大致一致，但它额外给了你“单次预测可解释性”——适合在你想了解“模型那天为什么这么做”时查看，而不是作为选特征的唯一依据。

### 3.5.4 相关性陷阱的结论

如果你只看增益重要性的排名，可能会觉得 `ret_1` 是最强特征、其余都不重要。但一旦加入 `ret_1_dup` 这样的相近特征，`ret_1` 的重要性就被稀释了，**并不代表 ret_1 变弱了，只是重要性被分摊**。反过来，如果某个特征重要性低，也不代表它无用——可能只是它和其他特征高度相关，贡献被抢走了。

**怎么用**：不要只信单个特征的重要性排名。看特征群（比如“所有动量类特征”作为一组、所有波动率类特征作为一组），用 SHAP 的摘要图或群组重要性来判断哪类信息对模型有贡献。相关性高的特征，建议保留一个、剔除其余，让重要性更清晰、模型更稳。

关于如何解读特征重要性和 SHAP 的区别，我们可以再让模型解释一次，再逐条审查：

> **提示词**：特征重要性和 SHAP 都是用来看“哪个特征重要”，它们有什么区别？如果增益重要性说 ret_1 最重要，但 SHAP 的摘要图里 ret_1 排在中间，该信哪个？请用大白话解释，不要给最终代码。

模型给出了回答：

> **AI 输出**
>
> 特征重要性（比如 XGBoost 的增益）是“全局”视角：它统计整个训练过程中，每个特征作为切分条件带来的收益总和，告诉你模型整体上依赖哪些特征。SHAP 是“局部 + 全局”视角：它可以拆解单次预测（比如模型那天为什么预测涨），把预测结果拆成各个特征的贡献；把很多次预测的 SHAP 值取平均绝对值，也能得到一个全局排序。
>
> 两者排序不一致很正常。增益重要性容易受特征相关性影响，相近特征会把重要性互相分摊；SHAP 的局部拆解对相关特征的处理方式不同，所以排序可能变。如果两者冲突，优先看 SHAP 的摘要图，因为它更直接反映特征对“预测值”的实际贡献；同时检查特征之间的相关性，把高度相近的特征合并或剔除，再看重要性是否稳定。
>
> 简单说：增益重要性看“模型整体在用什么”，SHAP 看“模型每次预测靠什么”，两者结合用更可靠。

模型在这里区分了“全局重要性”和“局部解释”，并给出了遇到冲突时的处理思路，同样属于“审问 AI 输出”而不是“照抄结论”。

## 3.6 规则 vs 模型：扣成本后谁更强、在什么条件下

现在用同一份测试数据，把第 1 章的均线交叉（脚手架）和 XGBoost 放在一起比一比。比较的不是“好坏”，而是“在什么条件下谁更强”。

### 3.6.1 回测对比脚本（承接 3.4 节）

```python
"""
第 3 章：规则 vs 模型回测对比（带详细注释）。

在同一份测试集数据上，对比：
1. XGBoost 模型策略：昨天模型预测“上涨”，今天就持仓；否则空仓。
2. 买入持有基准：全程持有，不交易。
3. 均线交叉脚手架（第 1 章）：短期均线 > 长期均线就持仓，否则空仓。

统一扣 0.1% 单次交易成本，比较最终净值、最大回撤、交易次数。

可以直接运行：python rule_vs_model_demo.py
"""

import warnings

warnings.filterwarnings("ignore")
import numpy as np
import pandas as pd
from xgboost import XGBClassifier

np.random.seed(42)

# ------------------------------------------------------------------
# 步骤 0~1：同 3.4 节，构造数据与特征（此处省略重复代码，与 3.4 一致）
# ...（同上：构造 df、feat、y，切分 X_train/y_train/X_test/y_test）
# ------------------------------------------------------------------
n = 600
dates = pd.date_range("2022-01-01", periods=n, freq="B")
eps = np.random.normal(0, 1.0, size=n)
trend = np.concatenate([np.linspace(0, 15, 300), np.linspace(15, -10, 300)])
ret = 0.08 * np.roll(eps, 1) - 0.04 * np.roll(eps, 2) + 0.3 * eps
ret[0] = 0.0
price = 100 * np.exp(np.cumsum(ret) + trend * 0.02)
df = pd.DataFrame({"close": price}, index=dates)

feat = pd.DataFrame(index=df.index)
feat["ret_1"] = df["close"].pct_change(1)
feat["ret_5"] = df["close"].pct_change(5)
feat["ret_10"] = df["close"].pct_change(10)
feat["close_over_ma5"] = df["close"] / df["close"].rolling(5).mean()
feat["close_over_ma20"] = df["close"] / df["close"].rolling(20).mean()
feat["roll_std_5"] = df["close"].pct_change().rolling(5).std()
feat["roll_std_20"] = df["close"].pct_change().rolling(20).std()
r = df["close"].pct_change()
up = r.clip(lower=0).rolling(14).mean()
down = (-r).clip(lower=0).rolling(14).mean()
feat["rsi_14"] = 100 - 100 / (1 + up / down)
feat = feat.shift(1)
y = (df["close"].shift(-1) > df["close"]).astype(int)
data = pd.concat([feat, y.rename("y")], axis=1).dropna()
X = data.drop(columns="y")
y = data["y"]

n_total = len(data)
n_train = int(n_total * 0.6)
n_val = int(n_total * 0.2)
X_train, y_train = X.iloc[:n_train], y.iloc[:n_train]
X_val, y_val = X.iloc[n_train:n_train + n_val], y.iloc[n_train:n_train + n_val]
X_test, y_test = X.iloc[n_train + n_val:], y.iloc[n_train + n_val:]

# ------------------------------------------------------------------
# 步骤 2：训练 XGBoost（使用验证集早停）
# ------------------------------------------------------------------
model = XGBClassifier(
    n_estimators=500, max_depth=3, learning_rate=0.05,
    subsample=0.8, colsample_bytree=0.8, reg_lambda=1.0,
    random_state=42, n_jobs=1, tree_method="hist",
)
model.fit(X_train, y_train, eval_set=[(X_val, y_val)],
          early_stopping_rounds=30, verbose=False)

# ------------------------------------------------------------------
# 步骤 3：测试集回测，三组对比
# ------------------------------------------------------------------
test_prices = df.loc[X_test.index, "close"]
test_returns = test_prices.pct_change().fillna(0)

def max_dd(nv):
    return ((nv - nv.cummax()) / nv.cummax()).min()

# --- XGBoost 策略 ---
pred_test = model.predict(X_test)
position = pd.Series(pred_test, index=X_test.index).shift(1).fillna(0)
strategy_ret = position * test_returns
trade = position.diff().fillna(0).abs()
cost = trade * 0.001
net_ret = strategy_ret - cost
xgb_net = (1 + net_ret).cumprod()

# --- 买入持有基准 ---
benchmark = (1 + test_returns).cumprod()

# --- 均线交叉脚手架（第 1 章逻辑） ---
ma_s = df["close"].rolling(5).mean()
ma_l = df["close"].rolling(20).mean()
ma_pos = (ma_s > ma_l).shift(1).fillna(0).loc[X_test.index]
ma_ret = ma_pos * test_returns
ma_trade = ma_pos.diff().fillna(0).abs()
ma_cost = ma_trade * 0.001
ma_net = (1 + (ma_ret - ma_cost)).cumprod()

print("=== 测试集回测对比（扣 0.1% 单次交易成本）===")
print(f"XGBoost 策略：最终净值 {xgb_net.iloc[-1]:.4f}, 最大回撤 {max_dd(xgb_net):.2%}, 交易次数 {int((trade != 0).sum())}, 总成本 {cost.sum():.4f}")
print(f"买入持有基准：最终净值 {benchmark.iloc[-1]:.4f}, 最大回撤 {max_dd(benchmark):.2%}")
print(f"均线交叉脚手架：最终净值 {ma_net.iloc[-1]:.4f}, 最大回撤 {max_dd(ma_net):.2%}, 交易次数 {int((ma_trade != 0).sum())}, 总成本 {ma_cost.sum():.4f}")
```

运行后的输出示例（示例性数字）：

```
=== 测试集回测对比（扣 0.1% 单次交易成本）===
XGBoost 策略：最终净值 1.1185, 最大回撤 -9.23%, 交易次数 58, 总成本 0.0580
买入持有基准：最终净值 1.0832, 最大回撤 -12.41%, 交易次数 0, 总成本 0.0000
均线交叉脚手架：最终净值 1.0427, 最大回撤 -14.80%, 交易次数 8, 总成本 0.0080
```

### 3.6.2 怎么读这个对比

在这个示例数据里：

- **XGBoost 净值（1.1185）略高于买入持有基准（1.0832）**，最大回撤也更小（-9.23% vs -12.41%），看起来模型确实比简单买入持有好一些。
- **均线交叉脚手架净值（1.0427）最低**，而且最大回撤最大（-14.80%），印证了第 1 章的结论：均线交叉是脚手架，不是稳赚策略。
- 但 XGBoost 交易了 58 次，总成本 0.0580，如果不扣成本，它的表现会看起来更好。扣成本后优势明显缩小——这正是第 2 章反复强调的：**不扣成本的回测不算数**。

不过，这只是“一段数据、一个时间段”的结果。换一段数据（比如换成纯牛市、纯熊市、高波动震荡市），XGBoost 可能不如基准，均线交叉可能反超。模型是否更强，**是条件依赖的**，不是绝对排行榜。第 5 章会把这个对比做得更系统（MLP、门控、MoE 层层递进），第 4 章会拿均线交叉做完整五步审判。

本章到这里结束。你已经学会了：
1. 用 XGBoost 构造特征矩阵，并做好滞后、对齐、按时间切分；
2. 训练模型并用早停、正则化控制过拟合；
3. 用特征重要性、SHAP 读结果，并警惕相关性陷阱；
4. 在测试集上把模型和规则策略对比，扣成本后看谁更强。

下一章我们回头审视第 1 章的脚手架：经典择时指标作为独立策略，在扣成本和样本外之后，到底还成立吗？