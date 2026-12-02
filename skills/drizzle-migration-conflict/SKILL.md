# Perbaikan Konflik Migrasi Drizzle (Drizzle Migration Conflict)

Mendiagnosis, memperbaiki, dan mencegah konflik migrasi Drizzle Kit: jurnal migrasi, snapshot skema, dan SQL ter-generate yang tidak lagi sepakat — biasanya setelah penggabungan cabang atau pengeditan manual. Prinsipnya: tentukan dulu sumber kebenaran mana yang menang, perbaiki sekecil mungkin, dan buktikan hasilnya di database sekali pakai.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `drizzle-migration-conflict`, hulu: chaunsin/agent-skills) — diadaptasi 29 Nov 2026. PEMOTONGAN: langkah versi asal yang memeriksa berkas konfigurasi kredensial/`.env` DIBUANG — skill ini hanya membaca artefak migrasi (folder migrasi, jurnal, snapshot, SQL), tidak pernah membaca atau menampilkan URL database, kata sandi, atau token; bila konfigurasi menunjuk variabel lingkungan, cukup catat NAMA variabelnya.

## Kapan dipakai

- `drizzle-kit` mengeluh snapshot/jurnal tidak konsisten, migrasi gagal diterapkan, atau dua cabang menghasilkan migrasi dengan nomor/indeks yang sama.
- Skema di kode dan riwayat migrasi berbeda pendapat tentang keadaan database.
- Bukan untuk: database produksi user (SQLite billing/SID) — perbaikan migrasi selalu dibuktikan dulu di salinan/database sekali pakai.

## Metode

1. **Inventarisasi artefak (read-only):** folder keluar migrasi, jurnal (`_journal.json`), snapshot per migrasi, dan SQL ter-generate. Catat ketidaksepakatan persisnya: entri jurnal tanpa berkas, snapshot yang melompat, indeks duplikat, atau SQL yang menyimpang dari snapshot-nya.
2. **Pilih mode perbaikan:** (a) jurnal/snapshot rusak tapi SQL benar, (b) SQL ter-generate menyimpang, (c) konflik gabungan dua cabang. Mode menentukan sumber kebenaran: keadaan database target yang sebenarnya > SQL yang pernah diterapkan > snapshot > jurnal.
3. **Perbaiki sekecil mungkin:** selaraskan artefak yang kalah dengan sumber kebenaran — jangan men-generate ulang seluruh riwayat bila satu entri yang rusak; jangan mengedit SQL migrasi yang SUDAH diterapkan di lingkungan mana pun (buat migrasi koreksi baru).
4. **Buktikan:** terapkan seluruh rantai migrasi dari kosong di database sekali pakai, lalu bandingkan skema hasilnya dengan skema yang diharapkan dari kode. Gagal di langkah ini = perbaikan belum selesai.
5. **Cegah kambuh:** satu penulis migrasi per cabang pada satu waktu, migrasi tidak diedit manual, dan konflik jurnal diselesaikan dengan men-generate ulang dari skema gabungan — bukan memilih salah satu sisi secara membabi buta.

## Pagar

- Jangan pernah menampilkan rahasia: URL/kredensial database tidak masuk laporan; rujuk nama variabel atau nama koneksi saja.
- Tidak ada perbaikan yang diterapkan ke database bersama/produksi sebelum lulus uji rantai-dari-kosong di lingkungan sekali pakai, dan untuk database user berlaku aturan backup dulu.
- Bila keadaan database target tidak diketahui, berhenti dan cari tahu (dari salinan/backup) — jangan menebak sumber kebenaran.
