# 《Python YOLO 游戏搬砖实战教程》

> 面向**编程与深度学习入门者**的实战书：从"感知 → 决策 → 执行"的闭环讲起，到环境搭建、YOLO 原理、模型训练、架构稳定性、性能核算、反检测，再落到 5 个具体游戏的搬砖实战。全书配套**带详细注释的 Python 代码**与 **Mermaid 图表**。

**主线**：感知 → 决策 → 执行 → 工程化 → VLM 架构定位 → 多游戏实战。
YOLO-World 作为开放词汇检测组件贯穿相关章节，视觉大模型（VLM）作为低频语义层在第 11 章统一论述、在后续实战章中按需引用。

---

## 全书目录

| 章 | 标题 | 核心内容 |
|---|---|---|
| **第 1 章** | 搬砖脚本的技术结构 | 感知—决策—执行闭环；像素匹配为什么不够用；封闭集类别固化与 YOLO-World 的解法；搬砖场景的四个技术约束（低延迟 / 低误检 / 低资源 / 输入特征可控） |
| **第 2 章** | 环境搭建 | 驱动 → CUDA/cuDNN → PyTorch → ultralytics 安装顺序；"pip 拉 CPU 版 torch"的坑；conda 隔离与版本钉住（含 CLIP）；GPU 推理链路 + YOLO-World 加载验收 |
| **第 3 章** | YOLO 原理与模型结构 | 检测=一次回归；单阶段速度—精度权衡；Backbone（C2f/SPPF）→ Neck（FPN+PAN）→ Head（解耦/无锚框）；正负样本与置信度；CIoU/DFL 损失；NMS 延迟代价；YOLO-World 的文本编码器路径；"需要理解到什么程度" |
| **第 4 章** | 感知层：MSS 与检测器实时视觉 | mss 高速截图；只截游戏客户区；封闭集 / YOLO-World 统一 `detect(frame)` 接口；conf/iou 调参（搬砖偏高、开放词汇再高）；预处理对齐（letterbox/BGR→RGB//255）；端到端延迟剖析与选型 |
| **第 5 章** | 决策层：从检测框到动作指令 | 类别体系外置（开放词汇接口）；目标优先级与最近目标；小地图粗定位；状态机（清怪/拾取/寻路/过图/再次挑战）；异常画面处理 |
| **第 6 章** | 执行层：输入模拟技术 | pyautogui 的局限；ctypes 调 `SendInput`（含 64 位 40 字节结构体陷阱）；随机延迟与拟人化轨迹；截图底层化；进程/打包痕迹处理 |
| **第 7 章** | 训练自己的搬砖模型 | 录屏抽帧与半自动/伪标注；VLM 做标注上游质检；LabelImg/CVAT 选型；零样本 vs 微调决策框架；数据集 8:2 划分与目录；YOLOv8n vs YOLO-World-S 起点；YOLO-World 微调特殊性（冻结 CLIP）；误检率/提示敏感性评估；ONNX/TensorRT 导出与离线词表 |
| **第 8 章** | 架构与稳定性 | 截图/推理/执行线程分离（生产者—消费者）；配置外置（检测器类型与类别清单）；日志与录像；异常重启与断线重连；多开实例资源隔离 |
| **第 9 章** | 性能与资源核算 | 资源开销构成；分段计时定位瓶颈；吞吐量模型与优化顺序（离线词表→降分辨率→换轻模型→退封闭集→量化）；FP16/INT8；何时降级用封闭集或传统 CV |
| **第 10 章** | 反检测技术实现 | 五个检测面拆解（进程/输入/行为/截图/完整性）；输入事件底层化与特征控制；截图与进程痕迹；行为序列随机化；"降暴露面"的心态 |
| **第 11 章** | 视觉大模型辅助搬砖 | VLM 定位=语义层而非检测层；空间定位短板与 YOLO 互补；快慢双层架构（YOLO 反射 / VLM 判断）；四类典型用途；游戏专用 vs 通用 VLM 选型；延迟预算与"不值得调用"判据；与 YOLO-World 的两种"开放"区分；工程边界 |
| **第 12 章** | 完整项目实战：DNF 类副本搬砖 | 项目模块划分（detector 双实现 + 可选 semantic 慢层）；YOLO-World 零样本半天验证；VLM 两个低频切入点；一周跑通最小闭环；"感知→决策→执行"调试顺序；故障排查表；多场景扩展 |
| **第 13 章** | 实战一：《逆水寒》货运经济计算驱动型搬砖 | 利润计算先于动作执行（穷举材料组合+按利润排序）；模板匹配+OCR+YOLO 分工；OCR 数值校验；PostMessage 后台点击；低血保命的优先级覆盖；YOLO-World/VLM 定位 |
| **第 14 章** | 实战二：《晶核》图色与 AI 混合执行 + 多开实例管理 | 低端机混合执行（图色+AI 穿插）；前台/后台模式取舍；"粗定位+精检测"分层调度；多开截图隔离与输入焦点管理（焦点漂移）；YOLO-World/VLM 定位（显存竞争） |
| **第 15 章** | 实战三：《魔兽世界》血条感知、资源节点与行为克隆的交叉 | 血条作为核心感知锚点；怪物/资源节点/UI 三层感知；脚本式决策 vs 行为克隆；颜色掩码+SSIM 二次验证；YOLO-World（采集适配）/VLM（异常判断）定位 |
| **第 16 章** | 实战四：《流放之路 2》小地图驱动的寻路与刷图循环 | 小地图是主感知面；小地图拼接与坐标系统一；A* 寻路（低频）与 YOLO 检测（高频）时序分工；祭坛/裂隙"事件触发"目标两态检测；YOLO-World 零样本适配新机制、VLM 语义摸清；全书收束 |

