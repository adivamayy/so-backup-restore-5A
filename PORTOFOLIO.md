# PORTOFOLIO: Otomasi Backup & Pemulihan Data Linux (Proyek 5A)

**Kelompok 6 | Kelas SI-PBI | MK Sistem Operasi & Praktikum Sistem Operasi**
**Repository utama:** https://github.com/adivamayy/so-backup-restore-5A
**Commit acuan akhir (`main`):** `7707c49`

> Berkas ini diisi oleh seluruh anggota. Bagian bertanda `<isi ...>` harus diganti dengan data asli masing-masing sebelum CP-4. Tautan fork dan hash commit harus bisa dibuka di GitHub.

## Ringkasan Proyek

Sistem shell script yang memvalidasi direktori sumber, membuat arsip `.tar.gz` bertimestamp lengkap dengan checksum SHA-256, memverifikasi integritasnya, dan memulihkannya ke direktori uji. Proses backup dikunci dengan `flock`, akses backup dibatasi lewat user dan group, dan laporan backup diuji dengan container Alpine 3.22 melalui bind mount read-only. Exit status berbeda untuk tiap jenis kegagalan (0, 1, 2, 3, 4, 5, 6), terdokumentasi di `README.md`.

## Peta Kontribusi

| Anggota | NIM | Komponen | Commit | Fork pribadi |
|---|---|---|---|---|
| Adiva Mayyadah P.P. | 2510512111 | Validasi sumber dan parameter | `8588f84`, `432b9e0` | `https://github.com/adivamayy/so-backup-restore-5A-adiva` |
| Ahmad Nafis Ridho | 2510512048 | Arsip `.tar.gz`, CPU/memori | `29635a4`, `d88656a`, `9a7a6b3`, `77eaf3d` | `https://github.com/Princefrozz/so-backup-restore-5A` |
| Khansa Khayyira K. | 2510512059 | Verifikasi SHA-256, pembatasan akses | `f0973fd`, `4ae81ff` |  `https://github.com/khansakhayyira/so-backup-restore-5A` |
| Muhammad Naufal Ghani | 2510512072 | Restore | `f834282` | `https://github.com/15naufalghani-max/so-backup-restore-5A.git` |
| Rania Lionar | 2510512085 | Lock, log, laporan, Docker | `cb0ed48`, `126428a`, `90a40ce` | `https://github.com/lioorania/so-backup-restore-5A` |

## Skenario Uji Positif dan Negatif per Anggota

| Anggota | Skenario (+) | Skenario (−) | Bukti |
|---|---|---|---|
| Adiva | Sumber valid diterima, exit 0 | Sumber tidak ada, kosong, tanpa parameter, atau tidak terbaca oleh akun lain, exit 2 | `evidence/mhs1_*.txt` |
| Nafis | Arsip terbentuk, `tar -tzf` sesuai, `sha256sum -c` OK, exit 0 | Tujuan tidak bisa ditulis atau tidak ada, exit 3; sumber tidak ada, exit 2 | `evidence/archive_uji.txt`, `evidence/uji_beban_nafis.txt` |
| Khansa | Checksum cocok, exit 0 | Isi arsip diubah, FAILED, exit 4 | `evidence/khansa_verify_test.txt`, `evidence/permission_test.txt` |
| Naufal | Restore identik dengan sumber (`diff -r`), exit 0 | Arsip rusak atau berpath berbahaya ditolak, exit 5 | `evidence/restore_uji.txt` |
| Rania | Container membaca laporan lewat mount `:ro`, exit 0; backup berhasil dan laporan valid, exit 0 | Backup kedua saat lock aktif ditolak, exit 6; tulis lewat mount `:ro` ditolak, exit 1; direktori tujuan sama dengan atau berada di dalam sumber ditolak, exit 3 | `evidence/uji_lock.txt`, `evidence/docker_readonly_rania.txt`, `evidence/uji_backup_rania.txt` |

Uji tingkat kelompok: dua proses backup dijalankan bersamaan, proses kedua ditolak oleh lock (exit 6).

---

## Bagian Adiva Mayyadah Putri Prasetyo (2510512111)

**Peran:** validasi sumber dan parameter, analisis sistem berkas dan proteksi akses.

**Yang saya kerjakan**
- `scripts/validate_input.sh`: lima pemeriksaan berurutan (parameter, keberadaan, tipe direktori, izin baca dan telusur, tidak kosong), pesan galat ke `stderr`, pencatatan ke log, exit 2 untuk semua kegagalan sumber.
- `tests/test_validasi.sh`: satu skenario positif dan tiga negatif dengan data dummy di direktori sementara.
- Eksperimen permission direktori 700, 704, dan 701 dengan dua akun (`adivamay` dan `penguji`), tercatat di `evidence/mhs1_akun_berbeda.txt` dan `evidence/mhs1_perm_direktori.txt`.
- `docs/analisis-adiva.md`, `tests/jalankan_semua_uji.sh`, serta finalisasi `README.md` dan `PORTOFOLIO.md`.

