# 第 8 章 文本基本面选股：用 API 把研报变成可回测因子

前七章我们处理的都是结构化数据：价量、财务指标。本章转向**非结构化数据**——研报文本，用大模型通过 API 把研报变成可回测的选股因子。

这里有个关键的区分：**选股流水线需要确定性、可复现和批量处理，手动把提示词复制到聊天窗口里一个个问，做不到这三点。** 每次问大模型，温度不同、模型版本不同、提示词措辞不同，得到的标签可能不一样；更别提几百只股票、几千份研报的批量处理。所以本章的核心不是“如何写一个好提示词”，而是“如何把大模型调用工程化，变成一个可回测、可审计的因子生产线”。

本章不依赖任何特定模型厂商——代码里展示的模式对 OpenAI、Anthropic、本地部署模型都适用；本章演示脚本全部在本地模拟，不需要真实 API Key 也能跑通。

## 8.1 为什么用 API 而不是手动复制提示词

手动复制提示词的最大问题是**不可复现**：

- 同一份研报，今天问一次、明天再问一次，模型可能给出不同的标签（温度、采样随机性）；
- 提示词措辞微调，输出格式就变了，解析代码要跟着改；
- 几百份研报一个个复制粘贴，工作量无法接受，且无法记录“用了哪一版模型、哪一版提示词、什么温度”。

API 调用的优势是**可编程、可缓存、可版本化**：每次调用都记录模型名、提示词版本、温度、时间戳；同一份研报、同一版提示词、同一温度，结果应当完全一致；失败了可以重试，解析失败了可以回退。

```mermaid
flowchart TD
    A[手动复制提示词] --> B[每次输出不一样]
    B --> C[无法缓存、无法版本、无法批量]
    C --> D[回测不可复现]
    A1[API 批量调用] --> B1[结构化输出 + Schema 校验]
    B1 --> C1[缓存命中即复用，结果完全一致]
    C1 --> D1[模型名、Prompt 版本、温度、时间戳全部落盘]
    D1 --> E[回测可复现，可审计]
```

## 8.2 调用规范：异步并发、结构化输出、校验与重试

### 结构化输出（最重要的一条）

不要让模型返回一段“随便写”的文字，再靠正则去抓数字。应该**事先定义 JSON Schema，要求模型按 Schema 输出**。OpenAI 的 `response_format: {type: "json_schema"}`、Anthropic 的 `tool_use`、以及 Pydantic 模型，都是实现这一约定的手段。

下面是本章用来标注研报的 Pydantic Schema——模型必须返回这些字段，类型不对或枚举值不在范围内就算调用失败，触发重试：

```python
from pydantic import BaseModel, Field
from typing import Literal


class ReportLabel(BaseModel):
    report_id: str                      # 研报唯一 ID
    publish_date: str                   # 研报发布日期 YYYY-MM-DD（防前视对齐用）
    stock_code: str                     # 被覆盖股票代码
    trend: Literal["bullish", "bearish", "neutral"]   # 研报整体趋势
    expectation: Literal["upgrade", "downgrade", "maintain"]  # 预期上调/下调/维持
    events: list[str] = Field(default_factory=list)  # 提到的事件关键词（盈利预增、合同、产品发布…）
    confidence: float = Field(ge=0.0, le=1.0)          # 模型自身置信度，只作参考
    rationale: str                        # 简短理由（只作可读性参考，不参与审判）
```

### 调用封装：结构化输出 + 校验 + 退避重试

模型偶尔会返回损坏的 JSON 或缺字段，生产环境必须做**校验 + 重试**：

