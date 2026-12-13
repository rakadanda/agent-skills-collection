---
name: remotion_best_practices
description: "Router praktik terbaik Remotion: skill mana dimuat untuk tugas apa (buat proyek, markup, render, caption, peta), plus aturan menjaga perubahan user dan membuka pratinjau Studio. Pelengkap lima skill remotion-* yang sudah terpasang."
---

# Remotion — Router Praktik Terbaik

> **CATATAN ADAPTASI LOKAL (13 Des 2026):** Diadaptasi dari remotion-dev/skills (repo tanpa file lisensi; ringkasan router ditulis ulang). Lima skill Remotion sudah terpasang sebelumnya (remotion-create, remotion-markup, remotion-render, remotion-captions, remotion-maps) — skill ini hanya routernya, tidak menduplikasi isi. TIDAK dipasang: installer `npx remotion skills add` dan Elements dari pustaka eksternal (kode asing per elemen harus diaudit dulu bila suatu saat dipakai).

## Routing tugas

- Buat video/komposisi baru atau proyek baru → **remotion-create**.
- Tulis/ubah markup React (komposisi, animasi, tipografi, media, audio, timing) → **remotion-markup**.
- Render video/still → **remotion-render** (VM: satu render sekali jalan, concurrency rendah, RAM bebas ±300–500 MB).
- Caption/subtitle (impor SRT, tampilkan, transkrip) → **remotion-captions**.
- Peta/animasi geografis → **remotion-maps** (tetap pakai layanan peta Meta sesuai aturan artefak; jangan CDN tile asing di artefak web).

## Aturan kerja

- **Jaga perubahan user:** bila kode berubah di luar percakapan, jangan timpa diam-diam — anggap disengaja atau tanyakan.
- **Deterministik:** keadaan dari `useCurrentFrame()`/waktu; tanpa `Math.random()` tak berbenih, tanpa ketergantungan urutan render.
- **Pratinjau:** periksa frame kunci sebagai still sebelum render penuh; render penuh hanya sesudah still lolos.
- **Audio:** loudness akhir -14 LUFS dicek di hasil ekspor (lihat skill ffmpeg-video-editor), bukan hanya di komposisi.
