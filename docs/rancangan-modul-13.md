## Langkah 2 — Analisis kebutuhan pengguna
Modul memberikan kasus katalog buku laboratorium dengan dua pengguna.
Pengguna	Masalah	Kebutuhan
Admin (petugas laboratorium)	Kesulitan menelusuri daftar buku	Mencari judul, filter kategori, serta CRUD
Pembaca (mahasiswa)	Kesulitan menemukan buku	Mencari judul dan filter kategori tanpa mengubah data

## Langkah 3 — Buat matriks kebutuhan dan hak akses
Gunakan matriks berikut sebagai hasil analisis.
Fitur	Admin	Pembaca
Login dan logout	Ya	Ya
Melihat daftar buku	Ya	Ya
Mencari berdasarkan judul	Ya	Ya
Filter berdasarkan kategori	Ya	Ya
Menambah buku	Ya	Tidak
Mengubah buku	Ya	Tidak
Menghapus buku	Ya	Tidak

Kriteria pentingnya:
- Pencarian cari=Laravel menghasilkan BK002.
- Filter kategori Pemrograman menghasilkan BK001 dan BK002.
- Pembaca yang mencoba membuka URL tambah buku secara langsung mendapatkan HTTP 403.

## Langkah 4 — Rancang skema database
Modul meminta tiga tabel berikut.

Tabel users
Kolom	Keterangan
id	Primary key
name	Nama pengguna
email	Email unik
password	Password yang sudah di-hash
role	admin atau pembaca

Tabel kategoris
Kolom	Keterangan
id	Primary key
nama	Nama kategori, harus unik

Tabel bukus
Kolom	Keterangan
id	Primary key
kode	Kode buku, harus unik
judul	Judul buku
kategori_id	Foreign key ke kategoris.id

Relasi database:
- Satu kategori dapat memiliki banyak buku.
- Satu buku memiliki satu kategori.
- Setiap pengguna mempunyai role admin atau pembaca.
Jangan membuat tabel baru. Ini hanya rancangan dari struktur database yang sudah digunakan.

## Langkah 5 Susun backlog praktik individu
Modul meminta backlog yang dapat diuji pada Modul 14.
Urutan	Pekerjaan	Bukti selesai
1	Membuat validasi cari maksimal 100 karakter dan kategori_id harus tersedia	Input tidak valid ditolak
2	Menambahkan filter judul pada BukuController@index menggunakan Eloquent	Pencarian Laravel menghasilkan BK002
3	Menambahkan filter kategori pada daftar buku	Kategori Pemrograman menampilkan BK001 dan BK002
4	Menyesuaikan Blade agar filter tampil dan hak akses tetap terjaga	Admin melihat tombol aksi, pembaca tidak
5	Menguji CRUD, pembatasan akses, dan relasi kategori	Matriks pengujian terisi dan issue diperbaiki
6	Melakukan commit dan dokumentasi	Riwayat Git dan bukti pengujian tersedia

## Langkah 6 — Buat kriteria penerimaan
Minimal lima kriteria. Gue buatkan enam agar semua kebutuhan modul tercakup.
No.	Kondisi pengujian	Kriteria penerimaan
1	Admin membuka /buku	Daftar buku dan fungsi CRUD tersedia
2	Pembaca membuka /buku	Daftar buku tampil tanpa tombol CRUD
3	Pembaca mencari Laravel	Hanya BK002 yang ditampilkan
4	Pengguna memilih kategori Pemrograman	BK001 dan BK002 ditampilkan
5	Pengguna mengirim pencarian kosong	Semua buku ditampilkan
6	Pembaca membuka /buku/create	Sistem memberikan HTTP 403