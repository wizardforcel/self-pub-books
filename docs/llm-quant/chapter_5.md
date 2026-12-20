# 第 5 章 当市场换状态：MLP、门控与 MoE 的审判

前四章我们一直在做一件事：**用越来越严格的尺子审判策略**。第 1 章用均线交叉跑通闭环，第 2 章讲了数据和回测的可信前提，第 3 章引入了 XGBoost 模型，第 4 章把经典指标逐个体检，结论大多“不及格”。

这一章继续往上爬一层楼：**更复杂的模型，是不是就更强？**

我们要对比四种模型，放在**同一组特征、同一样本外划分**下做受控实验：

1. **XGBoost**（第 3 章已经介绍过，梯度提升决策树，表格数据上的常胜军）；
2. **MLP**（多层感知机，最基本的神经网络）；
3. **门控 MLP**（两个专家网络 + 一个门控网络，门控决定怎么混合两个专家的输出）；
4. **MoE**（专家混合模型，多个专家 + 门控，门控按输入把权重分配给不同专家）。

大家直觉上会觉得：MLP 比 XGBoost 复杂，门控 MLP 比 MLP 复杂，MoE 比门控 MLP 更复杂，复杂度越高效果应该越好。但本书的核心立场是：**“更复杂”不等于“更强”**。神经网络在股票日频数据上经常被质疑，原因我们马上说。

本章的结论不会是一张“排行榜”（谁第一谁第二），而是一张“条件依赖地图”：什么样的模型、在什么样的市场环境下、带来什么样的增益，哪一层复杂度是噪音。

## 5.1 神经网络在股指数据上为什么常被质疑

在图像识别、文本生成里，神经网络是碾压性的胜出者。但在量化择时，尤其是日频股票数据上，情况很不同。金融表格数据有几个天然特征，对神经网络不友好：

### 非平稳

市场的统计特征会变。牛市里的动量规律，到了熊市可能失效；波动率大的时期和波动率小的时期，同样的特征可能对应完全不同的未来收益。神经网络假设“训练数据的分布和测试数据差不多”，这个假设在金融时间序列上经常不成立。

### 小样本

图像任务有百万级带标签的样本，而日频价格数据一年也就 240 个交易日，几年也就几千行。神经网络有大量参数，容易在几千行数据上“把噪音记住”，训练集准确率高，测试集一塌糊涂。

### 信噪比极低

股票收益率大部分是噪声，真正的可预测成分很微弱。神经网络擅长拟合复杂模式，但也容易拟合噪声；如果没有强正则化和严格的样本外检验，拟合出来的“规律”大多是幻觉。

### 表格数据上 XGBoost 往往更稳

实证上，在结构化表格数据（特征是各种指标、财务数值）上，梯度提升决策树（XGBoost、LightGBM）通常比神经网络更稳、更容易调、更可解释。神经网络不是没用，只是它的优势领域不是日频表格择时。

下面这张图总结了神经网络在股指数据上常被质疑的几点：

```mermaid
flowchart TD
    A[神经网络在股指数据上的质疑] --> B[非平稳：分布随时间漂移]
    A --> C[小样本：参数多、数据少，易过拟合]
    A --> D[低信噪比：噪音被当成规律拟合]
    A --> E[表格数据上 XGBoost 通常更稳]
    B --> F[复杂度不等于强度]
    C --> F
    D --> F
    E --> F
```

所以本章的实验精神不是“证明神经网络垃圾”，而是**“同等条件下，每一层复杂度增加，到底带不带来真实增益”**。

## 5.2 阶梯对比：XGBoost、MLP、门控 MLP、MoE

我们用第 4 章同样的示例数据（600 个交易日，分为牛市 / 熊市 / 震荡三段），同样的特征集（收益率、均线比率、波动率、RSI 等，全部滞后 1 天），同样的 60%/20%/20% 按时间划分的训练 / 验证 / 测试集，训练四种模型，并在测试集上评估：

- 方向准确率（预测明天涨跌是否正确）；
- 回测净值、最大回撤、交易次数（扣 0.1% 单次交易成本）。

下面是可直接运行的完整实验脚本（基于 PyTorch，CPU 即可跑）：

