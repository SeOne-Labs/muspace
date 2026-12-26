<p align="center">
  <img src="assets/muspace.png" width="84" alt="muspace" />
</p>

<h1 align="center">muspace</h1>

<p align="center">
  Satu profil untuk setiap ruang kerja. Pengelola profil Muse terisolasi untuk desktop.
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/muspace/releases/latest"><img src="https://img.shields.io/github/v/release/SeOne-Labs/muspace?label=release&color=563CC9&style=flat" alt="Latest Release" /></a>
  <a href="https://github.com/SeOne-Labs/muspace/releases"><img src="https://img.shields.io/github/downloads/SeOne-Labs/muspace/total?label=downloads&color=006B64&style=flat" alt="Total Downloads" /></a>
  <a href="https://github.com/SeOne-Labs/muspace/releases"><img src="https://img.shields.io/badge/platform-Windows%20x64-555555?style=flat" alt="Platform Windows x64" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> &middot;
  <strong>Indonesia</strong> &middot;
  <a href="README.zh-CN.md">中文</a> &middot;
  <a href="CHANGELOG.md">Changelog</a> &middot;
  <a href="ROADMAP.md">Roadmap</a> &middot;
  <a href="SECURITY.md">Security</a> &middot;
  <a href="https://github.com/SeOne-Labs/muspace/issues">Issues</a>
</p>

---

## Unduh

Installer resmi dipublikasikan melalui [GitHub Releases](https://github.com/SeOne-Labs/muspace/releases/latest).

| Platform | Arsitektur | Format | File | Status |
| --- | --- | --- | --- | --- |
| **Windows** | x64 | NSIS Setup | `muspace_1.0.0_x64-setup.exe` | Tersedia |
| **macOS** | arm64 / x64 | DMG | - | Belum tersedia |
| **Linux** | x64 | DEB | - | Belum tersedia |

> **Catatan:** Installer saat ini belum ditandatangani (unsigned). Pada Windows, SmartScreen dapat menampilkan peringatan saat pertama kali dijalankan. Verifikasi checksum SHA-256 sebelum memasang.

## Persyaratan

- **Windows:** Windows 10 / 11 (x64) dengan Microsoft Edge WebView2 Runtime (sudah bawaan di Windows 11).
- Tidak memerlukan instalasi Google Chrome.

## Fitur Utama

- **Isolasi profil per UUID** dalam satu jendela desktop menggunakan child WebView2 dengan direktori data terpisah (`data_directory`).
- **Panel kiri acrylic collapsible** (`236 px` ke rail avatar `60 px`, otomatis menciut saat jendela `< 720 px`) dengan pencarian cepat (`Ctrl+K`), grup **Disematkan** & **Profil lain**, dan menu tindakan.
- **Topbar frameless ramping (`40 px`)** dengan badge akun aktif, tombol navigasi **Kembali / Maju / Muat ulang**, dan sudut jendela native Windows 11 membulat (`DWMWCP_ROUND`).
- **Tema borderless modern**: `Acrylic`, `Ikuti sistem`, `Terang`, `Gelap`, serta opsi `Kurangi transparansi`.
- **Avatar & catatan lokal**: sinkronisasi foto avatar Muse **read-only** (`https://muse.ai`), dukungan pilih foto lokal (PNG/JPG/WebP diperkecil ke WebP 96x96), dan catatan singkat per profil (maks 80 karakter).
- **System tray opsional**: akses cepat jendela utama, keluar, dan hingga 5 akun disematkan (nonaktif secara bawaan demi privasi layar).
- **Pintasan keyboard**: `Ctrl+K` (cari), `Ctrl+N` (tambah akun), `Ctrl+1..9` (pindah cepat), panah + `Enter`, dan `Esc`.
- **Privasi lokal**: tanpa backend produk, tanpa telemetri, tidak meminta email atau sandi, dan tidak mengimpor cookie dari browser reguler.

## Verifikasi Checksum

Bandingkan checksum file unduhan dengan [SHA256SUMS.txt](SHA256SUMS.txt).

**Windows (PowerShell):**
```powershell
Get-FileHash -Algorithm SHA256 .\muspace_1.0.0_x64-setup.exe
```

## Catatan Penting

- Repositori ini hanya mendistribusikan **rilis resmi, installer, dan dokumentasi**. Kode sumber bersifat privat.
- Keluar dari Muse dilakukan langsung di situs resmi Muse. Menghapus profil lokal tidak menghapus akun Meta atau tugas cloud.
- **muspace** adalah proyek independen dan tidak berafiliasi dengan Meta.
- Laporkan bug atau saran di [GitHub Issues](https://github.com/SeOne-Labs/muspace/issues) tanpa menyertakan data akun, cookie, atau isi percakapan.
