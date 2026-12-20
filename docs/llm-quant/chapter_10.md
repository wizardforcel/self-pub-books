# 第 10 章 用 vibecoding 搭一个研究工作台

前九章我们建立了完整的审判体系：数据体检、择时与选股回测、模型对比、基本面与文本因子、HAF 大模型因子流水线。这些方法论只有落成能用的工具，才会真正改变研究效率。本章用 vibecoding（让大模型生成代码，人类负责审查与迭代）的方式，搭一个**研究工作台**。

工作台不是交易终端，也不连券商 API，也不下单。它只有一个目的：**让假设更快被检验、更快被淘汰。** 每一个功能都要服务于“提出假设 → 跑回测 → 看结果 → 发现问题 → 改假设”这个循环。

## 10.1 边界：研究工作台不是交易终端

先说清楚工作台**不做**什么，避免期望错位：

```mermaid
flowchart TD
    A[研究工作台] --> B[假设更快被检验和淘汰]
    A --> C[不做：实盘下单]
    A --> D[不做：资金管理]
    A --> E[不做：自动交易与券商 API 对接]
    A --> F[不做：连券商交易系统]
```

工作台里的回测是**研究用回测**，用来判断一个假设是否值得继续投入时间；它不等于实盘表现，也不保证可交付性。把工作台当交易终端使用，是最大的边界错误。

## 10.2 需求定义：工作台要回答的三个问题

在让大模型生成代码之前，先写清工作台要回答的三个问题。需求越具体，生成的代码越可控，审查也越容易：

1. **换区间还成立吗？** 把回测区间换成另一段历史时期，结果是否稳定？（样本外直觉）
2. **加成本后剩多少？** 佣金、印花税、滑点加进去，净值是否仍为正且优于基准？（成本意识）
3. **和基准比增量在哪？** 与买入持有基准相比，超额收益来自哪段时期、哪种市场环境？（基准对照）

这三个问题直接对应第 2 章的五步审判框架。工作台里的每一张图、每一个数字，都应该服务于这三个问题的回答。

**需求定义的例子**（可直接交给大模型生成第一版原型）：

> 做一个单文件的研究工作台：用户上传价格 CSV，选择策略（双均线交叉）和参数（短期窗口、长期窗口、交易成本）、设定回测截止日，输出策略净值、基准净值、最大回撤、交易次数、扣成本后净值；截止日之后的数据不得出现在回测里；每次运行自动保存参数版本与结果记录。

## 10.3 原型生成：Streamlit/Gradio 单文件起步

不要一开始就搞前后端分离、数据库、用户系统。编程入门者用 Streamlit 或 Gradio，一个 `.py` 单文件就能跑通最小原型，迭代快，审查也简单。

下面是工作台原型的核心回测内核（单文件，可直接运行；不依赖 Streamlit，但可以直接嵌入 Streamlit 界面）：

