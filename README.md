# Kumopoi Android App (with Built-in Cloudflare 1.1.1.1 DoH)

Aplikasi Android WebView untuk **https://beta.kumopoi.com** yang sudah tertanam **Cloudflare 1.1.1.1 (DNS-over-HTTPS)** di dalamnya.

## Fitur
- Fullscreen WebView untuk `https://beta.kumopoi.com`
- Built-in Cloudflare 1.1.1.1 (`https://cloudflare-dns.com/dns-query`) via OkHttp DoH
- Navigasi tombol Back Android terintegrasi
- Dilengkapi GitHub Actions untuk build `.apk` otomatis di cloud

## Cara Build APK Otomatis di GitHub
1. Upload seluruh isi repository ini ke GitHub.
2. Buka tab **Actions** pada repository GitHub kamu.
3. Jalankan workflow **Build Android APK** (atau otomatis berjalan saat *push* ke branch `main`).
4. Setelah selesai, unduh file APK pada bagian **Artifacts** (`Kumopoi-Debug-APK`).
