# Sistem Operasi Ide → Rencana Siap Bangun (Idea OS)

Pipeline lima fase yang mengubah ide mentah menjadi empat berkas terkait — pertanyaan klarifikasi, riset mendalam, PRD, dan rencana eksekusi bertahap dengan kriteria bunuh (kill criteria). Aturan kerasnya: PRD tidak ditulis sebelum riset selesai, dan rencana tidak ditulis sebelum PRD stabil. Untuk ide produk/aplikasi/bot/fitur baru user yang akan benar-benar dibangun (produk digital, fitur superapp billing, alat toko).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `idea-os`, hulu: Slashworks-biz/idea-os, MIT) — diadaptasi 29 Nov 2026. Berkas referensi/template/contoh dari repo asal tidak dibundel; alur inline di sini mandiri dan tidak mengklaim materi itu telah dimuat.

## Kapan dipakai

- User menyampaikan ide produk mentah dan ingin jalur terstruktur sampai antrean bangun, bukan jawaban sekali tembak.
- Bukan untuk: cek kewarasan cepat atas ide setengah jadi (cukup percakapan biasa/`before-you-build`), atau mengedit PRD yang sudah ada.

## Alur lima fase

Simpan keluaran di folder khusus baru untuk ide itu (mis. `~/workspace/goals/<slug>/` atau folder produknya); jangan menimpa dokumen yang sudah ada. Tandai setiap angka/klaim tanpa sumber sebagai `[asumsi]`.

### Fase 1 — Triase
Klasifikasikan dua sumbu dan nyatakan dalam satu baris sebelum lanjut:
- **Tingkat ide:** T1 utilitas akhir pekan • T2 MVP SaaS/pembungkus AI • T3 marketplace/B2B/teregulasi.
- **Kecanggihan pembangun:** S1 non-teknis (tanpa nama kerangka) • S2 hobiis (kerangka diperkenalkan dengan definisi) • S3 pendiri/PM senior (kosakata penuh).
Kedalaman riset/PRD/rencana dan jumlah pertanyaan mengikuti klasifikasi ini.

### Fase 2 — Klarifikasi → `questions.md`
4–18 pertanyaan (skala mengikuti kompleksitas), berkelompok: Siapa & Sakitnya · Ruang Lingkup & Pintu Masuk · Batasan & Tujuan. Setiap pertanyaan harus bisa mengubah apa yang dibangun — pertanyaan generik ditolak. Setelah ditulis: BERHENTI dan tunggu jawaban, atau nyatakan eksplisit asumsi mode otonom. Jangan lanjut riset sebelum tahap ini beres.

### Fase 3 — Riset → `research.md`
Riset web nyata: minimal 5 pencarian, 2 halaman kompetitor bernama yang benar-benar dibaca, 1 sumber untuk setiap angka ukuran pasar, tanggal pada setiap sumber. Seksi wajib: validasi masalah, JTBD, pasar (atas-bawah + bawah-atas), kompetitor (langsung/tidak langsung/pengganti + peta posisi), SWOT, distribusi (kecocokan kanal 100 pengguna pertama), risiko, dan 3–7 wawasan non-jelas. Pisahkan permintaan teramati, anekdot komunitas, dan asumsi ukuran pasar; target retensi/pilot berbayar yang belum tervalidasi dilabeli hipotesis. Jumlah pencarian adalah heuristik proses, bukan bukti kualitas riset.

### Fase 4 — PRD → `PRD.md`
Pernyataan masalah yang bisa dibuktikan salah, persona bernama, JTBD berperingkat, **non-goals yang wajib ada** (di sinilah PRD buruk mati), dan metrik pendahulu + metrik hasil.

### Fase 5 — Rencana → `plan.md`
Perjalanan pengguna (teks + diagram), rekomendasi platform yang terikat temuan riset, matriks stack (konservatif/modern/ujung), pembangunan bertahap MVP → v1 → target dengan **kriteria bunuh per fase**, rencana distribusi 100 pengguna pertama per fase, metrik per fase, dan 3–5 tindakan berikutnya yang segera.

## Batas

- Menghasilkan artefak perencanaan; tidak mengeksekusi pembangunan/deploy.
- Kualitas keluaran ditentukan kualitas sumber; rujukan lemah/kedaluwarsa menurunkan ketajaman rekomendasi — nyatakan itu bila terjadi.
- Lebih cocok untuk validasi ide baru daripada optimasi produk yang sudah berjalan lama.