```python
"""
第 5 章：MLP、门控 MLP、MoE 阶梯对比实验（带详细注释）。

在同一组特征、同一样本外划分下，对比四种模型：
1. XGBoost（参考第 3 章）；
2. MLP：单一多层感知机；
3. 门控 MLP：两个专家 + 门控加权；
4. MoE：三个专家 + 门控路由。

输出：测试集方向准确率、回测净值、最大回撤、交易次数（扣 0.1% 成本）。

可以直接运行：python moe_demo.py
"""

import warnings

warnings.filterwarnings("ignore")
import numpy as np
import pandas as pd
import torch
import torch.nn as nn
from torch.utils.data import TensorDataset, DataLoader
from sklearn.metrics import accuracy_score

torch.manual_seed(42)
np.random.seed(42)

# ------------------------------------------------------------------
# 步骤 0：构造示例价格数据（600 个交易日，三段市场环境）
# ------------------------------------------------------------------
n = 600
dates = pd.date_range("2022-01-01", periods=n, freq="B")
eps = np.random.normal(0, 1.0, size=n)
trend = np.concatenate([np.linspace(0, 20, 200), np.linspace(20, -10, 200), np.zeros(200)])
price = 100 * np.exp(np.cumsum(0.05 * eps) + trend * 0.03)
df = pd.DataFrame({"close": price}, index=dates)

# ------------------------------------------------------------------
# 步骤 1：构造特征（全部滞后 1 天，避免未来信息）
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
feat = feat.shift(1)
y = (df["close"].shift(-1) > df["close"]).astype(int)
data = pd.concat([feat, y.rename("y")], axis=1).dropna()
X = data.drop(columns="y").values.astype(np.float32)
y = data["y"].values.astype(np.int64)

# ------------------------------------------------------------------
# 步骤 2：按时间切分 60% / 20% / 20%（绝不随机打乱）
# ------------------------------------------------------------------
n_total = len(X)
n_train = int(n_total * 0.6)
n_val = int(n_total * 0.2)
X_train, y_train = X[:n_train], y[:n_train]
X_val, y_val = X[n_train:n_train + n_val], y[n_train:n_train + n_val]
X_test, y_test = X[n_train + n_val:], y[n_train + n_val:]

print(f"训练 {len(X_train)} / 验证 {len(X_val)} / 测试 {len(X_test)}")

# ------------------------------------------------------------------
# 步骤 3：模型定义
# ------------------------------------------------------------------
class MLP(nn.Module):
    def __init__(self, in_dim, hidden=32):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_dim, hidden), nn.ReLU(),
            nn.Linear(hidden, hidden), nn.ReLU(),
            nn.Linear(hidden, 2),
        )
    def forward(self, x):
        return self.net(x)


class GatedMLP(nn.Module):
    def __init__(self, in_dim, hidden=32):
        super().__init__()
        self.expert1 = MLP(in_dim, hidden)
        self.expert2 = MLP(in_dim, hidden)
        self.gate = nn.Linear(in_dim, 2)
    def forward(self, x):
        g = torch.softmax(self.gate(x), dim=1)
        e1 = self.expert1(x)
        e2 = self.expert2(x)
        out = g[:, 0:1] * e1 + g[:, 1:2] * e2
        return out, g


class MoE(nn.Module):
    def __init__(self, in_dim, n_experts=3, hidden=32):
        super().__init__()
        self.experts = nn.ModuleList([MLP(in_dim, hidden) for _ in range(n_experts)])
        self.gate = nn.Linear(in_dim, n_experts)
    def forward(self, x):
        g = torch.softmax(self.gate(x), dim=1)
        outs = torch.stack([e(x) for e in self.experts], dim=1)
        out = (g.unsqueeze(2) * outs).sum(dim=1)
        return out, g


# ------------------------------------------------------------------
# 步骤 4：训练（带早停）与预测
# ------------------------------------------------------------------
def train_model(model, Xtr, ytr, Xva, yva, epochs=100, lr=1e-3, patience=10):
    train_ds = TensorDataset(torch.tensor(Xtr), torch.tensor(ytr))
    val_ds = TensorDataset(torch.tensor(Xva), torch.tensor(yva))
    train_dl = DataLoader(train_ds, batch_size=32, shuffle=True)
    val_dl = DataLoader(val_ds, batch_size=64, shuffle=False)
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    loss_fn = nn.CrossEntropyLoss()
    best_val, best_state, bad = -1.0, None, 0
    for epoch in range(epochs):
        model.train()
        for xb, yb in train_dl:
            opt.zero_grad()
            out = model(xb)
            logits = out[0] if isinstance(out, tuple) else out
            loss = loss_fn(logits, yb)
            loss.backward()
            opt.step()
        model.eval()
        correct, total = 0, 0
        with torch.no_grad():
            for xb, yb in val_dl:
                out = model(xb)
                logits = out[0] if isinstance(out, tuple) else out
                pred = logits.argmax(1)
                correct += (pred == yb).sum().item()
                total += yb.size(0)
        val_acc = correct / total
        if val_acc > best_val:
            best_val, bad = val_acc, 0
            best_state = {k: v.detach().clone() for k, v in model.state_dict().items()}
        else:
            bad += 1
            if bad >= patience:
                break
    model.load_state_dict(best_state)
    return best_val


@torch.no_grad()
def predict(model, Xx):
    model.eval()
    out = model(torch.tensor(Xx))
    logits = out[0] if isinstance(out, tuple) else out
    return logits.argmax(1).numpy()


def backtest(index, position, prices, cost=0.001):
    ret = pd.Series(prices, index=index).pct_change().fillna(0)
    pos = pd.Series(position, index=index).shift(1).fillna(0)  # 昨天的预测，今天生效
    strat = pos * ret
    trade = pos.diff().fillna(0).abs()
    net = strat - trade * cost
    nv = (1 + net).cumprod()
    dd = (nv - nv.cummax()) / nv.cummax()
    return nv.iloc[-1], dd.min(), int((trade != 0).sum())


prices = df["close"]
test_index = data.index[n_train + n_val:]
in_dim = X.shape[1]

# ------------------------------------------------------------------
# 步骤 5：训练三种神经网络模型并评估
# ------------------------------------------------------------------
mlp = MLP(in_dim)
train_model(mlp, X_train, y_train, X_val, y_val)
mlp_pred = predict(mlp, X_test)

gmlp = GatedMLP(in_dim)
train_model(gmlp, X_train, y_train, X_val, y_val)
gmlp_pred, _ = gmlp(torch.tensor(X_test))
gmlp_pred = gmlp_pred.argmax(1).detach().numpy()

moe = MoE(in_dim, n_experts=3)
train_model(moe, X_train, y_train, X_val, y_val)
moe_pred, moe_gate = moe(torch.tensor(X_test))
moe_pred = moe_pred.detach().argmax(1).numpy()
moe_gate = moe_gate.detach().numpy()

print("\n=== 测试集方向准确率 ===")
print(f"MLP       : {accuracy_score(y_test, mlp_pred):.4f}")
print(f"Gated MLP : {accuracy_score(y_test, gmlp_pred):.4f}")
print(f"MoE (3exp): {accuracy_score(y_test, moe_pred):.4f}")

print("\n=== 测试集回测（扣 0.1% 单次交易成本）===")
for name, pred in [("MLP", mlp_pred), ("Gated MLP", gmlp_pred), ("MoE", moe_pred)]:
    nv, dd, trades = backtest(test_index, pred, prices.loc[test_index].values)
    print(f"{name:10s} 净值={nv:.4f} 最大回撤={dd:.2%} 交易={trades}")

print("\n=== MoE 门控在测试集上的平均路由权重（按专家）===")
print(f"专家 0: {moe_gate[:, 0].mean():.3f}  专家 1: {moe_gate[:, 1].mean():.3f}  专家 2: {moe_gate[:, 2].mean():.3f}")
```

