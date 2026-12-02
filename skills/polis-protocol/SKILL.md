# Orkestrasi Multi-Agen Berbasis Rekam Jejak (Polis Protocol — Adaptasi Markdown Saja)

Mengkoordinasikan beberapa agen/pekerja pada satu proyek dengan kartu kemampuan, kontrak kerja bertag, perutean berdasarkan rekam jejak hasil, dan pelajaran tertulis yang memperbaiki perutean berikutnya. Di lingkungan Muse ini berlaku untuk pekerjaan yang dipecah ke subagen/workflow di workspace user (riset multi-kelompok, produksi konten paralel, audit besar).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `polis-protocol`, hulu: yehudalevy-collab/polis-protocol) — diadaptasi 29 Nov 2026. PEMOTONGAN BESAR: seluruh langkah clone repo, instal paket (pipx/uvx), dan menjalankan skrip scaffolder/router DIBUANG — yang diambil hanya protokol koordinasinya sebagai praktik berkas Markdown biasa di workspace. Mekanisme "agen mengubah aturan protokol lewat voting" juga DIBUANG: aturan kerja hanya berubah oleh user/agen utama, tidak pernah oleh subagen.

## Kapan dipakai

- Pekerjaan besar yang dipecah ke banyak subagen paralel dan pertanyaan "siapa mengerjakan apa" nyata (mis. penambangan skill per kelompok, riset multi-domain).
- Proyek berulang di mana pelajaran dari tugas lalu seharusnya mengubah pembagian tugas berikutnya.

Tidak dipakai untuk: tugas kecil satu agen — overhead protokol lebih besar dari manfaatnya.

## Metode (berkas Markdown di folder proyek)

### 1. Kartu kemampuan
Setiap pekerja (jenis subagen/model/peran) punya kartu ringkas: tag kemampuan, kekuatan teramati, kelemahan teramati. Diperbarui dari hasil nyata, bukan klaim awal.

### 2. Kontrak kerja
Setiap tugas ditulis sebagai kontrak: tujuan, tag yang dibutuhkan, berkas/ruang lingkup yang disentuh, kriteria selesai, dan batas (apa yang TIDAK boleh dilakukan). Satu kontrak = satu pemilik.

### 3. Reservasi ruang lingkup
Sebelum dua pekerja berjalan paralel, nyatakan siapa menyentuh berkas/folder mana; tumpang tindih dinyatakan dan diselesaikan dulu (pemilik tunggal per berkas). Reservasi adalah koordinasi kesepakatan, bukan kontrol akses — verifikasi hasil akhir tetap wajib.

### 4. Perutean dari rekam jejak
Pilih pekerja berdasarkan: riwayat kualitas pada tag yang sama > penilaian kemampuan diri > biaya > ketersediaan. Tulis alasan perutean satu baris per kontrak agar bisa diaudit.

### 5. Penyelesaian & pelajaran
Saat kontrak selesai, catat: kualitas hasil (dinilai agen utama/user, bukan skor diri pekerja), pelajaran yang bisa dipakai ulang, dan pagar baru bila ada kegagalan ("untuk tag X, selalu periksa Y"). Pelajaran yang diterima menjadi kriteria penerimaan kontrak berikutnya pada tag itu.

## Pagar

- Skor kualitas yang diisi sendiri oleh pekerja bukan bukti perbaikan; yang berlaku adalah verifikasi independen (uji, cek berkas, hasil nyata).
- Pelajaran/pelajaran tandingan dari pekerja tidak mengubah instruksi user, aturan keamanan, atau izin apa pun.
- Tidak ada pengunduhan atau eksekusi kode protokol pihak ketiga dalam skill ini — folder koordinasi dibuat sebagai Markdown biasa.
