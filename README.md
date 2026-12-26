<p align="center">
  <img src="assets/muspace.png" width="84" alt="muspace" />
</p>

<h1 align="center">muspace</h1>

<p align="center">
  One profile for every workspace. Isolated multi-account desktop switcher for Muse.
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/muspace/releases/latest"><img src="https://img.shields.io/github/v/release/SeOne-Labs/muspace?label=release&color=563CC9&style=flat" alt="Latest Release" /></a>
  <a href="https://github.com/SeOne-Labs/muspace/releases"><img src="https://img.shields.io/github/downloads/SeOne-Labs/muspace/total?label=downloads&color=006B64&style=flat" alt="Total Downloads" /></a>
  <a href="https://github.com/SeOne-Labs/muspace/releases"><img src="https://img.shields.io/badge/platform-Windows%20x64-555555?style=flat" alt="Platform Windows x64" /></a>
</p>

<p align="center">
  <strong>English</strong> &middot;
  <a href="README.id.md">Indonesia</a> &middot;
  <a href="README.zh-CN.md">中文</a> &middot;
  <a href="CHANGELOG.md">Changelog</a> &middot;
  <a href="ROADMAP.md">Roadmap</a> &middot;
  <a href="SECURITY.md">Security</a> &middot;
  <a href="https://github.com/SeOne-Labs/muspace/issues">Issues</a>
</p>

---

## Download

Official installers are published under [GitHub Releases](https://github.com/SeOne-Labs/muspace/releases/latest).

| Platform | Architecture | Format | File | Status |
| --- | --- | --- | --- | --- |
| **Windows** | x64 | NSIS Setup | `muspace_1.0.0_x64-setup.exe` | Available |
| **macOS** | arm64 / x64 | DMG | - | Not available yet |
| **Linux** | x64 | DEB | - | Not available yet |

> **Note:** Current installers are unsigned. On Windows, SmartScreen may prompt on first launch. Verify the SHA-256 checksum before installing.

## Requirements

- **Windows:** Windows 10 / 11 (x64) with Microsoft Edge WebView2 Runtime (built into Windows 11).
- No Google Chrome installation required.

## Key Features

- **Per-UUID profile isolation** inside a single desktop window using child WebView2 instances with separate `data_directory` storage.
- **Collapsible acrylic left sidebar** (`236 px` expanding or collapsing to a `60 px` avatar rail, auto-compacting below `720 px` width) with quick search (`Ctrl+K`), **Pinned** and **Other profiles** groups, and row action menus.
- **Slim frameless topbar (`40 px`)** with active account badge, native **Back / Forward / Reload** controls, and native Windows 11 rounded window corners (`DWMWCP_ROUND`).
- **Modern borderless themes**: `Acrylic`, `System`, `Light`, `Dark`, and a `Reduce transparency` option.
- **Avatars and local notes**: read-only Muse avatar sync (`https://muse.ai`), custom local photo upload (PNG/JPG/WebP resized to 96x96 WebP), and short local notes (up to 80 characters).
- **Optional system tray**: quick access to the main window, Quit, and up to 5 pinned profiles (disabled by default to protect screen-sharing privacy).
- **Keyboard shortcuts**: `Ctrl+K` (search), `Ctrl+N` (add account), `Ctrl+1..9` (quick switch), arrow keys + `Enter`, and `Esc`.
- **Local-first privacy**: no product backend, no telemetry, never asks for email or password, and never imports cookies from regular browsers.

## Verify Download

Compare your downloaded file hash against [SHA256SUMS.txt](SHA256SUMS.txt).

**Windows (PowerShell):**
```powershell
Get-FileHash -Algorithm SHA256 .\muspace_1.0.0_x64-setup.exe
```

## Notes

- This repository distributes **official releases, installers, and documentation only**. Source code is private.
- Signing out of Muse is performed directly on the official Muse website. Deleting a local profile does not delete your Meta account or cloud tasks.
- **muspace** is an independent project and is not affiliated with Meta.
- Report bugs or feedback in [GitHub Issues](https://github.com/SeOne-Labs/muspace/issues) without including account details, cookies, or chat contents.
