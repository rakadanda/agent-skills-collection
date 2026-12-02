# Router Konversi PDF (PDF Conversion Router)

Mengonversi PDF ke Markdown/HTML/teks/JSON/DOCX dengan memilih jalur ekstraksi berdasarkan jenis dokumen — bukan satu pipeline default untuk semua PDF. Tujuannya fidelitas struktur: label tetap menempel pada nilainya, tabel tidak melebur jadi prosa.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `pdf-conversion-router`, komunitas) — diadaptasi 29 Nov 2026. Audit: POTONG — mode hybrid/full versi asal dapat mengirim halaman dokumen ke backend eksternal; di adaptasi ini konversi dilakukan lokal saja, dan pengiriman dokumen ke layanan luar hanya bila user menyetujui untuk dokumen itu. Mesin spesifik versi asal tidak diasumsikan terpasang; pakai perkakas dokumen Muse yang tersedia.

## Kapan dipakai

- PDF produk KDP, planner, atau laporan perlu diubah format (mis. naskah → Markdown untuk diedit, struk/laporan SID → catatan terstruktur).
- PDF hasil scan, bertabel berat, multi-kolom, atau ekspor slide yang ekstraksi biasanya berantakan.

## Alur

1. **Klasifikasikan PDF dulu**: teks digital asli (bisa diseleksi), hasil OCR berisik, scan gambar saja, ekspor slide, dokumen bertabel berat (keuangan/usaha), naratif (surat/artikel), atau campuran. Cek cepat: info halaman + uji ekstraksi teks satu halaman tengah.
2. **Klasifikasikan target**: Markdown-HTML bila struktur penting (tabel, campuran), Markdown murni bila keterbacaan teks lebih penting, teks untuk naratif cepat, JSON untuk pemrosesan mesin, DOCX hanya lewat perkakas pembangunan dokumen yang benar (mengganti nama ekstensi hasil ekstraksi BUKAN DOCX).
3. **Pilih jalur per kombinasi**: scan → OCR dulu baru ekstraksi; tabel berat → jalur yang mempertahankan tabel + metode klaster; slide → tanpa keluaran gambar bila tak diminta, waspadai footer berulang; naratif → jalur paling sederhana.
4. **Validasi pada seksi representatif** — satu seksi mudah DAN satu seksi sulit, jangan hanya halaman 1.
5. **Ulangi dengan pengaturan lebih kuat** bila gerbang validasi gagal, sebelum menyatakan selesai.

## Gerbang validasi

- Baris tabel tidak melebur jadi satu baris prosa panjang / satu sel raksasa.
- Header tabel utuh; label tidak terlepas dari nilai; satuan & rentang acuan tidak bergeser ke baris sebelah.
- Footer/nomor halaman berulang dibersihkan bila merupakan derau.
- Tabel jarang (sparse) tidak runtuh jadi paragraf; karakter pertama kolom tidak terpotong.

## Bendera merah (hasil belum siap)

Exit code sukses tapi struktur buruk; halaman 1 bagus tapi seksi kompleks di belakang rusak; pseudo-tabel penuh sel kosong; simbol/pecahan OCR liar. Perlakukan sebagai kegagalan jalur, bukan masalah format akhir.

## Batas

- Dokumen rahasia (data toko, keuangan, medis) diproses lokal; jangan unggah ke konverter daring tanpa persetujuan user per dokumen.
- Heuristik per jenis dokumen adalah titik awal, bukan jaminan — bukti dari dokumen itu sendiri yang menentukan.
