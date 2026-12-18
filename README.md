# Portofolio (video, foto & desain grafis dari Google Drive)

Video (17), foto (10), dan desain grafis (3) diambil langsung dari Google Drive,
jadi tidak ada file media yang perlu di-upload ke Vercel.

## Struktur file
```
portofolio/
├── index.html        ← kerangka halaman + teks (nama, judul, "Tentang")
├── css/style.css     ← semua tampilan: warna, ukuran kartu, jarak, lightbox
└── js/
    ├── data.js       ← DAFTAR KARYA (ID Drive, judul, orientasi). Paling sering diubah
    └── app.js        ← logika: membuat kartu, memisah video vertikal/horizontal, lightbox
```

## Yang biasa diubah
| Mau apa | Buka file | Cari |
|---|---|---|
| Ganti nama, teks pembuka, "Tentang", footer | `index.html` | `Nama Kamu`, `class="hero"`, `id="tentang"` |
| Ganti warna | `css/style.css` | blok `:root` paling atas |
| Ubah ukuran kartu / jumlah kolom | `css/style.css` | `.grid.land`, `.grid.port`, `.grid.sq` |
| Tambah / hapus karya | `js/data.js` | `VIDEOS`, `PHOTOS`, `DESIGNS` |
| Ganti judul karya | `js/data.js` | tambahkan `title: "Judul"` di baris karya |
| Paksa video jadi vertikal / horizontal | `js/data.js` | tambahkan `orient: "p"` atau `orient: "l"` |
| Kualitas gambar thumbnail / besar | `js/app.js` | angka `640` dan `2000` pada `thumb(...)` |
| Tambah section baru (mis. "Kontak") | `index.html` + `css/style.css` | salin blok `<section>` yang ada, dan tambah link di `<nav>` |

Menambah karya: salin ID file dari tautan Drive
(`https://drive.google.com/file/d/ID_FILE/view`) lalu tambahkan satu baris:
```js
{ id: "ID_FILE", title: "Judul Karya" },
```

## Menjalankan
- **Lokal:** klik dua kali `index.html` (butuh internet karena media dari Drive).
- **Vercel:** buka vercel.com/new lalu seret folder `portofolio` ini. Tidak perlu pengaturan build.

## Syarat agar media tampil
Semua file di Drive harus bisa dibuka lewat tautan:
- Klik kanan folder "Portofolio" di Drive, pilih Bagikan, lalu atur akses umum ke
  **"Siapa saja yang memiliki link"** (peran: Pelihat). Folder "Foto" di dalamnya ikut mengikuti.
- Tes di jendela penyamaran. Kalau media tidak muncul, aksesnya belum terbuka.

## Catatan
- Perlu internet untuk melihat video dan foto (tidak bisa offline).
- Video dipisah vertikal/horizontal dengan membaca bentuk thumbnail-nya.
- Video yang baru di-upload kadang butuh beberapa menit sebelum bisa diputar di Drive.
- Jika file Drive dihapus, dipindah, atau aksesnya dicabut, media itu akan hilang dari halaman.
