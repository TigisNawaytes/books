# CPS Technical & Operational Bookshelf

Portal rak buku untuk koleksi **Quarto Books** PT Cirebon Power Services (PLTU Cirebon Unit 1 — 1 × 660 MW):

- **WTP Technical & Operational Handbook (`P1GB` & `P1PU`)** → <https://tigisnawaytes.github.io/wtp-handbook/>
- **CPS Permit To Work Rules (`CPS-OPR-MP-SOP-603` Rev. 01)** → <https://tigisnawaytes.github.io/ptw-rules/>

## Menambah Buku Baru

1. Buat proyek Quarto Book baru di `~/books/<nama-buku>/` dan publish ke repo GitHub-nya sendiri (`gh-pages`).
2. Salin ikon SVG buku ke `assets/` di folder ini.
3. Tambahkan satu `<article class="book-card">` di `index.html`, lalu `git add . && git commit -m "..." && git push`.