---

## 阅读顺序

### 路径一：顺序读（推荐新手）

**1 → 2 → 3 → … → 16 一路读完。** 章节之间已经用"下一章预告"串好，直接顺序读即可。

### 路径二：按"想达到的目标"跳读

| 你的目标 | 先读 | 再读 |
|---|---|---|
| 只想最快跑起来一个 DNF 类脚本 | 1 → 2 → 4 → 5 → 6 → 12 | 12 跑稳后补 7、8、9 |
| 想搞懂 YOLO 内部（会调不会造） | 1 → 2 → 3 | 3.11 的"深度边界"对照着读 |
| 想训练自己的模型 | 1 → 2 → 4 → 7 | 7.8 评估 + 7.9 导出 |
| 想理解 VLM 到底能干嘛 | 1 → 4 → 11 | 11.1/11.2/11.3 是核心，11.4~11.8 按需 |
| 想看某个具体游戏怎么做 | 先读 1 + 4（通用骨架） | 直接跳对应实战章（13~16） |
| 多开 / 长期挂机稳定性 | 6 → 8 → 9 → 14 | 8.5 + 14.4 是重点 |

### 依赖关系（哪章是"前置知识"）

- **第 1 章**是全书骨架，建议先读；
- **第 3 章**的原理在 **4（调参）、7（训练）、9（选型）** 反复被引用；
- **第 11 章**是 VLM 的"单一出处"，**12~16 章提到 VLM 时都回指它**——跳读实战章前先把 11.1~11.3 过一遍；
- **第 12 章**是"通用架构的首次完整落地"，读 13~16 前建议先读它。

---

## 各章配套代码清单

代码均为**带详细注释的 Python**（部分含 Windows ctypes/ctypes.WinDLL 片段），内嵌在对应章节正文中。

### 第 1 章 · 搬砖脚本技术结构
- 最小搬砖骨架：`perceive() / decide() / act() / main()`（mss 截图 + YOLO + 最近怪策略 + 主循环）
- `find_by_template()`：最经典的模板匹配定位

### 第 2 章 · 环境搭建
- `verify_env.py` 验收脚本：`check_gpu()` / `check_closed_set()` / `check_world()`（GPU、封闭集、YOLO-World 三关）
- 安装命令序列（含 `--index-url` 避坑、`pip freeze` 钉版本）

### 第 3 章 · YOLO 原理与模型结构
- 纯概念章，无代码；配 2 张 Mermaid 图（三段式数据流、封闭集 vs YOLO-World 对比）

### 第 4 章 · 感知层
- mss 高速截图循环（BGRA→BGR）
- `get_client_region()`：win32gui 客户区捕获
- `parse_boxes()` + `ClosedSetDetector` / `WorldDetector`：统一 `detect(frame)` 接口
- `profile_perception()`：截图/文本编码/视觉推理/后处理分段计时

### 第 5 章 · 决策层
- `load_class_prompts()`：开放词汇类别清单外置
- `nearest_monster()` / `score_and_pick()`：最近目标与优先级打分
- `filter_valid()`：有效类别白名单（YOLO-World 近义误检过滤）
- `read_minimap_direction()`：小地图粗定位
- `Bot`：最小状态机（清怪→拾取→寻路→过图→再次挑战）+ `Config` 类别注入
- `is_anomaly()` / `recover()`：异常画面分类与恢复

