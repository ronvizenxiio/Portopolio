# Portofolio Koboi 🤠

Portofolio interaktif bertema duel koboi. Satu file `index.html`, tanpa framework dan tanpa proses build.

## Mengisi konten
Buka `index.html`, cari blok `const D = {...}` di bagian atas `<script>`, lalu ganti nama, deskripsi, projek, kegiatan, tugas kuliah, serta link YouTube dan Instagram.

Untuk foto: simpan fotomu sebagai `assets/foto.jpg`, lalu isi `photo:"assets/foto.jpg"`.

## Publikasi dengan GitHub Pages
1. Buat repository baru di GitHub, misalnya `portfolio` (Public).
2. Dari folder ini jalankan:
   ```bash
   git init
   git add .
   git commit -m "Portofolio pertama"
   git branch -M main
   git remote add origin https://github.com/USERNAME/portfolio.git
   git push -u origin main
   ```
3. Di GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. Tunggu 1–2 menit. Situsmu aktif di `https://USERNAME.github.io/portfolio/`.

Tips: kalau repository diberi nama `USERNAME.github.io`, alamatnya langsung `https://USERNAME.github.io/`.
