# Junctify

**Junctify** adalah aplikasi berbasis web untuk menganalisis tingkat kepuasan mahasiswa terhadap fasilitas Junction Kampus 1 UKRIDA menggunakan metode **Simple Additive Weighting (SAW)**.

## Tentang Proyek

Junctify dikembangkan untuk membantu proses pengumpulan, pengolahan, dan analisis data kuesioner mengenai kepuasan mahasiswa terhadap fasilitas kampus.

Aplikasi ini menyajikan hasil analisis dalam bentuk dashboard, peringkat fasilitas, serta saran dan masukan dari responden.

## Fitur Utama

- **Dashboard:** Menampilkan ringkasan hasil survei dan visualisasi tingkat kepuasan fasilitas.
- **Data Kuesioner:** Menampilkan data tanggapan yang dikumpulkan dari responden.
- **Hasil SAW:** Menampilkan hasil perhitungan dan peringkat fasilitas berdasarkan metode SAW.
- **Saran Responden:** Menampilkan kritik, saran, dan foto pendukung dari responden.
- **Sinkronisasi Spreadsheet:** Mengambil data terbaru dari Google Spreadsheet.
- **Autentikasi Admin:** Membatasi akses halaman pengelolaan melalui login administrator.

## Teknologi yang Digunakan

- React
- TypeScript
- Vite
- Tailwind CSS
- Supabase
- Google Sheets dan Google Apps Script

## Metode Analisis

Junctify menggunakan metode **Simple Additive Weighting (SAW)** untuk membantu menentukan peringkat fasilitas berdasarkan kriteria penilaian yang telah ditentukan.

Hasil perhitungan digunakan untuk memberikan gambaran mengenai fasilitas yang perlu mendapatkan perhatian dan peningkatan kualitas.

## Menjalankan Proyek

Pastikan Node.js sudah terpasang.

1. Clone repository:

   ```bash
   git clone URL_REPOSITORY
   ```

2. Masuk ke folder proyek:

   ```bash
   cd Analisis-Kepuasan-Fasilitas-Junction-Kampus-1
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Jalankan aplikasi:

   ```bash
   npm run dev
   ```

5. Build aplikasi:

   ```bash
   npm run build
   ```

## Konfigurasi Environment

Buat file `.env.local` dan sesuaikan variabel berikut dengan konfigurasi proyek:

```env
VITE_PUBLIC_SHEETS_API_URL=
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

Jangan mengunggah file `.env.local` atau Supabase Secret Key ke repository publik.

## Pengembangan

Junctify merupakan proyek pengembangan aplikasi web untuk analisis kepuasan fasilitas kampus di UKRIDA.

