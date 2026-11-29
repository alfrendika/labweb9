# Lab9Web – Praktikum 9: PHP Modular

**Mata Kuliah:** Pemrograman Web
**Program Studi:** Teknik Informatika, Universitas Pelita Bangsa

**Rahsya Alfrendika / 312510339 / I253C** 

---

## 1. Tujuan Project

Project ini merupakan hasil Praktikum 9 (PHP Modular). Aplikasi CRUD data barang dari Praktikum 8 dipecah menjadi modul-modul dengan tanggung jawab jelas, yaitu:

- template bersama (header, footer, navigasi),
- helper function yang dapat digunakan ulang,
- konfigurasi koneksi database yang terpusat,
- routing sederhana berbasis parameter URL `?page=...` dengan whitelist dan halaman 404.

## 2. Kebutuhan Perangkat

| Kebutuhan | Keterangan |
|---|---|
| Web server lokal | XAMPP / Laragon (Apache + MySQL) |
| PHP | Versi 7.4 ke atas (disarankan 8.x) |
| Database | MySQL / MariaDB |
| Editor | Visual Studio Code |
| Browser | Chrome / Firefox / Edge |
| Version control | Git dan akun GitHub |

## 3. Cara Menjalankan Aplikasi

1. Clone atau salin repository ke dalam folder `htdocs` (XAMPP) atau `www` (Laragon):
   ```bash
   git clone https://github.com/[username]/Lab9Web.git
   ```
2. Jalankan **Apache** dan **MySQL** dari XAMPP/Laragon.
3. Buka phpMyAdmin (`http://localhost/phpmyadmin`), lalu buat database dan tabel seperti pada Praktikum 8 (atau import file `.sql` bila tersedia).
4. Sesuaikan kredensial koneksi pada `config/database.php` (host, nama database, user, password).
5. Buka aplikasi di browser:
   ```
   http://localhost/Lab9Web/index.php
   ```

## 4. Struktur Direktori

```
Lab9Web/
├── index.php                 # titik masuk aplikasi + router
├── .htaccess                 # (opsional) URL rewrite
├── config/
│   └── database.php          # koneksi database (satu-satunya tempat)
├── views/
│   ├── header.php            # awal HTML + navigasi
│   ├── footer.php            # penutup HTML
│   ├── dashboard.php         # halaman utama
│   └── 404.php               # halaman tidak ditemukan
├── helpers/
│   └── functions.php         # function umum (formatRupiah, e, dll.)
├── modules/
│   └── barang/
│       ├── list.php
│       ├── add.php
│       ├── edit.php
│       └── delete.php
├── assets/
│   ├── css/style.css
│   └── js/
└── <img width="1917" height="1076" alt="image" src="https://github.com/user-attachments/assets/167369c6-2c35-41d6-9885-7a424b73a7e8" />
              # bukti hasil pengujian untuk laporan
```

| Direktori / File | Tanggung jawab |
|---|---|
| `index.php` | Router: membaca `?page=`, memeriksa whitelist, memuat file yang sesuai |
| `config/` | Konfigurasi aplikasi dan koneksi database |
| `views/` | Komponen tampilan yang dipakai bersama |
| `helpers/` | Function umum yang dipakai banyak modul |
| `modules/` | Fitur aplikasi yang dikelompokkan per domain |
| `assets/` | File statis (CSS, JS, gambar) |

## 5. Daftar Rute

| Rute (`?page=`) | File yang dimuat | Fungsi |
|---|---|---|
| `dashboard` (default) | `views/dashboard.php` | Halaman utama |
| `barang/list` | `modules/barang/list.php` | Menampilkan daftar barang |
| `barang/add` | `modules/barang/add.php` | Form tambah barang |
| `barang/edit` | `modules/barang/edit.php` | Form ubah barang |
| `barang/delete` | `modules/barang/delete.php` | Hapus barang (via POST) |
| *(rute lain)* | `views/404.php` | Halaman 404 (HTTP status 404) |

Contoh akses:

```
http://localhost/Lab9Web/index.php
http://localhost/Lab9Web/index.php?page=barang/list
http://localhost/Lab9Web/index.php?page=barang/add
http://localhost/Lab9Web/index.php?page=admin/rahasia   -> 404
```

## 6. Langkah Praktikum

### 6.1 Uji `include` dan `require`
Dibuat folder `lab9_php_modular` berisi `pesan.php` dan `uji-include.php`. Nama `pesan.php` diubah sementara untuk mengamati perbedaan perilaku.

| Konstruksi | File tidak ditemukan | Eksekusi selanjutnya |
|---|---|---|
| `include` | Warning | Tetap dilanjutkan |
| `require` | Fatal error | Dihentikan |

> Screenshot: `screenshots/01-include-require.png`

### 6.2 Template Layout
Dibuat `header.php`, `footer.php`, `home.php`, `about.php`, `kontak.php`, dan `style.css`. Setiap halaman memanggil template dengan `require_once __DIR__ . '/header.php'` dan `footer.php`, sehingga tampilan seragam dan perubahan navigasi cukup dilakukan di satu file.

> Screenshot: `screenshots/02-template.png`

### 6.3 Function PHP
Dipraktikkan function tanpa parameter, dengan parameter, dengan `return`, type declaration, dan nilai default. Function umum dipindahkan ke `helpers/functions.php`:

- `formatRupiah()` – memformat angka menjadi `Rp 150.000`
- `hitungDiskon()` – menghitung diskon dengan persen default
- `validasiEmail()` – memvalidasi format email
- `ringkasTeks()` – memotong teks panjang
- `e()` – escaping output (`htmlspecialchars`)

Latihan tambahan: `konversiCelciusKeFahrenheit()`, `tentukanStatusNilai()`, `hitungTotal()`.