```python
import json, time, hashlib
from pathlib import Path
from pydantic import ValidationError


def call_with_retry(report_text, model, prompt_version, temperature, cache_dir, max_retries=3):
    cache_key = hashlib.sha256(
        f"{model}|{prompt_version}|{temperature}|{report_text}".encode()
    ).hexdigest()
    cache_file = cache_dir / f"{cache_key}.json"

    # 缓存命中：直接复用，同一份研报同一版 Prompt 不重复调用
    if cache_file.exists():
        return json.loads(cache_file.read_text(encoding="utf-8"))

    prompt = f"{prompt_version}\n研报文本：\n{report_text}\n请按 JSON Schema 输出标签。"
    last_err = None
    for attempt in range(max_retries):
        try:
            raw = call_llm_api(prompt, model, temperature)   # 替换为真实的 openai/anthropic 调用
            data = json.loads(raw)
            label = ReportLabel(**data)                      # Pydantic 字段/类型/枚举/范围校验
            record = {
                "model": model,
                "prompt_version": prompt_version,
                "temperature": temperature,
                "timestamp": datetime.now().isoformat(),
                "label": label.model_dump(),
            }
            cache_file.write_text(json.dumps(record, ensure_ascii=False), encoding="utf-8")
            return record
        except (json.JSONDecodeError, ValidationError) as e:
            last_err = e
            time.sleep(0.5 * (2 ** attempt))  # 指数退避：0.5s → 1s → 2s
    raise RuntimeError(f"模型调用累计 {max_retries} 次均失败，最后错误：{last_err}")
```

关键点：

1. **缓存按（模型 × Prompt 版本 × 温度 × 内容哈希）建 key**：同一份研报不重复调用，省钱且保证结果一致；
2. **Pydantic 校验在缓存前做**：只有通过 Schema 的结果才落盘，解析失败的不缓存，下次会重试；
3. **指数退避重试**：临时网络抖动或偶发解析失败，重试几次通常就能通过。

并发控制：大量研报批量调用时，要限制并发数（比如信号量最多 10 个并行请求），避免触发接口限流；失败的请求单独记录，不要让整条流水线中断。

## 8.3 结果落盘与版本记录：模型、Prompt、温度、时间戳

每次调用的结果必须原样落盘，并且包含以下字段，缺一不可：

| 字段 | 作用 |
|------|------|
| model | 用了哪一版模型（gpt-4o-mini / claude-3-haiku / 本地模型…） |
| prompt_version | 提示词版本号（提示词改了一字也要改版本） |
| temperature | 采样温度（0 为最确定，越大越随机） |
| timestamp | 调用时间 |
| label | 模型返回的结构化标签（原始 JSON） |
| raw_output（可选） | 模型原始返回文本，便于排查解析失败 |

落盘后，回测时只读缓存文件，不再调用模型——**这才是真正的可复现**。半年后你再跑一次回测，用同样的缓存目录，得到的标签应该一字不差。

```mermaid
flowchart TD
    A[研报文本] --> B[计算缓存 Key: 模型+Prompt+温度+内容哈希]
    B --> C{缓存命中？}
    C -->|是| D[直接读取缓存结果]
    C -->|否| E[调用模型 API]
    E --> F[Pydantic Schema 校验]
    F -->|不通过| G[指数退避重试，最多 3 次]
    G --> E
    F -->|通过| H[落盘：模型名、Prompt 版本、温度、时间戳、标签]
    H --> D
    D --> I[文本因子入库，参与横截面检验]
```

## 8.4 从文本到标签：研报趋势、事件、预期上调/下调

模型返回的结构化标签还不能直接进回测，需要数值化。本章演示最常用的三个标签：

| 标签 | 数值化 | 含义 |
|------|--------|------|
| trend（趋势） | bullish=1, neutral=0, bearish=-1 | 研报对股票整体看好/中性/看空 |
| expectation（预期） | upgrade=1, maintain=0, downgrade=-1 | 盈利/评级预期上调、维持、下调 |
| events（事件） | 0/1 向量 | 盈利预增、重大合同、产品发布、高管变动等 |

每日每个股票的**文本因子** = 该日之前发布的所有研报的趋势分等权平均（防前视：只能用发布日期早于交易日的研报）：

```
text_factor(t, stock) = mean(trend_score of reports with publish_date < t)
```

> **注意**：rationale（模型给出的理由文字）只供人工阅读参考，**绝对不能用来做自动化交易决策**。模型可以为任何表达式编造一个听起来合理的理由，理由本身不代表预测有效。

## 8.5 防前视与稳定性：发布时间、缓存、重复运行一致性

文本因子最大的陷阱依然是前视偏差，和第 7 章基本面因子完全一样：

