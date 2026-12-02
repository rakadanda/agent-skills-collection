# Desain Dashboard (Dashboard Design)

Panduan merancang dashboard yang dibaca sekilas dan benar: hierarki angka dulu, grafik mengikuti pertanyaan, dan kepadatan yang terkendali. Konteks utama user: dashboard superapp billing TB Pilar Utama (penjualan hari ini, piutang jatuh tempo, stok menipis), panel PilarBox Kasir, dan ringkasan performa kolam konten.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `design-it/dashboard-design`, self) — diadaptasi 29 Nov 2026. Contoh implementasi multi-platform dari versi asal (SwiftUI/Flutter/React Native/Compose) dipadatkan menjadi prinsip lintas platform; tumpukan user adalah web (PC browser + HP), jadi aturan di bawah berorientasi web responsif.

## Kapan dipakai

- Merancang/meninjau dashboard atau layar ringkasan baru: billing, kasir, inventaris, analitik channel.
- Dashboard yang ada terasa ramai tapi pertanyaan terpenting justru tidak terjawab di layar pertama.
- Bukan untuk: laporan naratif berkala (itu wilayah Bercerita dengan Data) atau formulir transaksi (itu wilayah Audit UX alur).

## Prinsip inti

1. **Satu layar, satu pertanyaan utama.** Dashboard kasir menjawab "bagaimana hari ini dan apa yang butuh perhatian?" — angka utamanya (penjualan hari ini, jumlah transaksi, piutang jatuh tempo) di posisi pertama, terbesar, tanpa perlu gulir.
2. **Hierarki tiga tingkat:** (1) KPI utama 3–5 angka dengan perbandingan jujur (vs kemarin/periode sama), (2) grafik penjelas untuk KPI itu, (3) daftar tindak lanjut (yang menipis, yang jatuh tempo, yang gagal sinkron). Detail penuh selalu satu klik lebih dalam, bukan di layar utama.
3. **Grafik mengikuti pertanyaan:** tren = garis; perbandingan kategori = batang; komposisi = maksimal satu diagram bagian-utuh. Jangan memakai jenis grafik karena terlihat menarik.
4. **Kepadatan terkendali:** ruang kosong adalah alat baca; kelompokkan kartu per domain (uang, stok, antrean), sejajarkan tepi dan angka (rata kanan, desimal konsisten), dan batasi warna status pada artinya: normal netral, peringatan kuning, kritis merah — warna bukan dekorasi.
5. **Keadaan kosong & memuat dirancang:** dashboard tanpa data hari ini tetap harus menjelaskan dirinya ("belum ada transaksi — transaksi pertama akan muncul di sini"), dan angka yang sedang disinkronkan ditandai, bukan ditampilkan sebagai nol yang meyakinkan.
6. **Seluler bukan versi susut:** di HP, KPI utama bertumpuk vertikal dengan urutan prioritas yang sama; grafik yang tidak terbaca di lebar kecil diganti angka + tren mini.

## Yang dihindari

- Lebih dari ±7 kartu setara di layar utama (semua penting = tidak ada yang penting).
- Angka tanpa pembanding atau tanpa label periode ("Penjualan: 1.250.000" — hari apa?).
- Memperbarui otomatis yang menggeser tata letak saat sedang dibaca.
- Merah/kuning untuk keadaan normal demi "semangat visual".

## Pemeriksaan akhir

Baca sekilas 5 detik: apakah pertanyaan utama terjawab? Angka terbesar = angka terpenting? Setiap warna status bisa dijelaskan artinya? Keadaan kosong sudah dicoba?
