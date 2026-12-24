# Portal Akademik SMPN 7 Purwakarta (`portalspenju`) — Showcase

Dokumentasi dan pratinjau antarmuka untuk proyek pengembangan web **Sistem Akademik & Penilaian Terpadu SMPN 7 Purwakarta**.


## Fitur Utama
* **Autentikasi Multi-Peran & Keamanan:** Login terpadu untuk Administrator, Guru, dan Siswa dengan enkripsi kata sandi (`bcrypt`), proteksi sesi `CSRF`, serta sistem persetujuan akun oleh Admin.
* **Dashboard Administrator:** Ringkasan statistik siswa aktif, guru & tenaga kependidikan, rombongan belajar, mata pelajaran & KKM, rata-rata nilai sekolah, serta manajemen arsip data.
* **Portal Guru & Wali Kelas:** Pemilihan mata pelajaran dan rombel kelas secara terintegrasi, termasuk akses penuh untuk Wali Kelas.
* **Jurnal Harian Mengajar Guru:** Pencatatan agenda pembelajaran per pertemuan (hari/tanggal, materi pokok, kegiatan kelas, dan rekap absensi) lengkap dengan ekspor **CSV**.
* **Input Nilai & Presensi:** Lembar penilaian siswa berbasis KKM/KKTP dengan penyimpanan terakumulasi ke rekap rapor dan dukungan ekspor **CSV**.

## Teknologi yang Digunakan
* **Backend:** PHP
* **Database:** MySQL
* **Web Server / Infrastruktur:** Apache (XAMPP untuk pengembangan lokal), Hosting Rumahweb & Cloudflare
* **Frontend:** HTML, CSS, JavaScript

## Peran & Kontribusi
* **Team Leader (Ketua Tim Pengembang):** Mengoordinasikan pengembangan, migrasi basis data, *deployment*, dan sosialisasi sistem ke pihak sekolah.
* **Backend Developer:** Merancang dan mengembangkan modul **Jurnal Harian Mengajar Guru**, integrasi database, serta perbaikan alur autentikasi dan hak akses.

## Pratinjau Antarmuka

### 1. Halaman Login
<img width="959" height="440" alt="screenshots01-login" src="https://github.com/user-attachments/assets/4679b39a-d5a2-43bb-9a42-1a1fc4ba86be" />

### 2. Dashboard Administrator
<img width="959" height="439" alt="Cuplikan layar 2026-12-23 164537" src="https://github.com/user-attachments/assets/70d3caef-6bb3-47c6-a2ff-dd3c302ddb6e" />

### 3. Pilih Mata Pelajaran & Kelas Belajar (Guru)
<img width="943" height="428" alt="Cuplikan layar 2026-12-23 164613" src="https://github.com/user-attachments/assets/5e96a1e1-23c7-47f6-93f5-148ace118f5b" />

### 4. Jurnal Harian Mengajar Guru
<img width="959" height="437" alt="Cuplikan layar 2026-12-23 163013" src="https://github.com/user-attachments/assets/9f1ec9c3-475f-43e8-ad3a-a7aaef9fd833" />

### 5. Input Nilai Siswa
<img width="959" height="447" alt="Cuplikan layar 2026-12-23 164652" src="https://github.com/user-attachments/assets/fc1a2fff-1483-4733-ba5e-947df69c441a" />
