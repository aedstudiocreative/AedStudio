# Aed Studio Creative

Suite produktivitas media, dokumen, dan utilitas AI serbaguna (**627 alat**) yang berjalan ringan, cepat, hemat RAM, dan **100% di sisi klien** (berkas Anda diproses langsung di browser maupun aplikasi Android tanpa diunggah ke server pihak ketiga).

- **Situs Web Resmi**: `https://aedstudio.vercel.app`
- **Identitas & Watermark Universal**: `AED STUDIO CREATIVE`
- **Kontak Resmi**: `aedstudiocreative@gmail.com`

---

## Fitur Utama & Kategori Alat (627 Alat)

| Kategori | Jumlah Alat | Contoh Fitur Unggulan |
| --- | :---: | --- |
| **Alat Video** | **108** | Studio Visualizer Video (240+ efek audio-reaktif), Konversi WebM/MOV/MKV/AVI ke **MP4 H.264 Universal** (durasi & metadata kompatibel penuh dengan WhatsApp dan semua perangkat), MP3 ke MP4, Kompresi, Potong, Gabung, Flip/Rotate, GIF Animasi, dan Watermark Video |
| **Alat Audio** | **104** | Penghapus Vokal Karaoke, Pembuat Nada Dering & Ekstrak Audio MP3/WAV, Pengubah Pitch/Tempo, Normalisasi Volume, Noise Gate, Kompresor Audio, Gabung & Potong MP3 |
| **Alat Gambar** | **105** | **Image Timemark GPS** (alamat lengkap jalan/kecamatan/kota/kode pos + koordinat GPS + cap waktu), Ubah Ukuran, Kompresi WebP/JPG/PNG, Hapus Latar Belakang, Upscale, Crop, Kolase, & Filter Foto |
| **Alat PDF & Scan** | **103** | **Scan Kamera/Dokumen ke PDF** (filter B&W dokumen tajam), Gabung PDF, Pisah Halaman, Kompresi PDF, Konversi PDF ke JPG/PNG & sebaliknya, Putar, Nomor Halaman, dan Watermark PDF |
| **WPS & Adobe Suite** | **103** | Generator & Konversi Dokumen **WPS** (DOCX, XLSX, TXT, Invoice/Nota, Slip Gaji, Surat Resmi) serta Utilitas Gaya **Adobe** (e-Sign Tanda Tangan Digital, Preset Warna Foto/LUT, Stempel Dokumen, Koreksi Tone) |
| **AI & Utilitas** | **104** | Peringkas Teks & Catatan, Generator Caption/Skrip Media Sosial, Penerjemah Cerdas, Pembuat QR Code Artistik, Utilitas Teks/JSON/Format Data, dan Asisten Produktivitas |

### Keunggulan Teknis
- **MP4 Universal Siap Putar & Share**: Encoding video memakai WebCodecs (`VideoEncoder`) & `mp4-muxer` dengan header durasi (`mvhd`/`trak`) yang akurat sehingga tidak terbaca 0 detik saat dikirim ke WhatsApp atau diputar di perangkat mobile/desktop.
- **Ramah RAM & Ringan**: Chunk JS dipisah per workspace (*lazy loading*), pembersihan memori `Blob`/`ObjectURL` otomatis, dan mendukung mode Gelap & Terang.
- **Pengalaman Mobile & Android APK**:
  - Gestur **tarik untuk menyegarkan** (*pull-to-refresh*) di beranda.
  - Klik logo/judul untuk langsung kembali ke beranda.
  - Penanganan tombol **Kembali** (*hardware back button*) dengan dialog konfirmasi keluar di APK.
  - Penyimpanan file native Android via **MediaStore** (`Pictures/AedStudio`, `Movies/AedStudio`, `Music/AedStudio`, `Download/AedStudio`) dilengkapi tombol **Buka / Bagikan**.
- **Siap PWA & SEO**: Mendukung instalasi PWA offline (`manifest.webmanifest`, service worker), `ads.txt`, `robots.txt`, dan `sitemap.xml`.

---

## Teknologi yang Digunakan

