# BZBS AI Hub Next (v5.0.0)

> 本项目采用 **MIT + NO CLAUDE License (MITNC-1.0)**（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`），完整许可条款见 [LICENSE](LICENSE)，第三方组件许可核查见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

**BZBS AI Hub Next** 是面向 Windows 的极简多模型协作工作台与本地共享记忆中心，彻底重构并替代旧版多代补丁叠层架构，将原有分散的 140+ 脚本与拼接式单页精简为 **6 大正交后端模块 + 零依赖现代 Web UI + 原生桌面壳 + 零依赖 MCP Bridge**。

---

## 一、核心架构与重构亮点

| 维度 | 架构特性 | 说明 |
|---|---|---|
| **单一源码树** | `--edition personal \| portable \| community` | 消除三套重复源码拷贝，通过运行模式参数自动切换隔离数据目录与默认端口（`8775` / `18776` / `18777`）。 |
| **零重型依赖** | 纯 Python 3.12 标准库 + 原生 ES2022 + .NET 4.8 | 后端 `dependencies = []`、前端零 `node_modules`、Bridge 零第三方 npm 包，离线即可运行与构建。 |
| **MITNC-1.0 原生护盾** | 四道关卡全链路硬阻断 | 自动识别目标项目 MITNC 声明，在**配置保存、批次审批、额度切备、MCP Bridge 外发**全链路硬阻断受禁通道。 |
| **100% 兼容既有数据** | SQLite WAL + `bzbs_memory` + `.aihub` v2.1 | 完整兼容既有 `hub.db` 五表结构、`memory_search` / `memory_save` MCP 协议与个人迁移包格式。 |
| **不可变工作流与只读对账** | `BatchSnapshot` + 统一回执契约 | 批准后冻结关键配置防覆盖；重启自动复核构建证据；桌面通道 `unknown` 状态支持一键只读对账（绝不自动重发）。 |
| **离线核验与内置手册** | 在线检查更新 + 本地 SHA-256 核验 + 零 CDN 手册 | 顶栏一键打开离线交互手册，支持 GitHub 版本检查与断网环境下的安装包 SHA-256 指纹核验。 |

### 模块结构

- `aihub/memory/`：SQLite WAL 共享记忆库、`bzbs_memory` MCP stdio 服务端、五助手只读增量索引器、热备份与 `.aihub` v2.1 迁移。
- `aihub/security/`：区间并集合并脱敏引擎（含二次全量复扫断言）、MITNC-1.0 协议探测器与拦截器、路径穿越/重解析点守卫。
- `aihub/routing/`：合规模型目录（零受禁模型默认残留）、额度与冷却追踪器、MITNC 强门禁主备路由器。
- `aihub/workflow/`：唯一统一 DAG 状态机、不可变冻结快照、单一回执契约解析器、OpenCode CLI 与 Windows UIA 桌面通道。
- `aihub/verifier/`：静态语法/归属校验、Win32 PE/MSI 只读版本号提取、隔离构建证据强校验、发布包全字节流隐私与许可审计 Gate。
- `aihub/server/` & `web/`：强制仅绑定 `127.0.0.1` 的本地 HTTP 服务与零第三方依赖中文控制台（支持浅/深色主题）。
- `desktop/` & `scripts/build.py`：.NET Framework 4.8 WebView2 桌面宿主（支持无感浏览器降级）、白名单事务型 `Setup.exe` 与全量审计构建脚本。
- `bridge/server.mjs`：零依赖 Node.js ESM 多模型 MCP stdio 桥接器（内置 MITNC 实时硬阻断）。

---

## 二、安装包 SHA-256 校验与快速启动

### 1. 下载发行包后的 SHA-256 安全核验
若使用预编译发行版并在 Windows SmartScreen 看到「未知发布者」提示，请**先在 PowerShell 5.1 中核对 `SHA256SUMS.txt` 一致后再解除锁定运行**：

```powershell
Get-FileHash -Path ".\Setup.exe" -Algorithm SHA256
Get-Content -Path ".\SHA256SUMS.txt"
Unblock-File -Path ".\Setup.exe"
```

### 2. 三种模式快速启动（支持与旧版并行试用）

> 提示：若你正在运行旧版个人版（占用 `8775` 端口），推荐使用 `portable` 模式（默认 `18776` 端口）并行启动，零干扰验证迁移。

```powershell
# 1. 并行试用（Portable 便携模式，默认监听 http://127.0.0.1:18776/ ）
python -m aihub serve --edition portable

# 2. Community 标准模式（默认监听 http://127.0.0.1:18777/ ，数据位于 %LOCALAPPDATA%\AIHubCommunity\Data ）
python -m aihub serve --edition community

# 3. Personal 个人模式（默认监听 http://127.0.0.1:8775/ ）
python -m aihub serve --edition personal

# 4. 自定义端口与隔离数据目录
python -m aihub serve --edition portable --port 18888 --data-dir ./Data-Preview
```

启动后在浏览器打开对应本地地址（或直接双击编译后的 `AIHub.exe`），点击顶栏 **「使用手册」** 即可查阅离线分步教程，点击 **「检查更新」** 即可在线查新或离线校验安装包 SHA-256。

---

## 三、常用 CLI 与桌面宿主命令速查

```powershell
# 启动 bzbs_memory MCP stdio 服务（客户端名：Antigravity / Codex / OpenCode / DeepSeek / Gemini）
python -m aihub mcp Codex

# 扫描目标项目目录是否包含 MITNC-1.0 声明
python -m aihub check-mitnc .

# 桌面宿主无界面检测 WebView2 运行时与随包 SDK 就绪度
.\AIHub.exe --check-readiness

# 事务型安装 / 升级 / 白名单完整性复核 / 保护用户 Data 安全卸载
.\Setup.exe install   --source "." --target "$env:LOCALAPPDATA\Programs\BZBS-AIHub-Next"
.\Setup.exe verify    --target "$env:LOCALAPPDATA\Programs\BZBS-AIHub-Next"
.\Setup.exe uninstall --target "$env:LOCALAPPDATA\Programs\BZBS-AIHub-Next"

# 编译桌面端 AIHub.exe / Setup.exe 并生成通过全量隐私、许可与 PE 版本 Gate 的发行目录
python scripts/build.py --out build/release

# 对已有发行目录执行发布审计 Gate
python -m aihub verify-release build/release --manifest build/release/release-manifest.json

# 运行全量自动化与红队对抗测试套件
python -m unittest discover -s tests -v
```

---

## 四、文档与治理体系导航

- 📘 **超详细分步教程（安装、六大界面、五助手接入、迁移与 14 类报错词典）**：[docs/使用与迁移手册.md](docs/使用与迁移手册.md)
- 🌐 **离线交互式单页手册（支持全文实时搜索、目录导航与浅/深色切换）**：[docs/使用手册.html](docs/使用手册.html)
- 🛠️ **常见问题与精准排障速查（FAQ）**：[docs/常见问题.md](docs/常见问题.md)
- 📝 **版本演进与重构变更记录**：[CHANGELOG.md](CHANGELOG.md)
- 🔒 **零遥测与本地数据隐私声明**：[PRIVACY.md](PRIVACY.md)
- 🛡️ **安全架构、威胁防护与漏洞报告指南**：[SECURITY.md](SECURITY.md)
- ⚖️ **许可协议与第三方组件声明**：[LICENSE](LICENSE) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
