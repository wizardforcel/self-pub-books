# 附录 B 常见报错与调试清单

编程时遇到报错是常态，甚至可以说“写代码就是不断读报错、改报错的过程”。本附录按排查顺序组织，覆盖量化编程中最高频的报错类型。每个条目给出：报错长什么样、为什么会出现、怎么修复、如何避免。

## B.1 读报错的顺序：最后一行、文件行号、最小复现

### 排查口诀

遇到报错，按下面顺序做，不要第一时间把整段代码丢给 AI：

1. **看最后一行**：Python 报错信息通常很长，真正有用的提示往往在最后一行，例如 `ModuleNotFoundError: No module named 'pandas'`、`FileNotFoundError: [Errno 2] No such file or directory`。
2. **定位文件与行号**：报错里会写 `File "xxx.py", line 23, in <module>`，打开文件的第 23 行，错通常就在这一行附近。
3. **做最小复现**：把问题简化成只复现报错的几行代码，单独运行。如果简化后还能报错，你就抓住了问题核心；如果不报错了，问题在你删掉的那部分里。
4. **再求助**：带着“最小复现代码 + 报错全文 + 已尝试步骤”去问 AI 或查下面的附录。

### 示例

```
Traceback (most recent call last):
  File "first_script.py", line 12, in <module>
    df = pd.read_csv("sample_prices.csv")
FileNotFoundError: [Errno 2] No such file or directory: 'sample_prices.csv'
```

最后一行直接告诉你：找不到文件 `sample_prices.csv`。检查文件是否在当前目录、文件名拼写是否正确、是否先运行了生成文件的脚本。

### 正文关联

第 0.4 节（报错处理顺序）、第 8.6 节（结果落盘与版本记录，避免“文件找不到”）。

---

## B.2 安装与环境错误：包找不到、版本冲突、虚拟环境没激活

| 报错/现象 | 常见原因 | 修复方法 |
|-----------|---------|---------|
| `ModuleNotFoundError: No module named 'pandas'` | pandas 未安装，或装错了环境（装在系统 Python，运行时用了虚拟环境） | 在当前终端运行 `pip install pandas`；确认终端已激活和安装时一样的虚拟环境（命令行前有 `(.venv)`） |
| `'python' 不是内部或外部命令` | 安装时未勾选“Add Python to PATH”，或环境变量未生效 | 重新运行安装包选择“修改”，勾选 PATH；或手动把 Python 安装目录和 `Scripts` 子目录加到 Path |
| `pip` 命令找不到 | 未安装 pip，或 pip 不在 PATH 里 | 用 `python -m pip install pandas` 代替 `pip install pandas` |
| 虚拟环境激活失败（PowerShell 报错“禁止运行脚本”） | PowerShell 默认禁止运行 .ps1 脚本 | 运行 `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`，或改用命令提示符 `.venv\Scripts\activate.bat` |

### 验证环境是否正常

```powershell
python --version
pip --version
python -c "import pandas; print(pandas.__version__)"
```

三条命令都能输出版本号，环境就绪。

### 正文关联

第 0.2 节（安装 Python、虚拟环境、pip）、第 0.4 节（报错排查）、附录 D.1。

---

## B.3 数据类型与索引错误：字符串、日期、长度不匹配

| 报错/现象 | 常见原因 | 修复 |
|-----------|---------|------|
| `TypeError: can't multiply sequence by non-int of type 'float'` | 把字符串列当数字乘（如从 CSV 读取的价格列被当成字符串） | 读取后用 `pd.to_numeric(df["close"], errors="coerce")` 转成数字 |
| 日期解析失败 | CSV 里日期格式不统一（有的“2024-01-01”，有的“2024/01/01”） | `pd.read_csv(..., parse_dates=["date"])` 或 `pd.to_datetime(df["date"], format="%Y-%m-%d")` |
| `ValueError: arrays must be same length` | 两个 Series/DataFrame 长度不一致就想相加 | 检查索引是否对齐，用 `.align()` 或先筛选共同日期 |
| `KeyError: 'close'` | DataFrame 里没有这列（列名可能是“收盘价”或“Close”） | 先 `print(df.columns)` 确认列名，再用正确的列名 |

### 固定动作

每次读完数据，先执行这三行：

```python
print(df.columns)      # 确认列名
print(df.dtypes)       # 确认每列数据类型
print(df.head())       # 确认前几行长什么样
```

### 正文关联

第 0.3 节（读取价格数据）、第 1.2 节（AI 代码审查：数据字段假设）、附录 C.3（数据类型与索引）。

---

## B.4 缺失值、分组与合并错误：NaN、groupby、merge 的坑

| 报错/现象 | 常见原因 | 修复 |
|-----------|---------|------|
| 计算结果全是 NaN | 参与运算的任一一边有 NaN，NaN 传播 | 用 `.fillna(0)` 或 `.dropna()` 处理后再计算；先搞清楚 NaN 是“停牌”还是“未上市” |
| `groupby` 后索引变了 | 分组后结果的索引变成了分组键，后续对齐出错 | `groupby(..., as_index=False)` 或重置索引 `.reset_index()` |
| `merge` 后行数变多 | 合并键有重复值（一对多），产生笛卡尔积 | 检查键是否唯一，必要时先 `drop_duplicates` |
| `merge` 结果全是 NaN | 两边键格式不一致（有的带 `.SH` 后缀，有的不带） | 统一键的格式后再合并 |

### 正文关联

第 2.1 节（缺失值、停牌）、第 6.2 节（面板 merge、groupby）、附录 C.4（缺失值与对齐）。

---

## B.5 pandas 警告与静默错误：SettingWithCopy、未来信息、随机切分

有些错误**不会报错**，但会悄悄污染结果，比直接报错更危险：

| 静默错误 | 表现 | 修复 |
|---------|------|------|
| `SettingWithCopyWarning` | 对筛选后的 DataFrame 做链式修改，修改可能没生效 | 先 `.copy()` 一份，再修改：`df_sub = df.loc[...].copy()` |
| 随机打乱时间序列 | 训练/测试集用 `train_test_split(shuffle=True)`，未来信息泄露 | 时序数据只能按时间切分，绝不随机打乱（见第 2.2 节） |
| 滚动窗口用了未来数据 | 指标计算窗口跨过了当日 | 检查 `rolling`/`shift` 方向，确保只用截至当日的数据 |
| 基础数据未复权 | 除权日出现假大跌，制造假信号 | 统一复权口径（见第 2.1 节） |

### 正文关联

第 2.1 节（复权、停牌）、第 2.2 节（时间索引）、第 2.5 节（五步审判）、附录 C.3（未来信息检查清单）。

---

## B.6 最小复现与求助模板：什么时候问 AI、怎么问

不要把整个项目扔给 AI。带着下面的模板去问，得到的答案更准确：

```
【期望结果】：程序应该输出什么 / 跑出什么样的图表
【实际结果】：实际报错了什么 / 输出了什么异常值
【最小代码】：能复现问题的最少代码（贴完整可运行片段）
【报错全文】：把 Traceback 从头到尾复制过来，不要只截最后一行
【已尝试步骤】：你已经查了什么、改了什么、结果怎么样
```

问 AI 时的原则：**求解释和排查思路，不求直接代写**。AI 给的代码你不一定看得懂，解释才更有长期价值（见第 0.4 节和附录 C.1）。

### 正文关联

第 0.4 节、附录 C.1、C.6。