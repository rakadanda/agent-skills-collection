# Pola Pencarian Kemiripan (Similarity Search Patterns)

Pola merancang pencarian semantik/kemiripan (vektor) yang efisien: kapan dipakai, bagaimana menggabungkannya dengan pencarian kata kunci, dan bagaimana mengukur mutunya sebelum diskalakan. Versi asal sangat ramping dan menunjuk berkas playbook yang tidak ikut terpasang — adaptasi ini ditulis mandiri dan lengkap pada tingkat pola.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `similarity-search-patterns`, komunitas) — diadaptasi 29 Nov 2026. Berkas `resources/implementation-playbook.md` dari repo asal TIDAK disertakan; tidak ada kode luar yang dijalankan.

## Kapan dipakai

- Membangun pencarian semantik: arsip konten/transkrip channel, basis pengetahuan produk digital, pencarian barang mirip di katalog toko, atau retrieval untuk bot tanya-jawab.
- Pencarian kata kunci biasa terbukti melewatkan hasil yang relevan secara makna.
- Meninjau sistem retrieval yang sudah ada: lambat, atau hasilnya terasa acak.

Bukan untuk: pencarian eksak (kode barang, nomor faktur, nama persis) — itu tugas indeks biasa/SQL, bukan vektor.

## Pola inti

1. **Tentukan tugasnya dulu.** Kemiripan untuk apa: menemukan dokumen relevan, barang mirip, atau duplikat nyaris sama? Tiga tugas ini butuh ambang dan penilaian berbeda.
2. **Potong & sematkan dengan sadar.** Ukuran potongan (chunk) mengikuti satuan makna (paragraf/bagian), bukan jumlah karakter buta; simpan metadata sumber (dokumen, bagian, tanggal) bersama setiap vektor agar hasil bisa ditelusur ke sumbernya.
3. **Hibrida secara bawaan.** Gabungkan skor vektor dengan pencarian kata kunci (BM25/SQL LIKE terindeks) — vektor menangkap makna, kata kunci menangkap istilah persis dan nama. Bobot gabungan diuji, bukan ditebak.
4. **Saring sebelum rangking.** Terapkan filter metadata (bahasa, kanal, rentang tanggal, tenant) SEBELUM perangkingan kemiripan, supaya hasil dari ruang yang salah tidak pernah muncul.
5. **Ukur dengan set uji kecil.** 20–50 kueri nyata dengan hasil relevan yang diketahui: ukur recall@k dan periksa 10 hasil teratas secara manual. Tanpa set uji, "terasa lebih baik" bukan bukti.
6. **Skala bertahap.** Untuk koleksi kecil (ribuan item), pencarian vektor eksak di memori/SQLite sering cukup dan lebih sederhana; indeks aproksimasi (HNSW/IVF) baru dibutuhkan saat latensi terukur tidak memenuhi syarat — catat trade-off recall vs kecepatan tiap perubahan indeks.

## Pagar

- Hasil kemiripan adalah kandidat, bukan fakta: jawaban yang dibangun di atas retrieval wajib mengutip sumber aslinya dan tidak mengarang isi dokumen.
- Data pribadi/kredensial tidak masuk indeks vektor; indeks diperlakukan sebagai salinan data (akses dan retensinya diatur sama).
- Validasi pada data representatif milik proyek sebelum klaim mutu apa pun.
