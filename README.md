![AI Hub Community 工作台与示例项目](assets/banner.png)

# AI Hub Community · 多 AI 协作与共享记忆工作台

**Windows x64 · 中文界面 · 免费使用**　|　[English](README_EN.md)　[快速入门](docs/快速入门.md)　[常见问题](docs/常见问题.md)　[隐私说明](PRIVACY.md)

上午让一个 AI 整理方案，下午换另一个 AI 写代码。除了把方案发过去，你还得解释哪些地方已经测过、哪一步没通过、哪些文件不能改。

AI Hub 把这些信息放进同一份项目记录。你可以挑出几条记忆，生成交接稿，检查后再交给下一位助手。换对话或等额度恢复时，也能从上次停下的地方继续。

## 下载和安装

4.1 新增实时工作台、项目协作流、主备模型切换、只读历史来源关联和[环境修复](docs/环境修复.txt)。安装器内置 Python、Node.js 和 VC 组件。检测到缺少 WebView2 Runtime 时可选择在线补齐或离线包。

打开本仓库的 **Releases**，选择 v4.1.0 中的 **AIHub-Community-4.1.0-Setup.exe**。另有离线中文手册和 SHA256SUMS.txt。GitHub 自动提供的 Source code 压缩包只包含此资料仓库的文件。

1. 准备 Windows x64（内部版本 19041 起）、.NET Framework 4.8、[Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。无需另装 Python、Node.js 或 Docker。
2. 按[快速入门](docs/快速入门.md)核对校验值。安装器未签名，来源或校验值有疑问时请暂停安装。
3. 运行安装器，阅读并同意许可后，从开始菜单打开 AI Hub Community。全新安装默认空库。可以先写一条手记，不需要一次接入所有助手。

## 和不同助手接力

| 想做的事 | 从哪里开始 |
|---|---|
| 换对话后继续昨天的任务 | 在「共享记忆」搜项目名，按来源、模型和日期缩小范围 |
| 记住做过什么、下次做什么 | 在「项目管理」勾选任务，补上验证结果和不能改的内容 |
| 换一个 AI 接手 | 在「项目交接」选择记录，审阅后保存给指定助手或导出 Markdown |
| 让不同角色分别计划、执行和复核 | 在「协作中心」选择方案，检查每一步的目标，逐步确认 |
| 额度快用完 | 在「额度统计」核实余量，先保存交接记录，再决定是否换助手 |

![虚构的城市漫步地图项目交接稿](assets/screenshots/handoff.png)

## 支持范围

| 客户端 | 共享项目摘要 | 协作中心 |
|---|---|---|
| Codex、OpenCode | 可配置本机 MCP 读写 | 可预览后派单，取决于本机配置 |
| Antigravity、DeepSeek | 可配置本机 MCP 读写 | 手动交接 |
| 独立 Gemini | 审阅后手动传递文件与回执 | 手动交接 |

MCP 是助手调用本机工具的接口。助手是否主动调用取决于客户端和项目规则。首次接入请用虚构资料做一次读写验证。软件不提供模型、账号或免费推理额度，外部服务可能收费。任务推荐不会自动发送任务。

<details>
<summary>展开查看工作台截图（全部为模拟数据）</summary>

### 共享记忆
![共享记忆筛选与项目记录](assets/screenshots/memory.png)

### 项目进度
![项目卡片与任务进度](assets/screenshots/projects.png)

### 协作中心
![角色、模型和备用选择](assets/screenshots/team.png)

### 中文使用指南
![使用指南目录](assets/screenshots/guide.png)
</details>

## 数据和许可

默认不扫描聊天及账号额度。共享库与迁移包为本机明文。开启索引、交接文件或提交给外部 AI 前，请确认有权处理这些内容。详见[隐私说明](PRIVACY.md)。

这是安装包与文档发布仓库，不提供完整工程。安装后部分运行脚本可读。免费使用范围见 [LICENSE](LICENSE)，第三方组件分别适用[原有许可](THIRD_PARTY_NOTICES.md)。

[版本记录](CHANGELOG.md) · [安全反馈](SECURITY.md) · [中文离线手册](docs/使用手册.html)（下载后打开）
