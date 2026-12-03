<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

# InvenPro — Sistem Manajemen Inventaris & Aset

**InvenPro** adalah aplikasi web internal berbasis **Laravel** untuk mengelola pendataan aset dan inventaris secara terstruktur. Aplikasi ini dirancang sebagai sistem tertutup khusus pengelola (Administrator) untuk mencatat barang, kategori, lokasi ruangan, kondisi fisik aset, serta asal vendor/supplier dalam satu dashboard yang bersih dan responsif.

## Fitur Utama

* **Autentikasi Internal Admin:** Sistem login tertutup khusus Administrator untuk menjaga keamanan data aset, dilengkapi fitur atur ulang sandi (`/forgot-password`) tanpa pendaftaran publik.
* **Dashboard Ringkasan:** Menampilkan metrik KPI secara otomatis (Total Unit Aset, Kondisi Baik, Perlu Servis/Rusak, Total Ruangan) serta daftar 5 aset terbaru.
* **CRUD Master Data:** Pengelolaan data **Kategori**, **Ruangan**, dan **Supplier** menggunakan Bootstrap Modal.
* **CRUD Data Barang (Relasional):** Pengelolaan data aset utama yang terhubung langsung ke tabel Kategori, Ruangan, dan Supplier, lengkap dengan validasi kode aset unik dan status kondisi (`Baik`, `Perlu Servis`, `Rusak`).

## Teknologi & Struktur Database

* **Framework & Bahasa:** Laravel, PHP 8.3+
* **Database:** MySQL (`db_inventaris`)
* **Antarmuka (UI):** Bootstrap 5, Bootstrap Icons, Plus Jakarta Sans
* **Tabel Utama:** `users`, `kategoris`, `ruangans`, `suppliers`, dan `barangs` (berelasi *One-to-Many* menggunakan Eloquent ORM).

## Cara Instalasi Lokal

Pastikan **PHP 8.3+**, **Composer**, dan **MySQL** (Laragon/XAMPP) sudah terpasang.

1. **Clone repositori**
   ```bash
   git clone <url-repositori-github-anda>
   cd <nama-folder-proyek>
   ```

2. **Install dependensi**
   ```bash
   composer install
   ```

3. **Salin dan atur file `.env`**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Buat database MySQL baru bernama `db_inventaris`, lalu sesuaikan konfigurasi database di file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=db_inventaris
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. **Jalankan migrasi dan seeder (wajib untuk membuat akun Admin)**
   ```bash
   php artisan migrate --seed
   ```

5. **Jalankan server lokal**
   ```bash
   php artisan serve
   ```
   Buka aplikasi di browser melalui `http://127.0.0.1:8000`.

## Akun Demo Administrator

Karena sistem ini bersifat internal tanpa fitur registrasi publik, gunakan kredensial bawaan hasil *seeder* berikut untuk masuk ke dashboard:

| Keterangan | Detail |
| :--- | :--- |
| **Email** | `admin@inventaris.test` |
| **Password** | `password` |

## Pengembang

* **Nama:** [Isi Nama Anda]
* **NIM:** [Isi NIM Anda]
* **Mata Kuliah:** [Isi Nama Mata Kuliah]
