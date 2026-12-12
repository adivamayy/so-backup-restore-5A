
# Analisis dan Implementasi Khansa

## 1. Verifikasi Integritas Arsip Backup

Verifikasi integritas arsip backup dilakukan menggunakan algoritma SHA-256 untuk memastikan bahwa file arsip tidak mengalami perubahan sejak checksum dibuat.

Proses verifikasi dilakukan melalui script `scripts/verify.sh`.

## 2. Mekanisme Verifikasi

Proses verifikasi integritas arsip dilakukan melalui tahapan berikut:

1. Menerima path file arsip dan file checksum sebagai parameter.
2. Memeriksa keberadaan dan hak akses baca terhadap kedua file.
3. Membaca nilai checksum yang tersimpan pada file checksum.
4. Memvalidasi format checksum agar terdiri dari 64 karakter hexadecimal.
5. Menghitung checksum aktual menggunakan `sha256sum`.
6. Membandingkan checksum aktual dengan checksum yang tersimpan.
7. Menampilkan hasil verifikasi beserta exit status.

Exit status digunakan untuk menunjukkan hasil proses verifikasi:

- `0`: Checksum cocok dan integritas arsip terverifikasi.
- `2`: Parameter salah atau file tidak ditemukan/tidak dapat dibaca.
- `4`: Checksum berbeda atau format checksum tidak valid.

## 3. Hasil Pengujian

Pengujian dilakukan secara langsung menggunakan script `scripts/verify.sh` dengan file arsip dummy.

### A. Skenario Positif

File arsip dan file checksum memiliki nilai SHA-256 yang sesuai.

Hasil:
- Checksum aktual cocok dengan checksum yang diharapkan.
- Pesan: `BERHASIL: Integritas arsip telah diverifikasi.`
- Exit status: `0`.
- Status pengujian: Berhasil.

### B. Skenario Negatif

Isi file arsip diubah setelah checksum dibuat sehingga nilai SHA-256 aktual berbeda dari checksum yang tersimpan.

Hasil:
- Checksum aktual berbeda dengan checksum yang diharapkan.
- Pesan: `ERROR: Verifikasi integritas arsip gagal!`
- Exit status: `4`.
- Status pengujian: Berhasil, karena perubahan arsip berhasil terdeteksi.

Kedua pengujian berhasil dilakukan secara langsung menggunakan `scripts/verify.sh`. Bukti hasil pengujian disimpan dalam `evidence/khansa_verify_test.txt`.

## 4. Proteksi Akses Backup

Proteksi akses backup bertujuan membatasi hak akses pengguna terhadap direktori dan file backup berdasarkan kepemilikan (*ownership*) serta permission pada sistem Linux.

Implementasi dilakukan melalui script `scripts/set_backup_permissions.sh` dengan konfigurasi pada `config/backup-permissions.conf`.

### 4.1 Konfigurasi Akses

File `config/backup-permissions.conf` menyimpan parameter yang digunakan oleh script:

- `BACKUP_USER="backupuser"`: pengguna yang menjadi pemilik direktori dan file backup.
- `BACKUP_GROUP="backup-access"`: grup yang diberikan akses terhadap backup.
- `BACKUP_DIR="/tmp/backup-access-demo"`: direktori backup yang menjadi target pengaturan permission.
- `DIR_PERMISSION="750"`: permission untuk direktori backup.
- `FILE_PERMISSION="640"`: permission untuk file backup.

Pengaturan permission menghasilkan konfigurasi berikut:

| Objek | Owner | Group | Permission |
|---|---|---|---|
| Direktori backup | backupuser | backup-access | 750 (`rwxr-x---`) |
| File backup | backupuser | backup-access | 640 (`rw-r-----`) |

Dengan konfigurasi tersebut, pemilik dapat membaca dan menulis file backup. Anggota grup hanya dapat membaca file, sedangkan pengguna lain tidak memperoleh akses.

### 4.2 Mekanisme Implementasi

Script `scripts/set_backup_permissions.sh` menjalankan beberapa tahapan:

1. Memeriksa keberadaan file konfigurasi `config/backup-permissions.conf`.
2. Membaca parameter konfigurasi menggunakan `source`.
3. Memastikan script dijalankan dengan hak akses root melalui `sudo`.
4. Memastikan direktori yang digunakan sesuai dengan lokasi pengujian `/tmp/backup-access-demo`.
5. Memastikan direktori backup tersedia.
6. Memeriksa keberadaan pengguna `backupuser` dan grup `backup-access`.
7. Mengatur kepemilikan direktori menggunakan `chown`.
8. Mengatur permission direktori menggunakan `chmod`.
9. Mengatur kepemilikan dan permission file reguler yang berada langsung di dalam direktori backup.

