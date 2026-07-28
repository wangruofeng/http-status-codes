# http-status-codes — 项目约定（给 AI 协作时参考）

纯前端、单文件的 HTTP 状态码速查工具。面向人类的说明见 `README.md`；本文件记录**改代码时必须知道的红线与约定**。项目与同级目录 `../json-viewer`、`../xml-viewer` 保持同一套设计与代码风格。

## 红线（不要破坏）

- **单文件、零构建、零依赖**：全部 HTML / CSS / JS 都在 `index.html` 一个文件里。**禁止**引入打包器（Vite/Webpack 等）、框架（React/Vue 等）、npm 依赖或构建步骤。新增能力用原生 JS 实现。
- **纯前端、无后端**：所有数据与交互在浏览器本地完成，不上传任何数据。
- 主题用根元素 `html.dark` 类切换，配色全部走 `:root` / `html.dark` 里的 CSS 变量。新增颜色请复用已有变量，不要硬编码。
- `localStorage` 主题键固定为 `hsc-theme`，不要随意修改。

## 文件结构

- `index.html` — 全部代码（结构 + 样式 + 脚本 + 内嵌状态码数据）。
- `favicon.svg` — 站点图标，蓝紫渐变圆角方块 + 白色 `200` 字样。
- `.github/workflows/deploy.yml` — GitHub Pages 部署：仓库根即站点根，push 到 `main` 自动部署。
- `README.md` — 面向用户的功能说明与在线访问地址。
- `CLAUDE.md` — 本文件，记录项目红线与约定。

## 数据约定

- 状态码数据以 `STATUS_CODES` 常量内嵌在 `index.html` 中。
- 每条记录包含：`code`（数字）、`en`（英文名）、`zh`（中文名）、`desc`（中文说明 1–2 句）、`scenarios`（常见场景）。
- 保持 60+ 条、覆盖 1xx–5xx 五大类、无重复 `code`。

## UI 约定

- **按钮文案保持极简**：图标优先，文字尽量短。
- 页头右侧两个图标按钮：GitHub 源码链接（仓库 `https://github.com/wangruofeng/http-status-codes`，新标签页打开）、深浅色主题切换。
- 控制栏：搜索框 + 分类分段控件（全部 / 1xx / 2xx / 3xx / 4xx / 5xx）。
- 卡片按分类分组，状态码数字使用分类色：1xx 灰、2xx 绿、3xx 蓝、4xx 橙、5xx 红。

## 在线地址

已部署到 GitHub Pages：https://blog.wangruofeng007.com/http-status-codes/
