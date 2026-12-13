---
name: ffmpeg_video_editor
description: "Edit video dan audio lokal dengan FFmpeg secara terukur: potong, gabung, reframe 9:16/16:9, subtitle terbakar, hapus hening, samakan loudness -14 LUFS, ekspor platform, lalu verifikasi hasil dengan ffprobe dan QC frame. Pakai untuk semua pekerjaan edit file mp4/mov/wav, Reel, Shorts, dan pengiriman YouTube/TikTok. Tanpa cloud, tanpa API key."
---

# Editor Video FFmpeg Terukur

> **CATATAN ADAPTASI LOKAL (13 Des 2026):** Metodologi diadaptasi dari kajisho5/ffmpeg-skill (MIT). DIPOTONG: installer npm `npx ffmpeg-skill setup`, server MCP, dan 41 skrip Python bawaannya TIDAK dipasang/dijalankan (doktrin: tidak menjalankan skrip repo asing). Yang diambil adalah disiplin kerjanya; eksekusi memakai FFmpeg 8.1.2 yang sudah ada di VM + perintah yang ditulis sendiri per tugas.

## Prinsip inti: Edit → Ukur → Verifikasi → Kirim

1. **Probe dulu, jangan menebak.** `ffprobe` input: durasi, resolusi, fps, codec, sample rate, jumlah stream. Keputusan edit berdasarkan angka ini, bukan asumsi.
2. **Satu edit biasa = satu perintah.** Rangkai filter dalam satu panggilan ffmpeg bila bisa; hindari render berantai yang menurunkan kualitas tiap generasi.
3. **Dry-run untuk rencana besar.** Tulis perintah lengkap dulu, periksa filtergraph-nya, baru jalankan. Untuk batch, uji satu file dulu.
4. **Verifikasi output selalu.** ffprobe hasil (durasi/resolusi/audio sesuai target), ekstrak frame QC di beberapa titik (awal, tengah, akhir, titik transisi), dengarkan/ukur loudness. Klaim "selesai" hanya sesudah verifikasi ini.
5. **Laporkan dari hasil ukur**, bukan dari niat: durasi akhir, resolusi, LUFS, ukuran file, dan selisih dari yang diminta bila ada.

## Standar pengiriman kolam ini

- **Loudness:** -14 LUFS terintegrasi, true peak ≤ -1 dBTP (standar YouTube/TikTok/IG). Ukur dengan `loudnorm` mode print dulu, lalu terapkan koreksi linear; jangan dua kali normalisasi buta.
- **Reframe vertikal 1080×1920:** crop cerdas mengikuti subjek bila ada wajah/produk; bila tidak, latar blur dari frame yang sama (scale+boxblur) + video asli di tengah — jangan stretch.
- **Subtitle terbakar:** font besar kontras, aman dari zona UI platform (hindari 15% bawah untuk Shorts/Reels), sinkron per kalimat minimal; karaoke kata-per-kata hanya bila alignment tersedia.
- **Hapus hening:** `silenceremove` untuk jeda panjang di narasi; sisakan napas ±0,15 detik agar tidak terdengar terpotong kasar. Untuk potong hening otomatis berbasis level, `auto-editor` terpasang di VM (lihat bawah).
- **Ekspor:** H.264 High, yuv420p, CRF 18–20 untuk master, AAC 192k, `+faststart`. Thumbnail terpisah, jangan mengandalkan frame otomatis platform.
- **Label AI:** metadata upload `containsSyntheticMedia=true` untuk konten AI (aturan tetap user); teks caption tidak menggantikan label native.

## Alat pendamping terpasang di VM (13 Des 2026)

- `auto-editor` 31.12.0 (WyattBlue/auto-editor, Unlicense, 45 MB, via uv resmi): potong hening/level otomatis, ekspor XML Premiere/FCP bila perlu. `~/.local/bin/auto-editor`.
- `scenedetect` 0.7.4 (Breakthrough/PySceneDetect, BSD-3, 346 MB, via uv resmi): deteksi potongan adegan untuk clipping dan QC transisi. `~/.local/bin/scenedetect`.
- Keduanya CLI lokal tanpa akun/telemetri yang diketahui; uji `--help` lolos saat pemasangan.

## Batasan VM

RAM bebas nyata ±300–500 MB: satu render sekali jalan, preset `veryfast`/`faster`, hindari filter berat bertumpuk (denoise+upscale+stabilize sekaligus). Render panjang dipecah per segmen lalu digabung concat demuxer.
