# Website Edukasi 3R & Peta Lokasi Pembakaran Sampah Desa Cintalaksana

Website Edukasi Pengelolaan Sampah berbasis 3R (Reduce, Reuse, Recycle) dan Sistem Informasi Peta Interaktif Tempat Pembakaran Sampah untuk Desa Cintalaksana, Kecamatan Tegalwaru, Kabupaten Karawang.

---

## 📌 Deskripsi Project

Project ini dibangun untuk mendukung program edukasi kebersihan lingkungan dan pemetaan titik tempat pembakaran sampah masyarakat di Desa Cintalaksana. Sistem dilengkapi dengan **Dashboard Admin** berbasis PHP Native & PDO MySQL untuk mengelola data lokasi pembakaran secara terpusat, yang secara otomatis terintegrasi ke **Peta Interaktif Publik (Google Maps)** melalui **REST API JSON**.

---

## ✨ Fitur Utama

### 📱 1. Public Frontend & Edukasi 3R
- **Halaman Beranda (`index.html`)**: Media informasi dan edukasi prinsip 3R.
- **Modul Edukasi (`reduce.html`, `reuse.html`, `recycle.html`, `edukasi.html`)**: Panduan pemilahan sampah organik & anorganik.
- **Game Edukasi (`game.html`)**: Interactive Quiz / Game pemilahan sampah untuk warga.
- **Klasifikasi Sampah (`klasifikasi.html`)**: Klasifikasi jenis-jenis sampah.
- **Peta Interaktif Pembakaran Sampah (`map.html`)**: Display Google Maps fullscreen yang menampilkan titik lokasi pembakaran sampah beserta foto dan popup detail.

### 🔒 2. Backend & Dashboard Admin
- **Sistem Autentikasi Admin (`admin/login.php` & `admin/logout.php`)**: Keamanan login session dengan hash password (`password_verify`).
- **Dashboard Utama (`admin/dashboard.php`)**: Ringkasan statistik total lokasi, lokasi ditambah hari ini, serta akses menu cepat.
- **Modul CRUD Lokasi (`admin/lokasi/`)**:
  - **Read**: Daftar lokasi dengan pencarian realtime, pagination, dan thumbnail foto.
  - **Create**: Form tambah titik lokasi baru lengkap dengan koordinat Latitude/Longitude dan instant image preview.
  - **Update**: Edit data lokasi dan penggantian foto dengan pembersihan otomatis foto lama.
  - **Delete**: Hapus data lokasi via modal konfirmasi Bootstrap beserta penghapusan berkas fisik foto.
- **Validasi Keamanan & Hardening**: Prepared Statement (bebas SQL Injection), sanitasi input, validasi ekstensi & MIME type gambar, serta batasan ukuran file.

### 🌐 3. REST API Endpoint
- **Public API (`api/lokasi.php`)**: Menyediakan data lokasi tempat pembakaran sampah dalam format JSON standar yang dapat dikonsumsi oleh aplikasi frontend atau peta publik.

---

## 🛠️ Teknologi yang Digunakan

| Komponen | Teknologi / Library |
|---|---|
| **Programming Language** | PHP 8.x (Native) |
| **Database Engine** | MySQL / MariaDB (PDO Extension, Engine InnoDB) |
| **Frontend Framework (Admin)** | Bootstrap 5.3, Bootstrap Icons |
| **Frontend Framework (Publik)** | HTML5, Vanilla JavaScript, Tailwind CSS |
| **Map Engine** | Google Maps JavaScript API |
| **Icons & Fonts** | Lucide Icons, Google Fonts (Inter & Poppins) |
| **Local Server Environment** | Laragon / XAMPP (Apache / Nginx) |

---

## 📋 Persyaratan Sistem

- PHP versi 8.0 atau yang lebih baru.
- MySQL / MariaDB versi 5.7+ / 8.0+.
- Ekstensi PHP aktif: `pdo_mysql`, `gd`, `fileinfo`.
- Web Server: Apache / Nginx (Rekomendasi: Laragon di Windows).
- Browser Modern: Google Chrome, Mozilla Firefox, Microsoft Edge, atau Safari.

---

## 🚀 Cara Instalasi & Menjalankan Project

### 1. Kloning / Ekstrak Project
Letakkan folder project `web3r` ke dalam direktori web server Anda:
- **Laragon**: `C:\laragon\www\web3r`
- **XAMPP**: `C:\xampp\htdocs\web3r`

### 2. Import Database MySQL
1. Buka **phpMyAdmin** (`http://localhost/phpmyadmin`) atau database manager (HeidiSQL/DBeaver).
2. Buat database baru dengan nama `web3r`.
3. Import file database yang berada di lokasi:
   ```text
   database/web3r.sql
   ```

### 3. Konfigurasi Database
Buka file `config/database.php` dan sesuaikan kredensial database jika diperlukan:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'web3r');
define('DB_CHARSET', 'utf8mb4');
```

### 4. Jalankan Web Server
Aktifkan Apache & MySQL pada Laragon atau XAMPP.

### 5. Akses Aplikasi
- **Website Publik**: `http://localhost/web3r/index.html`
- **Peta Pembakaran Sampah**: `http://localhost/web3r/map.html`
- **REST API Endpoint**: `http://localhost/web3r/api/lokasi.php`
- **Panel Dashboard Admin**: `http://localhost/web3r/admin/login.php`

