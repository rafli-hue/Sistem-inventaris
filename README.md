# InvenPro — Sistem Manajemen Inventaris & Aset

## Deskripsi Aplikasi

InvenPro adalah aplikasi web berbasis Laravel untuk mengelola data inventaris dan aset secara terpusat. Aplikasi ini membantu mencatat barang beserta kategori, lokasi ruangan, dan supplier-nya, serta memantau jumlah dan kondisi barang.

**Permasalahan yang diselesaikan:** pencatatan inventaris yang manual atau tersebar menyulitkan pencarian lokasi barang dan pemantauan kondisi aset, serta membuat data rawan ganda. InvenPro mengatasinya dengan database yang saling berelasi, kode aset yang unik, dan dashboard ringkasan.

Aplikasi dibuat sebagai Tugas Pengganti UTS.

## Fitur Utama

- **Login dan logout** — admin harus login sebelum mengakses aplikasi, dan halaman privat dilindungi middleware `auth`.
- **CRUD Barang** — kode aset, nama, kategori, ruangan, supplier, jumlah, dan kondisi (Baik, Perlu Servis, Rusak).
- **CRUD Kategori**, **CRUD Ruangan** (nama, lantai, penanggung jawab), dan **CRUD Supplier** (nama, kontak, alamat).
- **Dashboard** — total unit aset, unit berkondisi baik, unit perlu servis atau rusak, total ruangan, dan 5 barang terbaru.
- **Validasi form** — field wajib, kode aset unik, dan nilai angka.
- **Proteksi CSRF** pada semua form, serta konfirmasi sebelum menghapus data.

## Struktur Database

| Tabel | Isi |
|---|---|
| `users` | name, email, password |
| `kategoris` | nama_kategori, deskripsi |
| `ruangans` | nama_ruangan, lantai, penanggung_jawab |
| `suppliers` | nama_supplier, kontak, alamat |
| `barangs` | kode_aset, nama_barang, kategori_id, ruangan_id, supplier_id, jumlah, kondisi |

**Relasi:** satu kategori, satu ruangan, dan satu supplier masing-masing memiliki banyak barang (one-to-many).

## Teknologi yang Digunakan

- Laravel 13
- PHP 8.3 atau lebih baru
- MySQL
- Blade Template
- Bootstrap 5.3 dan Bootstrap Icons (via CDN)
- Composer

## Cara Menjalankan Aplikasi

### Kebutuhan

- PHP 8.3 atau lebih baru
- Composer
- MySQL (misalnya lewat XAMPP atau Laragon)
- Git

### Langkah-langkah

1. **Clone repository**
   ```bash
   git clone https://github.com/rafli-hue/Sistem-inventaris.git
   cd Sistem-inventaris
   ```

2. **Install dependency**
   ```bash
   composer install
   ```

3. **Salin file environment dan buat app key**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Di Windows (Command Prompt), ganti perintah pertama dengan `copy .env.example .env`.

4. **Buat database kosong** di MySQL dengan nama `db_inventaris`.

5. **Atur koneksi database di file `.env`**
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=db_inventaris
   DB_USERNAME=root
   DB_PASSWORD=
   ```
   Sesuaikan `DB_USERNAME` dan `DB_PASSWORD` dengan MySQL di komputermu.

6. **Jalankan migration dan seeder**
   ```bash
   php artisan migrate --seed
   ```

7. **Jalankan aplikasi**
   ```bash
   php artisan serve
   ```
   Buka `http://127.0.0.1:8000` di browser.

### Akun untuk Login

| Email | Password |
|---|---|
| `admin@inventaris.test` | `password` |

Akun admin ini dibuat otomatis oleh seeder dan dapat mengakses seluruh fitur CRUD.

## Anggota Kelompok

| Nama | NIM | Kelas |
|---|---|---|
| Fathan Muhammad Rafi | 10122329 | IF-4 |
| Muhammad Rafli Ramadhan | 10124462 | IF-4 |

Program Studi Teknik Informatika, Fakultas Teknik dan Ilmu Komputer, Universitas Komputer Indonesia, Bandung.