```python
"""
第 10 章：研究工作台回测内核原型（单文件，带详细注释）。

可直接运行：python workbench_demo.py
输出：回测指标、运行记录、净值/回撤图表 workbench_backtest.png
"""

import warnings

warnings.filterwarnings("ignore")
import numpy as np
import pandas as pd
import matplotlib

matplotlib.use("Agg")
import matplotlib.pyplot as plt

np.random.seed(42)

# 示例价格数据（工作台里通常是用户上传的 CSV/Parquet）
days = pd.date_range("2022-01-01", periods=300, freq="B")
close = 100 + np.cumsum(np.random.normal(0, 1.0, size=len(days)))
df = pd.DataFrame({"close": close}, index=days)


def run_backtest(df, short_window, long_window, cost_per_trade=0.001, cutoff_date=None):
    """
    工作台的回测内核。所有可变参数都从外部传入，函数内部不硬编码。

    防未来信息保护：
    - cutoff_date：如果提供，只使用截止日之前的数据；截止日之后的
      行情不可见，模拟“真实回测时未来数据不可得”的边界。
    - 信号用收盘后计算，持仓 shift(1) 后生效，绝不让当天收盘信号
      影响当天收益。
    """
    if cutoff_date is not None:
        df = df.loc[df.index <= cutoff_date].copy()
        if len(df) < long_window + 5:
            raise ValueError("截止日期过近，数据不足以计算长期均线")

    ma_short = df["close"].rolling(short_window).mean()
    ma_long = df["close"].rolling(long_window).mean()
    signal = (ma_short > ma_long).astype(int)
    position = signal.shift(1).fillna(0)

    ret = df["close"].pct_change().fillna(0)
    strat_ret = position * ret
    trade = position.diff().fillna(0).abs()
    cost = trade * cost_per_trade
    net_ret = strat_ret - cost

    net_value = (1 + net_ret).cumprod()
    benchmark = (1 + ret).cumprod()
    running_max = net_value.cummax()
    drawdown = (net_value - running_max) / running_max

    return {
        "short_window": short_window,
        "long_window": long_window,
        "cost_per_trade": cost_per_trade,
        "cutoff_date": str(cutoff_date) if cutoff_date else "全样本",
        "n_days": len(df),
        "n_trades": int((trade != 0).sum()),
        "total_cost": float(cost.sum()),
        "final_net_value": float(net_value.iloc[-1]),
        "benchmark_net_value": float(benchmark.iloc[-1]),
        "max_drawdown": float(drawdown.min()),
        "net_value": net_value,
        "benchmark": benchmark,
        "drawdown": drawdown,
    }


# 工作台“用户”设定参数并运行（模拟界面输入）
params = {
    "short_window": 5,
    "long_window": 20,
    "cost_per_trade": 0.001,
    "cutoff_date": pd.Timestamp("2022-09-30"),
}
result = run_backtest(df, **params)

print("=== 研究工作台回测结果（参数来自界面输入，不可硬编码） ===")
for k in ["short_window", "long_window", "cost_per_trade", "cutoff_date", "n_days", "n_trades"]:
    print(f"  {k}: {result[k]}")
print(f"  总成本：{result['total_cost']:.4f}")
print(f"  策略最终净值：{result['final_net_value']:.4f}")
print(f"  基准最终净值：{result['benchmark_net_value']:.4f}")
print(f"  最大回撤：{result['max_drawdown']:.2%}")

# 截止日保护验证
result_full = run_backtest(df, short_window=5, long_window=20, cost_per_trade=0.001)
print(f"\n不加截止日保护（全样本 300 天）净值：{result_full['final_net_value']:.4f}")
print(f"加截止日保护（截至 2022-09-30）净值：{result['final_net_value']:.4f}")

# 运行记录（应落盘，供复现与审计）
record = {
    "run_id": "workbench_run_001",
    "params": params,
    "result_summary": {k: result[k] for k in [
        "n_days", "n_trades", "total_cost", "final_net_value",
        "benchmark_net_value", "max_drawdown",
    ]},
}
print("\n=== 本次运行记录 ===")
print(record)

# 画图
fig, axes = plt.subplots(2, 1, figsize=(10, 7))
axes[0].plot(result["net_value"].index, result["net_value"], label="策略净值")
axes[0].plot(result["benchmark"].index, result["benchmark"], label="基准", alpha=0.7)
if params["cutoff_date"]:
    axes[0].axvline(params["cutoff_date"], color="red", linestyle="--", label="回测截止日")
axes[0].set_title("双均线交叉回测（截止日后数据不可见）")
axes[0].legend()
axes[0].grid(True, alpha=0.3)
axes[1].plot(result["drawdown"].index, result["drawdown"], label="回撤", color="indianred")
axes[1].set_title("回撤曲线")
axes[1].legend()
axes[1].grid(True, alpha=0.3)
plt.tight_layout()
plt.savefig("workbench_backtest.png")
print("\n图表已保存 workbench_backtest.png")
```

运行结果（固定随机种子，直接复制运行可得一致数字）：

```
=== 研究工作台回测结果（参数来自界面输入，不可硬编码） ===
  short_window: 5
  long_window: 20
  cost_per_trade: 0.001
  cutoff_date: 2022-09-30 00:00:00
  n_days: 195
  n_trades: 10
  总成本：0.0100
  策略最终净值：0.9688
  基准最终净值：0.9281
  最大回撤：-9.61%

不加截止日保护（全样本 300 天）净值：0.9928
加截止日保护（截至 2022-09-30）净值：0.9688
```

两组数字不同，说明截止日保护生效了：带截止日的回测没有偷看 2022-09-30 之后的数据。如果工作台不做这个保护，用户选“截止日”也形同虚设，回测结果就会泄露未来信息。

## 10.4 审查纠偏：把五步框架翻译成代码审查清单

大模型生成原型后，不能直接上线。第 2 章的五步审判框架要翻译成工作台代码审查清单，每生成一版代码就过一遍：

| 审查项 | 对应五步 | 代码里要查什么 |
|--------|---------|--------------|
| 有没有基准对照 | 基准对照 | 代码里是否同时算“买入持有基准”并画在同一张图 |
| 截止日是否独立 | 样本外 | 回测是否严格截止于用户选定日期，之后数据不可见 |
| 成本是否可调 | 成本后净值 | 佣金/印花税/滑点是否是参数，而不是硬编码 |
| 换手率是否算出 | 成本后净值 | 是否统计交易次数并扣除成本 |
| 参数是否正确传入 | 参数稳定性 | 界面改参数、回测结果是否跟着变，而不是硬编码在内核 |
| 未来信息 | 样本外/防前视 | 信号是否 shift(1) 后生效，截止日后数据是否被过滤 |

下面是一个真实的 AI 审查示范，展示“一问一答”怎么做：

