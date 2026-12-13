---
name: pixel2motion_logo
description: "Ubah logo raster (PNG/JPG/WebP/screenshot) menjadi SVG bersih bergeometri sederhana lalu animasi logo reveal/intro merek (HTML/Remotion/GIF/MP4) dengan QA visual: frame akhir animasi harus mendarat persis di vektor statis yang lolos QC. Untuk intro channel dan identitas Pilar/Velmuna."
---

# Pixel → Vektor → Gerak (Animasi Logo)

> **CATATAN ADAPTASI LOKAL (13 Des 2026):** Diadaptasi dari vibe-motion/skills — pixel2motion (repo tanpa lisensi eksplisit; metodologi diringkas ulang, skrip repo tidak disalin/dijalankan).

## Dua disiplin

1. **Vektorisasi minimal:** geometri editable paling sederhana yang lolos QA visual. Logo dari 3 bagian semantik bisa dianimasikan bersih; hasil trace 400 titik tidak. Kehalusan tepi adalah gerbang keras; kemiripan bentuk (IoU) dimaksimalkan tanpa mengorbankan kesederhanaan.
2. **Koreografi gerak:** susun geometri itu mengikuti prinsip motion-design (anticipation, easing, follow-through) sesuai kepribadian merek.

## Kontrak frame akhir

Animasi WAJIB mendarat persis pada vektor statis yang sudah lolos QC — logo akhir tidak boleh berubah bentuk, warna, atau proporsi dari aslinya. Ini versi gerak dari aturan "jangan mengubah bentuk asli".

## Deliverable

- `logo.svg` statis bersih (struktur siap gerak).
- Animasi: HTML mandiri / komposisi Remotion / GIF / MP4 pendek sesuai kebutuhan permukaan.
- Bukti QA: perbandingan berdampingan raster asli vs vektor, cek frame akhir = vektor statis, cek keterbacaan ukuran kecil.

## Batasan

Logo merek pihak lain hanya untuk keperluan sah (mis. menunjukkan produk yang dijual); jangan membuat logo yang menyerupai merek lain. Bila raster sumber terlalu rusak untuk vektor setia, laporkan dan minta file asli ke user.
