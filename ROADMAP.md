# muspace / Urutan rilis

- [ ] **M0 · Kelayakan** — Buat prototype, dokumentasikan isolasi, login, penggunaan bersamaan dan deteksi profil sibuk per OS. Bila gagal, lanjutkan komponen independen dan laporkan hambatan spesifik. Jangan menurunkan isolasi.
- [ ] **M1 · Fondasi** — Scaffold Tauri + Vite, CI, migrasi, repository, validasi, command bertipe dan unit test.
- [ ] **M2 · Alur inti** — Onboarding, daftar, pencarian, pin, edit, browser adapter dan switching. Demonstrasikan A → B → A.
- [ ] **M3 · Keandalan** — Penghapusan, pemulihan crash, audit privasi, aksesibilitas dan uji kegagalan.
- [ ] **M4 · Rilis** — Paket native, uji instalasi dan upgrade, hasil QA, README, panduan logout dan penghapusan data, changelog dan checksum.

**Definisi selesai** — Semua P0 dan T01–T10 lulus pada target yang diklaim. Tidak ada cacat terbuka yang mencampur akun, menghapus data salah, membocorkan rahasia atau memblokir alur utama. Klaim selesai lintas platform menunggu ketiga OS. Kegagalan login resmi tidak boleh disamarkan dengan status sukses lokal.


## Keputusan setelah uji

Jika M0 gagal pada satu OS, lanjutkan UI dan pengujian mandiri. Tahan klaim lintas platform. Bila Chrome terpisah tidak diterima pengguna, tinjau alternatif sebelum menambahkan fitur tray. Setelah v1 stabil, prioritaskan P1 berdasarkan kendala pengguna. P2 membutuhkan catatan keputusan baru.

Lihat [backlog eksekusi](TASKS.md).