> **提示词**：我用大模型生成了一个研究工作台的回测内核，请帮我审查：有没有未来信息泄露？参数是否真的从界面传入，还是硬编码？截止日保护是否生效？请列出检查项，不要直接重写整段代码。

模型给出了回答：

> **AI 输出**
>
> 审查建议按下面这几条检查，不需要直接重写代码：
>
> 1. **未来信息**：信号是否用 `shift(1)` 后才作为持仓？截止日之后的数据是否被过滤？`pct_change()` 是否只用截至当日的收盘价？
> 2. **参数传递**：短期窗口、长期窗口、交易成本是否都作为函数参数？有没有写死在函数内部的数字（比如硬编码 `rolling(5)`）？
> 3. **截止日保护**：代码里是否有 `df.loc[df.index <= cutoff_date]` 这样的过滤？截止日为 None 时是否退化成全样本（并明确标注）？
> 4. **成本**：交易次数是否统计？佣金是否乘以换手次数从净收益里扣除？
> 5. **结果记录**：每次运行是否把参数和结果一起落盘，方便复现？

你看，模型没有直接给“修改后的代码”，而是给出了可操作的检查清单——这正是审查纠偏该有的形式：把第 2 章五步框架翻译成**代码审查问题**，让人类来判断，而不是让大模型一键“修好”。

## 10.5 迭代修改：通过改代码读懂代码

原型跑通后，不要只会“再让 AI 改一版”。最好的读懂代码的方式，是**亲手改代码**：

- 把参数从 5/20 改成 10/50，看净值、回撤、交易次数怎么变（第 1.4 节的参数敏感性，在工作台里秒出结果）；
- 把成本从 0.1% 改成 0.3%，看扣成本后净值是否还为正；
- 把截止日往前移一段，看样本外表现是否衰减；
- 把“均线交叉”改成“RSI 反转”，看代码结构要在哪里改，哪些部分是通用内核，哪些是策略特定。

每改一次，就多读懂一行代码。工作台的价值不在“能跑”，而在“改了之后你知道发生了什么”。

## 10.6 固化与验收：缓存、版本记录与反爽文设计

工作台进入日常使用前，要固化三条工程习惯，避免变成“看起来很好用、结果不可信”的爽文工具：

1. **缓存与版本记录**：每次模型调用（如果工作台里有大模型成分，比如自动生成因子标签）都要记录模型名、提示词版本、温度、时间戳，并按内容哈希缓存，同一份输入不重复调用——这既省钱，也保证结果可复现（第 8 章已详细展开）。
2. **结果落盘**：每次回测把参数、数据版本、截止日、指标结果一起写入磁盘（JSON/CSV），不要只显示在屏幕上。半年后想复现某次结论，有记录可查。
3. **反爽文设计**：界面默认**不显示回测截止日之后的数据**，不展示“截止日之后的超额收益”，不让用户在回测界面里看到未来行情；LLM 模块带缓存和版本记录，避免“每次问每次不一样”。

验收标准：把工作台交给没参与开发的同事，让他按第 10.2 节的三个问题各跑一次，如果能独立回答“换区间还成立吗、加成本后剩多少、增量在哪”，工作台就算验收通过。

关于“用 vibecoding 搭工作台，怎么知道生成的代码可不可信”，我们可以再让模型解释一次：

> **提示词**：我用大模型生成了研究工作台的回测内核，代码能跑出结果，但我完全不懂 Streamlit 也没写过回测代码。怎么判断生成的代码可不可信？该问模型什么，又该自己检查什么？请用大白话解释，不要给最终代码。

模型给出了回答：

> **AI 输出**
>
> 代码能跑出结果，只是第一步。判断可不可信，看四点：第一，看它有没有“硬编码”——参数是不是都从界面传入，还是有的数字写死在函数里；第二，看它有没有偷看未来——信号是不是收盘后才算、持仓是不是 shift(1) 后生效、截止日之后的数据是否被过滤；第三，看它有没有算成本——交易次数、佣金是否从净收益里扣；第四，看结果能不能复现——同样的参数和数据，跑两次结果是否一致。你可以把这些问题直接发给模型，让它逐条解释代码里对应的位置，但最后“是否可信”的判断由你来做：模型解释了什么，你就去代码里找到那几行，确认它们真的这么写。

你看，模型在这里把判断标准拆成了“硬编码、未来信息、成本、可复现”四条，正好对应第 10.4 节的审查清单——又是一次“审问 AI 输出”而不是“照抄结论”的示范。

本章到这里结束。你已经有了一个可运行的研究工作台原型，并且知道了怎么审查它、怎么改它、怎么固化它。第 11 章是全书的收束：从模糊想法到可检验假设，设计一次完整研究，写一份研究备忘录，最后回答“当一键生成几十个因子，你凭什么信一个”。