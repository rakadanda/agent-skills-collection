---
name: comment-mining
description: "Gali pertanyaan, keberatan, dan permintaan audiens dari komentar dengan kata-kata mereka sendiri."
---

# Tambang Komentar Audiens

> Diadaptasi dari TubeLabHQ/youtube-research-skills (MIT, © 2026 TubeLab, commit 9573e36) — 23 Des 2026. Ketergantungan TubeLab MCP berbayar DIPOTONG: data diambil dari yt.py Data API, Space radar-youtube, pencarian web, dan Studio Chrome PC. Metode + disiplin buktinya dipertahankan.

## Metode
1. Pilih 10-15 video per rasio outlier, bukan views mentah: 5 terbaru channel, 5 terbaik 3 bulan, 5 outlier channel mirip (≥50 komentar).
2. Buang spam, duplikat, balasan kreator sendiri. Kelompokkan: pertanyaan, keberatan, permintaan; bobot = likes (900 likes = 900 orang bertanya).
3. Tema hanya bila muncul di ≥3 video. Tandai tema dari channel sendiri vs channel mirip saja (= permintaan belum dijawab kita).
4. Kutipan verbatim, tafsir di baris terpisah. Parafrase jangan disebut kutipan.
5. Keluaran: permintaan terbesar, 5 tema, frasa audiens, 3 ide video penjawab tema.
## Jebakan
- Komentar teratas condong positif; sepi bukan berarti puas. Komentar mati = tidak ada data, bukan temuan.

## Disiplin bukti
- Peringkat per rasio outlier (views ÷ rata-rata/median channel), bukan views mentah.
- Tiap klaim sebut bukti + tanggal baca; tautan dibangun dari ID/handle data, jangan ditebak.
- Views besar like kecil = curigai berbayar. Tag bahasa cek judul+thumbnail.
