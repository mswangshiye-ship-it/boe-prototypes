# BOE Prototypes（高保真原型资产库）

统一管理多个业务系统的**高保真原型迭代、单页面多方案探索、版本变更记录、完整需求对话归档**以及**跨项目可复用前端资产**。

## 目录结构

```text
boe-prototypes/
├── index.html                          # 总门户页（GitHub Pages 在线预览入口）
├── README.md                           # 仓库总览、复用规范与同步指南
├── shared/                             # 跨项目可复用资产沉淀区
│   ├── shells/                         # 纯骨架母版（boe-side-blue-shell.html）
│   ├── modules/                        # 去业务化通用页面/模块
│   └── README.md                       # 复用规则说明
└── projects/                           # 各独立业务项目
    └── coe-dark-optical-sim/           # COE暗态光学仿真系统
        ├── index.html                  # 本项目版本与方案探索入口页
        ├── CHANGELOG.md                # 本项目每版修改文字记录
        ├── prototypes/                 # 正式合入后的主系统离线 HTML（每合入一页升一版）
        ├── proposals/                  # 单页面多方案探索区（轻量 HTML，长期保留）
        │   └── <page-id>/              # 如 forward-task-list
        │       ├── index.html          # 顶部 Tab 切换对比页（方案 A / B / C）
        │       ├── scheme-a.html
        │       ├── scheme-b.html
        │       ├── scheme-c.html
        │       └── README.md           # 对比说明与最终采纳结论
        └── chat-logs/                  # 完整原始对话归档（每次同步一个独立文件）
```

## 项目列表

| 项目名称 | 目录 | 当前最新版本 | 在线预览 |
| --- | --- | --- | --- |
| COE暗态光学仿真系统 | `projects/coe-dark-optical-sim` | `V1.0` | [进入版本页](./projects/coe-dark-optical-sim/index.html) |

## 跨项目复用规范

1. **复用纯骨架**：新建项目时从 `shared/shells/boe-side-blue-shell.html` 复制母版，替换 4 处配置即可得到新项目的 `V1.0` 纯骨架（详见 [`shared/shells/README.md`](./shared/shells/README.md)）。
2. **复用某个页面**：每个定稿页面合入主系统 `prototypes/<项目名>_V1.x.html` 时，必须包裹在独立 CSS 命名空间（`.page-<page-id>`）与起止注释 `<!-- PAGE: <page-id> START -->` / `END` 中，便于后续直接抽离搬运。
3. **沉淀高频模块**：多个项目都会用到的通用页面（如任务列表、资源库等），抽离去业务化通用版到 `shared/modules/`（详见 [`shared/README.md`](./shared/README.md)）。

## 标准迭代与同步工作流

### 节点 A：单页面方案探索（轻量版本号 `P1.x`）
- 在 `projects/<项目>/proposals/<page-id>/` 下产出方案 A / B / C 轻量可交互 HTML 与顶部 Tab 对比页 `index.html`。
- 方案探索期使用独立版本号 `P1.0 / P1.1 / P1.2...`，不与主系统正式版本（`V1.0 / V1.1`）混淆；修改记录维护在对应 `proposals/<page-id>/README.md` 变更表中，历史版本通过 Git 历史/标签（如 `ftl-p1.4`）回溯。
- 同步完整原始对话到 `chat-logs/YYYY-MM-DD_<page-id>_方案讨论.md`，推送后即可通过 GitHub Pages 在线体验对比。

### 换电脑接力修改某个方案
在新电脑执行 `git pull origin main`（首次用 `git clone`）后，开新对话发送：
> 「先读 `boe-prototypes/projects/<项目>/proposals/<page-id>/` 下的 `README.md` 和 `scheme-a/b/c.html`，我们继续修改该页面的方案。」

### 节点 B：方案定稿合入主系统
- 在 `proposals/<page-id>/README.md` 与对比页标记最终采纳方案（历史方案保留不删）。
- 将定稿页面合入新版本主系统 HTML（如 `V1.0` 纯骨架不动，合入第一页升为 `V1.1`）。
- 更新 `CHANGELOG.md`、项目 `index.html`（及总门户 `index.html`）、`chat-logs/`，提交并打 tag（如 `coe-v1.1`）后推送。

## 换电脑后如何拉取并接着干活

### 1. 首次在新电脑拉取（Clone）

```bash
git clone https://github.com/mswangshiye-ship-it/boe-prototypes.git
cd boe-prototypes
```

### 2. 日常切换电脑同步最新进度（Pull）

```bash
git pull origin main
```

### 3. 完成迭代后推送（Commit + Tag + Push）

```bash
git add .
git commit -m "feat(coe-dark-optical-sim): 发布 V1.1 - 合入AI正向预测任务列表"
git tag coe-v1.1
git push origin main --tags
```
