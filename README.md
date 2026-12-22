# BOE Prototypes（高保真原型资产库）

统一管理多个业务系统的**高保真原型迭代、版本变更记录、完整需求对话归档**以及**跨项目可复用前端资产**。

## 目录结构

```text
boe-prototypes/
├── index.html                          # 总门户页（GitHub Pages 在线预览入口）
├── README.md                           # 仓库总览与操作指南
├── shared/                             # 跨项目可复用资产沉淀区
│   ├── shells/                         # 可复用页面骨架（侧边导航/T型导航等）
│   ├── modules/                        # 可复用业务模块（角色权限、列表、弹窗等）
│   └── README.md
└── projects/                           # 各独立业务项目
    └── coe-dark-optical-sim/           # COE暗态光学仿真系统
        ├── index.html                  # 本项目版本索引页
        ├── CHANGELOG.md                # 本项目版本修改文字记录
        ├── prototypes/                 # 各里程碑版本离线 HTML 快照
        └── chat-logs/                  # 完整原始对话归档
```

## 项目列表

| 项目名称 | 目录 | 当前最新版本 | 在线预览 |
| --- | --- | --- | --- |
| COE暗态光学仿真系统 | `projects/coe-dark-optical-sim` | `V1.0` | [进入版本页](./projects/coe-dark-optical-sim/index.html) |

## 换电脑后如何拉取并接着干活

### 1. 首次在新电脑拉取（Clone）

```bash
git clone https://github.com/mswangshiye-ship-it/boe-prototypes.git
cd boe-prototypes
```

> 如果是私有仓库，执行 `git clone` 时按提示完成 GitHub 登录授权（或配置 SSH Key 后使用 `git@github.com:mswangshiye-ship-it/boe-prototypes.git`）。

### 2. 日常切换电脑同步最新进度（Pull）

每次在另一台电脑开始干活前，先拉取最新代码：

```bash
git pull origin main
```

### 3. 完成新版迭代后推送（Commit + Tag + Push）

1. 在对应项目的 `prototypes/` 下生成新版本 HTML（如 `COE暗态光学仿真系统_V1.1.html`）。
2. 更新该项目的 `CHANGELOG.md` 与 `index.html`，并将本次完整对话归档到 `chat-logs/`。
3. 提交并推送：

```bash
git add .
git commit -m "feat(coe-dark-optical-sim): 发布 V1.1 - 补充xxx页面"
git tag coe-v1.1
git push origin main --tags
```
