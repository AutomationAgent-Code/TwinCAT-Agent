# TwinCAT Agent

AI-assisted TwinCAT 3 automation for PLC projects, TwinCAT HMI and XAE workflows.

## Latest stable release

**v1.0.8.171 for Windows**

> **升级或卸载前请先备份。** v171 仅可选择保留 API 配置（含 API Key）。请提前将需要的聊天记录、附件、用户模板和项目记忆备份到程序及其数据目录之外。覆盖安装和卸载会清理旧的产品数据。
>
> **Back up before upgrading or uninstalling.** With v171, only API settings (including API keys) can be retained. Save any conversations, attachments, custom templates and project memory you need outside the installation and application data folders. Upgrading or uninstalling clears old application data.

[Download TwinCAT Agent v1.0.8.171](https://github.com/AutomationAgent-Code/TwinCAT-Agent/releases/download/v1.0.8.171/TwinCAT-Agent-Setup-v1.0.8.171.exe)

SHA256:

`7b777a4b77d40f45654fe5a5107175076bb16929e3715d100c7b1130fae38a61`

The [latest release page](https://github.com/AutomationAgent-Code/TwinCAT-Agent/releases/latest) contains the installer, checksum, release notes and the stable update manifest:

`https://github.com/AutomationAgent-Code/TwinCAT-Agent/releases/latest/download/latest.json`

The complete installer includes the local Agent backend, 32-bit and 64-bit runtime dependencies, TwinCAT HMI/TE2000 tools, offline documentation and optional XAE embedding. Close the selected XAE/Visual Studio instances before installing or upgrading their embedded extension.

## Installation and tray features

- A red-and-white step-by-step wizard guides you through the agreement, installation location, embedding targets, confirmation and result.
- A separate embedding page provides independent checkboxes for multiple targets: TcXaeShell 15.x (32-bit), TcXaeShell 17.x (64-bit), and TwinCAT-integrated Visual Studio 2019 (32-bit) / Visual Studio 2022 (64-bit). A compatible TwinCAT integration must already be installed in each selected Visual Studio instance.
- The tray's **Open XAE** submenu lists usable recorded embeddings, launches the selected host and refreshes its startup environment.

[Gitee release and split-package downloads](https://gitee.com/Ethan-Tian/TwinCAT-Agent-Release/releases/tag/v1.0.8.171) are also available. Download all four parts and `Merge-Installer.ps1` into one directory, then run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Merge-Installer.ps1
```

The script verifies each part and the complete SHA256 above, then reconstructs the same full installer. It does not install the product or overwrite a different existing EXE. No separate offline-documentation package is needed.

This repository distributes release assets only. Source code, project files and user configuration are not included in the public release repository.
