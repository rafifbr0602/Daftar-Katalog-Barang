<p align="center">
  <img width="200" height="208" alt="logo pc gear" src="https://github.com/user-attachments/assets/7c9d405d-51a3-4c40-b4c5-f7527118e346" />
</p>


<h1 align="center">PC Gear</h1>
 
<p align="center"><b>Sistem Informasi Katalog dan Penjualan Perangkat Elektronik Berbasis Website</b></p>
 
<p>
Aplikasi berbasis web untuk memudahkan pembeli mencari dan memesan perangkat elektronik serta aksesoris komputer, dan membantu admin mengelola produk dan pesanan.
</p>

## Tentang PC Gear
 
PC Gear merupakan aplikasi web toko online yang dikembangkan untuk mendukung penjualan laptop, PC, komponen, dan aksesoris komputer seperti keyboard, mouse, dan monitor. Pembeli dapat mencari produk lewat katalog, memasukkannya ke keranjang, memilih metode pembayaran COD atau QRIS, dan memantau status pesanan. Admin dapat mengelola data produk, memproses pesanan, dan memantau ringkasan penjualan.
 
## Fitur Aplikasi
 
### Pembeli
 
- Registrasi dan login akun
- Melihat katalog produk dengan pencarian, filter kategori, merek, rentang harga, dan pengurutan
- Melihat detail produk (gambar, harga, stok, deskripsi)
- Mengelola keranjang belanja
- Checkout dengan pembayaran COD atau QRIS
- Memantau status pesanan dan estimasi tiba
- Membatalkan pesanan yang belum dikirim
- Melihat dashboard dan riwayat pesanan
- Melihat halaman kontak dan informasi toko
 
### Admin
 
- Melihat ringkasan data (total produk, pembeli, pesanan, dan pendapatan)
- Memantau stok menipis dan produk terlaris
- Mengelola produk (tambah, ubah, hapus, dan unggah gambar)
- Mengelola pesanan masuk dan memperbarui status pesanan
- Mengisi estimasi tiba pesanan
- Membatalkan pesanan (stok otomatis dikembalikan)
- Mengekspor data produk ke CSV dan PDF
 
## Alur Pesanan
 
| Metode | Alur Status |
|---|---|
| COD | Dikemas → Dikirim → Selesai |
| QRIS | Menunggu pembayaran → Dikemas → Dikirim → Selesai |
 
Pesanan dapat berstatus **Dibatalkan** selama belum selesai. Untuk QRIS, admin mengubah status ke *Dikemas* setelah pembayaran diterima.
 
## Teknologi yang Digunakan
 
| Teknologi | Kegunaan |
|---|---|
| PHP (PDO) | Logika aplikasi dan akses database |
| MySQL | Penyimpanan data |
| HTML | Struktur halaman |
| CSS | Tampilan aplikasi |
| QRIS | Pembayaran non-tunai |
| XAMPP | Server lokal (Apache dan MySQL) |


## Desain UI/UX dan Wireframe
 
Desain antarmuka PC Gear mencakup dua bagian utama:
 
- **UI Design:** rancangan visual tampilan aplikasi.
- **Wireframe:** rancangan struktur dan tata letak halaman aplikasi.
 
Seluruh rancangan dapat dilihat melalui Figma berikut:
 
[Figma — PC Gear UI/UX](https://www.figma.com/design/rBuO7wqLZmB6pMk83Hklos/Untitled?node-id=0-1&t=mh9xiUm2FFwhC9qT-1)
 
## Struktur Repository
 
```
pc-gear/
├── uploads/
├── admin_pesanan.php
├── admin_produk.php
├── cart.php
├── config.php
├── dashboard.php
├── ekspor_produk.php
├── index.php
├── kontak.php
├── layout.php
├── login.php
├── logo pc gear.png
├── logout.php
├── pesanan.php
├── produk.php
├── register.php
└── style.css
```

## Dokumentasi Proyek

| Dokumentasi | Keterangan/Link |
|---|---|
| Dokumen SRS |  |
| Diagram Sistem |  |
| UI Design |  |
| Wireframe |  |
| Dokumentasi Google Drive |  |

## Struktur Database
 
| Tabel | Isi |
|---|---|
| `users` | Akun pengguna (username, password terenkripsi, role admin atau pembeli) |
| `kategori` | Kategori produk |
| `produk` | Data produk (nama, kategori, merek, harga, stok, gambar, deskripsi) |
| `pesanan` | Data pesanan (total, metode bayar, status, estimasi tiba) |
| `pesanan_item` | Rincian barang pada setiap pesanan |
 
## Cara Menjalankan
 
1. Pasang [XAMPP](https://www.apachefriends.org/) lalu jalankan **Apache** dan **MySQL**.
2. Salin folder `pc-gear` ke `htdocs`.
3. Buka phpMyAdmin, buat database `pc_gear`, lalu impor file `database.sql`.
4. Sesuaikan kredensial database di `config.php` bila berbeda dari bawaan XAMPP (user `root`, tanpa password).
5. Buka `http://localhost/pc-gear/` di browser.
 
## Pengaturan QRIS
 
Secara bawaan, kode QR berjalan dalam **mode demo**. Untuk memakai QRIS toko, isi variabel `$QRIS_STATIC` di `config.php` dengan string QRIS statis dari bank atau penyedia QRIS.
 
## Keamanan
 
- Kueri database memakai prepared statement
- Password disimpan dengan `password_hash`
- Output di-escape untuk mencegah XSS
- Akses halaman dibatasi berdasarkan peran (admin dan pembeli)
- Unggahan gambar divalidasi tipe dan ukurannya, dan eksekusi PHP di folder `uploads` diblokir

  ## Tim Pengembang

**PC GEAR — Kelompok 7**

| Nama | NPM |
|---|---|
| Rafi Febriwan | 202343501643 |
| Zul Afian Ramadiansyah| 202343501619 |
| Devin Fariz | 202343501642 |
 
## Kontak
 
- WhatsApp: 085218279947
- Email: halopcgear@gmail.com
- Instagram: @pcgear.id
- Alamat: Jl. Raya Ciracas No. 10, Jakarta (buka setiap hari, 09.00–20.00 WIB)

  ## Repository

[GitHub — PC GEAR](https://github.com/rafifbr0602/Daftar-Katalog-Barang)

<div align="center">

**PC GEAR**

Find Your Gear,Build Your Future.
