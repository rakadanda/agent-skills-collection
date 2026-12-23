---
name: niche-validator
description: "Vonis masuk / masuk dengan tekukan / jangan masuk satu niche dari bukti channel pendatang baru."
---

# Validator Niche YouTube

> Diadaptasi dari TubeLabHQ/youtube-research-skills (MIT, © 2026 TubeLab, commit 9573e36) — 23 Des 2026. Ketergantungan TubeLab MCP berbayar DIPOTONG: data diambil dari yt.py Data API, Space radar-youtube, pencarian web, dan Studio Chrome PC. Metode + disiplin buktinya dipertahankan.

## Metode
1. Uji sebenarnya: apakah channel BARU bisa menembus? Bukan views channel besar.
2. Sampel 10-15 channel di balik video teratas niche (skip <1.000 subs), catat video terlaris, rata-rata views, subscriber.
3. Tiga skor 0-100: Market Size (rata-rata video terlaris ÷ 1 jt × 100), Unsaturated (rata-rata views/subs ÷ 1,1 × 100), Profitable (RPM rendah ÷ $7 × 100). <50 lemah, 50-70 cukup, ≥71 kuat. Buang outlier >3× median rasio, sebut namanya.
4. Skor formula hanya cross-check; penilaian sendiri dari data penuh yang menentukan, jelaskan selisihnya.
5. >2 channel sampel kehilangan iklan = cari format bersama penyebabnya.
6. Keluaran: vonis + angka, format menang (≥3 outlier beda channel), celah yang tak disentuh pemimpin, rencana masuk + 3 judul pertama.
## Jebakan
- Sampel <10 channel = jangan vonis, sebut data yang dibutuhkan.
- Estimasi pendapatan di luar audiens Inggris tidak andal; Indonesia labeli perkiraan kasar.

## Disiplin bukti
- Peringkat per rasio outlier (views ÷ rata-rata/median channel), bukan views mentah.
- Tiap klaim sebut bukti + tanggal baca; tautan dibangun dari ID/handle data, jangan ditebak.
- Views besar like kecil = curigai berbayar. Tag bahasa cek judul+thumbnail.
