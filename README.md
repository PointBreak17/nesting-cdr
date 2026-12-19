# CDR Web Viewer & Converter

Aplikasi web inspeksi & konversi file `.cdr` (mode inspeksi lokal di browser + integrasi opsional ke backend Docker/Redis/Worker).

## Cara Deploy Cepat (GitHub Pages)
1. Buat repository baru di GitHub.
2. Unggah isi folder ini ke branch `main`.
3. Buka **Settings -> Pages -> Build and deployment**, pilih **GitHub Actions**.
4. Workflow `.github/workflows/pages.yml` akan otomatis mempublikasikan `public/index.html`.

## Backend Konversi Penuh (VPS + Docker)
Untuk konversi `.cdr` multi-halaman (LibreOffice Draw + Inkscape + Poppler + Redis/RQ + Caddy HTTPS), jalankan:
```bash
docker compose up -d --build
```
