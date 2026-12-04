# Aplikasi Katalog Buku Laboratorium - Praktikum Pemrograman Web (INF11197)

Repository ini berisi hasil pengerjaan rangkaian Praktikum Pemrograman Web (**INF11197**) Semester V, Fakultas Teknik dan Teknologi Kemaritiman, Universitas Maritim Raja Ali Haji (UMRAH). Proyek ini dikembangkan secara bertahap dari **Modul 9 hingga Modul 15** menggunakan framework **Laravel**.

## Daftar Isi
- [Tentang Proyek](#tentang-proyek)
- [Perkembangan Modul](#perkembangan-modul)
- [Fitur Utama & Hak Akses](#fitur-utama--hak-akses)
- [Struktur Basis Data](#struktur-basis-data)
- [Prasyarat & Instalasi](#prasyarat--instalasi)
- [Akun Uji Lokal](#akun-uji-lokal)
- [Pengujian (Testing)](#pengujian-testing)
- [Catatan Keamanan & Deployment](#catatan-keamanan--deployment)
- [Tim Dosen Pengampu](#tim-dosen-pengampu)

---

## Tentang Proyek
Aplikasi ini adalah sistem manajemen katalog buku sederhana untuk laboratorium yang menerapkan pola arsitektur **MVC (Model-View-Controller)** di Laravel. Tampilan antarmuka dibangun menggunakan HTML murni (Blade templating) tanpa CSS tambahan untuk memfokuskan pemahaman pada alur *request-response*, manipulasi basis data relasional, autentikasi, otorisasi berbasis peran, serta keamanan dasar aplikasi web.

---

## Perkembangan Modul
Proyek ini merupakan hasil integrasi berkelanjutan dari tujuh pertemuan praktikum:
1. **Modul 9 - Pengenalan Laravel dan Pola MVC:** Inisialisasi proyek, pembuatan `Model Buku` dengan data array statis, `BukuController`, routing dasar, serta tampilan daftar, pencarian sederhana, detail, dan penanganan 404.
2. **Modul 10 - Migration, Eloquent, dan CRUD:** Implementasi basis data MySQL/MariaDB, pembuatan migration & seeder (`kategoris` dan `bukus`), relasi Eloquent (`belongsTo` & `hasMany`), serta operasi CRUD lengkap dengan validasi dan token CSRF.
3. **Modul 11 - Autentikasi, Session, dan Middleware:** Implementasi sistem login/logout menggunakan `Model User` (password hashing), regenerasi session ID, dan perlindungan route katalog menggunakan middleware `auth`.
4. **Modul 12 - Otorisasi Multi-Role dan Keamanan Input:** Penambahan kolom `role` (`admin` dan `pembaca`), pembuatan `Gate::define('kelola-buku')`, pembatasan route tulis menggunakan middleware `can`, serta escaping output Blade (`{{ }}`) untuk mencegah XSS.
5. **Modul 13 - Perencanaan Praktik Aplikasi Terintegrasi:** Analisis kebutuhan pengguna (petugas lab & mahasiswa), perancangan matriks izin, skema tiga tabel, wireframe antarmuka, dan penyusunan backlog.
6. **Modul 14 - Implementasi dan Integrasi Katalog:** Penggabungan fitur filter pencarian judul (`cari`) dan filter kategori (`kategori_id`) berbasis query GET menggunakan Eloquent `when()`, serta integrasi penuh dengan hak akses peran.
7. **Modul 15 - UAT, Keamanan, Deployment, dan Demonstrasi:** Pelaksanaan *User Acceptance Testing* (UAT), pembuatan pengujian otomatis (`Feature Test`), uji keamanan CSRF manual, dan persiapan *checklist deployment*.

---

## Fitur Utama & Hak Akses

Aplikasi membagi pengguna menjadi dua peran (*role*) dengan batasan akses yang dikontrol melalui **Laravel Gate & Middleware**:

| Fitur / Endpoint | Method | Admin (`admin`) | Pembaca (`pembaca`) | Tamu (Belum Login) |
| :--- | :--- | :---: | :---: | :---: |
| Halaman Login | `GET /login` | Redirect `/buku` | Redirect `/buku` | ✅ Diizinkan |
| Proses Autentikasi | `POST /login` | - | - | ✅ Diizinkan |
| Lihat Daftar & Filter Buku | `GET /buku` | ✅ Diizinkan (dengan tombol Aksi) | ✅ Diizinkan (tanpa tombol Aksi) | ❌ Redirect `/login` |
| Form Tambah Buku | `GET /buku/create` | ✅ Diizinkan | ❌ Forbidden (`403`) | ❌ Redirect `/login` |
| Simpan Buku Baru | `POST /buku` | ✅ Diizinkan | ❌ Forbidden (`403`) | ❌ Redirect `/login` |
| Form Edit Buku | `GET /buku/{buku}/edit` | ✅ Diizinkan | ❌ Forbidden (`403`) | ❌ Redirect `/login` |
| Perbarui Data Buku | `PUT /buku/{buku}` | ✅ Diizinkan | ❌ Forbidden (`403`) | ❌ Redirect `/login` |
| Hapus Data Buku | `DELETE /buku/{buku}` | ✅ Diizinkan | ❌ Forbidden (`403`) | ❌ Redirect `/login` |
| Proses Logout | `POST /logout` | ✅ Diizinkan | ✅ Diizinkan | ❌ Redirect `/login` |

---

## Struktur Basis Data
Aplikasi menggunakan 3 tabel utama:
1. **`users`**: Menyimpan data kredensial pengguna (`id`, `name`, `email` [unique], `password` [hashed], `role` [default: `'pembaca'`]).
2. **`kategoris`**: Menyimpan data kategori buku (`id`, `nama` [unique]).
3. **`bukus`**: Menyimpan data katalog buku (`id`, `kode` [varchar(10), unique], `judul`, `kategori_id` [Foreign Key ke `kategoris.id`]).

---

## Prasyarat & Instalasi

Pastikan perangkat Anda telah terpasang **PHP**, **Composer**, **MySQL/MariaDB**, dan **Git**.

1. **Clone repository ini:**
   ```bash
   git clone <url-repository-anda>
   cd <nama-folder-proyek>
   ```

2. **Instal dependensi PHP:**
   ```bash
   composer install
   ```

3. **Konfigurasi Environment:**
   Salin file `.env.example` menjadi `.env` dan generate application key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Konfigurasi Database:**
   Buat database kosong di MySQL/MariaDB (misal: `praktikum_web`), lalu sesuaikan pengaturan berikut pada file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=praktikum_web
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Jalankan Migration dan Seeder:**
   Perintah ini akan membuat struktur tabel sekaligus mengisi data awal kategori (*Pemrograman*, *Basis Data*) dan data buku contoh (`BK001`, `BK002`):
   ```bash
   php artisan migrate --seed
   ```

6. **Jalankan Server Lokal:**
   ```bash
   php artisan serve
   ```
   Buka aplikasi di browser melalui alamat: `http://127.0.0.1:8000/login`

---

## Akun Uji Lokal
Jika akun uji belum tersedia setelah seeding, Anda dapat membuatnya melalui `php artisan tinker`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Hash;

// Membuat Akun Admin
$admin = User::updateOrCreate(
    ['email' => 'mahasiswa@example.test'],
    ['name' => 'Mahasiswa Praktikum', 'password' => Hash::make('LatihanWeb123!')]
);
$admin->role = 'admin';
$admin->save();

// Membuat Akun Pembaca
$pembaca = User::updateOrCreate(
    ['email' => 'pembaca@example.test'],
    ['name' => 'Pembaca Uji', 'password' => Hash::make('BacaWeb123!')]
);
$pembaca->role = 'pembaca';
$pembaca->save();
```
*(Catatan: Kredensial di atas hanya digunakan untuk pengujian lokal. Segera ubah kata sandi apabila aplikasi dipublikasikan).*

---

## Pengujian (Testing)
Proyek ini dilengkapi dengan *Feature Test* (`tests/Feature/AksesBukuTest.php`) untuk memverifikasi middleware autentikasi dan otorisasi peran (tamu dialihkan ke login, pembaca dapat melihat daftar namun mendapat status `403` saat mengakses form pembuatan buku, dan admin diizinkan mengakses form).

Untuk menjalankan pengujian otomatis:
```bash
php artisan test
```
*(Pengujian perlindungan `@csrf` dilakukan secara manual melalui browser/HTTP client dengan mengirimkan request POST tanpa token).*

---

## Catatan Keamanan & Deployment
- **Privasi Konfigurasi:** File `.env` tidak disertakan dalam repository ini demi menjaga kerahasiaan `APP_KEY` dan kredensial basis data.
- **Status Deployment:** Aplikasi dijalankan pada lingkungan lokal menggunakan server pengembangan (`php artisan serve`) untuk keperluan demonstrasi dan evaluasi praktikum *(belum di-deploy ke server produksi/hosting publik)*.
- **Standar Produksi:** Apabila di-deploy ke lingkungan *staging/produksi*, pastikan `APP_ENV=production`, `APP_DEBUG=false`, document root diarahkan ke direktori `public/`, dan optimasi cache dijalankan (`php artisan optimize`).

---

## Tim Dosen Pengampu
**Mata Kuliah:** Praktikum Pemrograman Web (`INF11197`)  
**Program Studi:** Teknik Informatika - Fakultas Teknik dan Teknologi Kemaritiman  
**Universitas Maritim Raja Ali Haji (UMRAH)**
- Berta Erwin Slam, S.T., M.Kom.
- Muhamad Radzi Rathomi, S.Kom., M.Cs.
- Nolan Efranda, M.Kom.