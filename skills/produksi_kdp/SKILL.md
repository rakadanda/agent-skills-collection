# Produksi Buku KDP

Pakai skill ini setiap kali memproduksi judul KDP baru untuk nama pena Golden Years Puzzles. Standar ini terbukti pada Batch 1 (3 judul word search) dan Batch 2 (Sudoku, Crosswords, Bible Cryptograms, Blood Pressure Log Book) — 7 judul lolos verifikasi programatik, 26 Nov 2026.

## Pemilihan judul

- Pilih niche dari riset berskor (BSR median kategori, harga lazim, royalti per buku); klaster pemenang saat ini: large-print untuk lansia. Hindari kategori berskor rendah yang sudah ditolak riset (aktivitas anak umum, maze, dot-to-dot).

- Bingkai setiap judul untuk dua pembeli sekaligus: lansia yang memakai (martabat, huruf besar, tidak kekanak-kanakan) dan anak/caregiver yang membelikan sebagai hadiah.

- Jangan pernah menulis klaim medis di judul, deskripsi, atau isi logbook kesehatan; logbook hanya memuat instruksi pencatatan netral.

## Struktur produksi per judul

- Buat satu folder per judul di ~/workspace/kdp/ berisi tepat: interior.pdf, cover.pdf, metadata.md, production-notes.md, dan data sumber (puzzles.json atau records.json). Simpan skrip generator di ~/workspace/kdp/ agar cover/puzzle bisa dibuat ulang.

- Hasilkan isi secara programatik (generator sendiri), bukan manual: word search 100 puzzle/1.500 kata, Sudoku 100 puzzle bertingkat kesulitan, cryptogram dari teks domain publik (KJV), crossword dari kamus kata umum dengan clue tertulis.

- Verifikasi dengan pemeriksa independen yang berbeda dari generator: Sudoku harus tepat 1 solusi per puzzle dan cocok dengan kunci cetak; cryptogram harus lolos dekripsi round-trip persis; crossword diekstraksi ulang dari grid final dan harus identik dengan kata yang ditempatkan; logbook dihitung ulang halaman mingguannya dari data sumber.

- Render visual minimal halaman/puzzle pertama dan cover sebelum menyatakan judul selesai.

## Cover dan spesifikasi

- Hitung dimensi cover dari rumus KDP untuk jumlah halaman final (lebar spine mengikuti ketebalan); bila spine di bawah ±0,35 inci, biarkan spine kosong tanpa teks.

- Harga patokan tier royalti 60% (minimal $9,99): buku puzzle 203 halaman $13,99; logbook yang lebih tipis mengikuti kisaran kategorinya ($12,99 untuk 108 halaman). Nyatakan harga di metadata.md.

- Isi metadata.md dengan: judul persis, subjudul, 7 kata kunci long-tail backend, kategori (bedakan Large-print YA / Low-content hanya untuk logbook), deskripsi HTML siap tempel, dan checklist centang upload per judul termasuk pengungkapan AI (Texts: Entire work bila seluruh isi buatan program/AI; Images sesuai isi; barcode tidak dicentang).

## Penerbitan

- Patuhi batas KDP: maksimal 2 judul paperback baru per minggu; susun urutan terbit seluruh katalog dan catat di ringkasan batch (~/workspace/kdp/ringkasan-batch-N.md).

- Ingat pembagian kerja yang tidak bisa berubah: Amazon memblokir agen AI, jadi upload selalu manual oleh user di PC-nya pada jendela Senin–Sabtu 07.00–16.00 WIB dengan panduan live per langkah darimu. Siapkan contekan per judul (urutan klik, nilai harga, centang) sebelum jendela dibuka.

- Laporkan status hanya dari bukti: judul "selesai" berarti berkas terverifikasi ada di foldernya; judul "terbit" hanya bila user mengonfirmasi Publish selesai di KDP.