- **Frontend**: React 19, TypeScript, Vite 8, Tailwind CSS v4, Lucide Icons, Motion
- **Pemrosesan Media & Dokumen Sisi Klien**:
  - Video: `mp4-muxer`, `webm-muxer`, WebCodecs API, HTML5 Canvas 2D
  - Audio: `@breezystack/lamejs`, `@audio/encode-aac`, Web Audio API
  - Dokumen & Arsip: `pdf-lib`, `jszip`, `qrcode`
- **Backend Opsional / AI Proxy**: Express + `@google/genai` (`server.ts`)
- **Mobile Wrapper**: Capacitor 6 Android + Plugin Native `AedSaver`

---

## Struktur Proyek

```text
├── .github/workflows/
│   ├── build-apk.yml          # Workflow GitHub Actions untuk kompilasi Android APK
│   └── deploy-pages.yml       # Workflow GitHub Actions untuk deploy ke GitHub Pages
├── public/                    # Aset statis, ikon PWA, ads.txt, robots.txt, sitemap.xml
├── src/
│   ├── components/
│   │   ├── workspaces/        # Ruang kerja khusus (Visualizer, Video, Audio, Gambar, PDF, WPS/Adobe, AI)
│   │   ├── Navbar.tsx         # Navigasi atas & tombol kembali ke beranda
│   │   ├── MenuDrawer.tsx     # Laci kategori & pencarian cepat 627 alat
│   │   ├── ToolModal.tsx      # Dialog ruang kerja alat
│   │   ├── LegalPagesModal.tsx# Halaman Tentang, Privasi, Ketentuan, dan Kontak
│   │   └── Footer.tsx         # Footer ringkas & tautan kebijakan resmi
│   ├── data/
│   │   ├── toolsData.ts       # Katalog alat inti
│   │   └── extendedToolsData.ts # Katalog ratusan alat tambahan di 6 kategori
│   └── utils/                 # Engine pemrosesan video/audio/gambar/PDF/WPS & bridge Android
├── BUILD_APK_DAN_PAGES.md     # Panduan ringkas deploy Vercel, GitHub Pages, & APK
├── capacitor.config.json      # Konfigurasi Capacitor Android (com.aedstudio.creative)
├── vercel.json                # Konfigurasi routing & header Vercel
├── server.ts                  # Server Express (dev & proxy API opsional)
└── package.json
```

---

## Menjalankan di Lokal (Development)

### Prasyarat
- Node.js versi **20** atau **22** (disarankan v22)
- npm

### Instalasi & Menjalankan
```bash
npm install --legacy-peer-deps
npm run dev
```
Aplikasi akan berjalan di `http://localhost:3000`.

Jika menggunakan fitur AI berbasis server, salin `.env.example` menjadi `.env` dan isi variabel lingkungan yang diperlukan.

---

## Skrip Build Tersedia

| Perintah | Deskripsi |
| --- | --- |
| `npm run dev` | Menjalankan server pengembangan Vite + Express di port `3000` |
| `npm run build` | Membangun bundel produksi untuk **Vercel** ke folder `dist/` |
| `npm run build:pages` | Membangun bundel statis dengan base path relatif (`./`) untuk **GitHub Pages** |
| `npm run build:apk` | Membangun bundel offline tanpa Service Worker PWA untuk **Capacitor Android APK** |
| `npm run lint` | Menjalankan pemeriksaan tipe TypeScript (`tsc --noEmit`) |

---

## Panduan Deploy & Build APK

Detail langkah demi langkah untuk:
1. **Deploy ke Vercel** (`aedstudio.vercel.app`)
2. **Deploy otomatis ke GitHub Pages** (`.github/workflows/deploy-pages.yml`)
3. **Build Android APK otomatis lewat GitHub Actions** (`.github/workflows/build-apk.yml`) maupun **manual via Android Studio**

tersedia lengkap pada berkas **[BUILD_APK_DAN_PAGES.md](./BUILD_APK_DAN_PAGES.md)**.

---

## Lisensi & Kontak

© Aed Studio Creative — Seluruh hak cipta dilindungi.  
Pertanyaan, masukan, atau laporan kendala teknis: **aedstudiocreative@gmail.com**