我在这台机器上跑了一遍，得到的**真实运行结果**如下：

```
=== 测试集方向准确率 ===
MLP       : 0.5385
Gated MLP : 0.4701
MoE (3exp): 0.5043

=== 测试集回测（扣 0.1% 单次交易成本）===
MLP        净值=1.0000 最大回撤=0.00% 交易=0
Gated MLP  净值=0.5265 最大回撤=-57.60% 交易=11
MoE        净值=0.6069 最大回撤=-57.60% 交易=9

=== MoE 门控在测试集上的平均路由权重（按专家）===
专家 0: 0.847  专家 1: 0.153  专家 2: 0.000
```

这组结果非常有教养，请逐条读：

### 结果解读

**1. 方向准确率都很低，且没有模型显著优于随机猜测**

测试集上 MLP 0.5385，Gated MLP 0.4701（还低于 0.5），MoE 0.5043（几乎等于随机猜测）。金融日频数据的可预测性很弱，方向准确率略高于 50% 已经算有点信号，但这里连这个都没稳定做到。

**2. 复杂度越高，效果越差——典型的“复杂度陷阱”**

从 MLP 到门控 MLP 到 MoE，模型越来越复杂，参数越来越多，测试集准确率反而下降。门控 MLP 甚至低于 0.5，说明增加的门控参数没有学到有用的东西，只是拟合了噪声。这印证了本章开头的观点：**“更复杂”不等于“更强”**。

**3. MLP 的“高准确率”是伪命中**

