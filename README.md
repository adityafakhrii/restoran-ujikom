# Restoran Ujikom

Aplikasi pemesanan dan manajemen kasir restoran berbasis web yang dibuat untuk Uji Kompetensi Keahlian (Ujikom) Rekayasa Perangkat Lunak (RPL) di SMKN 2 Sukabumi.

## Fitur Utama

- **Halaman Pelanggan**
  - Registrasi sesi pelanggan dan pemilihan meja (`/`)
  - Daftar menu makanan & minuman serta pencarian menu (`/daftarmenu`, `/search`)
  - Keranjang belanja (tambah, kurang, hapus item) dan checkout (`/keranjang`, `/checkout`)
  - Pantau status pesanan (`/pesanan-saya`)
- **Backend Multi-Role** (`admin`, `waiter`, `kasir`, `owner` melalui `/login-backend`)
  - Manajemen data menu (CRUD)
  - Manajemen data karyawan / user
  - Pengelolaan status pesanan (diterima, dibayar, dibatalkan)
  - Pengelolaan transaksi pembayaran
  - Ekspor laporan pesanan dan laporan transaksi ke PDF

## Tech Stack

- **Backend**: PHP 8.2+, Laravel 12, Laravel DomPDF
- **Frontend**: Vite, Sass, Axios, Lodash
- **Database**: MySQL / MariaDB (skema tersedia di `restoran-ujikom.sql`)

## Cara Menjalankan

1. Clone repository dan masuk ke folder project:
   ```bash
   git clone https://github.com/adityafakhrii/restoran-ujikom.git
   cd restoran-ujikom
   ```
2. Install dependency PHP dan Node.js:
   ```bash
   composer install
   npm install
   npm run build
   ```
3. Salin file `.env.example` menjadi `.env`, sesuaikan konfigurasi database, lalu import `restoran-ujikom.sql` ke database MySQL/MariaDB Anda.
4. Generate application key dan jalankan server lokal:
   ```bash
   php artisan key:generate
   php artisan serve
   ```
