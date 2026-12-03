# Cekihan Calculator V2 (CodeIgniter 3)

Aplikasi kalkulator skor permainan Cekihan berbasis CodeIgniter 3 menggunakan penyimpanan sesi lokal (tanpa database).

## Fitur Utama

- Penambahan pemain (`/game`)
- Pencatatan skor selama permainan berlangsung (`/game/play`)
- Ringkasan hasil akhir permainan (`/game/result`)

## Cara Menjalankan

1. Sesuaikan `base_url` pada `application/config/config.php` dengan alamat lokal yang digunakan.
2. Jalankan melalui Apache/XAMPP atau PHP built-in server:

```bash
php -S 127.0.0.1:8080 index.php
```

Akses aplikasi melalui `http://127.0.0.1:8080`.
