# Portfolio 2024

Portofolio statis pertama: profil, dua proyek, dan form kontak. Dibuat dengan Bootstrap 5.1 dan AOS untuk animasi saat scroll, tanpa build.

Buka `index.html` langsung di browser, atau jalankan lewat Docker:

```sh
docker build -t portfolio-2024 .
docker run -d --name portfolio-2024 -p 8096:80 portfolio-2024
```

Halamannya ada di http://localhost:8096.

Form kontak mengirim isinya ke Google Sheet lewat Google Apps Script (URL-nya di `index.html`). Pesan yang dikirim dari salinan lokal juga masuk ke sheet itu.

Sumber landing page SMKN 5 sudah tidak ada, jadi kartunya hanya berisi screenshot tanpa link.
