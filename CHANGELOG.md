# Changelog

## 1.0.0 - 2026-12-26 (Windows x64 Release Candidate)

### Ditambahkan
- **Shell desktop borderless acrylic** dengan sudut jendela native Windows 11 membulat (`DWMWCP_ROUND`), bayangan lembut, serta pilihan tema `Acrylic`, `Ikuti sistem`, `Terang`, `Gelap`, dan `Kurangi transparansi`.
- **Panel kiri pengelolaan akun yang bisa di-collapse** (`236 px` ke rail avatar `60 px`, otomatis menciut saat lebar jendela `< 720 px`) dengan pencarian cepat (`Ctrl+K`), grup **Disematkan** & **Profil lain**, status real-time (`Aktif`, `Terbuka`, `Penghapusan tertunda`, `Perlu perbaikan`), dan menu tindakan.
- **Topbar frameless ramping `40 px`** dengan toggle panel kiri, logo `muspace`, badge akun aktif, tombol navigasi **Kembali / Maju / Muat ulang** (WebView2 native), dan kontrol jendela rounded.
- **Isolasi satu jendela per UUID** menggunakan child WebView2 (`Window::add_child` + `data_directory`) dengan allowlist domain HTTPS resmi Muse dan penyedia login OAuth resminya (`muse.ai`, `agent.meta.ai`, `meta.com`, `facebook.com`, `instagram.com`, `accounts.google.com`, `appleid.apple.com`).
- **Sinkronisasi avatar Muse read-only** melalui `ICoreWebView2::ExecuteScript` (WebP `96x96`, validasi MIME/base64 ketat, maks `192 KiB`, cache lokal terpisah dari SQLite, tanpa membuka IPC ke halaman Muse).
- **Foto avatar kustom lokal** (PNG/JPG/WebP diperkecil ke WebP `96x96` di sisi klien) dan **catatan lokal singkat** (maks `80` karakter) per profil.
- **System tray** (`Tampilkan muspace`, **Keluar**, serta hingga 5 akun disematkan yang bersifat opt-in, default nonaktif).
- **Pintasan keyboard lengkap**: `Ctrl+K` (cari), `Ctrl+N` (tambah akun), `Ctrl+1..9` (pindah cepat), `ArrowUp/ArrowDown` + `Enter` (pilih & buka), `Esc` (batal dialog).
- **Opsi buka akun terakhir saat mulai** (opt-in, default nonaktif sesuai F10).
- **Tombol Tutup sesi** langsung dari pemberitahuan `Penghapusan tertunda`.
- **Keamanan & keandalan lokal**: SQLite `rusqlite 0.44` migrasi `001_initial.sql`, validasi Unicode NFC/casefold/grafem 1-40, deteksi lockfile non-destruktif, penghapusan anti-junction Windows, log allowlist 7 hari, CSP ketat, single instance, dan capability IPC terbatas hanya pada jendela `main`.

### Belum termasuk / Catatan kompatibilitas
- **Windows x64** adalah target build v1.0.0 saat ini; **macOS** dan **Linux** masih berstatus `ISOLATION_UNAVAILABLE` hingga diverifikasi pada runner native.
- Installer Windows belum ditandatangani (unsigned); periksa checksum SHA-256 pada [WINDOWS_RELEASE_CHECKLIST.md](docs/qa/WINDOWS_RELEASE_CHECKLIST.md).
- Uji manual dua akun Muse nyata (50x perpindahan A/B, MFA/passkey, logout lintas akun) tetap harus dituntaskan operator sebelum distribusi publik luas.
