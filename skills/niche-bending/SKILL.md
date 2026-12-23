---
name: niche-bending
description: "Bawa format video yang terbukti menang ke pasar, bahasa, atau audiens baru (target global) dengan bukti outlier gratis — tanpa layanan berbayar, tanpa mengarang volume pencarian."
---

# niche-bending — Format Terbukti, Pasar Baru

Inti metodologi: jangan cari niche dari nol. Ambil **format** yang sudah terbukti
menang di satu pasar (struktur judul, janji, ritme adegan), lalu tekuk (bend) ke
pasar/bahasa/audiens lain yang permintaannya nyata dan persaingannya lebih tipis.
Yang dipindah adalah formatnya, bukan videonya — konten tetap orisinal penuh.

## Kapan dipakai

- Channel lokal mau melebar global (mis. format Indonesia → versi Inggris).
- Format menang di satu kolam mau diuji di kolam lain (ATM lintas kolam).
- Topik jenuh di bahasa asal, tetapi long-tail bahasa target masih kosong.

## Data — hanya jalur gratis terbukti

1. **Outlier format asal**: kumpulkan video publik kompetitor/self lewat YouTube
   Data API resmi (`yt.py`, konektor youtube-analytics), minimal 4 video per
   channel+format, ranking dengan `~/workspace/tools-konten/riset-kemasan/outlier_plus.py`
   (views/hari vs median channel+format + views/subs). Format disebut terbukti
   hanya bila ada outlier ≥2× median, bukan karena satu video besar dari channel besar.
2. **Permintaan pasar target**: `autocomplete_manual.py` (ketik manual seed bahasa
   target di kotak cari YouTube) + `trends_csv.py` (CSV manual trends.google.com,
   properti YouTube Search). Angka Trends itu relatif, BUKAN volume pencarian —
   jangan pernah menulis volume karangan.
3. **Kepadatan pesaing target**: hitung dari hasil API pencarian judul sejenis di
   bahasa target: berapa channel kecil (<10 rb subs) yang videonya menembus
   views/subs ≥3×. Banyak channel kecil menang = celah nyata; hanya channel raksasa
   yang menang = pasar terkunci.

## Langkah

1. **Bedah format asal** jadi 5 unsur: janji judul, hook 30 detik, struktur adegan,
   durasi, CTA. Tulis yang mana yang membuat outlier-nya menang (bukti angka),
   yang mana sekadar ciri channel asal.
2. **Pilih tekukan**: bahasa baru, negara/region baru, audiens baru (anak→dewasa),
   atau sudut baru (fakta→biaya/kegagalan). Satu tekukan per uji — jangan ubah
   semuanya sekaligus, nanti tidak tahu variabel mana yang bekerja.
3. **Uji permintaan target** (langkah data 2–3 di atas). Gagal di sini = berhenti,
   format bagus di pasar tanpa permintaan tetap mati.
4. **Kemasan target**: judul ≤50 karakter bahasa target, angka/janji di depan,
   thumbnail maks 3 kata (`yt-package` + `thumb_qc.py`). Jangan terjemahkan judul
   mentah-mentah; tulis ulang mengikuti pola judul outlier pasar target.
5. **Nilai ekonomi**: RPM audiens target vs asal hanya sebagai estimasi berlabel
   (Tier-1 jauh di atas Indonesia), dan hanya bernilai bila penonton target benar
   datang — cek geografi penonton di Studio sesudah tayang, jangan diasumsikan.
6. **Uji kecil, gerbang jelas**: 3 video uji, nilai 7/28 hari (median views,
   retensi, subs baru, geografi). Lanjut hanya bila median uji ≥ median format asal
   atau geografi target terbukti datang. Catat vonisnya, jangan perpanjang uji diam-diam.

## Aturan keras kita

- Label AI native wajib tiap upload AI, di pasar mana pun.
- Jangan korbankan channel asal yang sedang bergerak demi tekukan yang belum terbukti:
  tekukan jalan di channel/slot terpisah sampai gerbangnya lolos.
- Jadwal channel yang dikunci user tidak diubah oleh skill ini.
- Klaim dilabeli TERKONFIRMASI/MUNGKIN/MENUNGGU; "tanpa pesaing" wajib dibuktikan
  pencarian adversarial, bukan perasaan.

## Tambahan dari TubeLabHQ (MIT, 23 Des 2026, MCP dipotong)
- Cek kepadatan ide teratas: hitung hasil yang benar-benar mirip ide, bukan total pencarian (total terpotong, tak berarti).
- Audiens tujuan harus sudah menonton topiknya; jangan pindah format hanya berdasar kata.