### 第 6 章 · 执行层
- `SendInput` 完整 ctypes 封装：`MOUSEINPUT / KEYBDINPUT / INPUT` + `send_event() / mouse_move_to() / mouse_click() / press_key()`
- `assert ctypes.sizeof(INPUT) == 40`（64 位结构体陷阱）
- `human_pause()`：随机延迟；`bezier()` + `human_move_to()`：拟人化轨迹

### 第 7 章 · 训练模型
- `extract_frames()`：录屏抽帧
- 伪标注循环（学渣打草稿 + 人工修正）
- `vlm_quality_check()`：VLM 标注质检示意
- 数据集 8:2 划分脚本；`data.yaml` 标准结构
- `model.train()` 封闭集 / YOLO-World 微调两组示例
- `prompt_sensitivity()`：文本提示敏感性评估
- ONNX/TensorRT 导出 + 离线词表 `set_classes`+`save` 示例

### 第 8 章 · 架构与稳定性
- `BotThreads`：截图/推理线程 + 队列解耦（帧队列丢旧帧）
- `DetectorCfg` + `load_cfg()`：配置外置（yaml）
- `log_frame()` + `Recorder`：日志与带框录像
- `game_alive()` / `frozen_check()` / `auto_recover()`：自愈循环
- `BotInstance`：多开实例隔离

### 第 9 章 · 性能与资源核算
- `resource_snapshot()`：单帧耗时 / FPS / 显存 / GPU 利用率（含 `torch.cuda.synchronize()`）
- `profile_pipeline()`：截图/推理/后处理分段定位瓶颈
- `find_fixed_ui()`：稳定 UI 降级模板匹配
- TensorRT 导出命令（FP16）

### 第 10 章 · 反检测技术
- `humanized_press()`：拟人按键 + 概率"思考停顿"
- `decide_next_action()`：行为序列随机化
- 运行目录痕迹清单（结构示意）

### 第 11 章 · 视觉大模型（VLM）辅助搬砖
- 纯架构章，无代码；配 2 张 Mermaid 图（YOLO 补定位的分工、快慢双层架构）+ 两类"开放"对照表

### 第 12 章 · DNF 完整项目实战
- 项目目录结构（capture/detector/decision/control/semantic/config/main）
- YOLO-World 零样本探针（`set_classes(["monster","item","gate"])` 跑录屏帧）
- 一周计划表、调试顺序、故障排查表、多场景扩展判断图

### 第 13 章 · 逆水寒货运搬砖
- `CostMaterial` + `enumerate_best()`：8 种材料组合穷举 + 按利润排序
- `which_materials()`：模板匹配识别材料
- `quality_by_color()`：HSV 色域品质分类
- `validate_price()` / `read_price_robust()`：OCR 数值校验与回退
- `post_click()`：PostMessage 后台点击
- `decide()`：低血保命优先级覆盖

### 第 14 章 · 晶核混合执行 + 多开
- `HybridLoop.tick()`：图色与 YOLO 穿插调度
- `Instance` + `FocusDriftError`：多开截图隔离 + 输入前焦点校验

### 第 15 章 · 魔兽世界血条感知
- `red_bar_candidates()`：HSV 双阈值红色掩码 + 形态学 + 轮廓
- `ssim_verify()` / `detect_hp_bars()`：SSIM 二次验证
- 感知分层表（怪物/资源/UI 各配工具）

### 第 16 章 · 流放之路 2 小地图驱动
- `stitch_minimap()`：小地图拼接（特征点匹配帧间偏移 + 全局坐标累加）
- `follow_route()`：A* 寻路（低频）+ YOLO 检测（高频）时序分工
- `handle_event()`：祭坛/裂隙两态检测策略

---

## 全书工具定位总表（收束）

| 技术 | 解决什么 | 在哪定位 |
|---|---|---|
| **传统 CV / OCR / 模板匹配** | 信号稳定环节，成本最低 | 第 13~16 章反复验证 |
| **封闭集 YOLO（YOLOv8 等）** | 动态目标的语义级检测 | 第 3、4、7 章 |
| **YOLO-World（开放词汇）** | 检测层的"类别开放"（免重训换类别） | 第 1、3、4、7、9 章 |
| **VLM（视觉大模型）** | 语义层的"判断开放"（未知状态/场景校验/类别发现） | 第 11 章统一，各实战章按需引用 |

选型的三个维度：**信号稳不稳？延迟预算够不够？语义复杂度多高？**

---

## 目录结构

```
py-yolo-game-auto/
├── README.md        # 本文件：目录 / 阅读顺序 / 代码清单
├── AGENTS.md        # 写作要求（面向入门者、大白话、带注释代码 + mermaid）
├── asset/
│   └── detail.md    # 全书完整细纲
├── ch01.md ~ ch16.md   # 各章正文
```
