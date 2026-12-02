# Deploy dengan Docker

Prasyarat di server aplikasi: **Docker + Docker Compose** dan akses jaringan ke server PostgreSQL terpisah. Container menjalankan PHP, Nginx, dan scheduler; database tidak disediakan oleh Compose.

## Instalasi pertama

```sh
git clone <URL_REPOSITORY> asset-kantorku && cd asset-kantorku
cp .env.docker.example .env
nano .env                # isi APP_URL dan DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD
docker compose up -d --build
```

Isi `DB_HOST` dengan alamat atau hostname server PostgreSQL yang dapat dijangkau dari container, bukan `localhost`. Pastikan PostgreSQL menerima koneksi dari server aplikasi dan firewall mengizinkan port database. Set `RUN_SEED=true` bila perlu data awal.

Saat container start, otomatis: menunggu database → `migrate --force` → (opsional) seed → `optimize` → menjalankan Nginx, PHP-FPM, dan `schedule:work`.

Jika `APP_KEY` dikosongkan, key dibuat sekali dan disimpan di volume `storage` (`storage/app/.app_key`). Jangan hapus volume tersebut — atau salin key-nya ke `.env` agar aman.

Setelah login pertama dengan akun seed (`password`), ganti password dan kembalikan `RUN_SEED=false`.

## Update

```sh
git pull --ff-only
docker compose up -d --build
```

## Perintah berguna

```sh
docker compose logs -f app                      # log aplikasi
docker compose exec app php artisan <perintah>  # artisan
```

## Catatan

- Data aplikasi persisten ada di volume `storage` (lampiran, key). Backup volume tersebut dan database pada server PostgreSQL secara terpisah.
- Jika sebelumnya menggunakan service `db`, data di volume `pgdata` lama tidak dipindahkan otomatis. Backup dan migrasikan data ke server PostgreSQL eksternal sebelum mengalihkan aplikasi; jangan hapus volume lama sebelum data diverifikasi.
- HTTPS: taruh reverse proxy (Caddy/Nginx/Traefik/Cloudflare) di depan port `APP_PORT`.
- Tanpa Compose: `docker build -t asset-kantorku .` lalu `docker run -d -p 80:80 --env-file .env -v asset_storage:/var/www/html/storage asset-kantorku` dengan konfigurasi database eksternal di `.env`.
