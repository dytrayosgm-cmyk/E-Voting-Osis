# E-Voting OSIS

[![Laravel](https://img.shields.io/badge/Laravel-13.x-red.svg?style=flat-square&logo=laravel)](https://laravel.com)
[![Livewire](https://img.shields.io/badge/Livewire-4.x-pink.svg?style=flat-square&logo=livewire)](https://livewire.laravel.com)
[![Tailwind CSS](https://img.shields.io/badge/TailwindCSS-v4-blue.svg?style=flat-square&logo=tailwindcss)](https://tailwindcss.com)
[![PHP](https://img.shields.io/badge/PHP-%5E8.3-777BB4.svg?style=flat-square&logo=php)](https://php.net)
[![Tests](https://img.shields.io/badge/Tests-49%20Passed%20(232%20assertions)-brightgreen.svg?style=flat-square&logo=php)](tests)

Sistem E-Voting pemilihan pengurus OSIS berbasis web untuk jaringan lokal sekolah (LAN/intranet Wi-Fi) di **SMK An-Nurmaniyah Tangerang**. Sistem dirancang *offline-ready*: pemungutan suara tetap berjalan tanpa koneksi internet eksternal pada hari pemilihan.

Proyek ini dikembangkan dalam kegiatan PKM dan memisahkan dua area utama: **Panel Admin** untuk panitia dan **Bilik Suara Digital** untuk siswa.

## Fitur inti

- Dua mode pemilihan: pasangan ketua-wakil atau kandidat individu.
- Verifikasi pemilih dengan NIS dan token 4 karakter.
- Monitoring DPT dan perolehan suara secara *real-time*.
- Import DPT massal melalui CSV dan pembuatan token otomatis.
- *Secret ballot*: token pemilih tidak disimpan bersama pilihan suara.
- Perlindungan suara ganda melalui application lock, transaksi database dengan *pessimistic locking*, dan unique constraint.
- Audit log untuk sesi, suara masuk, dan aktivitas mencurigakan.
- Export berita acara dan rekapitulasi hasil dalam CSV.
- Manajemen admin, proteksi multi-sesi, dan reset simulasi untuk gladi bersih.

## Teknologi

- PHP 8.3+, Laravel 13, Livewire 4
- Tailwind CSS v4, Vite
- MySQL/MariaDB atau SQLite
- PHPUnit untuk automated testing

## Menjalankan secara lokal

```bash
git clone https://github.com/dytrayosgm-cmyk/E-Voting-Osis.git
cd E-Voting-Osis
composer install
npm install
cp .env.example .env
php artisan key:generate
```

Atur koneksi database pada `.env`, lalu jalankan:

```bash
php artisan migrate --seed
php artisan storage:link
npm run build
php artisan serve
```

Buka `http://127.0.0.1:8000/` untuk bilik suara dan `http://127.0.0.1:8000/admin/login` untuk panel admin.

> Kredensial awal hasil seeding hanya untuk setup lokal. Segera ganti sebelum sistem digunakan, dan jangan publikasikan kredensial aktif di dokumentasi.

## Pengujian

```bash
php artisan test --compact
```

Test suite mencakup alur voting, mode paslon dan individu, import DPT, keamanan admin, serta pencegahan suara ganda.

## Dokumentasi

- [Panduan lengkap dan troubleshooting](PANDUAN_LENGKAP_DAN_TROUBLESHOOTING.md)
- [Dokumentasi dan panduan lengkap (PDF)](DOKUMENTASI_DAN_PANDUAN_LENGKAP_EVOTING_OSIS.pdf)
