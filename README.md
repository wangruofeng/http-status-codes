# HTTP 状态码速查工具

一个纯前端的单文件 HTTP 状态码参考工具，双击 `index.html` 即可使用，无需安装、无需后端、无任何外部依赖。

## 功能特性

- 🔍 **即时搜索**：按状态码数字、英文名、中文名、说明或常见场景实时过滤。
- 🗂️ **分类筛选**：全部 / 1xx / 2xx / 3xx / 4xx / 5xx，快速定位问题类型。
- 📋 **一键复制**：
  - 点击卡片复制**状态码数字**（如 `404`）；
  - 卡片右上角按钮复制完整状态名（如 `404 Not Found`）。
- 🔗 **URL 直达**：访问 `index.html#404` 即可滚动并高亮对应卡片，方便分享与书签。
- 🎨 **深浅色主题**：跟随系统偏好，状态保存在 `localStorage`。
- 📱 **自适应布局**：桌面端网格展示，移动端单列查看。

## 使用方式

直接用浏览器打开 `index.html` 即可：

```bash
open index.html        # macOS
# 或拖入浏览器
```

在地址栏追加 `#状态码` 可直接定位，例如 `index.html#500`。

## 技术说明

- 单一 HTML 文件，原生 HTML / CSS / JavaScript，零依赖、零构建步骤。
- 数据以内嵌 JS 常量形式收录 60+ 条 RFC 标准状态码（含 418、451 等）。
- 所有解析与渲染均在浏览器本地完成，不上传任何数据。

## 在线访问

已通过 GitHub Pages 部署，可直接访问：

🔗 **https://blog.wangruofeng007.com/http-status-codes/**

源码仓库：https://github.com/wangruofeng/http-status-codes
