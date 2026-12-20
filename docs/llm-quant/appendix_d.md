# 附录 D 环境与工具速查

本附录是第 0 章的长期参考，覆盖全书用到的安装、包、编辑器、数据接口、终端命令。所有命令都在终端（命令提示符 / PowerShell / 终端）里运行。

## D.1 安装与虚拟环境：Python、pip、venv/conda 最小命令

### 检查 Python 是否已安装

```powershell
python --version
python3 --version
```

能看到类似 `Python 3.11.x` 即表示已安装。

### 创建与激活虚拟环境（推荐每个项目一个）

```powershell
# 在项目文件夹里创建虚拟环境（命名为 .venv）
python -m venv .venv

# Windows 命令提示符激活
.venv\Scripts\activate.bat

# Windows PowerShell 激活
.venv\Scripts\Activate.ps1

# macOS / Linux 激活
source .venv/bin/activate
```

激活后，命令行前会出现 `(.venv)` 字样，后续的 `python`、`pip` 都指向这个独立环境。

### 安装与管理第三方库

```powershell
# 安装本书必需库
pip install pandas numpy matplotlib

# 用国内镜像加速（清华大学）
pip install pandas numpy matplotlib -i https://pypi.tuna.tsinghua.edu.cn/simple

# 查看已安装库
pip list

# 导出依赖清单（供他人或他日重装）
pip freeze > requirements.txt

# 从清单重装
pip install -r requirements.txt

# 升级 pip 本身
python -m pip install --upgrade pip
```

### 常见坑

- **忘了激活虚拟环境**：安装和运行都要在同一个激活的环境里做。
- **把库装到了系统 Python**：导致不同项目互相干扰，后续冲突难以排查。

### 正文关联

第 0.2 节（安装与最小工具链）。

---

## D.2 常用包速查：pandas、numpy、openai、pydantic、streamlit

| 包 | 用途 | 是否必需 | 常用命令/示例 |
|-----|------|---------|-------------|
| pandas | 表格数据处理（DataFrame、Series）、读取 CSV/Parquet、计算收益率 | 是 | `pd.read_csv()`, `df.rolling()`, `df.pct_change()` |
| numpy | 数值计算、随机数生成、数组运算 | 是 | `np.random.seed()`, `np.cumsum()` |
| matplotlib | 绘图（净值曲线、回撤曲线） | 是 | `plt.plot()`, `plt.show()` |
| xgboost | 梯度提升决策树模型（第 3 章） | 第 3 章选装 | `XGBClassifier()` |
| scikit-learn | 评估指标（accuracy_score、roc_auc_score） | 第 3 章选装 | `accuracy_score()` |
| shap | 模型解释（SHAP 值，第 3.5 节） | 第 3.5 章选装 | `shap.TreeExplainer()` |
| openai | 调用大模型 API（第 8—9 章） | 第 8—9 章选装 | `openai.ChatCompletion.create()` |
| pydantic | 结构化输出 Schema 校验（第 8 章） | 第 8 章选装 | `class ReportLabel(BaseModel)` |
| streamlit | 轻量 Web 工作台原型（第 10 章） | 第 10 章选装 | `streamlit run app.py` |

安装方式同上（D.1），按章节需求按需安装，不要一开始装太多。

### 正文关联

第 0 章（环境安装）、第 3 章（XGBoost/shap）、第 8—10 章（openai/pydantic/streamlit）。

---

## D.3 编辑器与 Jupyter：单元格、内核、路径和调试

### VS Code + Python 扩展（推荐）

1. 安装 VS Code：https://code.visualstudio.com/
2. 打开扩展商店（`Ctrl+Shift+X`），搜索并安装微软官方的 "Python" 扩展。
3. 打开 `.py` 文件后，右下角会显示当前 Python 解释器；点击可切换到 `.venv` 里的解释器。
4. 运行脚本：在编辑器右上角点击运行按钮，或终端里 `python 文件名.py`。

### Jupyter Notebook（可选，适合交互式探索）

```powershell
pip install jupyter
jupyter notebook
```

- **单元格执行顺序**：Jupyter 中单元格可以乱序执行，变量状态保留在内存里。建议“内核 → 重启并全部运行”来验证代码可复现。
- **工作目录**：Jupyter 的当前目录是启动 notebook 时所在的文件夹，读取相对路径文件时要注意。
- **调试**：变量资源管理器可以查看当前内存里的 DataFrame 内容，适合探索性分析，但最终回测代码应保存为 `.py` 脚本，确保可复现。

### 常见坑

- **“No Python interpreter selected”**：右下角选择解释器，或命令面板（`Ctrl+Shift+P`）→ “Python: Select Interpreter”。
- **代码没错但跑不出来**：大概率是工作目录不对，脚本找不到数据文件；先 `print(Path.cwd())` 确认当前目录。

### 正文关联

第 0.2 节（编辑器）、第 0.3 节（第一个脚本）、附录 D.1（虚拟环境与 VS Code 解释器要对应）。

---

## D.4 数据接口与本地缓存：读数据、存数据、固定版本

### 读写常见格式

```python
import pandas as pd

# CSV
df = pd.read_csv("data.csv", index_col="date", parse_dates=True)
df.to_csv("output.csv")

# Parquet（更快、体积更小，适合大量历史数据）
df.to_parquet("data.parquet")
df = pd.read_parquet("data.parquet")
```

### 数据版本记录（可复现的前提）

回测可复现的第一步是固定数据版本。建议：

1. 原始数据文件不动，直接保留下载时的副本；
2. 清洗后的数据文件加版本标记，如 `prices_v1_20230101_20231231.parquet`；
3. 实验记录里注明用了哪个数据文件、日期范围、复权方式（见第 2.6 节和附录 C.6 记录模板）。

### 正文关联

第 0.4 节（查附录习惯）、第 2.6 节（可复现实验模板）、第 8.3 节（结果落盘与版本记录）。

---

## D.5 终端与文件命令速查

| 操作 | Windows（命令提示符 / PowerShell） | macOS / Linux（终端） |
|------|-----------------------------------|----------------------|
| 查看当前目录 | `cd` （不带参数） | `pwd` |
| 列出文件 | `dir` | `ls` |
| 切换目录 | `cd 路径` | `cd 路径` |
| 查看文件头 | `type 文件名`（命令提示符）<br>`Get-Content 文件名 -TotalCount 20`（PowerShell） | `head -n 20 文件名` |
| 复制文件 | `copy 源 目标` | `cp 源 目标` |
| 创建文件夹 | `mkdir 文件夹名` | `mkdir 文件夹名` |
| 删除文件 | `del 文件名` | `rm 文件名` |

### 正文关联

第 0.2.3 节（终端）、第 0.5 节（文件路径）。