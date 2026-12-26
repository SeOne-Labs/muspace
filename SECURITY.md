# muspace / Model ancaman dan pemulihan

1. **Pembuatan** — Reservasi baris provisioning, buat direktori baru eksklusif dengan penanda kepemilikan pada direktori induk khusus profil, lalu set ready. Jika crash, cocokkan penanda dan UUID sebelum melanjutkan. Jika ragu, needs_repair. Jangan adopsi direktori asing.
2. **Peluncuran** — Kunci per UUID, baca ulang state, validasi executable dari lokasi instalasi tepercaya per OS, verifikasi direktori, lalu panggil std::process::Command dengan argumen terpisah berupa --user-data-dir=<direktori khusus> dan URL tetap https://muse.ai/. Jangan gunakan shell, remote debugging, nama tampilan sebagai path, atau opsi yang menonaktifkan keamanan browser. Lepas kunci setelah dispatch. Bila proses gagal dibuat, pertahankan waktu sebelumnya. Bila pencatatan gagal setelah dispatch, laporkan peringatan dan jangan membuka ulang otomatis.
3. **Penghapusan** — Kunci yang sama, tandai pending_delete, blokir pembukaan baru. Pastikan profil tidak dipakai melalui pemeriksaan spesifik OS yang sudah diuji. PID pemanggil awal saja tidak cukup. Bila ragu hentikan penghapusan. Verifikasi root, penanda, UUID dan cegah traversal, symlink serta junction ke luar. Hapus hanya pohon milik UUID itu tanpa mengikuti tautan. Hapus baris terakhir. Jika parsial, simpan status untuk dicoba ulang secara eksplisit. Jangan memakai UUID lama lagi.
4. **Privasi** — Tanpa telemetri default. Log lokal hanya kode kejadian, waktu dan ID permintaan acak, maksimum 7 hari. Hilangkan nama, path, argumen proses, URL dan data autentikasi. Jangan membaca database cookie atau mengambil screenshot otomatis. Jelaskan bahwa uninstall aplikasi mungkin menyisakan profil lokal.

| Kode | Pesan dan tindakan |
|---|---|
| BROWSER_MISSING | “Chrome belum ditemukan.” Pasang Chrome lalu periksa ulang |
| ISOLATION_UNAVAILABLE | “Pemisahan profil belum dapat dipastikan.” Blokir buka dan tampilkan panduan konfigurasi |
| PROFILE_BUSY | “Tutup jendela profil ini lalu coba lagi.” Jangan matikan proses |
| STORAGE_ERROR | “Data lokal tidak dapat disimpan.” Periksa izin atau ruang disk. Jangan reset database |
| PROFILE_INVALID | “Folder profil tidak cocok.” Blokir buka dan hapus otomatis |
| LAUNCH_FAILED | “Browser gagal dibuka.” Tawarkan coba lagi |
| NAME_TAKEN | “Nama profil sudah dipakai.” Pertahankan isian |


## Uji batas kepercayaan

| Ancaman | Kontrol | Uji negatif |
|---|---|---|
| Renderer mengirim path atau command | Handler bertipe, kapabilitas minimum, URL tetap | Sertakan executable di patch dan pastikan ditolak |
| Dua profil berbagi direktori | UUID dari Rust, root terpisah, blokir konfigurasi tidak tervalidasi | T03 dengan profil reguler sebagai kontrol |
| Penggantian folder saat hapus | Operasi relatif terhadap handle direktori tepercaya, tanpa mengikuti link, gagal tertutup saat ada race | T07 dengan folder umpan |
| Log berisi rahasia | Daftar field yang diizinkan dan tanpa dump mentah | T10 dengan nilai canary sintetis |
| Sesi dipakai pengguna OS lain | Hak akses lokal terbatas, panduan kunci layar | Audit izin instalasi per pengguna |

Kunci muspace tidak mengunci Chrome. Bila akses eksklusif tidak dapat dibuktikan, tunda penghapusan. Jangan gunakan percobaan menghapus berkas sebagai deteksi profil sibuk. Isolasi direktori tidak menjamin kerahasiaan dari malware atau pengguna akun OS yang sama.

Tinjau [kapabilitas Tauri](https://v2.tauri.app/security/capabilities/) sebelum mengunci build. Insiden kebocoran menghentikan distribusi target terdampak.
