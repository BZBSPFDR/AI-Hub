# 5.0.5

首页增加首次协作引导，区分配置识别与实际登录。预览隐藏凭据，自动通道改用明确名称。更新限流后可通过官方发布页确认版本。

# 5.0.4

独立收藏项目目录，冻结主备模型顺序，完善 OpenCode 会话和 Antigravity 回执核验。

# 5.0.3

支持复用项目目录、清理非活动记录、按需使用 Codex 规划与复核。

# 5.0.2

新增五助手协作模板、反重力 CLI、Gemini 临时对话、DeepSeek Harness。任务独立运行，服务重启后按请求编号接续。限额拒绝与不确定结果分别处理，额度切备和失败返工各限一次。

# 更新日志 (Changelog)

本项目所有重要的架构重构、功能新增、安全加固与合规修复均记录于此。版本号遵循语义化版本规范（Semantic Versioning 2.0.0）。

---

## [5.0.0] - 2026-12 — Next 架构全面重构版

`v5.0.0` 是 BZBS AI Hub 的里程碑式彻底重构版本（**BZBS AI Hub Next**），消除了旧版多代补丁叠层产生的 140+ 零散脚本与三套分叉代码目录，收敛为单一源码树、零重型第三方依赖的正交模块化体系。

### 核心新增 (Added)
- **单一源码三模式引擎 (`aihub/config.py`)**：原生支持 `--edition personal | portable | community`，自动隔离默认监听端口（`8775` / `18776` / `18777`）、数据存储目录与本机索引授权策略。
- **MITNC-1.0 原生合规护盾 (`aihub/security/mitnc.py` & `bridge/server.mjs`)**：
  - 自动探测目标工作区 `LICENSE*`、`README*`、`pyproject.toml`、`package.json`、`Cargo.toml`、`*.spdx` 中的 `LicenseRef-MITNC-1.0` 声明，并支持 `manual_override` 手动强制锁。
  - 在**路由配置保存、工作台批次预览/批准、主模型额度耗尽切备、MCP Bridge 子进程派发**四道关卡实施全链路硬阻断，并输出结构化 `mitnc_blocked` 审计日志。
- **区间并集脱敏与二次复扫引擎 (`aihub/security/sanitizer.py`)**：
  - 采用重叠区间并集合并算法处理混合敏感串，仅将严格位于目标项目根目录内的合法路径自动转换为 POSIX 相对路径，其余越界路径、API Key、Token、PEM 私钥、带凭据 URL、邮箱、手机号与身份证号统一遮盖为 `[REDACTED]`，并执行二次全量复扫断言（`reverified_clean`）。
- **不可变工作流与桌面通道只读对账 (`aihub/workflow/`)**：
  - 统一六阶段 DAG 状态机（草案 → 预览 → 批准冻结 `BatchSnapshot` → 拓扑调度 → 回执回收 → 终验）；服务重启后自动重载磁盘状态并复核隔离构建证据。
  - Windows UIA 桌面通道新增 **`unknown` 状态只读对账（`reconcile_readonly`）**，仅只读采集本地候选文件与窗口文本裁决，彻底杜绝自动重发导致的代码污染。
- **事务型桌面安装器与优雅降级宿主 (`desktop/Host.cs` & `desktop/Setup.cs`)**：
  - `AIHub.exe` 支持单实例互斥锁、系统托盘驻留、后台 Python 服务守护，以及缺少 WebView2 Runtime 时的**零崩溃系统默认浏览器回退界面**与 `--check-readiness` 诊断。
  - `Setup.exe` 实现基于 `release-manifest.json` 的逐文件 SHA-256 验真、重解析点（Junction / Symlink）拦截、WebView2 安装器 Authenticode 数字签名校验、异常 100% 原子回滚，以及绝不误删用户 `Data/` 目录的白名单安全卸载。
- **全字节流发布审计门禁 (`aihub/verifier/release_audit.py` & `scripts/build.py`)**：
  - 编译自动禁用 PDB 调试路径注入，递归扫描发行目录及内嵌 ZIP、EXE/DLL（含 UTF-8 与奇偶偏移 UTF-16LE 宽字符流），拦截任何本机路径泄漏、密钥前缀、私人数据库残余或 PE/MSI 版本不一致。
- **在线版本检查、离线 SHA-256 核验与零隐私离线手册体系**：
  - Web 控制台顶栏新增 **「使用手册」** 与 **「检查更新」** 快捷入口；「备份与迁移」视图顶部集成 GitHub 最新版本检查与离线安装包 SHA-256 核验表单。
  - 新增零外链 CDN 的独立交互式 `docs/使用手册.html`、6 大章节超详尽 `docs/使用与迁移手册.md`、`docs/常见问题.md`、`PRIVACY.md` 与 `SECURITY.md`。

### 兼容性与安全加固 (Changed & Security)
- **100% 向后兼容既有数据**：保留 `hub.db` SQLite WAL 五表结构、`bzbs_memory` MCP stdio（兼容按行 NDJSON 与 `Content-Length` 帧）及 `.aihub` v2.1 迁移包协议。
- **`.aihub` 导入纵深防御 (`aihub/memory/migration.py`)**：强制校验三成员白名单（`hub.db`、`profile.json`、`version.txt`）、512MB 流式解压防压缩炸弹、SQLite 禁止 `VIEW` / `TRIGGER` 注入检测，并在导入时自动剔除旧配置残余受禁模型项、强制关闭自动回退。
- **Gemini 独立检索安全门**：针对 `Gemini` MCP 客户端保留并强化 `gemini-since` 授权标记校验与出库二次实时脱敏过滤。
- **严格本地回环绑定**：HTTP 服务强制锁定 `127.0.0.1` / `localhost`，拒绝绑定非回环网卡暴露至外部网络。

---

## [4.1.0] 及更早历史版本 — 初代演进归档

- **v4.0 ~ v4.1.0**：建立初代本地 SQLite 共享记忆库（`hub.db`）、五大 AI 助手 `bzbs_memory` MCP 接入雏形、`.aihub` v2.1 个人迁移包格式以及早期多脚本桌面调度实验，相关数据格式均可通过 `.aihub` v2.1 迁移包无损平滑升级至 `v5.0.0`。
