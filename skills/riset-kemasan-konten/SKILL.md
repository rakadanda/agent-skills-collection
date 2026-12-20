---
name: riset-kemasan-konten
description: "Rantai konten celah 1/2/3/6: riset permintaan manual patuh (autocomplete worksheet+ingest, CSV Google Trends), outlier views/hari, QC thumbnail ukuran nyata, cek struktur naskah, kalkulator gerbang 14/30 + pelacak CTR internal. Helper lokal tanpa jaringan di ~/workspace/tools-konten/riset-kemasan/."
---

# Riset & Kemasan Konten

Helper: `~/workspace/tools-konten/riset-kemasan/` (README + SUMBER audit di sana).
Semua lokal, tanpa jaringan/API key. Urutan pakai per video panjang:

1. **Riset permintaan** — `autocomplete_manual.py worksheet "<seed>"`, ketik
   query satu-satu di kotak pencarian YouTube (manual, jangan diotomatiskan),
   salin saran, `ingest` untuk klaster maksud. Lanjut saring maksud
   (keyword-intent-identifier), bandingkan A vs B di Google Trends properti
   YouTube Search, unduh CSV, `trends_csv.py`. Angka Trends relatif 0–100,
   bukan volume. Outlier kompetitor: data API resmi → `outlier_plus.py`
   (views/hari vs median channel+format) + `yt-viral/swipe.py` (views/median).
2. **Kemasan** — judul lint `yt-package/title.py`, kontras teks
   `tools-konten/thumbnail/kontras.py`, lalu `thumb_qc.py` dan nilai
   pratinjau 120px/grayscale dengan mata sebelum tayang. A/B asli hanya
   Test & Compare Studio (pemenang watch time share, bukan CTR).
3. **Naskah** — hook dinilai `yt-script/hookscore.py`, struktur dicek
   `naskah_cek.py` (durasi, hook 30 dtk, re-hook sag 40–65%, CTA di akhir).
4. **Pengukuran** — retensi CSV Studio `yt-retention/retention.py`;
   gerbang 14/30 `gerbang_ctr.py gerbang` (target per kolam di file JSON);
   log CTR per video `gerbang_ctr.py ctr` (benchmark = median internal).

Dilarang: scraping autocomplete massal, endpoint suggest tak resmi,
vidIQ/TubeBuddy otomasi, pytrends/trendspyg di VM (Selenium+Chrome).