> Screenshot: `screenshots/03-function.png`

### 6.4 Struktur Direktori
Direktori `config`, `views`, `helpers`, `modules`, dan `assets` dibuat sesuai struktur pada bagian 4.

> Screenshot: `screenshots/04-struktur-direktori.png`

### 6.5 Routing dengan Whitelist
`index.php` memuat daftar rute dalam array `$routes`. Nilai `page` diperiksa dengan `is_string()` dan `array_key_exists()`. Jika tidak terdaftar, aplikasi mengirim status 404 dan menampilkan `views/404.php`. Input URL **tidak pernah** digabungkan langsung menjadi path file.

> Screenshot: `screenshots/05-routing.png` dan `screenshots/06-halaman-404.png`

### 6.6 Integrasi dan Refactor CRUD (Praktikum 8)
1. Project CRUD Praktikum 8 disalin sebagai project baru (project asli tidak diubah).
2. Koneksi database dipindahkan ke `config/database.php` dan dimuat dengan `require_once`.
3. Header, navigasi, dan footer dipindahkan ke `views/`.
4. Function umum dipindahkan ke `helpers/functions.php`.
5. Halaman CRUD dikelompokkan ke `modules/barang/`.
6. `index.php` dibuat sebagai router dan seluruh halaman didaftarkan.
7. Semua tautan diubah menjadi pola `index.php?page=...`.
8. Seluruh fitur CRUD diuji ulang.

> Screenshot: `screenshots/07-crud-list.png`, `08-crud-tambah.png`, `09-crud-ubah.png`, `10-crud-hapus.png`

### 6.7 (Opsional) URL Rewrite dengan `.htaccess`
Aturan `RewriteCond` dan `RewriteRule` meneruskan URL seperti `/Lab9Web/barang/list` ke `index.php?page=barang/list`. Fitur ini membutuhkan `mod_rewrite` aktif dan `AllowOverride All` pada konfigurasi Apache.

## 7. Hasil Pengujian

| No | Skenario | Hasil yang Diharapkan | Status |
|---|---|---|---|
| 1 | Buka `index.php` | Dashboard tampil | [ ] |
| 2 | Buka `?page=barang/list` | Daftar barang tampil | [ ] |
| 3 | Tambah barang | Data tersimpan dan tampil di daftar | [ ] |
| 4 | Ubah barang | Data berubah | [ ] |
| 5 | Hapus barang | Data terhapus | [ ] |
| 6 | Buka `?page=admin/rahasia` | Halaman 404 | [ ] |
| 7 | Buka `?page=` (kosong) | Ditangani aman (404/dashboard) | [ ] |
| 8 | Buka `?page[]=x` (bukan string) | Halaman 404 | [ ] |
| 9 | Header/footer di semua halaman | Konsisten | [ ] |

## 8. Kendala dan Solusi

| Kendala | Penyebab | Solusi |
|---|---|---|
| [isi kendala yang benar-benar dialami] | [isi penyebab] | [isi solusi] |
| *Contoh:* CSS tidak tampil | Path aset salah setelah dipindah ke `assets/css/` | Perbaiki `href` pada `header.php` |
| *Contoh:* `Failed opening required` | Path file salah | Gunakan `__DIR__` untuk membentuk path |
| *Contoh:* `Cannot redeclare function` | `functions.php` termuat lebih dari sekali | Gunakan `require_once` |

## 9. Jawaban Pertanyaan Pemahaman

1. **Modularisasi** adalah teknik membagi aplikasi menjadi bagian kecil berdasarkan tanggung jawabnya. Manfaatnya: kode dapat dipakai ulang, perawatan lebih mudah, dan pekerjaan tim dapat dibagi per modul.
2. `include` hanya menghasilkan warning jika file tidak ada dan eksekusi berlanjut, sedangkan `require` menghasilkan fatal error dan eksekusi berhenti.
3. `require_once` cocok untuk konfigurasi database karena file tersebut wajib ada dan tidak boleh dimuat berulang (mencegah koneksi atau deklarasi ganda).
4. **Parameter** adalah variabel pada deklarasi function, **argumen** adalah nilai yang dikirim saat function dipanggil, dan **return** adalah nilai yang dikembalikan function ke pemanggilnya.
5. Header dan footer dipisahkan agar tidak ditulis berulang, perubahan cukup dilakukan di satu tempat, dan konten halaman tetap fokus pada isinya.
6. `index.php` berfungsi sebagai titik masuk sekaligus router yang menentukan modul mana yang dimuat berdasarkan parameter `page`.
7. Whitelist memastikan hanya halaman yang terdaftar yang bisa diakses, sehingga file lain tidak bisa dipanggil lewat manipulasi URL.
8. Risikonya path traversal dan pemanggilan file yang tidak dimaksudkan (misalnya file konfigurasi atau file sensitif), yang dapat berujung pada kebocoran data atau eksekusi kode.
9. `RewriteCond` menetapkan syarat (hanya jika bukan file/direktori fisik), sedangkan `RewriteRule` meneruskan URL ke `index.php?page=$1`.
10. `config` untuk koneksi database, `views` untuk header/footer/dashboard, `helpers` untuk function umum (validasi, format), dan `modules` untuk halaman CRUD (list, add, edit, delete).

## 10. Catatan Keamanan

- Whitelist rute, tidak ada `require $_GET['page']`.
- Output ditampilkan melalui `e()` (`htmlspecialchars`) untuk mencegah XSS.
- Detail error database tidak ditampilkan ke pengguna (`error_log` + pesan umum).
- Operasi tambah, ubah, dan hapus diproses lewat metode **POST** dengan validasi di server.

## 11. Pengumpulan

Repository: `https://github.com/[username]/Lab9Web`
URL repository dikirim melalui e-learning sesuai instruksi dosen.
