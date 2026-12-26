<p align="center">
  <img src="assets/muspace.png" width="84" alt="muspace" />
</p>

<h1 align="center">muspace</h1>

<p align="center">
  每个工作区一个独立配置。面向 Muse 的多账号桌面隔离切换工具。
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/muspace/releases/latest"><img src="https://img.shields.io/github/v/release/SeOne-Labs/muspace?label=release&color=563CC9&style=flat" alt="Latest Release" /></a>
  <a href="https://github.com/SeOne-Labs/muspace/releases"><img src="https://img.shields.io/github/downloads/SeOne-Labs/muspace/total?label=downloads&color=006B64&style=flat" alt="Total Downloads" /></a>
  <a href="https://github.com/SeOne-Labs/muspace/releases"><img src="https://img.shields.io/badge/platform-Windows%20x64-555555?style=flat" alt="Platform Windows x64" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> &middot;
  <a href="README.id.md">Indonesia</a> &middot;
  <strong>中文</strong> &middot;
  <a href="CHANGELOG.md">Changelog</a> &middot;
  <a href="ROADMAP.md">Roadmap</a> &middot;
  <a href="SECURITY.md">Security</a> &middot;
  <a href="https://github.com/SeOne-Labs/muspace/issues">Issues</a>
</p>

---

## 下载

官方安装包发布在 [GitHub Releases](https://github.com/SeOne-Labs/muspace/releases/latest)。

| 平台 | 架构 | 格式 | 文件名 | 状态 |
| --- | --- | --- | --- | --- |
| **Windows** | x64 | NSIS 安装包 | `muspace_1.0.0_x64-setup.exe` | 可用 |
| **macOS** | arm64 / x64 | DMG | - | 暂未发布 |
| **Linux** | x64 | DEB | - | 暂未发布 |

> **提示：** 当前安装包尚未进行代码签名。在 Windows 上首次运行时，SmartScreen 可能会弹出提示。安装前请先核对 SHA-256 校验值。

## 系统要求

- **Windows：** Windows 10 / 11 (x64)，需要 Microsoft Edge WebView2 Runtime（Windows 11 已内置）。
- 无需安装 Google Chrome。

## 主要功能

- **按 UUID 独立隔离账号**：在单个桌面窗口中使用独立的子 WebView2 实例与独立 `data_directory` 目录，会话互不干扰。
- **可折叠亚克力左侧栏**：支持 `236 px` 展开与 `60 px` 头像窄栏切换（窗口宽度低于 `720 px` 时自动收起），提供快速搜索（`Ctrl+K`）、**置顶**与**其他配置**分组及操作菜单。
- **纤细无边框顶栏（`40 px`）**：显示当前活跃账号徽章，内置原生**后退 / 前进 / 刷新**按钮，并启用 Windows 11 原生圆角窗口（`DWMWCP_ROUND`）。
- **无边框现代主题**：支持 `Acrylic`、跟随系统、浅色、深色，以及“降低透明度”选项。
- **头像与本地备注**：支持对 `https://muse.ai` 进行**只读**头像同步，也可上传本地图片（PNG/JPG/WebP，自动压缩为 96x96 WebP）并为每个账号添加简短本地备注（最多 80 字符）。
- **可选系统托盘**：可快速唤起主窗口、退出应用，以及按需显示最多 5 个置顶账号（默认关闭，避免屏幕共享时暴露账号名）。
- **键盘快捷键**：`Ctrl+K`（搜索）、`Ctrl+N`（新建账号）、`Ctrl+1..9`（快速切换）、方向键 + `Enter`、`Esc`。
- **本地优先隐私保护**：无产品后端、无遥测、不收集邮箱或密码，也不会从常规浏览器导入 Cookie。

## 校验下载文件

请将下载文件的哈希值与 [SHA256SUMS.txt](SHA256SUMS.txt) 进行比对。

**Windows (PowerShell)：**
```powershell
Get-FileHash -Algorithm SHA256 .\muspace_1.0.0_x64-setup.exe
```

## 说明

- 本仓库仅分发**官方发布版本、安装包与文档**，源代码保持私有。
- 退出登录请直接在 Muse 官方网站中操作。删除本地配置不会删除 Meta 账号或云端任务。
- **muspace** 为独立项目，与 Meta 无隶属关系。
- 反馈问题或建议请前往 [GitHub Issues](https://github.com/SeOne-Labs/muspace/issues)，请勿提交账号信息、Cookie 或对话内容。
