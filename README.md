# Portfolio Muhammad Irfan — Atelier Architecture V3.0

Website portofolio pribadi **Muhammad Irfan** (Mahasiswa S1 Sistem Informasi, Universitas Sriwijaya) yang menampilkan profil, filosofi kerja, matriks kemampuan teknis, daftar proyek, riwayat pengalaman organisasi dan magang, latar belakang akademik, serta kanal kontak dan unduhan CV.

## Teknologi yang Digunakan

- **HTML5** (Semantic markup & native `<dialog>` elements)
- **CSS3** (Modular CSS architecture: design tokens, base, layout, navigation, motion, dialog; Light & Dark theme)
- **JavaScript (ES6+)** (Modular runtime: theme switcher, navigation drawer, smooth scroll, works filter, project/certificate/toolkit dialogs, 2D/3D canvas visuals)
- **GSAP (`gsap` v3.12.5 + `ScrollTrigger`)** untuk animasi transisi dan interaksi scroll
- **Vite (`vite` v6.4.5)** sebagai development server dan production bundler
- **esbuild** untuk bundling modul JavaScript ke `js/bundle.js`

## Struktur Proyek

```text
portofolioirfan/
├── css/
│   ├── 01-tokens.css
│   ├── 02-base.css
│   ├── 03-layout.css
│   ├── 04-nav.css
│   ├── 05-motion.css
│   └── 06-dialog.css
├── img/                        # Aset gambar proyek, foto profil, dan sertifikat (.webp)
├── js/
│   ├── main.js                 # Entry point runtime JavaScript
│   ├── bundle.js               # Hasil bundle esbuild dari js/main.js
│   ├── atelier3d.js            # Kanvas 3D interaktif pada bagian entrance
│   ├── mindApparatus.js        # Visualisasi interaktif bagian The Mind
│   ├── toolkitSimulator.js     # Simulator dialog untuk bagian The Toolkit
│   ├── worksFilter.js          # Filter kategori proyek
│   ├── showcase.js             # Dialog detail proyek (dossier)
│   ├── certificate.js          # Dialog pratinjau sertifikat
│   ├── cursor.js               # Kursor kustom & pratinjau sertifikat
│   ├── motion.js               # Animasi GSAP & ScrollTrigger
│   ├── nav.js                  # Navigasi desktop & mobile drawer
│   ├── scroll.js               # Indikator progres scroll & section aktif
│   ├── smoothScroll.js         # Smooth scrolling
│   ├── telemetry.js            # Jam WIB real-time & salin email
│   └── theme.js                # Pengelola tema terang/gelap
├── public/
│   └── cv.pdf
├── CV Muhammad Irfan.pdf       # Berkas CV utama yang ditautkan pada tombol unduh CV
├── index.html                  # Halaman utama website
├── package.json                # Konfigurasi dependensi dan skrip npm
├── package-lock.json
├── vite.config.js              # Konfigurasi Vite
├── .gitignore
└── README.md
```

## Cara Menjalankan Secara Lokal

Pastikan **Node.js** dan **npm** sudah terpasang di sistem Anda.

1. Masuk ke direktori proyek dan pasang dependensi:
   ```bash
   npm install
   ```
2. Jalankan server pengembangan lokal (Vite):
   ```bash
   npm run dev
   ```
   Buka URL lokal yang ditampilkan pada terminal (default: `http://localhost:3000`).
3. Untuk membuat bundle JS dan build produksi ke folder `dist/`:
   ```bash
   npm run build
   ```
4. Untuk meninjau hasil build produksi secara lokal:
   ```bash
   npm run preview
   ```

## Tautan

- **Live Website (Deployment):** https://muhammad-irfan10.vercel.app/
- **GitHub Repository:** https://github.com/MuhammadIrfan1009/portofolioirfan