**Kendala dan perbaikan:** Saat memindahkan file dari Windows ke WSL, muncul file Zone.Identifier dan .save yang ikut terdeteksi Git. Saya tambahkan *:Zone.Identifier dan data/ ke .gitignore agar tidak ter-commit, lalu memeriksa git status dan git diff --stat sebelum commit.

**Tautan:** repo pribadi `https://github.com/adivamayy/so-backup-restore-5A-adiva` | branch feat/validasi dan fix/test-validasi| commit `8588f84`, `432b9e0`

---

## Bagian Ahmad Nafis Ridho (2510512048)

**Peran:** pembuatan arsip `.tar.gz` bertimestamp beserta checksum SHA-256, serta pengamatan proses, CPU, dan memori pada dua ukuran beban.

**Yang saya kerjakan**
- `scripts/archive.sh`: validasi parameter, direktori sumber (`-d`, `-r`, `-x`, tolak `/`), direktori tujuan (`-d`, `-w`, `-x`, tolak tujuan sama dengan atau di dalam sumber), pembuatan arsip `.tar.gz` berpath relatif (`-C`) lewat berkas sementara `.partial` lalu `mv -n` atomik, penolakan penimpaan arsip dengan nama sama, pembuatan `.sha256` dari dalam direktori tujuan (lewat `.sha256.partial`), `trap cleanup EXIT`, pencatatan log ke `stderr`/file log, dan `stdout` khusus path arsip (exit `0`, `1`, `2`, `3`).
- `tests/uji_archive.sh` dan `evidence/archive_uji.txt`: pengujian otomatis 6 skenario positif dan negatif (`TC-A1`–`TC-A6`: arsip valid dengan `tar -tzf` dan `sha256sum -c`, tujuan *read-only* `chmod a-w`, tujuan tidak ada, sumber tidak ada, tujuan di dalam sumber, serta parameter kurang) di direktori sementara `mktemp -d` dengan hasil `11 lulus, 0 gagal, 0 dilewati`.
- `evidence/uji_beban_nafis.txt`: pengamatan penggunaan CPU dan memori pada beban `10 MB` dan `300 MB` acak (`/dev/urandom`) masing-masing 3× run memakai `/usr/bin/time -v` (dengan Docker Desktop ditutup) serta pengamatan pohon proses `tar` → `gzip` melalui `ps -ef --forest`.
- `docs/analisis-nafis.md`: analisis proses & pipa IPC (`tar` → `gzip`), sistem berkas/I/O, perbandingan CPU & memori dua beban, proteksi, keterbatasan, dan matriks kasus uji.

**Kendala dan perbaikan (refleksi):** Di awal pengerjaan, `scripts/archive.sh` belum memakai shebang, izin eksekusi Git masih `100644`, sempat terkena perbedaan akhiran baris CRLF/LF antara Windows dan WSL, serta saat percobaan pembuatan data acak `dd` sempat terbuat berkas `urandom` di root repo. Perbaikannya: menambahkan `#!/usr/bin/env bash`, menormalkan akhiran baris LF (`.gitattributes`), mengaktifkan mode `100755` (`git update-index --chmod=+x`), menghapus berkas sementara, dan membiasakan `git add <nama_file>` serta cek `git status` dan `git diff --staged` sebelum commit. Dari pengerjaan ini saya memahami mekanisme pipa proses, penulisan atomik, pengukuran beban `/usr/bin/time -v`, dan alur branch/PR Git yang rapi; hal yang masih perlu saya pelajari lebih lanjut adalah pengecekan sisa ruang disk (`df`), sinkronisasi ke penyimpanan fisik (`fsync`), dan pengukuran I/O langsung pada *filesystem* disk di luar `tmpfs`.

**Tautan:** repo pribadi `https://github.com/Princefrozz/so-backup-restore-5A` | branch `fitur/arsip` dan `fitur/arsip-cp3` | commit `29635a4`, `d88656a`, `9a7a6b3`, `77eaf3d`

## Bagian Khansa Khayyira K. (2510512059)

**Yang saya kerjakan**
- `scripts/verify.sh`: mengembangkan script untuk memverifikasi integritas arsip backup menggunakan checksum SHA-256 dengan membandingkan checksum arsip dan file checksum.
- `tests/test_verify.sh`: membuat pengujian untuk memastikan proses verifikasi berhasil ketika checksum sesuai dan mendeteksi kegagalan ketika isi arsip mengalami perubahan.
- `config/backup-permissions.conf`: membuat file konfigurasi untuk menentukan pengaturan kepemilikan dan hak akses backup.
- `scripts/set_backup_permissions.sh`: mengembangkan script untuk menerapkan pengaturan user, group, dan permission berdasarkan konfigurasi.
- `tests/test_permissions.sh`: membuat pengujian untuk memastikan pengaturan hak akses backup diterapkan sesuai konfigurasi.

