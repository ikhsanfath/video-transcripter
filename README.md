# Transkrip Emosi

Transkrip video/audio dengan timestamp, emosi narator, tag suara ElevenLabs, dan prompt untuk membuat video serupa. Satu file HTML, memakai Gemini API.

## Deploy ke GitHub Pages
1. Buat repo baru `transkrip-emosi` di github.com/new (Public).
2. Add file > Upload files, unggah `index.html` dan `README.md`, lalu Commit.
3. Settings > Pages > Source: Deploy from a branch > `main` / root > Save.
4. Buka https://ikhsanfath.github.io/transkrip-emosi/

## Pakai
Tempel API key dari aistudio.google.com, pilih file, klik Transkrip sekarang.

## Catatan
- Jangan menulis API key di dalam kode.
- Audio dipotong per 5 menit. File sangat besar bisa membuat browser kehabisan memori.
- Timestamp dan emosi adalah perkiraan model, cek ulang sebelum dipakai.