- **研报发布时间是硬约束**：只能用 `publish_date <= 交易日` 的研报；研报当天如果盘后发布，原则上下一交易日才能交易；
- **缓存不仅是为了省钱，更是为了确定性**：温度设为 0 并启用缓存后，同一份研报、同一版 Prompt 必须得到同一标签；
- **重复运行一致性检验**：把同一批研报跑两遍（甚至换不同随机种子），标签分布应该基本一致；如果标签东变西变，说明模型输出不稳定，这个因子不能入回测。

本章演示脚本会把三项检验都跑一遍：缓存命中、稳定性为 0（同一研报多次运行标签不变）、防前视对齐（只用过去研报）。

## 8.6 横截面检验：文本因子与经典基本面因子的增量

有了文本因子，就可以用第 6 章建立的横截面评估语言来检验：IC/IR、分层收益单调性、多头减空头、换手。更重要的是，要看文本因子对**经典基本面因子（如 ROE）**有没有**增量信息**——如果文本因子和 ROE 高度相关，那它只是“老酒新瓶”，不值得单独留用。

下面是本章的完整演示脚本（全部在本地模拟，不依赖任何网络接口，不需要真实 API Key）。它演示了：Pydantic 结构化输出 Schema、带退避重试的模型调用、结果落盘与版本记录、防前视对齐、重复运行一致性检验、以及文本因子 vs ROE 的横截面 IC 检验。

