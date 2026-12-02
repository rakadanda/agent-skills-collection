# Tinjauan Kode Brooks — Risiko Pelapukan (Brooks Review)

Tinjauan kode/diff yang memburu risiko pelapukan (decay), bau desain, dan masalah keterpeliharaan, dengan format temuan yang konkret: **Gejala → Sumber → Akibat → Perbaikan**. Berdasarkan prinsip-prinsip dari buku-buku rekayasa perangkat lunak klasik (tradisi Brooks dan kawan-kawan). Untuk menjaga kode superapp billing, PilarBox (Go + SQLite), dan alat-alat bantu tetap bisa dirawat saat fitur bertambah.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `brooks-review`, komunitas) — diadaptasi 29 Nov 2026. **Catatan:** versi asal merujuk berkas pendamping `_shared/` yang tidak disertakan di katalog; adaptasi ini tidak mengarang isi berkas itu — yang dipakai hanya format temuan & disiplin buktinya sebagai daftar periksa heuristik.

## Kapan dipakai

- Meninjau PR/diff atau kode yang ditempel user, terutama sebelum digabung ke aplikasi yang dipakai produksi (kasir, billing).
- Audit keterpeliharaan berkala pada modul yang mulai sulit diubah.

## Metode

1. **Tetapkan lingkup secara eksplisit:** berkas/diff yang ditinjau dan yang sengaja dilewati. Laporkan lingkup di awal hasil.
2. **Pindai risiko pelapukan per berkas**, cari gejala konkret, misalnya:
   - Fungsi/modul yang menampung terlalu banyak tanggung jawab (perubahan satu fitur menyentuh banyak tempat).
   - Duplikasi logika yang sudah menyimpang satu sama lain.
   - Kopling tersembunyi: urutan pemanggilan yang wajib tapi tidak dinyatakan, status global yang diubah dari jauh.
   - Abstraksi prematur atau sebaliknya: salin-tempel yang seharusnya diabstraksikan.
   - Penanganan error yang menelan kegagalan secara diam-diam.
   - Nama & struktur yang tidak lagi mencerminkan perilaku sebenarnya.
3. **Uji cepat:** periksa apakah perubahan punya uji yang menyertainya dan apakah jalur error teruji — inspeksi perintah uji proyek; jangan menjalankan rangkaian uji repo tak tepercaya hanya karena panduan menyuruhnya. Pelaporan eksekusi uji dinyatakan terpisah dari temuan baca-saja.
4. **Tulis setiap temuan dalam format wajib:**

```text
[berkas:baris] Gejala: …
Sumber/prinsip: … (verifikasi kutipan/bab buku persisnya sebelum mengatribusikan)
Akibat yang terbukti: …
Perbaikan terkecil: …
```

## Aturan bukti

- Hanya temuan konkret ber-bukti yang dilaporkan; ambang angka semata (panjang fungsi dsb.) bukan cacat tanpa akibat yang ditunjukkan.
- Nyatakan area yang tidak ditinjau sebagai belum ditinjau, bukan bersih.
- Tinjauan ini baca-saja: perbaikan diterapkan hanya bila user memintanya; perubahan destruktif/berbiaya selalu butuh persetujuan.
- Jangan mengutip kredensial, ketergantungan, atau perilaku layanan eksternal sebagai temuan tanpa memverifikasinya lebih dulu.
