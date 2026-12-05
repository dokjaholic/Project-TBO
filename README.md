# CompLexity.px — Computational Complexity Web Presentation

Website edukasi bertema retro pixel pastel menggunakan palet warna pilihan:
- `#FFF8E7` (Cream Background)
- `#930500` (Deep Crimson — Teks, Border, & Pixel Shadow)
- `#9588EA` (Soft Lavender — Aksen Kartu & Tombol)
- `#F2AEBC` (Pastel Pink — Aksen Lanskap & Sorotan)

## Struktur Folder
- `index.html` — **Halaman 1**: Judul materi "(3) Computational Complexity", ilustrasi pixel art, dan kartu profil presenter.
- `video.html` — **Halaman 2**: Panggung pemutar video (mendukung upload langsung file `.mp4` lokal maupun link YouTube).
- `material.html` — **Halaman 3**: Penjabaran lengkap seluruh sub-materi beserta simulator pertumbuhan Big-O dan diagram Venn kelas kompleksitas.
- `style.css` — File styling utama (mudah diubah warna atau font-nya di bagian `:root`).
- `assets/` — Folder tempat menaruh file video (`.mp4`) atau foto profil Anda.

## Cara Mengubah Konten
1. **Mengubah Profil (Halaman 1):** Buka `index.html`, cari bagian `id="profile"`, lalu ganti nama, NIM, atau ganti elemen `<svg>` avatar dengan `<img src="assets/foto.jpg" ...>`.
2. **Menaruh Video Permanen (Halaman 2):** Taruh file video Anda ke dalam folder `assets/` (misalnya `assets/presentasi.mp4`), lalu buka `video.html` dan aktifkan tag `<video controls src="assets/presentasi.mp4"></video>` di dalam `#videoContainer`.
3. **Menambah/Mengedit Materi (Halaman 3):** Buka `material.html` dan edit teks di dalam masing-masing `<section class="material-section">`.
