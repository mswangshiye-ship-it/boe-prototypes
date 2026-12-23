# AI正向预测 · 任务列表（`forward-task-list`）方案对比

- **当前方案版本**：`P1.8`（`✅ 已采纳方案 A → 合入 V1.1`）
- **对应需求**：`M2_AI正向预测_信息架构与核心流程重构方案.md`、`AICOE云端平台_原型_V2.1.html`
- **在线切换对比**：[`index.html`](./index.html)（顶部 Tab 切换方案 A / B / C / 交互规则表 / 交互与状态规范）
- **交互规则与状态交付**：[`interaction-table.html`](./interaction-table.html)（可下载 CSV/MD/PDF） ｜ [`INTERACTION_SPEC.md`](./INTERACTION_SPEC.md) ｜ [`states-spec.html`](./states-spec.html)

## 方案对比

| 维度 | 方案 A（推荐基线） | 方案 B（常驻同屏） | 方案 C（KPI + 双视图） |
| --- | --- | --- | --- |
| 空间布局 | 默认右栏 `clamp(440px, 46vw, 880px)` 可拖拽拉宽（520~1300px），左表保底 520px 自动极简列 | 左表右图常驻双栏同屏（对齐 V2.1） | 顶部 4 张 KPI 卡 + 卡片/表格切换 + 点击卡片滑出色相图抽屉 |
| 状态筛选 | 带实时计数角标的 Tab 切换 | 带实时计数角标的 Tab 切换 | KPI 概览卡 + 规格达标/超规 chips |
| 色相图交互 | `Lab(L=75)→sRGB` 全彩背景、自适应拉宽铺满、`-3~3` 小字号坐标轴、紧凑标签图例 | 同左 + 5 色 Popover 换色器 | 单卡高亮 + 一键汇总全部点位总览 |
| 适用场景 | 兼顾批量管理生产态与多任务对比分析态 | 高频盯着色相图与规格判定做光学分析 | 任务较多、偏向巡检与快速总览 |

## 方案变更记录（`P1.x`）

> 方案探索期使用独立的轻量版本号 `P1.0 / P1.1 / P1.2...`，不与主系统正式版本（`V1.0 / V1.1`）混淆。平时目录只保留最新 `scheme-a/b/c.html`，历史版本通过 Git 历史和标签（如 `ftl-p1.4`）回溯。

| 版本 | 日期 | 修改范围 | 修改内容 | 关联对话 |
| --- | --- | --- | --- | --- |
| `P1.8` | 2026-12-23 | 方案 A | 对齐 `V2.1` 嵌入全屏对比详情页（打通 `查看对比详情` 与 `查看已标记详情 (N)`，含规格 KPI、联动点图、结果判定表与 `仅看差异` 参数矩阵）；嵌入完整 `V2.1` 新建预测右抽屉（结构分流、`已有开口`/`未知开口` 草稿保留、`RGB椭圆` 联动、`COC` 四分区、CF 彩膜、实测校准与内反系数校验）；色相图高度自适应增高铺满右栏 | [`2026-12-23_forward-task-list_方案讨论.md`](../../chat-logs/2026-12-23_forward-task-list_方案讨论.md) |
| `P1.7` | 2026-12-23 | 规则表交付 | 精简 [`INTERACTION_SPEC.md`](./INTERACTION_SPEC.md) 为 6 列单一表格（新增 `序号`、`改后优势说明` 与「新建预测任务由弹窗改为右侧宽抽屉」）；新增 [`interaction-table.html`](./interaction-table.html) 合并单元格版（支持下载 Excel/CSV、Markdown、打印 PDF）并挂入 `index.html` 顶部 `交互规则表` Tab | [`2026-12-23_forward-task-list_方案讨论.md`](../../chat-logs/2026-12-23_forward-task-list_方案讨论.md) |
| `P1.6` | 2026-12-23 | 规范交付 | 新增 [`INTERACTION_SPEC.md`](./INTERACTION_SPEC.md) 正式交互规则文档（6 章结构）与 [`states-spec.html`](./states-spec.html) 可视化组件状态示意板，并在 `index.html` 顶部新增「交互与状态规范」Tab | [`2026-12-23_forward-task-list_方案讨论.md`](../../chat-logs/2026-12-23_forward-task-list_方案讨论.md) |
| `P1.5` | 2026-12-23 | A / B | 统一全 5 态勾选与点击行切换（完成行带色点、非完成行仅管理）；批量条按需显隐并带实时计数 `(N)`，删除跳过运行中；色相图增加未入图提示条与空态遮罩；色板与默认石墨灰规则对齐 V2.1；Hover 点位/短标签/图例/表格行三向联动高亮 + Tooltip + 重合点拼色合并；新增直接点击圆点换色（含重合点分列与 `× 移出`）、5 色连续画笔模式；底部新增 `查看已标记详情 (N)` 按钮 | [`2026-12-23_forward-task-list_方案讨论.md`](../../chat-logs/2026-12-23_forward-task-list_方案讨论.md) |
| `P1.4` | 2026-12-22 | A / B | 色相图图表随容器拉宽自适应铺满；显示 `-3 ~ 3` 小字号横纵坐标轴；项目标识改为一行多个的紧凑胶囊标签 | [`2026-12-22_forward-task-list_方案讨论.md`](../../chat-logs/2026-12-22_forward-task-list_方案讨论.md) |
| `P1.3` | 2026-12-22 | A / B | 右侧客户规格输入排版调整为单行紧凑样式：`a* [最小] ~ [最大] b* [最小] ~ [最大]` | 同上 |
| `P1.2` | 2026-12-22 | A / B | 列表「全部状态」筛选从下拉框升级为带实时计数角标的 Tab 切换样式 | 同上 |
| `P1.1` | 2026-12-22 | A / B / C | 方案 A 实现 `clamp(440px, 46vw, 880px)` 可拖拽双栏（520~1300px，左表保底 520px）；方案 B 补全 V2.1 列表与色相图；方案 C 新增点击卡片滑出色相图抽屉、分页与全部点位汇总 | 同上 |
| `P1.0` | 2026-12-22 | A / B / C | 初始化 3 套轻量可交互方案及顶部 Tab 对比页，对齐 V2.1 核心字段与真实全彩背景色相图 | 同上 |

## 换电脑后继续修改本方案

1. **拉取最新仓库**：
   - 首次在新电脑使用：`git clone https://github.com/mswangshiye-ship-it/boe-prototypes.git && cd boe-prototypes`
   - 已有本地仓库：`git pull origin main`
2. **在新对话发送接力口令**：
   > 「先读 `boe-prototypes/projects/coe-dark-optical-sim/proposals/forward-task-list/` 下的 `README.md` 和 `scheme-a/b/c.html`，我们继续修改 AI正向预测-任务列表的方案 A/B/C。」
3. **改完收工前同步**：
   - 发一句 **「同步到仓库」**，递增 `P1.x` 版本号、追加本文件变更表、导出完整对话并 `git push origin main --tags`。

## 评审结论（已定稿）

- **最终采纳方案**：✅ **方案 A（`P1.8`）**
- **历史方案留档**：`scheme-a.html` / `scheme-b.html` / `scheme-c.html` 冻结为历史评审档案，后续改动以主系统 `prototypes/COE暗态光学仿真系统_V1.1.html` 为唯一源头
- **合入目标版本**：[`../../prototypes/COE暗态光学仿真系统_V1.1.html`](../../prototypes/COE暗态光学仿真系统_V1.1.html)（Tag: `coe-v1.1`）