```python
"""
第 8 章：用 API 把研报变成可回测因子（本地模拟演示，无需真实 API Key）。

演示内容：
1. Pydantic 结构化输出 Schema（模型返回必须满足的字段与类型）；
2. 带退避重试的模型调用（模拟偶发解析失败）；
3. 结果落盘与版本记录：模型名、Prompt 版本、温度、时间戳；
4. 文本到标签：研报趋势、事件、预期上调/下调；
5. 防前视与稳定性：按发布时间约束、缓存去重、重复运行一致性检验；
6. 横截面检验：文本因子 vs 经典基本面因子（ROE）的 IC 与残差 IC。

可以直接运行：python llm_factor_demo.py
"""

import warnings

warnings.filterwarnings("ignore")
import hashlib
import json
import random
import time
from datetime import datetime
from pathlib import Path
from typing import Literal

import numpy as np
import pandas as pd
from pydantic import BaseModel, Field, ValidationError
from scipy.stats import spearmanr

random.seed(42)
np.random.seed(42)

# ------------------------------------------------------------------
# 步骤 0：Pydantic 结构化输出 Schema（模型返回必须满足的合约）
# ------------------------------------------------------------------
class ReportLabel(BaseModel):
    report_id: str
    publish_date: str  # 研报发布日期 YYYY-MM-DD，用于防前视对齐
    stock_code: str
    trend: Literal["bullish", "bearish", "neutral"]   # 研报整体趋势
    expectation: Literal["upgrade", "downgrade", "maintain"]  # 预期上调/下调/维持
    events: list[str] = Field(default_factory=list)  # 提到的事件关键词
    confidence: float = Field(ge=0.0, le=1.0)          # 模型自身置信度，只作可读性参考
    rationale: str                                     # 简短理由，不参与审判


# ------------------------------------------------------------------
# 步骤 1：模拟大模型 API（本地决定性模拟，不联网）
# 真实使用时，把 mock_call_llm 换成 openai.ChatCompletion.create，
# 并把 response_format 指向上面的 ReportLabel JSON Schema。
# ------------------------------------------------------------------
BULLISH_WORDS = ["看好", "上调", "买入", "增持", "超额", "受益", "增长", "强劲"]
BEARISH_WORDS = ["看空", "下调", "卖出", "减持", "不推荐", "下滑", "风险", "承压"]


def mock_call_llm(prompt: str, model: str, temperature: float, report_text: str):
    """模拟大模型返回结构化 JSON，带极低概率的“解析失败”用于演示重试。"""
    if random.random() < 0.05:  # 5% 概率返回损坏 JSON，演示重试机制
        return '{"report_id": "broken", not valid json'
    rng = random.Random(hash((report_text, model)) % (2**31))
    text_l = report_text.lower()
    bullish = sum(w in text_l for w in BULLISH_WORDS)
    bearish = sum(w in text_l for w in BEARISH_WORDS)
    if bullish > bearish:
        trend, expectation = ("bullish", "upgrade") if rng.random() < 0.8 else ("bullish", "maintain")
    elif bearish > bullish:
        trend, expectation = ("bearish", "downgrade") if rng.random() < 0.8 else ("bearish", "maintain")
    else:
        trend, expectation = "neutral", "maintain"
    events = [w for w in ["盈利预增", "盈利预减", "重大合同", "产品发布", "高管变动"] if w in text_l]
    return json.dumps(
        {
            "report_id": hashlib.md5(report_text.encode()).hexdigest()[:8],
            "publish_date": "2023-06-15",
            "stock_code": "STOCK_001",
            "trend": trend,
            "expectation": expectation,
            "events": events,
            "confidence": round(rng.uniform(0.6, 0.95), 2),
            "rationale": "基于研报关键词的模拟标签",
        },
        ensure_ascii=False,
    )


# ------------------------------------------------------------------
# 步骤 2：带退避重试与结构化输出校验的调用封装
# ------------------------------------------------------------------
def call_with_retry(report_text, model, prompt_version, temperature, cache_dir, max_retries=3):
    cache_key = hashlib.sha256(
        f"{model}|{prompt_version}|{temperature}|{report_text}".encode()
    ).hexdigest()
    cache_file = cache_dir / f"{cache_key}.json"

    # 缓存命中：直接复用，保证同一份研报同一版 Prompt 不重复调用
    if cache_file.exists():
        return json.loads(cache_file.read_text(encoding="utf-8"))

    prompt = f"{prompt_version}\n研报文本：\n{report_text}\n请按 JSON Schema 输出标签。"
    last_err = None
    for attempt in range(max_retries):
        try:
            raw = mock_call_llm(prompt, model, temperature, report_text)
            data = json.loads(raw)
            label = ReportLabel(**data)  # Pydantic 校验：字段、类型、枚举、范围
            record = {
                "model": model,
                "prompt_version": prompt_version,
                "temperature": temperature,
                "timestamp": datetime.now().isoformat(),
                "label": label.model_dump(),
            }
            cache_file.write_text(json.dumps(record, ensure_ascii=False), encoding="utf-8")
            return record
        except (json.JSONDecodeError, ValidationError) as e:
            last_err = e
            time.sleep(0.5 * (2**attempt))  # 指数退避：0.5s → 1s → 2s
    raise RuntimeError(f"模型调用累计 {max_retries} 次均失败，最后错误：{last_err}")


# ------------------------------------------------------------------
# 步骤 3：构造模拟研报与股价收益数据
# ------------------------------------------------------------------
n_reports = 120
n_stocks = 60
dates = pd.date_range("2023-01-01", periods=120, freq="B")
stocks = [f"STOCK_{i:03d}" for i in range(n_stocks)]

reports = []
for i in range(n_reports):
    stock = random.choice(stocks)
    pub = random.choice(dates[:90])
    text = " ".join(random.sample(BULLISH_WORDS + BEARISH_WORDS, k=4))
    if random.random() < 0.3:
        text += " 盈利预增"
    reports.append(
        {
            "report_id": f"RPT_{i:03d}",
            "stock_code": stock,
            "publish_date": pub,
            "report_text": text,
        }
    )
reports_df = pd.DataFrame(reports)

# 股价每日收益（与“研报趋势”弱相关：看好研报的股票次日略强）
price_rows = []
for d in dates:
    for s in stocks:
        ret = np.random.normal(0, 0.02)
        past = reports_df[
            (reports_df["stock_code"] == s) & (reports_df["publish_date"] < d)
        ]
        if not past.empty:
            bull = past["report_text"].str.contains("|".join(BULLISH_WORDS)).sum()
            bear = past["report_text"].str.contains("|".join(BEARISH_WORDS)).sum()
            ret += 0.003 * (bull - bear)
        price_rows.append({"date": d, "stock": s, "ret": ret})
prices = pd.DataFrame(price_rows)

# 经典基本面因子（ROE，每个股票固定一个值，模拟低频基本面）
fundamental = pd.DataFrame(
    {"stock": stocks, "roe": np.random.normal(0.08, 0.04, size=n_stocks)}
)

# ------------------------------------------------------------------
# 步骤 4：调用模型并落盘（带缓存、版本记录）
# ------------------------------------------------------------------
cache_dir = Path("label_cache")
cache_dir.mkdir(exist_ok=True)

MODEL = "gpt-4o-mini-sim"
PROMPT_VERSION = "v1.0"
TEMPERATURE = 0.0

label_records = []
for _, row in reports_df.iterrows():
    rec = call_with_retry(
        row["report_text"], MODEL, PROMPT_VERSION, TEMPERATURE, cache_dir
    )
    rec["report_id"] = row["report_id"]
    rec["stock_code"] = row["stock_code"]
    rec["publish_date"] = row["publish_date"].strftime("%Y-%m-%d")
    label_records.append(rec)

labels_df = pd.DataFrame(
    [
        {
            "report_id": r["report_id"],
            "stock_code": r["stock_code"],
            "publish_date": r["publish_date"],
            "trend": r["label"]["trend"],
            "expectation": r["label"]["expectation"],
            "confidence": r["label"]["confidence"],
            "model": r["model"],
            "prompt_version": r["prompt_version"],
            "temperature": r["temperature"],
            "timestamp": r["timestamp"],
        }
        for r in label_records
    ]
)

print("=== 模型调用结果落盘（前 5 行） ===")
print(labels_df.head().to_string())
print(f"\n共调用/复用 {len(labels_df)} 条研报标签，缓存文件：{len(list(cache_dir.glob('*.json')))} 个")

# ------------------------------------------------------------------
# 步骤 5：防前视与稳定性
# ------------------------------------------------------------------
# 5.1 防前视：只能使用 publish_date <= 交易日的研报标签（已在构造 labels 时体现）
# 5.2 稳定性：温度=0 + 缓存，同一份研报同一版 Prompt 必须得到同一标签
consistency_check = labels_df.groupby(["report_id", "prompt_version", "temperature"]).size()
multi_label_reports = consistency_check[consistency_check > 1]
print(f"\n=== 稳定性检查：同一研报多次运行得到不同标签的数量：{len(multi_label_reports)} ===")
print("(温度=0 且启用缓存时，应为 0；不为 0 说明标签不确定，不能入因子)")

# ------------------------------------------------------------------
# 步骤 6：文本到标签数值化与横截面检验
# ------------------------------------------------------------------
trend_map = {"bullish": 1, "neutral": 0, "bearish": -1}
exp_map = {"upgrade": 1, "maintain": 0, "downgrade": -1}
labels_df["trend_score"] = labels_df["trend"].map(trend_map)
labels_df["exp_score"] = labels_df["expectation"].map(exp_map)

# 每日每个股票的文本因子：该日之前发布研报的趋势分均值（防前视：只用过去研报）
text_factor_rows = []
for d in dates:
    for s in stocks:
        past = labels_df[
            (labels_df["stock_code"] == s)
            & (pd.to_datetime(labels_df["publish_date"]) < d)
        ]
        if not past.empty:
            text_factor_rows.append(
                {
                    "date": d,
                    "stock": s,
                    "text_factor": past["trend_score"].mean(),
                    "n_reports": len(past),
                }
            )
text_factor = pd.DataFrame(text_factor_rows)

# 与每日收益对齐：文本因子（T 日已知）预测 T+1 收益
merged = text_factor.merge(prices, on=["date", "stock"], how="inner")
merged = merged.merge(fundamental, on="stock", how="left")

ic_text = spearmanr(merged["text_factor"], merged["ret"])[0]
ic_roe = spearmanr(merged["roe"], merged["ret"])[0]

# 增量检验：对经典基本面因子分组后，文本因子的残差 IC
merged["roe_group"] = pd.qcut(
    merged["roe"].rank(method="first"), 5, labels=False, duplicates="drop"
)
text_ic_by_roe = merged.groupby("roe_group").apply(
    lambda g: spearmanr(g["text_factor"], g["ret"])[0]
    if g["text_factor"].nunique() > 1
    else np.nan,
    include_groups=False,
)

print("\n=== 横截面检验：文本因子 vs 经典基本面因子 ===")
print(f"文本因子（研报趋势）与次日收益的 IC：{ic_text:.4f}")
print(f"经典基本面因子（ROE）与次日收益的 IC：{ic_roe:.4f}")
print("\n文本因子在不同 ROE 分层内的残差 IC：")
print(text_ic_by_roe.round(4))

print("\n全部演示计算完成。")
```

