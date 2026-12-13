# YT2MP3

Converter YouTube ke MP3 buat background musik no copyright / Creative Commons.
Publik, gratis, semua di GitHub:

- **Halaman**: https://perasyudha.github.io/yt2mp3/ (GitHub Pages)
- **Mesin convert**: GitHub Actions (`.github/workflows/convert.yml`)

## Cara pakai

1. Buka https://perasyudha.github.io/yt2mp3/
2. Tempel link YouTube, pilih kualitas, klik Convert.
3. Tab GitHub kebuka dengan issue terisi — klik **Submit new issue**
   (butuh akun GitHub gratis).
4. Tunggu 1–2 menit. Link download MP3 muncul sebagai komentar di issue itu,
   issue otomatis ditutup. File juga tersimpan di release `mp3`.

Batas durasi 30 menit per video. Judul issue formatnya
`[convert] <url> <128|192|320>` — bisa juga bikin issue manual dengan format itu.

## Backend lokal (opsional)

Folder `backend/` berisi server FastAPI + yt-dlp buat convert tanpa issue.
Jalanin `python app.py`, lalu isi `http://localhost:7860` di
"Pengaturan backend" pada halaman converter.

Pakai hanya buat audio yang memang boleh dipakai ulang
(no copyright / Creative Commons / punya sendiri).
