# Alur Kerja Basis Data (Database Workflow Bundle)

Alur fase untuk pekerjaan basis data: desain skema, implementasi & migrasi, optimasi kueri, operasi, dan kualitas data. Disesuaikan ke stack user: SQLite untuk PilarBox Kasir & superapp billing TB Pilar Utama (sumber harga asli dari backup database SID Retail Pro), dan SQL umum bila proyek lain membutuhkannya.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `database`, workflow-bundle, personal) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — seluruh rujukan pemanggilan skill/agen asing asal (`@database-architect`, `@postgresql`, Prisma/Neon, dll.) DIBUANG; fase dan pagar migrasi/backup dari file asal dipertahankan dan dipertajam untuk SQLite lokal.

## Kapan dipakai
- Mendesain skema baru (billing multi-kasir, antrean offline, buku pelanggan/piutang).
- Merencanakan migrasi skema yang aman pada database yang sudah berisi data nyata.
- Mengoptimasi kueri lambat (terutama laporan — tersangka leher botol PilarBox).
- Menyiapkan pipeline/ekspor data (mis. mengambil daftar harga dari backup SID).

## Fase (pakai hanya yang dibutuhkan)
1. **Desain:** kumpulkan kebutuhan → rancang skema & relasi → strategi indeks sejak awal (kolom yang dicari laporan harus terindeks) → rancang untuk skala target yang dinyatakan (mis. 500–1.000 trx/hari), bukan skala imajiner.
2. **Implementasi:** buat migrasi sebagai berkas berversi yang bisa diulang; data seed untuk uji memakai data sintetis.
3. **Optimasi kueri:** ukur dulu (EXPLAIN QUERY PLAN di SQLite), perbaiki indeks/kueri berdasarkan bukti, ukur lagi. Tebakan tanpa rencana kueri bukan optimasi.
4. **Operasi:** mode WAL + sinkronisasi yang sesuai untuk SQLite kasir; jadwal checkpoint; pemantauan ukuran berkas & WAL.
5. **Kualitas data:** cek invarian berkala (faktur unik, tidak ada item yatim, penomoran sinkron dengan transaksi terakhir) — pola yang sama seperti pemeriksaan backup SID yang pernah dilakukan.

## Pagar migrasi (wajib, dari file asal dipertahankan)
- Identifikasi persis database & akun sasarannya sebelum menyentuh apa pun.
- Backup dulu DAN uji restore-nya — backup yang belum pernah direstore bukan backup.
- Latih migrasi pada salinan data non-produksi yang representatif; verifikasi jumlah baris & invarian sesudahnya, plus kompatibilitas aplikasi.
- Nyatakan efek kunci/downtime dan rencana rollback atau perbaikan-maju sebelum menjalankan.
- Jangan mengekspor catatan produksi privat (data pelanggan, transaksi asli) sebagai data uji — gunakan salinan teranonimkan/sintetis dan kredensial berhak minimum.

## Batas
Fase pipeline data besar (ETL lintas sistem) di luar cakupan ramping ini; kerjakan sebagai proyek tersendiri bila muncul.
