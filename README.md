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
* **Formulir Pemesanan & Validasi HTML5:** Memuat pilihan lapangan (`<select>`), tanggal bermain (`<input type="date">`), pilihan durasi dan slot jam mulai (`<input type="radio">`), nama lengkap dengan validasi pola huruf (`pattern="\D+"`), alamat email (`<input type="email">`), serta catatan tambahan (`<textarea>`), seluruhnya dilengkapi atribut `required`.
* **Informasi Tarif & Ketentuan:** Panel samping berisi rincian tarif per jam setiap lapangan, biaya sewa raket, dan informasi promo diskon jam pagi (07.00 – 11.00 WIB).
* **Alur Konfirmasi & Modal:** Saat formulir dikirim, muncul tampilan `modal` konfirmasi sebelum menampilkan halaman bukti reservasi beserta kode pemesanan (`PM-7K2QXD`).

### C. Identitas Visual & Teknologi
* **Struktur & Layout:** HTML5 Semantik (`<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<footer>`) dan sistem grid Bootstrap 5 (`container`, `row`, `col-*`).
* **Tipografi & Warna:** Menggunakan font **Fraunces** untuk judul dan **Plus Jakarta Sans** untuk teks isi, dengan palet warna *Forest Green* (`#16302A`), *Ivory* (`#F7F3EA`), *Champagne* (`#CDB88A`), dan aksen *Lime* (`#C9E26E`).

---

## 2. Wireframe (Kerangka Tata Letak)

Tahap *wireframe* (`docs/wireframe/`) merancang struktur tata letak (*low-fidelity*) untuk memetakan hierarki konten dan komponen antarmuka sebelum penerapan warna dan gambar.

### Wireframe Halaman Beranda (Desktop & Mobile)
<table>
  <thead>
    <tr>
      <th align="center">Tampilan Desktop</th>
      <th align="center">Tampilan Mobile</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/wireframe/wireframe-beranda-utama-desktop.svg" alt="Wireframe Beranda Desktop">
      </td>
      <td valign="top" align="center">
        <img src="docs/wireframe/wireframe-beranda-utama-mobile.svg" alt="Wireframe Beranda Mobile">
      </td>
    </tr>
  </tbody>
</table>

### Wireframe Halaman Reservasi, Modal & Konfirmasi
<table>
  <thead>
    <tr>
      <th align="center">Formulir Reservasi (Desktop)</th>
      <th align="center">Modal Konfirmasi</th>
      <th align="center">Bukti Reservasi</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/wireframe/wireframe-reservasi-kosong-desktop.svg" alt="Wireframe Reservasi Desktop">
      </td>
      <td valign="top" align="center">
        <img src="docs/wireframe/wireframe-reservasi-modal-desktop.svg" alt="Wireframe Modal Desktop">
      </td>
      <td valign="top" align="center">
        <img src="docs/wireframe/wireframe-reservasi-konfirmasi-desktop.svg" alt="Wireframe Konfirmasi Desktop">
      </td>
    </tr>
  </tbody>
</table>

---

## 3. Mockup (Desain Visual Akhir)

Tahap *mockup* (`docs/mockup/`) menerapkan identitas visual PadelMate, tipografi, fotografi arena, serta variasi tampilan *Light Mode* dan *Dark Mode*.

### Mockup Halaman Beranda (Light Mode & Dark Mode)
<table>
  <thead>
    <tr>
      <th align="center">Beranda — Light Mode</th>
      <th align="center">Beranda — Dark Mode</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/mockup/mockup-beranda-light.png" alt="Mockup Beranda Light">
      </td>
      <td valign="top" align="center">
        <img src="docs/mockup/mockup-beranda-dark.png" alt="Mockup Beranda Dark">
      </td>
    </tr>
  </tbody>
</table>

### Mockup Halaman & Alur Reservasi
<table>
  <thead>
    <tr>
      <th align="center">Reservasi — Light Mode</th>
      <th align="center">Reservasi — Dark Mode</th>
      <th align="center">Alur Reservasi — Mobile</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top" align="center">
        <img src="docs/mockup/mockup-reservasi-light.png" alt="Mockup Reservasi Light">
      </td>
      <td valign="top" align="center">
        <img src="docs/mockup/mockup-reservasi-dark.png" alt="Mockup Reservasi Dark">
      </td>
      <td valign="top" align="center">
        <img src="docs/mockup/mockup-alur-reservasi-mobile.png" alt="Mockup Alur Reservasi Mobile">
      </td>
    </tr>
  </tbody>
</table>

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

---

## 5. Struktur Direktori Proyek

```text
padelmate/
├── css/
│   └── style.css                          # Stylesheet kustom & tema Light/Dark
├── docs/
│   ├── arsip-lama/                        # Arsip rancangan SVG tahap awal
│   ├── bukti-pengujian/
│   │   ├── tangkapan-layar/               # Screenshot uji desktop, tablet, mobile
│   │   ├── bukti-responsif-beranda.png    # Ringkasan bukti responsif beranda
│   │   └── bukti-responsif-reservasi.png  # Ringkasan bukti responsif reservasi
│   ├── mockup/                            # Desain high-fidelity (PNG)
│   ├── wireframe/                         # Kerangka tata letak low-fidelity (SVG)
│   └── index.html                         # Halaman galeri dokumentasi UI
├── img/                                   # Aset gambar arena, fasilitas, & logo
├── index.html                             # Halaman utama (Beranda)
├── reservasi.html                         # Halaman formulir reservasi lapangan
└── README.md                              # Laporan dokumentasi proyek praktikum