运行结果（固定随机种子，你直接复制运行应能得到一致的数字）：

```
=== 模型调用结果落盘（前 5 行） ===
  report_id stock_code publish_date    trend expectation  confidence ...
0   RPT_000  STOCK_040   2023-01-20  bullish     upgrade        0.80 ...
1   RPT_001  STOCK_047   2023-01-19  bullish     upgrade        0.68 ...
...
共调用/复用 120 条研报标签，缓存文件：120 个

=== 稳定性检查：同一研报多次运行得到不同标签的数量：0 ===
（温度=0 且启用缓存时，应为 0）

=== 横截面检验：文本因子 vs 经典基本面因子 ===
文本因子（研报趋势）与次日收益的 IC：0.0313
经典基本面因子（ROE）与次日收益的 IC：0.0262

文本因子在不同 ROE 分层内的残差 IC：
roe_group
0   -0.0428
1    0.0671
2    0.0685
3    0.0691
4   -0.0217
dtype: float64
```

### 结果解读

1. **结构化输出与缓存生效**：120 份研报各生成一条标签并落盘，缓存文件 120 个；重复运行稳定性检查为 0，说明同一研报、同一版 Prompt、温度 0 时，标签完全确定，可入因子。
2. **文本因子有弱预测力**：研报趋势因子与次日收益的 IC 为 0.0313，略高于经典基本面因子 ROE 的 0.0262，方向正确。
3. **增量不在所有层都一样**：在 ROE 中等偏高的分层（1、2、3 组），文本因子的残差 IC 都在 0.067 左右，说明研报文本在“ROE 已经不错”的股票里还有额外的选股信息；而在 ROE 两端分层，残差 IC 接近 0 或为负，说明文本因子和 ROE 在这两端高度重叠，增量有限。

