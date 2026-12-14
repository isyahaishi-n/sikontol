# Kabar Warga — Setup MySQL XAMPP

Sudah dikonfigurasi: `.env` memakai `DB_CONNECTION=mysql`,
host `127.0.0.1`, port `3306`, database `kabarwarga`, user `root`,
password kosong (default XAMPP). Database terpisah dari `sikawan`
supaya tabel desain SIKAWAN tidak tertimpa.

## Langkah di PC

1. Buka XAMPP Control Panel, Start **Apache** dan **MySQL**.
   Cek versi PHP: `php -v` harus **8.3+** (project ini Laravel 13,
   `composer.json` minta PHP ^8.3). XAMPP lama 8.2 akan gagal
   `composer install` — pakai XAMPP build PHP 8.3/8.4.
2. Buat database: buka http://localhost/phpmyadmin → tab SQL →
   paste isi `buat-database.sql` → Go.
   (atau buat manual database kosong bernama `kabarwarga`)
3. Di folder project ini, jalankan:

   ```bat
   composer install
   npm install
   php artisan key:generate
   php artisan migrate --seed
   php artisan storage:link
   npm run build
   php artisan serve
   ```

   `migrate --seed` membuat 19 tabel + akun admin dari `ADMIN_*`
   di `.env` (default admin@example.com / password).
   Mau data demo realistis: `php artisan migrate:fresh --seeder=DemoSeeder`
4. Buka http://localhost:8000 — login pengurus di `/masuk`.
   Tabelnya bisa dicek di phpMyAdmin → database `kabarwarga`.

## Catatan

- MySQL di XAMPP sebenarnya MariaDB; driver `mysql` Laravel jalan
  normal di situ, tidak perlu ganti apa-apa.
- Kalau password root XAMPP sudah diganti, sesuaikan `DB_PASSWORD` di `.env`.
- Kalau port MySQL bukan 3306, sesuaikan `DB_PORT`.
