# vcs-bth-config

Setting Linphone untuk Virtual Customer Service (kiosk digital signage) di Bandara Batam.

Panggilan: **signage → tablet operator**, lewat server SIP lokal. Codec video: **H264** (H265 dan AV1 dimatikan, karena signage tidak bisa memutarnya dan layar jadi hitam).

## File

| File | Dipasang di | Isi |
|---|---|---|
| `tablet.xml` | Tablet operator (Redmi Pad 2 Pro) | Kirim 720p, maksimal 1000 kbps |
| `signage.xml` | Digital signage | Kirim VGA (640×480), maksimal 800 kbps |
| `tablet-cadangan.xml` | Tablet operator | Kirim 600×800, maksimal 1200 kbps. Pakai **hanya kalau** layar signage masih sering berkedip hijau atau video terasa lag dengan `tablet.xml` |

Signage sengaja dibuat VGA. Kalau signage juga kirim 720p, chip-nya kewalahan dan layar sering berkedip hijau.

## URL provisioning

Tablet:
```
https://raw.githubusercontent.com/johanesbrian/vcs-bth-config/main/tablet.xml
```

Signage:
```
https://raw.githubusercontent.com/johanesbrian/vcs-bth-config/main/signage.xml
```

Cadangan tablet:
```
https://raw.githubusercontent.com/johanesbrian/vcs-bth-config/main/tablet-cadangan.xml
```

## Cara pasang (Linphone 6)

1. Screenshot dulu setting akun SIP (username, server, password) untuk cadangan.
2. Buka Linphone → ☰ → **Settings** → **Advanced settings**.
3. Paste URL yang sesuai di **Remote provisioning URL**, lalu tap **Download & apply**.
4. Force stop Linphone (App info → Force stop), lalu buka lagi.
5. Telepon dari signage ke tablet. Di tablet, tap **ikon sinyal (kanan atas)** untuk membuka statistik. Hasil yang benar:
   - Codec: **H264**
   - Resolution: **↑ 720×1280, ↓ 640×480**
   - Bandwidth ↑ sekitar **1000 kbps**
   - Loss rate **0%**
6. Kalau semua sudah sesuai, **kosongkan lagi kolom Remote provisioning URL** di kedua perangkat. Setting tetap tersimpan, dan perangkat jadi tidak bergantung pada internet atau GitHub.

## Tips di lokasi

- Sambungkan signage pakai **kabel LAN** kalau bisa, atau Wi-Fi 5 GHz.
- Beri **lampu yang cukup di depan operator**. Ruangan gelap membuat kamera turun ke ~15 fps dan video terlihat patah-patah.
- Telepon tidak butuh internet selama tablet dan signage masih satu jaringan lokal dengan server SIP.
