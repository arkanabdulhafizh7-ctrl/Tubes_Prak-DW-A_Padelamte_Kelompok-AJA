# PadelMate — Website Informasi & Reservasi Lapangan Padel

**PadelMate** adalah website informasi klub olahraga dan simulasi reservasi lapangan padel modern yang berlokasi di Jagakarsa, Jakarta Selatan. Website ini dikembangkan sebagai laporan praktikum Desain Web menggunakan **HTML5 semantik**, **CSS3 eksternal (`css/style.css`)**, serta **Bootstrap 5** tanpa JavaScript eksternal, melalui tahapan perancangan **Wireframe**, **Mockup**, hingga **Implementasi Website Responsif**.

---

## Anggota Kelompok (Kelompok AJA)

| No | Nama Lengkap | NPM |
| :--: | :--- | :---: |
| 1 | Farid Zhahir Muttaqin | 4525210105 |
| 2 | Arkan Abdul Hafizh | 4525210137 |
| 3 | Ratu Annisaa Nabila Meysun | 4525210063 |
| 4 | Nazwa Aulia Hanifa | 4525210053 |

---

## 1. Penjelasan Website

Website **PadelMate** terdiri dari dua halaman utama yang saling terintegrasi dan mendukung mode tampilan terang (*Light Mode*) serta mode gelap (*Dark Mode*):

### A. Halaman Beranda (`index.html`)
* **Navigasi & Pengaturan Tema:** Menggunakan komponen `navbar` Bootstrap 5 dengan menu navigasi responsif serta tombol pengalih tema terang/gelap berbasis CSS.
* **Hero Section & Banner Promo:** Menampilkan identitas visual klub, tombol navigasi cepat menuju halaman reservasi, informasi ringkas fasilitas, dan komponen `alert` promo member baru.
* **Katalog Lapangan & Fasilitas:** Menampilkan pilihan arena (*Indoor Arena A*, *Indoor Arena B*, *Outdoor Sky Court*) beserta fasilitas pendukung (*Pro Shop* dan *Lounge*) dalam bentuk komponen `card` dengan panel rincian spesifikasi dan tarif sewa.
* **Alur Reservasi & Tata Tertib:** Menyajikan langkah-langkah pemesanan lapangan secara terurut (`<ol>`) dan tata tertib bermain di area klub (`<ul>`).
* **FAQ & Lokasi Arena:** Menyediakan daftar pertanyaan yang sering diajukan (*accordion* interaktif) serta informasi alamat, jam operasional (07.00 – 23.00 WIB), dan peta lokasi di Jl. Srengseng Sawah, Jagakarsa, Jakarta Selatan.

### B. Halaman Reservasi (`reservasi.html`)
* **Formulir Pemesanan & Validasi HTML5:** Memuat pilihan lapangan (`<select>`), tanggal bermain (`<input type="date">`), pilihan durasi dan slot jam mulai (`<input type="radio">`), nama lengkap dengan validasi pola (`pattern="\D+"`), alamat email (`<input type="email">`), serta catatan tambahan (`<textarea>`), seluruhnya dilengkapi atribut `required`. Slot tersedia, terisi, dan dipilih ditampilkan langsung di formulir.
* **Informasi Tarif & Ketentuan:** Panel statis “Informasi Tarif” menampilkan tarif per lapangan, biaya sewa raket, serta promo diskon jam pagi (07.00–11.00 WIB); tidak ada panel ringkasan harga yang berubah saat formulir diisi.
* **Alur Konfirmasi & Modal:** Pengiriman formulir membuka modal konfirmasi berbasis target CSS, lalu tautannya menampilkan bukti reservasi dengan kode simulasi tetap (`PM-7K2QXD`). Data booking tidak disimpan ke server.

