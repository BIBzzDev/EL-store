# Online Store

**Aplikasi E-Commerce Berbasis PHP dan MySQL untuk Pengelolaan Produk, Pelanggan, Keranjang Belanja, dan Pesanan.**

[![PHP](https://img.shields.io/badge/PHP-Native-777BB4?style=flat-square&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Status](https://img.shields.io/badge/Status-Development-orange?style=flat-square)](#status-proyek)

Online Store adalah aplikasi toko online yang dikembangkan menggunakan PHP dan MySQL. Aplikasi ini menyediakan sistem untuk menampilkan produk, mengelola keranjang belanja, memproses checkout, serta mengelola aktivitas toko melalui dashboard administrator.

Proyek ini dirancang dengan pemisahan area pelanggan dan administrator agar pengelolaan toko dapat dilakukan melalui antarmuka yang berbeda.

---

## Fitur Utama

### Customer

- Katalog produk dengan gambar dan informasi produk.
- Tampilan detail produk.
- Registrasi akun pelanggan.
- Login dan logout pelanggan.
- Keranjang belanja.
- Pengelolaan jumlah dan item keranjang.
- Proses checkout.
- Informasi dan pengelolaan pesanan.
- Informasi metode pembayaran.
- Halaman kontak.

### Administrator

- Dashboard administrator.
- Autentikasi administrator.
- Pengelolaan produk (tambah, lihat, edit, hapus).
- Pengelolaan kategori produk.
- Pengelolaan kategori utama.
- Pengelolaan slider.
- Pengelolaan data pelanggan.
- Pengelolaan pesanan.
- Pengelolaan pembayaran.
- Pengelolaan akun pengguna.
- Pengelolaan profil administrator.

## Teknologi

| Teknologi | Penggunaan |
|---|---|
| PHP | Logika aplikasi dan pemrosesan server |
| MySQL | Penyimpanan dan pengelolaan database |
| MySQLi | Komunikasi aplikasi dengan database |
| HTML5 | Struktur halaman |
| CSS3 | Tampilan dan desain antarmuka |
| JavaScript | Interaksi halaman |
| Bootstrap | Komponen dan layout antarmuka |
| jQuery | Manipulasi DOM dan interaksi |
| Owl Carousel | Komponen slider dan carousel |
| Font Awesome | Ikon antarmuka |

## Struktur Proyek

```text
Online-Store/
│
├── admin_area/                 # Dashboard administrator
│   ├── includes/               # Komponen admin
│   ├── css/                    # Style admin
│   ├── js/                     # Script admin
│   └── product_images/         # Gambar produk
│
├── customer/                   # Area pelanggan
│
├── functions/                  # Fungsi utama aplikasi
│
├── includes/                   # Konfigurasi dan komponen bersama
│
├── mysql/                      # File database
│
├── website/
│   └── all/                    # Aset website
│
├── cart.php                    # Keranjang belanja
├── checkout.php                # Proses checkout
├── contactus.php               # Halaman kontak
├── customer_registration.php   # Registrasi pelanggan
├── details.php                 # Detail produk
├── index.php                   # Halaman utama
├── order.php                   # Informasi pesanan
├── payment_options.php         # Pilihan pembayaran
├── result.php                  # Hasil pencarian
├── saloon.php                  # Halaman produk
├── trimer.php                  # Halaman toko
├── logout.php                  # Logout pelanggan
├── js.js                       # JavaScript utama
├── style.css                   # Style utama
└── README.md
```

## Alur Aplikasi

```mermaid
flowchart TD
    A["Pengunjung"] --> B["Halaman Utama"]
    B --> C["Katalog Produk"]
    C --> D["Detail Produk"]
    D --> E["Keranjang Belanja"]
    E --> F["Checkout"]
    F --> G["Autentikasi Pelanggan"]
    G --> H["Proses Pesanan"]
    H --> I["Informasi Pembayaran"]

    J["Administrator"] --> K["Login Admin"]
    K --> L["Dashboard"]
    L --> M["Kelola Produk"]
    L --> N["Kelola Kategori"]
    L --> O["Kelola Pelanggan"]
    L --> P["Kelola Pesanan"]
    L --> Q["Kelola Pembayaran"]
```

## Persyaratan

Sebelum menjalankan aplikasi, pastikan perangkat sudah memiliki:

- PHP.
- MySQL atau MariaDB.
- Apache Web Server.
- Browser modern.
- XAMPP atau lingkungan server lokal sejenis.

Disarankan menggunakan XAMPP untuk mempermudah konfigurasi PHP dan MySQL.

## Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/BIBzzDev/Online-Store.git
```

Masuk ke direktori proyek:

```bash
cd Online-Store
```

### 2. Pindahkan ke Web Server

Jika menggunakan XAMPP, letakkan folder proyek di:

```text
C:/xampp/htdocs/Online-Store
```

### 3. Jalankan Apache dan MySQL

Buka XAMPP Control Panel, kemudian aktifkan:

- Apache
- MySQL

### 4. Konfigurasi Database

Buka phpMyAdmin melalui:

```text
http://localhost/phpmyadmin
```

Buat database baru sesuai dengan konfigurasi aplikasi.

Selanjutnya:

1. Buka folder `mysql/`.
2. Cari file database berekstensi `.sql`.
3. Pilih database yang sudah dibuat.
4. Import file SQL tersebut melalui menu Import di phpMyAdmin.

### 5. Konfigurasi Koneksi

Buka file konfigurasi database:

```text
includes/db.php
```

Sesuaikan informasi koneksi MySQL dengan lingkungan lokal.

Contoh konfigurasi:

```php
<?php

$con = mysqli_connect(
    "localhost",
    "root",
    "",
    "nama_database"
);

if (!$con) {
    die("Koneksi database gagal: " . mysqli_connect_error());
}

?>
```

Sesuaikan nama database dengan database yang sudah dibuat. Gunakan konfigurasi yang sesuai dengan struktur asli aplikasi.

### 6. Jalankan Aplikasi

Buka browser dan akses:

```text
http://localhost/Online-Store
```

Untuk mengakses area administrator:

```text
http://localhost/Online-Store/admin_area/
```

Gunakan akun yang tersedia di database untuk melakukan autentikasi.

## Struktur Database

Database digunakan untuk menyimpan dan mengelola informasi yang dibutuhkan aplikasi.

Beberapa entitas yang digunakan berdasarkan implementasi aplikasi meliputi:

| Entitas | Fungsi |
|---|---|
| Products | Menyimpan informasi produk |
| Customers | Menyimpan data pelanggan |
| Admins | Menyimpan akun administrator |
| Cart | Menyimpan item keranjang belanja |
| Customer Order | Menyimpan informasi pesanan |
| Payments | Menyimpan informasi pembayaran |
| Product Category | Mengelompokkan produk |
| Categories | Mengelola kategori toko |

Nama entitas di atas mengikuti tabel yang terlihat pada implementasi aplikasi. Untuk struktur kolom dan relasi lengkap, lihat file database pada folder `mysql/`.

## Penggunaan

**Sebagai pelanggan:**

1. Buka halaman utama toko.
2. Jelajahi katalog produk.
3. Pilih produk yang ingin dibeli.
4. Masukkan produk ke keranjang.
5. Lanjutkan ke halaman checkout.
6. Lakukan autentikasi jika diperlukan.
7. Ikuti proses pesanan dan pembayaran yang tersedia.

**Sebagai administrator:**

1. Buka halaman administrator.
2. Login menggunakan akun admin.
3. Masuk ke dashboard.
4. Kelola produk dan kategori.
5. Pantau informasi pelanggan.
6. Kelola pesanan dan pembayaran.

## Status Proyek

**Dalam Pengembangan**

Online Store merupakan proyek pengembangan aplikasi e-commerce berbasis PHP dan MySQL.

Fokus utama proyek ini adalah membangun sistem toko online dengan pengelolaan produk, pelanggan, pesanan, dan administrasi dalam satu aplikasi.

## Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:

- [ ] Peningkatan keamanan autentikasi.
- [ ] Optimalisasi query database.
- [ ] Peningkatan desain responsif.
- [ ] Pengelolaan stok produk.
- [ ] Peningkatan sistem pencarian dan filter.
- [ ] Integrasi payment gateway.
- [ ] Notifikasi status pesanan.
- [ ] Riwayat transaksi pelanggan.
- [ ] Pengujian keamanan dan performa.

## Kontribusi

Kontribusi berupa saran, laporan bug, dan pengembangan fitur sangat terbuka.

1. Fork repository.
2. Buat branch baru.
3. Lakukan perubahan.
4. Uji fitur yang dikembangkan.
5. Kirim Pull Request.

## Lisensi

Silakan periksa file lisensi repository sebelum menggunakan, memodifikasi, atau mendistribusikan proyek ini.

---

<div align="center">

**ONLINE STORE**

*Building a simple and functional e-commerce experience.*

Developed by **[BIBzzDev](https://github.com/BIBzzDev)**

</div>
