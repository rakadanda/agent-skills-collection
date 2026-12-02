# Analisis Radar & Satelit Cuaca (Radar-Satellite Analysis)

Menafsirkan produk radar dan satelit cuaca sebagai pengamatan penginderaan jauh — bukan kebenaran permukaan: validasi metadata, geometri, kalibrasi, dan mutu produk SEBELUM menafsirkan fitur apa pun, lalu pisahkan tegas apa yang benar-benar diukur instrumen dari inferensi meteorologisnya. Relevansi user terbatas tapi nyata: membaca citra hujan/badai untuk keputusan operasional toko & pengiriman material di Subang, dan memeriksa klaim cuaca pada konten sebelum tayang.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `radar-satellite-analysis`, self/ShianMike) — diadaptasi 29 Nov 2026. Tanpa pemotongan keamanan (versi asal sendiri melarang mengekspos kredensial/token sumber data — pagar itu dipertahankan). Cakupan dipersempit ke penafsiran produk yang sudah tersedia; skill ini tidak mengunduh data.

## Kapan dipakai

- Menafsirkan citra radar reflektivitas/kecepatan atau citra satelit (tampak, inframerah, uap air) dari sebuah kejadian cuaca.
- Melacak pertumbuhan/peluruhan badai dari rangkaian pengamatan, atau menyusun nowcast jangka sangat pendek.
- Menilai apakah sebuah fitur pada citra benar-benar didukung datanya.

## Metode

1. **Kontrak analisis dulu.** Catat: kejadian & fenomena sasaran, wilayah, interval waktu (UTC); situs radar/produk/interval scan/sudut elevasi — atau platform satelit/produk/sektor/saluran/mode scan; ketinggian pengukuran/geometri pandang; masker mutu, kalibrasi, kebijakan data hilang; definisi fitur dan keluaran yang diharapkan; kriteria vonis yakin / tentatif / tak konklusif. Pisahkan selalu: waktu pengamatan, awal/akhir scan, waktu pembuatan berkas, waktu pengambilan, waktu analisis — berkas yang cepat dibuat bukan pengukuran yang lebih baru.
2. **Validasi sebelum menafsir.** Konfirmasi identitas produk & dimensi dari metadata; terapkan skala/offset/nilai-isi/kalibrasi/flag mutu produk SEBELUM menghitung statistik; periksa scan hilang, celah cakupan, nilai jenuh/tak sah — jangan ratakan celah tanpa melabelinya. Jumlah piksel tinggi bukan resolusi tinggi bila berkas/salurannya kasar.
3. **Khusus radar.** Perhitungkan lebar & ketinggian berkas yang membesar dengan jarak, halangan terrain, pelipatan jarak, atenuasi, clutter, dan dealiasing kecepatan. Bedakan reflektivitas dasar, cairan terintegrasi kolom, dan tinggi puncak gema — ambang & makna fisiknya tidak bisa saling menggantikan.
4. **Khusus satelit.** Suhu kecerahan, reflektansi, dan suhu puncak awan adalah besaran berbeda. Paralaks puncak awan adalah soal geometri pandang (awan tinggi bergeser dari tapak permukaannya, terutama dekat tepi sektor). Produk tampak/inframerah/uap air/RGB ditafsirkan menurut fisika salurannya masing-masing dan ketersediaan cahaya siang.
5. **Tafsir & vonis.** Jelaskan struktur/gerak/proksi intensitas dengan kualifikasi ketidakpastiannya; nyatakan asumsi pengambilan (retrieval) setiap kali menurunkan besaran permukaan dari proksi.

## Pagar

- Jangan simpulkan ukuran hujan es, kecepatan angin permukaan, laju hujan, atau jumlah petir dari satu proksi tunggal tanpa menyatakan asumsinya; jangan klaim arah/intensitas masa depan badai dari satu citra diam.
- Jangan ekspos kredensial, URL bertanda tangan, atau nama bucket privat sumber data dalam laporan apa pun.
- Nowcast dari skill ini adalah bahan pertimbangan, bukan peringatan resmi — untuk keselamatan, rujuk selalu BMKG.