**Refleksi:**
Selama pengerjaan proyek ini, salah satu tantangan yang saya hadapi adalah memastikan proses verifikasi checksum dapat membedakan arsip yang masih utuh dengan arsip yang telah mengalami perubahan. Untuk memastikan hal tersebut, saya membuat skenario pengujian positif dan negatif, yaitu memverifikasi arsip dengan checksum yang sesuai serta mengubah isi arsip untuk memastikan sistem dapat mendeteksi ketidaksesuaian checksum. Tantangan lainnya adalah memastikan pengaturan hak akses backup dapat diterapkan sesuai dengan konfigurasi yang telah ditentukan. Saya mengatasinya dengan memisahkan pengaturan dalam file konfigurasi dan menerapkannya melalui script `set_backup_permissions.sh`, kemudian melakukan pengujian untuk memeriksa hasil penerapan permission. Dari proses tersebut, saya belajar bahwa implementasi fitur perlu disertai pengujian pada berbagai kondisi agar kesalahan dapat diketahui dan diperbaiki sebelum fitur digunakan dalam sistem secara keseluruhan.

**Tautan:** repo pribadi `https://github.com/khansakhayyira/so-backup-restore-5A` | Commit: `f0973fd`, `4ae81ff`, `3f17274`

## Bagian Muhammad Naufal Ghani (2510512072)

**Yang dikerjakan:** 
* `scripts/restore.sh`: gerbang validasi parameter/izin, verifikasi integritas melalui `verify.sh`, inspeksi struktur arsip `tar -tzf` anti-*path traversal*, ekstraksi ke direktori sementara dengan `--no-same-owner`, pembersihan otomatis via `trap`, serta publikasi atomik melalui `mv`
* `tests/test_restore.sh`: membangkitkan data uji deterministik dengan arsip valid, arsip terpotong dengan checksum lama/baru, arsip tanpa checksum, serta arsip dengan *path traversal* dan *absolute path*
*  `tests/make_fixtures_restore.sh`: pengujian otomatis skenario TC-R1 hingga TC-R8 dan menyimpan buktinya pada `evidence/restore_uji.txt`
*   `docs/analisis-naufal.md`: dokumentasi analisis konsep sistem operasi

**Refleksi:** 
* **Hal yang Sudah Dikuasai:** Pemahaman praktis mengenai operasi atomik `rename(2)` pada satu *filesystem*, pemisahan aliran `stdout` dan `stderr` dalam rekayasa shell script, pengelolaan *exit status*, serta perancangan skenario uji negatif yang deterministik.
* **Hal yang Masih Perlu Dipelajari:** Pengukuran profil beban memori/I/O tingkat kernel secara mendalam dan penerapan mekanisme pembatasan kuota ukuran ekstraksi (*anti zip-bomb*) sebelum proses dekompresi dijalankan.

**Fork:** `https://github.com/15naufalghani-max/so-backup-restore-5A.git` | Commit: `77523f1` `7e110b6` 

## Bagian Rania Lionar (2510512085)

**Yang dikerjakan:** `scripts/backup.sh`, `scripts/report.sh`, `tests/test_backup.sh`, uji `flock`, logging, validasi direktori tujuan, integrasi checksum dan laporan, serta pengujian Docker read-only.

**Refleksi:** Selama pengerjaan proyek ini, saya bertanggung jawab dalam mengintegrasikan proses backup melalui `scripts/backup.sh` dan pembuatan laporan melalui `scripts/report.sh`. Saya mengimplementasikan mekanisme penguncian menggunakan `flock` untuk mencegah beberapa proses backup berjalan secara bersamaan, menambahkan logging untuk mencatat aktivitas dan kesalahan, serta mengintegrasikan proses validasi sumber, pembuatan arsip, verifikasi checksum, dan pembuatan laporan backup. Saya juga menambahkan validasi agar direktori tujuan tidak sama dengan atau berada di dalam direktori sumber.
Selain implementasi, saya membuat automated test untuk menguji keberhasilan backup, input yang tidak valid, dan proses backup bersamaan. Saya juga melakukan pengujian Docker menggunakan bind mount read-only untuk memastikan laporan dapat dibaca tetapi tidak dapat dimodifikasi melalui container. Melalui proyek ini, saya mempelajari penggunaan file locking, pengelolaan proses, logging, exit code, integrasi antar-script Bash, serta pentingnya pengujian untuk memastikan keamanan dan keandalan sistem backup. Saya juga belajar mendokumentasikan hasil pengujian agar setiap implementasi dapat dipertanggungjawabkan.

**Fork:** `https://github.com/lioorania/so-backup-restore-5A` | **Commit**: `cb0ed48`, `126428a`, `90a40ce`

---

## Pernyataan

Proyek dikerjakan secara berkelompok dengan kontribusi nyata masing-masing anggota. Seluruh pengujian dijalankan di VM Linux dengan data dummy tanpa rekayasa keluaran, dan sumber atau referensi pihak lain dicantumkan di setiap berkas analisis.