### C. Identitas Visual & Teknologi
* **Struktur & Layout:** HTML5 Semantik (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>`) dan sistem grid Bootstrap 5 (`container`, `row`, `col-*`).
* **Tipografi & Warna:** Menggunakan font **Fraunces** untuk judul dan **Plus Jakarta Sans** untuk teks isi, dengan palet warna *Forest Green* (`#16302A`), *Ivory* (`#F7F3EA`), *Champagne* (`#CDB88A`), dan aksen *Lime* (`#C9E26E`).

---

## 2. Wireframe (Kerangka Tata Letak)

Tahap *wireframe* (`docs/wireframe/`) menampilkan struktur informasi dan hierarki tata letak dalam format grayscale untuk desktop, tablet, dan mobile.

### Wireframe Halaman Beranda

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/wireframe/01-beranda-desktop-wireframe.svg" alt="Wireframe beranda desktop" width="280"> | <img src="docs/wireframe/01-beranda-tablet-wireframe.svg" alt="Wireframe beranda tablet" width="280"> | <img src="docs/wireframe/01-beranda-mobile-wireframe.svg" alt="Wireframe beranda mobile" width="280"> |

### Wireframe Halaman Reservasi

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/wireframe/02-reservasi-desktop-wireframe.svg" alt="Wireframe reservasi desktop" width="280"> | <img src="docs/wireframe/02-reservasi-tablet-wireframe.svg" alt="Wireframe reservasi tablet" width="280"> | <img src="docs/wireframe/02-reservasi-mobile-wireframe.svg" alt="Wireframe reservasi mobile" width="280"> |

### Wireframe Konfirmasi Reservasi Berhasil

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/wireframe/03-konfirmasi-berhasil-desktop-wireframe.svg" alt="Wireframe konfirmasi desktop" width="280"> | <img src="docs/wireframe/03-konfirmasi-berhasil-tablet-wireframe.svg" alt="Wireframe konfirmasi tablet" width="280"> | <img src="docs/wireframe/03-konfirmasi-berhasil-mobile-wireframe.svg" alt="Wireframe konfirmasi mobile" width="280"> |

### Wireframe Modal Konfirmasi

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/wireframe/04-modal-konfirmasi-desktop-wireframe.svg" alt="Wireframe modal konfirmasi desktop" width="280"> | <img src="docs/wireframe/04-modal-konfirmasi-tablet-wireframe.svg" alt="Wireframe modal konfirmasi tablet" width="280"> | <img src="docs/wireframe/04-modal-konfirmasi-mobile-wireframe.svg" alt="Wireframe modal konfirmasi mobile" width="280"> |

---

## 3. Mockup (Desain Visual Akhir)

Tahap *mockup* (`docs/mockup/`) menerapkan identitas visual PadelMate, warna, tipografi, dan komponen desain akhir pada desktop, tablet, dan mobile.

### Mockup Halaman Beranda

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/mockup/01-beranda-desktop-mockup.svg" alt="Mockup beranda desktop" width="280"> | <img src="docs/mockup/01-beranda-tablet-mockup.svg" alt="Mockup beranda tablet" width="280"> | <img src="docs/mockup/01-beranda-mobile-mockup.svg" alt="Mockup beranda mobile" width="280"> |

### Mockup Halaman Reservasi

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/mockup/02-reservasi-desktop-mockup.svg" alt="Mockup reservasi desktop" width="280"> | <img src="docs/mockup/02-reservasi-tablet-mockup.svg" alt="Mockup reservasi tablet" width="280"> | <img src="docs/mockup/02-reservasi-mobile-mockup.svg" alt="Mockup reservasi mobile" width="280"> |

### Mockup Konfirmasi Reservasi Berhasil

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/mockup/03-konfirmasi-berhasil-desktop-mockup.svg" alt="Mockup konfirmasi desktop" width="280"> | <img src="docs/mockup/03-konfirmasi-berhasil-tablet-mockup.svg" alt="Mockup konfirmasi tablet" width="280"> | <img src="docs/mockup/03-konfirmasi-berhasil-mobile-mockup.svg" alt="Mockup konfirmasi mobile" width="280"> |


### Mockup Modal Konfirmasi

| Desktop | Tablet | Mobile |
| :---: | :---: | :---: |
| <img src="docs/mockup/04-modal-konfirmasi-desktop-mockup.svg" alt="Mockup modal konfirmasi desktop" width="280"> | <img src="docs/mockup/04-modal-konfirmasi-tablet-mockup.svg" alt="Mockup modal konfirmasi tablet" width="280"> | <img src="docs/mockup/04-modal-konfirmasi-mobile-mockup.svg" alt="Mockup modal konfirmasi mobile" width="280"> |

---

## 4. Hasil Implementasi Website & Pengujian Responsif

Berikut hasil akhir implementasi kode HTML5, CSS3, dan Bootstrap 5 yang telah diuji pada tampilan **Desktop**, **Tablet**, dan **Smartphone/Mobile** (`docs/bukti-pengujian/`):

### A. Tampilan Hasil Implementasi Halaman Beranda
<table>
  <thead>
    <tr>
      <th align="center">Beranda Desktop (Light)</th>
      <th align="center">Beranda Desktop (Dark)</th>
      <th align="center">Detail Lapangan &amp; FAQ</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/tangkapan-layar/beranda-utama-light-desktop.jpg" alt="Hasil Beranda Light Desktop">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/tangkapan-layar/beranda-utama-dark-desktop.jpg" alt="Hasil Beranda Dark Desktop">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/tangkapan-layar/beranda-detail-terbuka-light-desktop.jpg" alt="Hasil Detail Lapangan">
      </td>
    </tr>
  </tbody>
</table>

### B. Tampilan Hasil Implementasi Alur Reservasi
<table>
  <thead>
    <tr>
      <th align="center">Form Reservasi</th>
      <th align="center">Modal Konfirmasi</th>
      <th align="center">Halaman Bukti Booking</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/tangkapan-layar/reservasi-kosong-light-desktop.jpg" alt="Hasil Form Reservasi">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/tangkapan-layar/reservasi-modal-light-desktop.jpg" alt="Hasil Modal Konfirmasi">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/tangkapan-layar/reservasi-konfirmasi-light-desktop.jpg" alt="Hasil Bukti Konfirmasi">
      </td>
    </tr>
  </tbody>
</table>

### C. Ringkasan Pengujian Responsivitas (Desktop, Tablet & Mobile)
<table>
  <thead>
    <tr>
      <th align="center">Responsivitas Halaman Beranda</th>
      <th align="center">Responsivitas Halaman Reservasi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/bukti-responsif-beranda.png" alt="Bukti Responsif Beranda">
      </td>
      <td valign="top" align="center">
        <img src="docs/bukti-pengujian/bukti-responsif-reservasi.png" alt="Bukti Responsif Reservasi">
      </td>
    </tr>
  </tbody>
</table>

## link figma : https://www.figma.com/design/VbiTBNoEKm0rNURmXixL7L/padlemate?node-id=1-2&t=xIirtl6zl0duMRBe-1

---

## 5. Struktur Direktori Proyek

```text
Tubes_Prak-DW-A_Padelamte_Kelompok-AJA/
├── css/
│   └── style.css                          # Stylesheet kustom & tema Light/Dark
├── docs/
│   ├── bukti-pengujian/
│   │   ├── tangkapan-layar/               # Screenshot uji desktop, tablet, mobile
│   │   ├── bukti-responsif-beranda.png    # Ringkasan bukti responsif beranda
│   │   └── bukti-responsif-reservasi.png  # Ringkasan bukti responsif reservasi
│   ├── mockup/
│   │   ├── 01-beranda-{desktop,tablet,mobile}-mockup.svg
│   │   ├── 02-reservasi-{desktop,tablet,mobile}-mockup.svg
│   │   ├── 03-konfirmasi-berhasil-{desktop,tablet,mobile}-mockup.svg
│   │   └── 04-modal-konfirmasi-{desktop,tablet,mobile}-mockup.svg
│   └── wireframe/
│       ├── 01-beranda-{desktop,tablet,mobile}-wireframe.svg
│       ├── 02-reservasi-{desktop,tablet,mobile}-wireframe.svg
│       ├── 03-konfirmasi-berhasil-{desktop,tablet,mobile}-wireframe.svg
│       └── 04-modal-konfirmasi-{desktop,tablet,mobile}-wireframe.svg
├── img/
│   ├── fasilitas-olahraga.jpg
│   ├── lapangan-indoor-a.jpg
│   ├── lapangan-indoor-b.jpg
│   ├── lapangan-outdoor.jpg
│   ├── padel-player-gemma.png
│   ├── padelmate-hero-logo.svg
│   └── pro-shop-olahraga.jpg
├── index.html                             # Halaman utama (Beranda)
├── reservasi.html                         # Halaman formulir reservasi lapangan
├── README.md                              # Laporan dokumentasi proyek praktikum
└── .git/                                  # Metadata repository Git
```
