# Pola Optimasi SQL (SQL Optimization Patterns)

Mendiagnosis kueri lambat dengan rencana kueri (query plan), membuktikan hasil tidak berubah, baru mengklaim lebih cepat. Konteks nyata user: SQLite pada superapp billing TB Pilar Utama & PilarBox Kasir — leher botol yang sudah teridentifikasi adalah laporan tanpa indeks, dan database SID Retail Pro toko (produksi, diperlakukan read-only).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `sql-optimization-patterns`, komunitas; katalog menandainya risk critical, tetapi isi mentahnya sendiri read-only-first dan bergeng otorisasi — vonis audit adaptasi ini: AMAN dengan pagar di bawah) — diadaptasi 29 Nov 2026. Playbook contoh dari repo asal tidak disertakan; tidak ada kode luar yang dijalankan.

## Kapan dipakai

- Laporan/daftar di superapp billing terasa lambat (faktur, piutang, rekap harian) atau kueri PilarBox melewati anggaran latensi soak test.
- Mendesain indeks baru atau menulis ulang kueri yang dicurigai N+1.
- Meninjau kueri terhadap SALINAN database SID untuk analisis (tidak pernah di database produksi langsung).

## Metode

1. **Kumpulkan fakta dulu:** engine & versi, kueri persisnya beserta parameter nyata, perkiraan jumlah baris, distribusi data, dan lingkungan yang diizinkan. Tanpa ini, optimasi adalah tebakan.
2. **Read-only sebagai bawaan.** Diagnosis dimulai dari membaca rencana: `EXPLAIN QUERY PLAN` (SQLite) / `EXPLAIN` (Postgres). Ingat `EXPLAIN ANALYZE` MENJALANKAN pernyataan — hanya di data representatif yang disetujui, dan rollback transaksi tidak membatalkan semua efek samping (trigger, sequence, penulisan berkas WAL).
3. **Bandingkan hasil sebelum membandingkan kecepatan.** Simpan hasil kueri lama (jumlah baris + checksum/urutan pada kunci unik); kueri baru wajib menghasilkan himpunan yang sama, termasuk kasus seri (tie) pada pagination dan kesetaraan agregasi.
4. **Catat rencana & kondisi pengukuran:** rencana yang teramati, waktu, ukuran data, dan status cache. Indeks dan penulisan ulang adalah HIPOTESIS — indeks yang menolong satu kueri bisa membebani penulisan (penting untuk target 500 trx/hari PilarBox: setiap indeks baru di tabel penjualan diuji terhadap laju commit).
5. **Terapkan perubahan terkecil, ukur ulang, dan dokumentasikan** sebelum–sesudah beserta pemeriksaan kebenarannya.

## Pagar keras (database user)

- **Backup dulu, selalu:** tidak ada DDL, perubahan indeks, atau migrasi pada database yang dipakai tanpa backup terverifikasi yang bisa dipulihkan.
- **Database produksi toko (SID) & database billing live = read-only untuk diagnosis.** Semua eksperimen di salinan; perubahan skema produksi hanya lewat alur rilis aplikasi toko yang sudah ada, dengan persetujuan user.
- Perubahan konfigurasi engine, maintenance (VACUUM/ANALYZE di jam operasional), atau DDL apa pun butuh otorisasi eksplisit untuk lingkungan itu.
- Hasil uji SQLite tidak membuktikan performa/keamanan Postgres, dan sebaliknya — klaim dibatasi engine yang diuji.
