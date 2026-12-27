# 第三方组件与许可证声明 (Third-Party Notices)

本项目自身采用 **MIT + NO CLAUDE License (MITNC-1.0)**（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`），详见根目录 `LICENSE` 与 `licenses/MITNC-1.0.txt`。

## 运行时与发行包依赖清单

| 组件 | 用途 | 许可证 | 随包位置 / 文本 | 兼容性核查 |
|---|---|---|---|---|
| Python 3.12 标准库 | 核心后端、HTTP 服务、MCP、SQLite、证据核验 | PSF-2.0 | 本机或发行版运行时 | 宽松许可，无 GPL 传染冲突 |
| Node.js (标准库 ESM) | `bridge/server.mjs` 多模型 MCP stdio 桥接 | MIT | 本机或发行版运行时 | 宽松许可，无冲突 |
| Microsoft Edge WebView2 SDK (`Microsoft.Web.WebView2.Core.dll`, `Microsoft.Web.WebView2.WinForms.dll`, `WebView2Loader.dll`) | Windows 桌面窗口宿主 | Microsoft WebView2 License | `deps/webview/` & `licenses/WebView2-LICENSE.txt`, `licenses/WebView2-NOTICE.txt` | 允许随桌面应用再分发，无传染冲突 |
| Web 前端 (`web/`) | 原生 ES2022 + CSS 变量控制台 | LicenseRef-MITNC-1.0 | 零第三方 npm 包依赖 | 无第三方许可冲突 |

## 核查结论
- 后端 `pyproject.toml` 声明 `dependencies = []`，无任何第三方 Python 包依赖。
- 前端与 MCP Bridge 零第三方 npm 运行时依赖，无 GPL/AGPL 传染性许可冲突，符合 MITNC-1.0 发布要求。
