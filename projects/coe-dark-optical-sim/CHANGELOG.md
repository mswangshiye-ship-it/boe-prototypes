# 变更记录（CHANGELOG）

本项目所有版本的修改内容均记录于此，按版本号倒序排列。

---

## [V1.1] - 2026-12-23

### 新增（合入「AI正向预测 · 任务列表」方案 A · `P1.8`）
- 保留 `V1.0` 纯骨架快照不动，复制生成 `prototypes/COE暗态光学仿真系统_V1.1.html`，按 `.ftl-scope` 作用域完全隔离样式与脚本，挂载至侧栏 `AI正向预测 → 任务列表`（`data-page-id="forward-task-list"`）。
- 完整合入方案 A 全部已确认交互：
  - 可拖拽双栏（默认右栏 `clamp(440px, 46vw, 880px)`，范围 `440/520 ~ 1300px`，左表硬保底 `520px`，`<680px` 极简列）。
  - 带实时计数角标状态 Tab + 单行客户规格输入 + 自适应增高 `-3~3` 色相图。
  - 统一全 5 态勾选与点击行切换（完成行带色点、非完成行仅管理）、批量栏按需显隐并带 `(N)` 计数、琥珀色提示条与空图遮罩。
  - 对齐 `V2.1` 5 色 Token 与默认石墨灰规则、三入口 5 色 Popover、重合点扇形拼色合并与分列换色、5 色连续画笔模式、Hover 三向联动高亮 + Tooltip。
  - 全屏 **`对比详情页`**（打通 `查看对比详情` 与 `查看已标记详情 (N)`，含规格 KPI、联动点图、结果判定表与 `仅看差异` 参数矩阵）。
  - 右侧 `720px` 宽抽屉 **`新建预测任务`**（完整对齐 `V2.1`：结构分流、`已有开口`/`未知开口` 草稿保留、`RGB椭圆` 联动、`COC` 四分区、CF 彩膜、实测校准与内反系数校验）。

### 样式打磨（BOE UIKIT v3.1 组件 Token 对齐与布局优化 · 2026-12-23）
- **面板与画布**：左右双栏（`AI 正向预测` / `客户规格（a* / b*）`）直接应用 BOE `2-2-content-surface` 渐变底色（含深色模式适配），统一面板内边距为 `24px`（`--boe-primitive-spacing-6`），移除外层容器多余实心底色，使面板直接浮于原生画布之上。
- **查询列表与表格**：引用 `basic-query-list` + `6-15-table` / `--component-table-*` Token；内容行及固定列（`.col-sticky-left` / `.col-sticky-right`）默认底色统一为 `#fcfcfc`，选中/悬停/联动高亮统一为 `var(--color-primary-bg)`（`#E6F2FF`）；去掉「已选 N 条」批量栏底色。
- **状态 Tab 与搜索框**：状态切换改造为分段式 Tab 标签样式（灰底胶囊槽 + 白色激活标签 + 主蓝文字），并与搜索框并排放在同一行；修复 Tab 点击事件 `onclick` 括号缺失问题。
- **分页器**：去掉分页上方分割线，页码按钮对齐 BOE `.boe-page-btn` `32×32` 与 `--component-pagination-*` Token。
- **按钮组件 Token**：内嵌 BOE 官方 `boe-button-tokens.css`（补齐浅色模式 `:root` 缺失定义），全页面所有按钮（`.btn`、`.btn-sm`、`.btn-primary`、`.btn-ghost`、`.btn-danger-outline`、`.btn-link`、`.brush-exit-btn`、`.color-pop-rm`、`.legend-main`、`.legend-rm`）全面切换为 `--boe-component-button-*` Token（主按钮扁平纯色填充、幽灵按钮主蓝文字、无多余渐变与阴影）。
- **右侧色相图比例**：默认宽度由 `46vw` 调整为 `30%`（`min-width: 320px`），同步优化窄栏下客户规格标题与双行输入框、双行图例及底部按钮防溢出与高度适配。

### 产出物
- 原型文件：`prototypes/COE暗态光学仿真系统_V1.1.html`
- 关联方案档案：`proposals/forward-task-list/`（`INTERACTION_SPEC.md`、`interaction-table.html`、`states-spec.html`）
- 完整原始对话：`chat-logs/2026-12-23_forward-task-list_方案讨论.md`

---

## [V1.0] - 2026-12-22

### 新增
- 基于 BOE 业务模板「基础页面架构 · 侧边导航（`side-blue`）」搭建「COE暗态光学仿真系统」离线单文件高保真原型。
- 设置系统名称为 `COE暗态光学仿真系统`（不以 `AI` 开头，自动在名称后置 BOE AI+ 标识），菜单实例 ID 为 `coe-dark-optical-sim`。
- 配置管理员完整侧边导航结构：
  - 首页（默认选中）
  - 监控看板（仅管理员可见，`data-admin-only="true"`）
  - 任务中心（仅管理员可见，`data-admin-only="true"`）
  - AI正向预测：任务列表、暂定
  - AI反向预测：任务列表、暂定
  - 资源库：彩膜数据库、反射率库、内反系数库
- 预留角色可见性控制样式：将 `<main>` 的 `data-user-role` 切换为 `rd` 时自动隐藏「监控看板」与「任务中心」。

### 产出物
- 原型文件：`prototypes/COE暗态光学仿真系统_V1.0.html`
- 完整原始对话：`chat-logs/2026-12-22_V1.0.md`
