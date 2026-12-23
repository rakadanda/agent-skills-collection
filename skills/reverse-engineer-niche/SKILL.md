---
name: reverse-engineer-niche
description: "Bedah satu niche YouTube secara terstruktur dari data publik gratis: peta kompetitor, pola judul outlier, celah long-tail, dan kandidat topik berperingkat — tanpa MCP/kredit berbayar."
---

# reverse-engineer-niche — Bedah Niche dari Data Publik

Tujuan: sebelum produksi, tahu persis siapa yang menang di niche itu, dengan pola
apa, dan di mana celah yang bisa dimasuki channel kecil kita. Semua dari data
publik resmi, bukan estimasi layanan berbayar.

## Kapan dipakai

- Memilih topik video panjang berikutnya per akun.
- Gerbang 14/30 hari: niche ini masih layak diteruskan atau polanya harus diganti.
- Channel stagnan padahal volume jalan (masalahnya pola, bukan jumlah).

## Data — hanya jalur gratis terbukti

1. **Sampel kompetitor**: 8–15 channel niche yang sama, campuran besar dan kecil.
   Video publik + views + tanggal lewat YouTube Data API resmi (`yt.py`).
   Minimal 4 video per channel+format agar median bermakna.
2. **Outlier ternormalisasi**: `outlier_plus.py` (views/hari vs median
   channel+format, views/subs). Views mentah hanya mengukur ukuran channel;
   kelipatan median mengukur kekuatan ide.
3. **Permintaan**: `autocomplete_manual.py` untuk long-tail nyata +
   `trends_csv.py` untuk arah tren. Tidak ada volume pencarian karangan —
   YouTube tidak menerbitkannya, angka pihak ketiga adalah estimasi.

## Langkah bedah

1. **Peta niche**: tabel channel, subs, median views/hari format panjang,
   video outlier terbaik + kelipatannya. Tandai channel kecil yang menembus
   (views/subs ≥3×) — itu bukti celah, bukan channel raksasa.
2. **Pola pemenang**: dari outlier ≥2×, abstraksikan pola judul (angka, dolar,
   pertanyaan, kontras), durasi, dan janji thumbnail. Pola yang hanya muncul di
   satu channel = ciri channel itu; pola di ≥3 channel = pola niche.
3. **Pola pecundang**: judul/format yang berulang di video bawah median —
   termasuk pola kita sendiri yang menurun monoton. Ini yang dihentikan.
4. **Celah**: irisan permintaan autocomplete yang belum dijawab outlier mana pun,
   atau subtopik yang hanya digarap channel besar dengan kemasan lemah.
5. **Kandidat berperingkat**: 3 topik, tiap topik judul ≤50 karakter, pola yang
   ditiru disebut namanya, alasan permintaan, dan risiko kejenuhan. Satu
   rekomendasi teratas, bukan menu datar.
6. **Gerbang**: nilai hasil produksi kandidat pada 7/28 hari terhadap median
   channel kita sendiri. Bedah ulang hanya bila pola berubah, bukan tiap minggu.

## Aturan keras kita

- Jangan salin judul/thumbnail kompetitor persis; tiru polanya, isi orisinal.
- Satu istilah/janji per video; judul terpotong di HP = kemasan gagal.
- Estimasi RPM/revenue pihak ketiga tidak dipakai sebagai bukti; uang dinilai
  dari dasbor kita sendiri.
- Label AI native wajib; riset ini tidak mengubah jadwal terkunci user.

## Tambahan dari TubeLabHQ (MIT, 23 Des 2026, MCP dipotong)
- Skor formula cross-check niche-validator: Market Size, Unsaturated, Profitable (lihat skill niche-validator); penilaian sendiri tetap menentukan.
- Format hanya disebut pola bila ≥3 outlier beda channel; channel kehilangan iklan >2 di sampel = cari format bersama penyebabnya.