Pengaturan permission menggunakan `750` untuk direktori dan `640` untuk file. Direktori memberikan hak baca dan penelusuran kepada anggota grup, sedangkan file memberikan hak baca tanpa hak tulis.

Script juga membatasi lokasi pengujian agar pengaturan permission hanya diterapkan pada direktori yang telah ditentukan dalam konfigurasi.

### 4.3 Exit Status

Script menggunakan exit status untuk menunjukkan hasil proses:

- `0`: pengaturan permission berhasil diterapkan.
- `1`: file konfigurasi tidak ditemukan atau script tidak dijalankan sebagai root.
- `2`: lokasi direktori tidak sesuai atau direktori backup tidak ditemukan.
- `3`: pengguna atau grup yang dikonfigurasi tidak ditemukan.
- `4`: gagal mengatur kepemilikan atau permission direktori maupun file.

## 5. Pengujian Backup Access Restrictions

Pengujian dilakukan untuk memastikan bahwa pembatasan akses berjalan sesuai dengan kepemilikan dan keanggotaan grup pengguna.

Terdapat tiga jenis pengguna yang diuji:

- **backupuser:** operator sekaligus pemilik direktori dan file backup.
- **backupreader:** pengguna yang memiliki akses baca melalui grup `backup-access`.
- **outsider:** pengguna yang tidak memiliki izin akses terhadap backup.

### 5.1 Pengujian Membaca File

Hasil pengujian:

| Pengguna | Hasil | Exit Status |
|---|---|---:|
| backupuser | Berhasil membaca file | 0 |
| backupreader | Berhasil membaca file | 0 |
| outsider | Permission denied | 1 |

### 5.2 Pengujian Menulis File

Hasil pengujian:

| Pengguna | Hasil | Exit Status |
|---|---|---:|
| backupuser | Berhasil menambahkan isi file | 0 |
| backupreader | Permission denied saat menulis | 1 |
| outsider | Tidak dapat mengakses file | 1 |

Hasil tersebut menunjukkan bahwa operator memiliki hak baca dan tulis, anggota grup hanya memiliki hak baca, sedangkan pengguna di luar grup tidak dapat mengakses file backup.

### 5.3 Automated Testing

Pengujian otomatis dilakukan menggunakan `tests/test_permissions.sh`.

Enam skenario yang diuji meliputi:

1. `backupuser` dapat membaca file.
2. `backupreader` dapat membaca file.
3. `outsider` tidak dapat membaca file.
4. `backupuser` dapat menulis file.
5. `backupreader` tidak dapat menulis file.
6. `outsider` tidak dapat membaca file.

Hasil pengujian:

- Total pengujian: 6.
- PASS: 6.
- FAIL: 0.
- Final result: ALL TESTS PASSED.
- Exit status: 0.

### 5.4 Kesimpulan Pengujian

Pengujian menunjukkan bahwa pengaturan kepemilikan dan permission berhasil membatasi akses berdasarkan peran pengguna. Operator dapat membaca dan menulis, reader hanya dapat membaca, sedangkan outsider tidak dapat mengakses file backup.

Seluruh skenario pengujian otomatis menghasilkan status sesuai harapan.

## 6. Kesimpulan

Implementasi pada bagian Khansa mencakup dua aspek utama, yaitu verifikasi integritas arsip backup menggunakan SHA-256 dan proteksi akses backup melalui pengaturan kepemilikan serta permission Linux.

Verifikasi SHA-256 digunakan untuk mendeteksi perubahan isi arsip melalui perbandingan checksum. Sementara itu, `set_backup_permissions.sh` mengatur kepemilikan dan hak akses direktori maupun file backup berdasarkan konfigurasi yang telah ditentukan.

Hasil pengujian verifikasi menunjukkan bahwa perubahan isi arsip dapat dideteksi. Pengujian proteksi akses juga menunjukkan bahwa operator dapat membaca dan menulis, reader hanya dapat membaca, dan outsider tidak dapat mengakses file.

Dengan demikian, kedua implementasi tersebut mendukung integritas arsip serta pembatasan akses terhadap data backup.