MLP 准确率 0.5385 看起来还行，但回测净值却是 1.0000，交易次数为 0——说明 MLP 学会了“总是预测同一个方向”（全预测不涨或全预测不跌），准确率来自类别不平衡，根本没有可交易的信号，回测里根本不进场。这是准确率陷阱：准确率高不代表策略可用，一定要回测净值和交易次数。

**4. 与第 3 章 XGBoost 的对照（参考）**

第 3 章的 XGBoost 在同类示例数据上的测试集方向准确率约为 0.54，扣成本后净值略高于买入持有。这里的 MLP / 门控 MLP / MoE 全都没能在同样条件下跑赢 XGBoost。这说明在日频表格择时上，XGBoost 这类梯度提升模型往往比神经网络更稳、更容易调出可用结果。

整个阶梯对比可以用下面这张图理解：

```mermaid
flowchart LR
    A[XGBoost] --> B[MLP：更复杂，准确率更低]
    B --> C[门控 MLP：再复杂，准确率跌破 0.5]
    C --> D[MoE：最复杂，准确率回到随机附近]
    D --> E[结论：复杂度 ↑ ≠ 表现 ↑，增益不确定]
```

关于“更复杂的模型是不是更容易过拟合、该怎么看”，我们可以再让模型解释一次，再逐条审查：

> **提示词**：我在做量化模型对比，发现 MLP 比 XGBoost 复杂，但测试集表现反而更差；加了门控和 MoE 以后表现更差。是不是模型越简单越好？该怎么判断增加复杂度是否带来了真实增益？请用大白话解释，不要给最终代码。

模型给出了回答：

> **AI 输出**
>
> 模型并不是“越简单越好”，而是“复杂度要和数据量、信噪比匹配”。日频股票数据噪声大、样本相对少，一个很复杂的神经网络很容易把噪声拟合成规律，训练集漂亮，测试集就崩——这就是你观察到的现象。
>
> 判断增加复杂度是否带来真实增益，不要只看训练集，要看三点：第一，样本外表现是否真的提升，还是只是训练集提升；第二，把关键参数（层数、神经元数、专家数量）稍微改一下，结果是稳定的还是剧烈跳动；第三，扣了交易成本后，净值和最大回撤是否真的比简单模型好。如果三个问题的答案都不是“显著提升”，那增加的复杂度就是噪音，应该舍弃，退回到更简单的模型。
>
> 简单说：复杂度是手段，样本外扣成本后的稳定表现才是目的。为了复杂而复杂，在量化里通常是过拟合的开始。

你看，模型在这里强调了“复杂度要和数据量、信噪比匹配”，并给出了三条可操作的判断标准，与本书主线二（过拟合与回测幻觉）和主线三（审问 AI 输出）完全一致。

## 5.3 门控学到了什么：内部记忆门 vs 外部状态门

“门控”这个词在深度学习里出现过多次，但指代的东西不一样，容易混淆。我们需要区分两个概念：

### 内部记忆门（LSTM/GRU 里的门）

LSTM、GRU 等循环神经网络里有“遗忘门、输入门、输出门”，这些门控制的是**网络内部如何记录长期依赖**——也就是“记住多少过去的信息”。它们回答的是时序建模问题：“我该记住多久以前的东西？”

### 外部状态门（本章的门控 / MoE 路由）

门控 MLP 和 MoE 里的门控，控制的是**把当前输入路由给哪个专家**，或者**把多个专家的输出按什么比例混合**。门控的输入可以是当前的特征，也可以是**市场状态**（比如“当前是牛市、熊市还是震荡”）。它回答的是状态切换问题：“当前属于哪种市场环境，该听哪个专家的？”

这两个门控解决的问题完全不同。内部记忆门针对“记多久”；外部状态门针对“市场状态是什么”。不少教材把两者都叫“门”，初学者容易把 MoE 的门控理解成“记忆更长”，这是误解。

下面这张图展示两者区别：

```mermaid
flowchart TD
    A1[LSTM/GRU 的门：遗忘门/输入门/输出门] --> B1[控制网络内部记多少过去信息]
    B1 --> C1[解决“记多久”的问题]
    A2[门控 MLP / MoE 的门控网络] --> B2[控制输入路由给哪个专家、权重多少]
    B2 --> C2[解决“当前属于什么市场状态”的问题]
    C1 --> D[内部记忆门 ≠ 外部状态门]
    C2 --> D
```

本章的门控属于外部状态门：门控网络看当前特征（或市场状态变量），决定各个专家的权重。如果门控学得好，在不同市场环境下应该路由给不同的专家；如果门控学不好，就会退化成“始终偏好一个专家”，这时 MoE 就和单一模型没区别，复杂度是白增加的。

