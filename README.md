# Project by NV — Website

Website landing page untuk **Project by NV** (Privat Home Tutor · Calistung & Fun Learning).
Situs statis murni: HTML + CSS, tanpa build step.

## Struktur

```
project-by-nv/
├── index.html      # halaman utama
├── style.css       # gaya tambahan (animasi, FAQ, hover)
├── vercel.json     # konfigurasi Vercel
└── assets/         # foto & favicon
```

## Upload ke GitHub

1. Buka https://github.com/new → buat repository baru (misal `project-by-nv`), klik **Create repository**.
2. Di halaman repo, klik **uploading an existing file**.
3. Ekstrak ZIP ini, lalu seret **isi** folder `project-by-nv` (index.html, style.css, vercel.json, README.md, folder assets) ke browser.
4. Klik **Commit changes**.

Atau lewat terminal:

```bash
cd project-by-nv
git init
git add .
git commit -m "Website Project by NV"
git branch -M main
git remote add origin https://github.com/USERNAME/project-by-nv.git
git push -u origin main
```

## Deploy ke Vercel

1. Masuk ke https://vercel.com dengan akun GitHub.
2. **Add New… → Project** → pilih repo `project-by-nv` → **Import**.
3. Framework Preset: **Other**. Build Command & Output Directory biarkan kosong.
4. Klik **Deploy**. Situs akan online di `https://project-by-nv.vercel.app` (atau nama serupa).

Setiap kali ada commit baru ke GitHub, Vercel otomatis memperbarui website.

## Yang perlu diisi

Cari teks berikut di `index.html` lalu ganti:
- `[ISI INFO HARGA & JADWAL]` (bagian FAQ)
- `[ISI AREA LAYANAN]` (footer)
