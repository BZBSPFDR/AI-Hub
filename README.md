# BZBS AI Hub Next 5.0.5

在 Windows 上把一个项目拆给多个助手，核对每步交付，再把可共享的结论保存到本机记忆库。可以先只接一个助手。

[下载 5.0.5](https://github.com/BZBSPFDR/AI-Hub/releases/tag/v5.0.5) · [使用与迁移](docs/使用与迁移手册.md) · [常见问题](docs/常见问题.md) · [更新记录](CHANGELOG.md) · [English](README_EN.md)

## 安装

1. 准备 Windows x64、.NET Framework 4.8、Python 3.12 并将 Python 添加到 PATH。建议安装 Edge WebView2 Runtime。MCP Bridge 另需 Node.js。使用各助手前先安装并登录相应客户端。
2. 在发布页下载 AIHub-Community-5.0.5-Setup.exe 和 SHA256SUMS.txt。也可下载 Portable ZIP，完整解压到可写目录。GitHub 自动生成的 Source code 压缩包仅包含公开文档。
3. 安装包未签名。在下载目录用 PowerShell 运行 `Get-FileHash .\AIHub-Community-5.0.5-Setup.exe`，逐位核对摘要并确认来源。升级前退出托盘并备份。便携版从解压目录启动 AIHub.exe。

## 第一次协作

1. 在「五助手诊断」检查配置。文件存在不代表模型已登录。先在对应客户端测试一个简单问题。
2. 在「模型路由与合规」核对主模型及备选。没有配置多个服务时可以先手动录入回执。
3. 在「协作工作台」选择现有空文件夹，输入“生成一份说明文档并核对文件内容”。可以先保存目录，或直接创建草案。智能拆解会请求单独确认。
4. 预览时核对收件助手、任务依赖与允许访问的目录。批准后会向对应服务发送必要信息，可能产生费用。等待回执后检查产物，再终验归档。遇到结果未知先只读对账，避免重复执行。

五助手模板使用 Gemini、Antigravity、Codex、DeepSeek 和 OpenCode。使用 Gemini 中文桌面规划时，先从主菜单选择 Gemini 发起新对话，确认临时对话按钮可用并保留空白输入框。不要在 Agent 会话中直接发起规划。

## 数据和许可

本机数据库和导出文件可能包含明文资料。分享或录屏前检查路径、记忆、任务和日志。当前仓库用于公开版本下载及文档，个人安装与数据不随包发布。

[许可证 MITNC-1.0](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md) · [隐私](PRIVACY.md) · [安全反馈](SECURITY.md)
