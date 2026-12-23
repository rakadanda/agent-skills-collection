---
name: niche-watchlist
description: "Pantau niche terjadwal, laporkan hanya yang berubah: channel baru, mover, perubahan iklan."
---

# Watchlist Niche YouTube

> Diadaptasi dari TubeLabHQ/youtube-research-skills (MIT, © 2026 TubeLab, commit 9573e36) — 23 Des 2026. Ketergantungan TubeLab MCP berbayar DIPOTONG: data diambil dari yt.py Data API, Space radar-youtube, pencarian web, dan Studio Chrome PC. Metode + disiplin buktinya dipertahankan.

## Metode
1. Simpan pencarian tetap per niche (config) + keadaan terakhir (state: subscriber, median views, monetisasi, firstSeen). Pencarian jangan diubah antar-run; niche diubah = baseline baru.
2. Baru = pertama terlihat sejak run lalu. Mover = median views naik >50%. Perubahan iklan butuh tanggal perubahan; iklan mati saja bukan 'kehilangan iklan'.
3. Baca channel baru/mover: video terbaik per rasio, topik berulang, bentuk judul berulang. Vonis layak dipelajari atau tidak + alasan.
4. Jangan sebut breakout di bawah 1K median views atau <5 video. Channel hilang dari sampel lalu kembali bukan channel baru.
## Kolam user
Pantau niche Kok Bisa (fakta geografi), Never Finished (proyek gagal), MVR (simulasi kendaraan) mingguan.

## Disiplin bukti
- Peringkat per rasio outlier (views ÷ rata-rata/median channel), bukan views mentah.
- Tiap klaim sebut bukti + tanggal baca; tautan dibangun dari ID/handle data, jangan ditebak.
- Views besar like kecil = curigai berbayar. Tag bahasa cek judul+thumbnail.