---

## 🔑 Akun Login Admin Default

| Parameter | Kredensial |
|---|---|
| **URL Login** | `http://localhost/web3r/admin/login.php` |
| **Username** | `admin` |
| **Password** | `admin123` |

---

## 📁 Struktur Folder Project

```text
web3r/
├── admin/                     # Directory Panel Administrator
│   ├── includes/              # Component Reusable Admin Layout
│   │   ├── footer.php         # Footer Admin
│   │   ├── header.php         # Header & Top Navbar Admin
│   │   └── sidebar.php        # Sidebar Menu Navigasi Admin
│   ├── lokasi/                # Modul CRUD Data Lokasi
│   │   ├── create.php         # Form Tambah Lokasi Baru
│   │   ├── delete.php         # Handler Hapus Lokasi
│   │   ├── edit.php           # Form Edit Data Lokasi
│   │   └── index.php          # Tabel Daftar Lokasi (Search & Pagination)
│   ├── dashboard.php          # Dashboard Utama Admin (Statistik)
│   ├── login.php              # Halaman Form Login Admin
│   └── logout.php             # Script Logout Session Admin
├── api/                       # Directory REST API Endpoint
│   └── lokasi.php             # JSON API Endpoint Data Lokasi
├── assets/                    # Directory Asset Gambar Statis
│   └── location-placeholder.jpg # Placeholder Gambar Default
├── config/                    # Directory File Konfigurasi
│   ├── auth.php               # Helper Session & Proteksi Login
│   └── database.php           # Singleton Connection PDO Database
├── database/                  # Directory Script Database
│   └── web3r.sql              # Schema Database & Seed Data Initial
├── uploads/                   # Directory Storage File Media Upload
│   └── lokasi/                # Simpan File Foto Lokasi Pembakaran
├── edukasi.html               # Halaman Edukasi Kolaborasi 3R
├── game.html                  # Halaman Game Edukasi 3R
├── index.html                 # Halaman Utama (Beranda)
├── klasifikasi.html           # Halaman Klasifikasi Jenis Sampah
├── map.html                   # Halaman Peta Interaktif Pembakaran Sampah
├── recycle.html               # Halaman Edukasi Recycle
├── reduce.html                # Halaman Edukasi Reduce
├── reuse.html                 # Halaman Edukasi Reuse
└── README.md                  # Dokumentasi Resmi Project
```

---

## 🔄 Alur Sistem & Integrasi Modul

```text
┌────────────────────────────────────────────────────────┐
│                   ADMINISTRATOR                        │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
              ┌───────────────────────────┐
              │    admin/login.php        │
              └─────────────┬─────────────┘
                            │
                            ▼
              ┌───────────────────────────┐
              │   admin/dashboard.php     │
              └─────────────┬─────────────┘
                            │
                            ▼
              ┌───────────────────────────┐
              │    admin/lokasi/*         │
              │ (Create, Read, Edit, Del) │
              └─────────────┬─────────────┘
                            │
                            ▼
              ┌───────────────────────────┐
              │   MySQL Database (web3r)  │
              └─────────────┬─────────────┘
                            │
                            ▼
              ┌───────────────────────────┐
              │     api/lokasi.php        │
              │      (JSON Endpoint)      │
              └─────────────┬─────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│                PETA PUBLIK (map.html)                  │
│       Fetch API -> Render Marker Google Maps           │
└────────────────────────────────────────────────────────┘
```

---

## 🧪 Panduan Testing / Pengujian

1. **Pengujian Autentikasi**:
   - Buka `http://localhost/web3r/admin/dashboard.php` langsung -> Otomatis ter-redirect ke `login.php`.
   - Masukkan username/password salah -> Alert kegagalan muncul.
   - Masukkan `admin` / `admin123` -> Masuk ke dashboard.

2. **Pengujian CRUD Lokasi**:
   - Masuk ke menu **Lokasi Bakaran**.
   - Klik **Tambah Lokasi**, isi nama, alamat, latitude, longitude, dan unggah foto.
   - Periksa daftar lokasi -> Data baru tampil di baris paling atas.
   - Klik ikon **Edit** -> Ubah nama/foto lokasi -> Simpan -> Periksa perubahan.
   - Klik ikon **Hapus** -> Konfirmasi hapus -> Data dan berkas foto fisik terhapus.

3. **Pengujian API & Peta Publik**:
   - Buka `http://localhost/web3r/api/lokasi.php` -> Memastikan output format JSON valid.
   - Buka `http://localhost/web3r/map.html` -> Memastikan titik marker tampil sesuai koordinat database secara otomatis.

---

## 🚢 Panduan Deployment di Laragon

1. Salin folder `web3r` ke `C:\laragon\www\`.
2. Pastikan Apache & MySQL berjalan di control panel Laragon.
3. Buka browser dan akses domain lokal Laragon: `http://web3r.test` atau `http://localhost/web3r`.

---

## 📄 Lisensi & Hak Cipta

Project ini dikembangkan untuk Program Edukasi Pengelolaan Sampah 3R Desa Cintalaksana, Kab. Karawang.

**Author**: Tim KKN Universitas Buana Perjuangan Karawang & Tim Pengembang Website Edukasi Desa Cintalaksana.