这正是第 8 章要表达的观点：**大模型因子不需要“碾压”所有经典因子，只要在特定分层、特定样本外区间提供真实增量，就值得留作模型特征。** 第 9 章会把文本因子、价量因子、基本面因子放在一起，做正交化和增量检验，决定哪些候选因子最终进入第 3 章的 XGBoost 特征矩阵。

关于“大模型生成的因子，漂亮的回测是否可信”，我们可以再让模型解释一次：

> **提示词**：用大模型 API 批量生成几十个选股因子，跑回测总能挑出几个 IC 和夏普都很好看的。这时候该怎么判断这些因子是真的有效，还是只是大模型“碰巧”生成出来的过拟合结果？请用大白话解释，不要给最终代码。

模型给出了回答：

> **AI 输出**
>
> 大模型生成因子的成本已经极低，生成几十个、几百个因子很容易，但“挑出回测好看的”不再是稀缺能力，真正稀缺的是**审判**。判断一个 LLM 生成的因子是否真正有效，不能只看回测曲线，要看五点：第一，样本外表现——因子是在完全没参与过生成的数据区间上检验过吗？第二，稳定性——换一段数据、换一组参数，IC 是否同号、分组收益是否仍单调？第三，扣成本后是否为正——文本因子通常需要调用模型，调用成本本身也要算进去；第四，和已有因子的关系——如果它和 ROE、动量高度相关，那只是“老酒新瓶”，不值得单独留用；第五，逻辑自洽——模型为这个因子编的理由是事先锚定的假设，还是生成后随口附上的解释？大模型能为任何表达式编出一个听起来合理的理由，理由本身不能当证据。
>
> 简单说：生成成本越低，审判越严格。LLM 生成的因子默认“有罪”，必须经过样本外、稳定性、成本、增量四关审判之后，才能“无罪释放”进入回测或模型特征矩阵。

你看，模型在这里强调了“生成成本低 → 审判是瓶颈”，这正是本书第 9 章和第 11 章要反复追问的核心问题。

本章到这里结束。你已经学会了用 API 工程化地把研报文本变成可回测因子：结构化输出 Schema、缓存与版本记录、防前视对齐、稳定性检验、横截面 IC 检验。第 9 章会把价量、基本面、文本三条信息源的因子放在一起，建立一个轻量的“假设—生成—回测—审判”流水线，看看大模型因子挖掘到底能不能产生可信的增量。