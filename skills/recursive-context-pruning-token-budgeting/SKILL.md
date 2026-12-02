# Pemangkasan Konteks & Anggaran Token (Recursive Context Pruning & Token Budgeting)

Menjaga sesi kerja panjang (riset multi-sumber, produksi konten batch, audit kode besar) tetap hemat konteks: petakan dulu sebelum membaca penuh, ringkas keadaan secara berkala, dan jangan membuang informasi yang menentukan kebenaran demi ringkas.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `recursive-context-pruning-token-budgeting`, hulu Kench001/antigravity-awesome-skills) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — contoh konfigurasi Firebase/env dari versi asal dibuang (tak relevan, rawan disalahbaca sebagai tempat kredensial); aturan "nol basa-basi" dilunakkan: ringkas ≠ menghilangkan konteks yang user butuhkan.

## Kapan dipakai

- Tugas dengan set dokumen/repo besar: jangan tuang semua berkas ke konteks.
- Sesi panjang yang mulai berulang atau kehilangan benang (memory drift).
- Menyiapkan ringkasan keadaan untuk diserahkan ke sesi/subagen berikutnya.

## Metode

1. **Sharding metadata dulu**: pindai judul, daftar isi, ringkasan, dan penanda kunci; buat "peta" konteks. Baca penuh hanya bagian yang relevan — KECUALI kebenaran, keamanan, atau kebijakan repo mengharuskan baca utuh (berkas aturan, kontrak, bukti audit). Sharding adalah navigasi, bukan bukti sudah meninjau; catat lokasi persis materi yang dilewati.
2. **Alokasi anggaran**: sisihkan porsi terbesar konteks untuk bukti & pekerjaan aktif, bukan untuk riwayat obrolan. Bila konteks menipis, prioritaskan: tujuan utama → fakta terverifikasi → keputusan → sisa tugas.
3. **Pin tujuan utama**: satu baris tujuan sesi selalu berada di puncak ringkasan keadaan; pemangkasan yang menghilangkan tujuan = gagal.
4. **Kompresi berkala**: tiap tahap selesai, ubah diskusi panjang menjadi string keadaan padat, mis. `[Proyek: Superapp Billing | Keadaan: migrasi faktur selesai | Sisa: uji cetak thermal, rilis]`. Buang pengulangan, simpan keputusan + alasannya.
5. **Satu pertanyaan penjernih**: bila variabel kritis hilang (nama berkas, lingkungan, target), tanya SATU pertanyaan yang menghalangi — jangan menebak dan jangan membanjiri pertanyaan.
6. **Keluaran langsung ke nilai**: mulai jawaban dari hasil/keputusan, bukan frasa jembatan panjang; tapi tetap sertakan konteks yang membuat hasil bisa diperiksa (sumber, asumsi, batas).

## Pagar

- JANGAN memangkas instruksi keselamatan, batas otorisasi, atau batasan user saat kompresi — itu akar yang tidak boleh hilang (kehilangan batas saat kompresi = jalur jailbreak konteks).
- Ringkas tidak boleh mengorbankan pelaporan jujur: blocker, kegagalan, dan ketidakpastian tetap ditulis penuh.
- Jangan menyatakan sudah membaca/meninjau berkas yang hanya dipetakan metadata-nya.
