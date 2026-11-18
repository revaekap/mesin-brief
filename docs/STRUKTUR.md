# Struktur Mesin Brief

Mesin Brief adalah aplikasi web satu halaman untuk membuat brief proyek portofolio, menyiapkan materi publikasi, dan melacak progres pengerjaan. Aplikasi menggunakan HTML, CSS, dan JavaScript tanpa framework atau proses build.

## Pohon repositori

```text
mesin-brief/
├── index.html
├── README.md
└── docs/
    └── STRUKTUR.md
```

- `index.html` adalah titik masuk aplikasi. HTML dan CSS mengatur tampilan, sementara JavaScript sebaris memuat katalog brief, menghasilkan brief dan materi publikasi, serta menjalankan tracker proyek. Tracker mencatat jadwal, progres, tautan hasil, dan rentetan aktivitas.
- `README.md` memuat nama repositori.
- `docs/` berisi dokumentasi repositori, termasuk panduan ini.

## Menjalankan secara lokal

Buka `index.html` di browser, atau jalankan server statis dari akar repositori dengan Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Buka `http://127.0.0.1:8000/`, lalu buat brief dan pilih **Mulai kerjakan brief ini** untuk memasukkannya ke tracker. Saat dibuka secara lokal, tracker menyimpan data di `localStorage` browser. Di lingkungan yang menyediakan layanan `db` dan `user` melalui `window.claude.use`, tracker dapat menggunakan penyimpanan lingkungan tersebut. Koneksi internet diperlukan untuk memuat font dari Google Fonts.
