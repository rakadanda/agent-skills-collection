# Peningkat PageSpeed & Web Vitals (PageSpeed Enhancer)

Mengurai laporan PageSpeed Insights/Lighthouse menjadi daftar perbaikan terprioritas lintas empat pilar — Performance, Accessibility, Best Practices, SEO — lalu memperbaikinya per batch terverifikasi. Untuk situs TB Pilar Utama, halaman penjualan produk digital, dan aplikasi web billing.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `pagespeed-enhancer`, personal) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — metodologi audit teks dari laporan yang diberikan user; catatan batas ukur dan kehati-hatian CSP dari file asal dipertahankan.

## Kapan dipakai
- User menempel laporan PageSpeed/Lighthouse atau menyebut skor ("Performance 65, LCP 4,2 dtk").
- Keluhan spesifik: LCP lambat, CLS bergeser, INP berat, skor aksesibilitas/SEO rendah.
Skill ini tidak menjalankan Lighthouse sendiri — minta laporan atau URL hasil uji dari user.

## Metode
1. **Baca laporan apa adanya:** catat tanggal, versi alat, perangkat (mobile/desktop), dan skor per pilar. Pisahkan penyebab teramati dari hipotesis.
2. **Temukan leher botol utama dulu** (biasanya LCP): identifikasi elemen LCP, rantai jalur kritisnya — TTFB, CSS/JS penghambat render, gambar hero yang di-lazy-load, font.
3. **Batch perbaikan terprioritas (P1→P3):** tiap temuan berisi lokasi, perubahan konkret, dan risiko. Contoh pola P1 yang umum: ubah `@import` CSS menjadi `<link>`, gambar LCP dimuat eager + preload, kompres/konversi gambar (pertahankan berkas sumber asli), buang JS tak terpakai.
4. **Terapkan per batch kecil, uji ulang setelah tiap batch** — jangan menumpuk 20 perubahan lalu menebak mana yang bekerja.
5. **Pilar lain:** aksesibilitas (kontras, ARIA, urutan heading), best practices (header keamanan), SEO (meta, struktur) — diperiksa setelah performa, dengan bobot sesuai tujuan halaman.

## Kehati-hatian wajib
- Core Web Vitals dinilai dari data lapangan persentil ke-75; skor lab Lighthouse 100 ≠ performa lapangan sempurna, dan skor aksesibilitas 100 ≠ sertifikasi WCAG.
- Header CSP/COOP/Permissions-Policy bisa mematahkan integrasi: gabungkan dengan konfigurasi deploy nyata, uji login/popup/kamera/embed sebelum penegakan penuh; mulai report-only. HSTS + preload bersifat persisten dan sulit dibatalkan — hanya bila seluruh domain siap.
- Angka perbaikan pada contoh bersifat ilustratif, bukan janji hasil untuk situs user.
- Mengirim URL ke layanan audit publik mengungkapkan URL itu — untuk halaman yang belum diluncurkan, gunakan laporan lokal yang ditempel user.
