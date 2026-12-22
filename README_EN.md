![AI Hub Community](assets/banner.png)

# AI Hub Community for Windows

[简体中文](README.md) · [Privacy](PRIVACY.md) · [License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)

Pick up a project with a different AI assistant without repeating every previous conversation. Keep a short record of decisions, verified results, and unfinished tasks. Select what to share, review the handoff, then send it to the next assistant.

The desktop interface and the 19-chapter manual are in Simplified Chinese. The sample screenshots use fictional data.

## Install

1. Use Windows x64 (build 19041+) with .NET Framework 4.8, [Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Open Releases and download AIHub-Community-4.1.0-Setup.exe and SHA256SUMS.txt. Compare the SHA-256 digest using PowerShell Get-FileHash. The installer is unsigned. Only proceed if you trust its origin.
3. Review the license and install for the current Windows user. Open AI Hub Community from the Start menu. A fresh installation starts with an empty library.

## First project

Choose 写记忆 to save a fictional project note. Under 迁移与接入 configure one assistant at a time, restart it and check 连接诊断. Ask the assistant to search for the project and report a detail you did not include in your question.

- Codex, OpenCode, Antigravity and DeepSeek can use the local MCP memory tools after configuration. Tool use depends on the client.
- The collaboration planner supports confirmed dispatch for configured Codex and OpenCode routes. Other handoffs are manual.
- Standalone Gemini uses reviewed files in this edition. There is no automatic Gemini memory bridge.
- Local history and account indexing require opt-in. The database and exports are plaintext. Assistants may send information to external providers and incur charges.

![Project handoff using fictional data](assets/screenshots/handoff.png)

Back up before upgrades. Disconnect configured clients before uninstalling. Exit from the system tray. Uninstalling retains user data in %LOCALAPPDATA%\\AIHubCommunity\\Data.

This repository distributes documentation and release assets. It does not contain the complete build project. Some installed scripts are readable. Third-party rights are preserved.

Version 4.1 adds the live studio, collaboration flow, model switcher, and read-only history linking. The installer bundles VC libraries. WebView2 Runtime 131 or newer is required. Close the tray app before running Repair.exe.
