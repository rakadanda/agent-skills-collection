# Pengembangan Snowflake (Snowflake Development)

Pola pengembangan di warehouse Snowflake: gaya SQL, MERGE untuk upsert, data semi-terstruktur, dan pilihan pipeline (Dynamic Tables vs Streams+Tasks). User saat ini TIDAK memakai Snowflake — database nyatanya SQLite (superapp billing & PilarBox) dan SID Retail Pro — jadi skill ini simpanan bersyarat: dipakai hanya bila proyek masa depan benar-benar memilih Snowflake, dan pola umumnya (upsert idempoten, disiplin penamaan, uji biaya sebelum jalan) tetap berguna sebagai pembanding.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `snowflake-development`, komunitas) — diadaptasi 29 Nov 2026. PEMOTONGAN BESAR: seluruh contoh kode koneksi berkredensial (membaca password dari environment), bagian Cortex AI/AI_CLASSIFY dan Snowpark (layanan AI berbayar), serta dbt-on-Snowflake dibuang — adaptasi ini pola SQL & pipeline murni, tanpa kredensial dan tanpa layanan berbayar.

## Kapan dipakai

- Proyek baru secara eksplisit memilih Snowflake (bukan asumsi bawaan — untuk skala toko/user saat ini SQLite/Postgres hampir selalu cukup; keputusan engine mengikuti skill Desain Database).
- Meninjau SQL/pipeline Snowflake yang sudah ada milik klien/proyek bersama.

Bukan untuk: database produksi user yang berjalan (SQLite/SID) — jangan memigrasikan atau menyentuhnya atas dasar skill ini.

## Pola yang dipertahankan

1. **Penamaan & gaya SQL konsisten:** skema per domain, nama tabel/kolom deskriptif, satu gaya kapitalisasi per proyek, dan komentar pada objek yang tidak jelas maksudnya.
2. **Upsert dengan MERGE:** satu pernyataan MERGE per target dengan kunci bisnis yang jelas; uji kasus sisip, ubah, dan tidak-berubah; MERGE harus idempoten — menjalankan ulang tidak menggandakan baris.
3. **Data semi-terstruktur:** simpan JSON mentah apa adanya di kolom varian, ekstrak kolom yang sering disaring/diagregasi menjadi kolom biasa terindeks secara konseptual — jangan menyaring berulang di JSON mentah untuk laporan rutin.
4. **Pilihan pipeline:** Dynamic Tables untuk transformasi deklaratif yang cukup dinyatakan sebagai kueri; Streams+Tasks untuk logika perubahan (CDC) yang butuh kontrol urutan dan penanganan galat eksplisit. Pilih berdasarkan kebutuhan kontrol, bukan kebiasaan.
5. **Disiplin biaya:** Snowflake menagih compute — perkirakan biaya kueri/pipeline sebelum dijalankan rutin, tetapkan batas warehouse untuk pekerjaan eksperimen, dan tinjau kueri termahal berkala. Tidak ada kueri eksplorasi tanpa batas di warehouse produksi.
6. **Uji di lingkungan non-produksi dulu,** dengan data representatif dan pemeriksaan hasil baris-per-baris pada sampel, sebelum jadwal otomatis dinyalakan.

## Pagar

- Kredensial Snowflake (bila suatu hari dipakai) hanya lewat jalur koneksi resmi Muse — tidak pernah ditulis di skill, repo, atau catatan.
- Fungsi AI berbayar per-token tidak dipakai tanpa keputusan biaya eksplisit dari user.
