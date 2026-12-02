# Perencanaan & Pemecahan Tugas (Planning and Task Breakdown)

Mengubah spec/kebutuhan yang jelas menjadi daftar tugas berurutan yang bisa dieksekusi: graf dependensi, irisan vertikal, ukuran tugas kecil, kriteria penerimaan + langkah verifikasi per tugas, dan checkpoint antar-fase. Untuk pembangunan superapp billing, PilarBox, produk digital, dan proyek multi-langkah lain di workspace user.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `planning-and-task-breakdown`, hulu: addyosmani/agent-skills, risk: none di katalog) — diadaptasi 29 Nov 2026. Teks murni; rujukan berkas pendamping repo asal tidak dibundel.

## Kapan dipakai

- Ada spec/kebutuhan yang jelas dan pekerjaan perlu dipecah sebelum kode disentuh.
- Tugas terasa terlalu besar/kabur untuk dimulai, atau pekerjaan akan berjalan lintas sesi/subagen.

## Proses

### 1. Masuk mode rencana
Baca spec dan konteks proyek; tulis rencana sebagai berkas (rencana tertulis selamat dari pergantian sesi dan pemadatan konteks — rencana di kepala tidak).

### 2. Petakan graf dependensi
Tandai tugas mana yang membuka tugas mana. Yang harus berurutan: migrasi database, perubahan state bersama, rantai dependensi. Yang bisa paralel: fitur yang hanya berbagi kontrak API (tetapkan kontraknya dulu, baru paralelkan).

### 3. Iris vertikal, bukan horizontal
Setiap irisan menghasilkan jalur utuh yang bisa diverifikasi (mis. "kasir bisa menyimpan satu transaksi sampai tersimpan di SQLite" sebelum "semua laporan selesai"). Jangan mengerjakan semua lapisan sekaligus tanpa satu pun jalur yang terbukti jalan.

### 4. Tulis tugas dengan format tetap

```text
## Tugas [N]: [judul singkat]
- Kriteria penerimaan: [kondisi teramati yang membuktikan tugas ini benar]
- Verifikasi: [uji/cek konkret yang dijalankan]
- Sentuhan: [≤ ±5 berkas; lebih dari itu = pecah lagi]
- Bergantung pada: [nomor tugas / tidak ada]
```

### 5. Urutkan + checkpoint
Susun mengikuti dependensi; sisipkan checkpoint antar-fase besar: di checkpoint, semua verifikasi fase itu hijau sebelum lanjut. Rencana ditinjau & disetujui user sebelum implementasi besar dimulai.

## Ukuran tugas

Tugas ideal: selesai dalam satu sesi fokus dan bisa diverifikasi sendiri. Tugas "implementasikan fiturnya" tanpa kriteria = bukan tugas. Semua tugas berukuran XL = rencana belum dipecah.

## Dalih yang ditolak

- "Nanti ketahuan sambil jalan" → kekusutan dan kerja ulang; 10 menit merencana menghemat berjam-jam.
- "Tugasnya sudah jelas" → tuliskan tetap; dependensi tersembunyi muncul justru saat ditulis.
- "Merencana itu overhead" → merencana ADALAH tugasnya; implementasi tanpa rencana hanya mengetik.

## Bendera merah

Mulai implementasi tanpa daftar tugas tertulis • tugas tanpa kriteria penerimaan • tanpa langkah verifikasi • tanpa checkpoint • urutan dependensi tidak dipertimbangkan.

## Verifikasi rencana (sebelum mulai)

- [ ] Setiap tugas punya kriteria penerimaan
- [ ] Setiap tugas punya langkah verifikasi
- [ ] Dependensi teridentifikasi dan urutannya benar
- [ ] Tidak ada tugas menyentuh >±5 berkas
- [ ] Checkpoint ada di antara fase besar
- [ ] User sudah meninjau dan menyetujui rencana
