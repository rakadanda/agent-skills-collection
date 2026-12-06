---
name: cuplikan-resmi
description: >-
  Ambil SATU cuplikan pendek (maks 15 detik) dari SUMBER RESMI (kanal/akun
  pemilik asli: konferensi pers, wawancara, pernyataan resmi) dan ubah
  menjadi segmen vertikal 720x1280 siap rakit untuk video Format Campuran
  Lagi Rame (narasi pembuka -> cuplikan -> narasi penutup), lengkap dengan
  baris kredit sumber. Pakai saat memproduksi video slot REGULER yang
  membutuhkan bukti visual dari sumber resmi. Bukan untuk breaking kecuali
  cuplikan sudah di tangan sebelum produksi. Tidak ada cuplikan resmi yang
  terjangkau -> produksi narasi penuh, jangan ambil dari akun reupload.
---

# Cuplikan Resmi (Official-Clip Sourcing)

Langkah produksi nyata untuk elemen "cuplikan sumber resmi" pada Format
Campuran Lagi Rame (keputusan user 5 Des 2026; alat dibangun 6 Des 2026).
Sebelum alat ini ada, langkah cuplikan tidak pernah dijalankan — semua
video tayang narasi penuh. Skill ini membuat langkah itu eksplisit dan
wajib dicoba untuk slot reguler.

## Kapan dipakai

- Produksi video slot REGULER (terjadwal) yang topiknya punya momen
  pernyataan/wawancara resmi yang layak jadi bukti visual.
- Bukan untuk breaking — breaking tetap narasi penuh, KECUALI cuplikan
  sudah di tangan sebelum produksi dimulai.
- Bukan untuk mengambil cuplikan pertandingan dari pemegang hak siar,
  video musik, atau materi hiburan utuh.

## Alat

Semua di `~/workspace/lagi-rame/cuplikan/`:

- `ambil_cuplikan.py` — unduh segmen (yt-dlp di `bin/yt-dlp`) + potong +
  konversi ffmpeg.
- `daftar-sumber-resmi.md` — DAFTAR PUTIH kanal resmi + aturan verifikasi
  kanal. Baca sebelum memilih sumber.
- `README.md` — cara pakai lengkap + aturan rakit.
- `contoh/` — hasil uji nyata (PSSI TV, konferensi pers EXCO PSSI).

## Input yang dibutuhkan

1. **URL video sumber resmi** — dari kanal di daftar putih, atau kanal
   resmi setara yang lolos aturan verifikasi di daftar putih.
2. **Timestamp mulai** potongan (detik / MM:SS / HH:MM:SS) — pilih momen
   pembicara sedang menyampaikan pernyataan kunci.
3. **Durasi** — MAKS 15 detik (alat menolak lebih).
4. **Nama sumber** persis seperti yang akan tampil di kredit, mis.
   "PSSI TV", "Kementerian Perhubungan RI".

## Pagar keras (jangan dilonggarkan)

- Sumber HANYA kanal/akun pemilik asli. Akun reupload/fan/agregator
  DILARANG, apa pun alasannya.
- 1 potong maks 15 detik; total semua cuplikan dalam satu video maks
  ±40% durasi video.
- Prioritas keamanan: wawancara/podcast/konferensi pers > pernyataan
  resmi > cuplikan acara resmi > cuplikan pertandingan dari kanal resmi
  liga/klub (risiko klaim tertinggi — hindari dari pemegang hak siar).
- Nama sumber WAJIB masuk deskripsi YouTube, caption TikTok, dan teks
  pos Facebook (dari berkas .kredit.txt hasil alat).
- Cuplikan tidak pernah menjadi isi utama; karya utama tetap narasi/
  komentar sendiri.
- Tidak ada cuplikan resmi yang terjangkau → narasi penuh. Catat alasan
  SEBENARNYA di metadata produksi; jangan menulis "tidak diperoleh tepat
  waktu" tanpa benar-benar menjalankan langkah ini.

## Langkah menjalankan

```bash
cd <folder-topik-hari-itu>
python3 ~/workspace/lagi-rame/cuplikan/ambil_cuplikan.py \
  --url "<URL sumber resmi>" \
  --mulai 00:03:20 --durasi 12 \
  --sumber "<Nama Sumber>" \
  --out segcuplikan1.mp4 --out-dir .
```

Pilihan penting:

- `--mode blur` (default): video sumber tampil utuh di atas latar blur —
  tidak ada isi terpotong. `--mode isi`: crop tengah memenuhi layar,
  hanya untuk subjek yang memang di tengah frame.
- `--tanpa-kredit`: label "Sumber: ..." tidak dibakar ke video (baris
  kredit .txt tetap dibuat dan tetap wajib ditempel ke metadata).

Lalu rakit: segmen narasi pembuka → segmen cuplikan → segmen narasi
penutup. Audio cuplikan adalah audio asli sumber (suara pembicara =
buktinya); jangan ditimpa TTS pada segmen cuplikan.

## Format output

- **Segmen video** `segcuplikan*.mp4`: 720×1280, H.264 High, yuv420p,
  25 fps, AAC-LC 24 kHz mono — identik dengan spec `segnarrasi*.mp4`
  pipeline Lagi Rame, sehingga bisa ikut concat `-c copy` di
  build_generic.py. Membawa header "LAGI RAME" dan label "Sumber: ..."
  terbakar di video (kecuali `--tanpa-kredit`).
- **Baris kredit** di `<nama-segmen>.kredit.txt`, format:
  `Cuplikan: <Nama Sumber> — <URL> (potongan <timestamp> selama <d> detik; segmen <d> detik)`
  Tempel baris ini ke deskripsi YouTube / caption TikTok / teks FB.

## Verifikasi hasil (wajib sebelum rakit)

1. `ffprobe` segmen: 720×1280, h264, 25 fps, aac 24000 Hz mono, durasi
   sesuai permintaan.
2. Ekstrak 1 frame (`ffmpeg -ss <tengah> -frames:v 1`) dan lihat:
   gambar utuh, tidak ada teks/watermark akun reupload, label kredit
   terbaca.

## Batasan

- Unduhan bisa gagal (batas wilayah, login wall, video dihapus, blokir
  bot sesekali). Coba sumber resmi LAIN dari daftar putih; tetap gagal →
  narasi penuh dan laporkan apa adanya.
- Alat hanya mengambil dari URL yang diberikan; pemilihan sumber dan
  timestamp tetap keputusan produksi (agen), dengan daftar putih sebagai
  pagar.
- Skill ini tidak mengunggah/menerbitkan apa pun — hanya menyiapkan
  segmen + kredit untuk tahap rakit dan jadwal yang sudah ada.
