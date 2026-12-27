# 安全架构与漏洞披露策略 (Security Policy)

本文档阐述 **BZBS AI Hub Next (v5.0.0)** 的受支持版本、多层纵深安全防护机制、安装包验真规范以及安全漏洞负责任披露流程。

---

## 一、受支持的安全维护版本

| 版本系列 | 安全维护状态 | 说明 |
|---|---|---|
| **v5.0.x (Next)** | **积极维护（当前主力）** | 单一源码正交架构，包含全部最新安全门禁与事务安装防护 |
| **< v5.0.0 (旧版 4.x)** | 停止功能更新（建议迁移） | 建议通过 `.aihub` v2.1 迁移包平滑升级至 `v5.0.0` |

---

## 二、核心安全防护机制

### 1. 本地回环网络隔离与防跨站篡改
- **强制本地回环绑定**：HTTP 服务端（`aihub/config.py` / `aihub/server/app.py`）仅允许绑定 `127.0.0.1` 或 `localhost`，即使传入外部网卡地址也会被自动降级锁定至 `127.0.0.1`。
- **静态资源目录边界校验**：静态文件托管层通过 `Path.resolve().relative_to(web_dir)` 严格拦截任何 `..` 目录穿越尝试，并默认附带 `X-Content-Type-Options: nosniff` 与 `Cache-Control: no-store` 响应头及 4MB 请求体上限。
- **前端零依赖与输出转义**：前端控制台与离线手册零第三方 npm 运行时依赖（彻底消除供应链投毒面），所有动态数据渲染均经过 `escapeHtml` 转义，外部更新链接强制校验 `https:` 协议。

### 2. SQLite 数据库与 `.aihub` v2.1 迁移包安全校验
- **防恶意 SQLite 对象注入**：在导入迁移包或恢复外部数据库前，`validate_sqlite_db` 会校验 16 字节标准 SQLite 3 魔数头、执行 `PRAGMA integrity_check`，并扫描 `sqlite_master` **严禁包含任何 `VIEW` 或 `TRIGGER`**（防止读取时触发隐式 SQL 注入或副作用）。
- **防压缩炸弹与防 Zip Slip**：`.aihub` 导入器强制核对归档成员集合必须严格等于 `{"hub.db", "profile.json", "version.txt"}`，拒绝任何子目录、盘符或路径分隔符，并对解压字节流施加 512MB 流式硬上限。

### 3. `Setup.exe` 事务型安装与防符号链接劫持
- **重解析点（Junction / Symlink）全链路阻断**：`Setup.exe` 与 `Readiness.cs` 在创建目录、读取源清单、写入临时文件、回滚及卸载的每一步均检查 `FileAttributes.ReparsePoint`，防止攻击者利用 NTFS 联接点将写入或删除重定向至系统敏感目录。
- **白名单 SHA-256 归属校验与用户数据保护**：
  - 安装/升级时所有文件先写入 `.aihub_tmp` 并完成 SHA-256 校验后再落盘复核，中途任何异常（包括文件占用或 WebView2 引导失败）均触发 **100% 原子回滚**；
  - 卸载时严格仅删除路径在 `installed-manifest.json` 白名单内**且当前文件 SHA-256 与发行清单一致**的受管程序文件，绝不误删用户的 `Data/` 数据库或用户修改过的文件。
- **WebView2 引导安装器双重验真**：当指定 `--webview2-installer` 时，安装器在独立临时沙箱中强制校验预期 SHA-256 与有效 **Authenticode 数字签名**，签名无效立即拒绝执行并回滚。

### 4. MITNC-1.0 合规护盾与外部进程零 Shell 注入
- **零 Shell 拼接执行**：`bridge/server.mjs`、`desktop/Host.cs` 与 `aihub/workflow/` 调用外部 CLI 子进程时一律采用参数数组直传（`shell: false` / `UseShellExecute = false`），且 CLI 名称严格限制在静态白名单映射内，阻断命令注入。
- **MITNC-1.0 四道硬阻断**：针对受 `LicenseRef-MITNC-1.0` 保护的项目，在路由保存、工作台批次审批冻结、运行期额度切备与 MCP Bridge 外发前实施四重校验，并留存不可篡改的 `mitnc_blocked` 审计事件。

---

## 三、用户端安装包安全核验建议

在运行任何下载的发行版二进制文件（`Setup.exe` / `AIHub.exe`）或放行 Windows SmartScreen 弹窗前，请始终校验官方发布的 `SHA256SUMS.txt` 或 `release-5.0.0.json`：
1. 在已运行的工作台「备份与迁移 → 本地安装包 SHA-256 核验」表单中输入清单与安装包路径一键核验；
2. 或在 Windows PowerShell 5.1 中执行 `Get-FileHash -Path ".\Setup.exe" -Algorithm SHA256` 进行离线比对。

---

## 四、负责任地报告安全漏洞

如果你在本项目中发现了潜在的安全漏洞（包括但不限于路径穿越、脱敏绕过、本地权限提升、MITNC-1.0 阻断绕过或命令注入）：

1. **请勿在公开 Issue 或公共讨论区直接披露可利用的攻击载荷（PoC）**。
2. 请优先通过代码托管仓库的 **GitHub Security Advisories（「Security → Report a vulnerability」私密漏洞报告通道）** 提交报告。
3. 报告中建议包含（请务必提前脱敏，切勿附带你的真实密钥或本机隐私路径）：
   - 受影响的版本号、运行模式（`personal` / `portable` / `community`）与模块相对路径；
   - 最小可复现步骤或单元验证脚本；
   - 潜在安全影响评估与修复建议。
4. 维护团队将在确认报告后优先制定修复补丁、补充回归红队测试用例并在新版本发布说明中致谢。
