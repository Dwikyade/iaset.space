# iAset - Sistem Informasi Manajemen Aset

iAset adalah aplikasi Sistem Informasi Manajemen Aset berbasis web yang dikembangkan menggunakan framework PHP CodeIgniter 3. Aplikasi ini dirancang untuk memudahkan instansi atau perusahaan dalam mendata, mengelola, dan memonitor aset-aset yang dimiliki.

## Fitur Utama

- **Dashboard**: Ringkasan data statistik aset.
- **Kelola Barang & Kategori**: Manajemen data master barang dan kategori barang.
- **Kelola Lokasi**: Manajemen data lokasi aset.
- **Kelola Data Aset**: Pendataan detail aset (harga, kondisi, umur ekonomis, dll).
- **Pengadaan Aset**: Pencatatan data pengadaan aset baru.
- **Penghapusan Aset**: Proses penghapusan aset yang sudah tidak layak pakai.
- **Penyusutan Aset**: Perhitungan nilai penyusutan aset.
- **Monitoring Aset**: Pemantauan kondisi dan status aset secara real-time atau berkala.
- **Laporan**: Pembuatan dan cetak laporan aset terintegrasi.
- **Cetak QR Code**: Pembuatan dan pencetakan QR Code untuk masing-masing aset agar mempermudah pelacakan fisik.
- **Manajemen User**: Pengelolaan hak akses pengguna sistem.

## Teknologi yang Digunakan

- **Backend**: PHP (CodeIgniter 3)
- **Database**: MySQL / MariaDB
- **Frontend**: HTML, CSS, JavaScript (Terintegrasi dengan template admin)

## Panduan Instalasi

Berikut adalah langkah-langkah untuk menjalankan aplikasi iAset di komputer lokal:

1. **Persiapan Environtment**
   Pastikan Anda telah menginstal aplikasi web server lokal seperti XAMPP, WAMP, atau Laragon.

2. **Clone / Download Repository**
   Letakkan atau clone repository ini ke dalam folder root web server Anda (contoh untuk XAMPP: folder `htdocs`).
   ```bash
   git clone https://github.com/Dwikyade/iaset.space.git iaset
   ```

3. **Import Database**
   - Buka phpMyAdmin (biasanya dapat diakses melalui `http://localhost/phpmyadmin`).
   - Buat database baru dengan nama **`iaset`**.
   - Lakukan Import file database yang berada pada path **`Database/iaset.sql`** ke database `iaset` tersebut.

4. **Konfigurasi Database**
   Secara default, kredensial database sudah di-setting untuk lingkungan XAMPP standar:
   - Host: `localhost`
   - User: `root`
   - Password: `(kosong)`
   - Nama DB: `iaset`

   Jika Anda memiliki kredensial yang berbeda, ubah file koneksi pada:
   `application/config/database.php`

5. **Jalankan Aplikasi**
   Buka web browser Anda dan akses aplikasi melalui URL:
   ```text
   http://localhost/iaset
   ```

## Kredensial Login
Untuk masuk ke dalam sistem, silakan gunakan akun yang terdapat pada tabel `user` di database `iaset` (melalui phpMyAdmin), atau tanyakan kepada administrator untuk kredensial default.

## Pengembang
- [Dwikyade](https://github.com/Dwikyade)

## Lisensi
Seluruh hak cipta dilindungi oleh pemilik repository.
