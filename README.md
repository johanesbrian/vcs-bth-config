# vcs-bth-config

Setting Linphone untuk Virtual Customer Service (kiosk digital signage) di Bandara Batam.

Panggilan: **signage → tablet operator**, lewat server SIP lokal. **Setting final yang dipakai: tablet `tablet-720-vp8.xml` + ketiga signage `signage.xml`.** Video operator dikirim 720p dengan codec **VP8**, karena chip H264 di signage menimbulkan kedip hijau di 720p. H265 dan AV1 dimatikan, karena signage tidak bisa memutarnya dan layar jadi hitam.

## File

| File | Dipasang di | Isi |
|---|---|---|
| `tablet-720-vp8.xml` | Tablet operator (Redmi Pad 2 Pro) | **Dipakai.** Kirim 720p via VP8, maksimal 1000 kbps. Tanpa kedip hijau |
| `tablet.xml` | Tablet operator | Kirim 720p via H264. Kedip hijau sesekali di signage. Jangan dipakai kecuali box signage sudah diganti |
| `signage.xml` | Digital signage | Kirim VGA (640×480), maksimal 800 kbps |
| `tablet-vga.xml` | Tablet operator | Kirim VGA (480×640), maksimal 1000 kbps. Gambar kurang tajam tapi **paling aman dari kedip hijau** (kondisi awal, sebelum 720p, tidak ada kedip hijau). Cadangan terakhir kalau `tablet-720-vp8.xml` bermasalah |

Signage sengaja dibuat VGA. Kalau signage juga kirim 720p, chip-nya kewalahan dan layar sering berkedip hijau.

## URL provisioning

Tablet:
```
https://raw.githubusercontent.com/johanesbrian/vcs-bth-config/main/tablet-720-vp8.xml
```

Signage:
```
https://raw.githubusercontent.com/johanesbrian/vcs-bth-config/main/signage.xml
```

Tablet versi VGA (tanpa kedip hijau):
```
https://raw.githubusercontent.com/johanesbrian/vcs-bth-config/main/tablet-vga.xml
```

Catatan: resolusi 600×800 (svga) **tidak didukung kamera tablet**. Video operator jadi tidak terkirim sama sekali (statistik ↑ 0x0), jadi jangan dipakai.

## Cara pasang (Linphone 6)

1. Screenshot dulu setting akun SIP (username, server, password) untuk cadangan.
2. Buka Linphone → ☰ → **Settings** → **Advanced settings**.
3. Paste URL yang sesuai di **Remote provisioning URL**, lalu tap **Download & apply**.
4. Force stop Linphone (App info → Force stop), lalu buka lagi.
5. Telepon dari signage ke tablet. Di tablet, tap **ikon sinyal (kanan atas)** untuk membuka statistik. Hasil yang benar:
   - Codec: **VP8**
   - Resolution: **↑ 720×1280, ↓ 640×480**
   - Bandwidth ↑ sekitar **1000 kbps**
   - Loss rate **0%**
6. Kalau semua sudah sesuai, **kosongkan lagi kolom Remote provisioning URL** di kedua perangkat. Setting tetap tersimpan, dan perangkat jadi tidak bergantung pada internet atau GitHub.

## Tips di lokasi

- Sambungkan signage pakai **kabel LAN** kalau bisa, atau Wi-Fi 5 GHz.
- Beri **lampu yang cukup di depan operator**. Ruangan gelap membuat kamera turun ke ~15 fps dan video terlihat patah-patah.
- Telepon tidak butuh internet selama tablet dan signage masih satu jaringan lokal dengan server SIP.