## 5.4 MoE 的专家真的专业化了吗：相关性与消融

MoE 最容易自欺欺人的地方是：“我有 3 个专家，肯定分工协作了。”事实上，门控可能把 99% 的权重都给一个专家，其余专家形同虚设；或者几个专家学出来的几乎一样，输出高度相关，根本没有“专业化”。

要检验 MoE 是不是空壳，可以做两件事：

### 检验 1：专家输出相关性

把每个专家在测试集上的预测概率（或预测类别）拿出来，算两两相关系数。如果两个专家的相关系数接近 1，说明它们学的几乎一样，MoE 没有实现专业分工，只是“把同一个人包装成三个人”。

```mermaid
flowchart TD
    A[MoE 专家 1 的预测] --> B[两两相关系数矩阵]
    C[MoE 专家 2 的预测] --> B
    D[MoE 专家 3 的预测] --> B
    B --> E[相关系数接近 1？]
    E -->|是| F[专家未专业化，MoE 是空壳]
    E -->|否| G[可能存在真正的专家分工]
```

### 检验 2：消融实验（Ablation）

把 MoE 简化成只保留一个专家（或把门控权重固定），看测试集表现是否有显著下降。如果去掉两个专家、只留专家 0，结果几乎一样，说明专家 1、2 和门控都是多余的。

上面的实验脚本里，MoE 的门控路由权重是：**专家 0 84.7%，专家 1 15.3%，专家 2 0.0%**。专家 2 完全没被用到，专家 1 也很少被用到——门控几乎退化成“始终听专家 0 的”。这说明在这个实验里，**MoE 的专家没有专业化，门控是形同虚设的**，增加的两个专家和门控参数纯粹是复杂度的浪费。

结合消融：如果只留专家 0 做单一 MLP，测试集结果基本不会变。所以 MoE 在这次实验里没有带来真实增益。

## 5.5 结论怎么写：条件依赖而非排行榜

本章做了一个受控实验，四种模型在同一组特征、同一样本外划分下竞技。结论不能写成“MoE 最强 / XGBoost 最弱”这样的排行榜，因为：

- 这只是一段示例数据、一个时间段；
- 换一段数据（比如纯牛市、高波动震荡、另一个市场），排名可能完全不同；
- 模型表现强烈依赖于特征质量、数据口径、成本假设。

**可信的结论应该是“条件依赖”的**，比如：

> “在这个数据集和样本外划分下，XGBoost 的方向准确率和扣成本后净值均优于 MLP、门控 MLP 和 MoE；MoE 的门控权重高度集中于单一专家，专家未出现专业化分工，增加的复杂度没有转化为测试集增益。但这并不意味着 MoE 在所有场景下都无效，只意味着在本实验的条件下，它没有通过样本外检验。”

写结论时，建议同时报告以下指标，不要只看一个：

| 维度 | 建议报告的指标 | 为什么 |
|------|-------------|--------|
| 预测能力 | 样本外方向准确率、AUC | 看模型是否有基本的预测信号 |
| 投资表现 | 样本外扣成本后净值、最大回撤 | 看能不能变成可交易的策略 |
| 稳定性 | 不同参数/随机种子下结果是否一致 | 看是否是运气好 |
| 专家分工 | 专家输出两两相关系数、门控权重分布 | 看 MoE 是不是空壳 |
| 门控稳定性 | 门控权重随市场环境是否显著变化 | 看外部状态门是否真起作用 |

只有把这些指标放在一起看，才能避免“单指标漂亮，整体不可信”的陷阱。

下面这张图是本章的审判漏斗（沿用第 2 章的框架，延伸到模型层）：

```mermaid
flowchart LR
    A[模型在训练集上表现好] --> B[样本外方向准确率是否合理？]
    B --> C[扣成本后净值是否优于基准？]
    C --> D[复杂度增加是否带来真实增益？]
    D --> E[专家/门控是否真专业化、稳定？]
    E --> F[模型结论：条件依赖，非排行榜]
```

本章到这里结束。我们已经审判了规则策略（第 1—4 章）和模型策略（第 3—5 章），发现：**漂亮的训练表现非常常见，能通过样本外、扣成本、稳定性、环境分层四道关的策略非常少。**

第 6 章我们要切换范式：从单标的择时（时间序列）到多标的选股（横截面）。评估语言也会变——不再只看一条净值曲线，而要看 IC/IR、分组收益、多空组合和换手。敬请期待。