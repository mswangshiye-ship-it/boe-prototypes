# Shells（页面骨架母版）

存放跨项目复用的基础页面架构骨架。新建项目时请从本目录复制，不要从历史业务项目目录拷贝。

## 可用骨架

- `boe-side-blue-shell.html`：BOE 侧边蓝色导航纯骨架（含完整离线样式、图标、折叠交互、状态栏页签联动与深/浅主题切换，支持 `data-user-role="admin" | "rd"` 角色显隐控制）。

## 新建项目复用步骤

1. 复制 `boe-side-blue-shell.html` 到 `projects/<新项目slug>/prototypes/<新项目名>_V1.0.html`。
2. 只需替换以下 4 处配置：
   - `<title>`：页面标题
   - `data-boe-ai-title`：状态栏系统名称（不以 `AI` 开头时自动后置 AI+ 标识）
   - `data-menu-instance`：菜单实例 ID（各项目唯一，防止侧栏折叠状态互相覆盖）
   - `<div class="menu-scroll">`：按新项目替换导航菜单项与 `data-page-id`
3. 业务页面内容建议包裹在独立命名空间（如 `.page-<page-id>`）与起止注释 `<!-- PAGE: <page-id> START -->` / `<!-- PAGE: <page-id> END -->` 中，便于后续跨项目抽离复用。
