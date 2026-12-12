# Slideshow Signage VCS Hang Nadim — Cara Pasang

Isi paket:
- `index.html` — pemutar slideshow (bisa jalan tanpa internet)
- `slides/` — folder untuk PNG hasil download dari Canva

## 1. Download slide dari Canva
1. Buka desain **vcs-bth** di Canva → **Bagikan → Unduh**.
2. Jenis file **PNG**, pilih **semua halaman**, lalu unduh (hasilnya file ZIP).
3. Ekstrak, lalu ubah nama file sesuai urutan halaman: `1.png` (utama), `2.png` (info), `3.png` (Wi-Fi), `4.png` (Natal), `5.png` (Tahun Baru), `6.png` (Imlek), `7.png` (Idulfitri), `8.png` (Iduladha), `9.png` (HUT RI).
4. Masukkan semuanya ke folder `slides/`.

## 2. Isi alamat tablet operator
Buka `index.html` dengan editor teks, lalu ubah baris:
```
CALL_URI: "sip:222@192.168.1.10",
```
Ganti `222` dan IP dengan alamat SIP tablet operator (lihat di Linphone tablet, bagian akun, formatnya `sip:NOMOR@IP`).

## 3. Salin ke signage
Salin folder ini (index.html + slides) ke penyimpanan signage, misalnya `Download/vcs-slideshow/`.

## 4. Jalankan dengan Fully Kiosk Browser
1. Install **Fully Kiosk Browser** dari Play Store di signage.
2. Start URL: `file:///sdcard/Download/vcs-slideshow/index.html`
3. Aktifkan: jalan otomatis saat signage menyala, layar penuh, layar selalu menyala.
4. Aktifkan fitur yang mengembalikan Fully ke depan setelah tidak ada aktivitas beberapa detik, supaya setelah telepon selesai layar kembali ke slideshow (fitur ini ada di versi PLUS berbayar).

## 5. Atur tombol (wajib dites)
1. Buka `index.html?test` di Fully.
2. Tekan tombol KANAN, catat `code`-nya. Tekan tombol KIRI, catat juga.
3. Isi di `index.html`:
```
CALL_KEYS: ["kode tombol kanan"],
HANGUP_KEYS: ["kode tombol kiri"],
```
4. Kembali ke `index.html` biasa, tekan tombol kanan: Linphone harus terbuka dan menelepon tablet operator.
   Kalau Linphone tidak menelepon, kabari — cara membuka Linphone dari halaman perlu disesuaikan.

## Tanggal hari raya
Slide hari raya hanya tampil di sekitar tanggalnya (atur di bagian `SLIDES`).
Tanggal Imlek, Idulfitri, dan Iduladha 2027 sudah diisi sesuai SKB 3 Menteri. **Perbarui setiap tahun.**
Slide Wi-Fi dimatikan (`enabled: false`) sampai nama Wi-Fi diisi di Canva.
