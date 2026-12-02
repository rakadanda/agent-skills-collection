# Desain Database (Database Design)

Prinsip memilih engine dan merancang skema berdasarkan konteks, bukan kebiasaan: berpikir dulu tentang pola akses, hubungan, dan indeks — baru menulis SQL. Konteks bawaan user: SQLite adalah pilihan yang sah dan sering benar (superapp billing TB Pilar Utama, PilarBox Kasir di STB RAM 1GB); jangan memaksakan Postgres untuk masalah berskala SQLite.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `database-design`, komunitas) — diadaptasi 29 Nov 2026. PEMOTONGAN: rujukan skrip `scripts/schema_validator.py` dari repo asal DIBUANG — tidak ada skrip unduhan yang dijalankan; validasi skema dilakukan dengan validator ORM lokal proyek dan peninjauan manual.

## Kapan dipakai

- Memilih engine untuk fitur/produk baru (SQLite vs Postgres vs NoSQL) atau meninjau pilihan yang sudah dibuat.
- Merancang skema baru: entitas, hubungan, kunci, batasan.
- Meninjau skema yang diusulkan sebelum migrasi ditulis.

## Daftar periksa keputusan (sebelum skema apa pun)

- [ ] Pola akses utama jelas? (siapa membaca/menulis apa, seberapa sering, gabungan laporan apa yang rutin)
- [ ] Engine dipilih UNTUK konteks ini: penyebaran (perangkat tunggal/edge/server), konkurensi tulis, kebutuhan multi-tenant masa depan (superapp billing direncanakan multi-tenant = fase SaaS — rancang tenant_id sejak awal bila itu jalurnya)?
- [ ] Strategi indeks direncanakan bersama skema, bukan setelah lambat?
- [ ] Tipe hubungan terdefinisi (satu-ke-banyak, banyak-ke-banyak lewat tabel penghubung, kepemilikan & aturan hapus)?
- [ ] Rencana migrasi aman: backup dulu, migrasi bisa dibalik atau punya jalur pulih, diuji di salinan?

## Prinsip rancangan

- **Normalkan untuk kebenaran, denormalkan hanya dengan alasan terukur** (laporan spesifik yang terbukti berat) dan catat sumber kebenaran kolom turunannya.
- **Kunci & batasan di database, bukan hanya di aplikasi:** kunci asing, unik, dan CHECK menjaga data saat aplikasi berubah; nomor faktur bernomor server pada billing adalah contoh batasan yang wajib hidup di lapisan data.
- **Indeks mengikuti kueri nyata:** gabungan (composite) mengikuti urutan saringan kueri laporan; hindari indeks spekulatif — tiap indeks membebani penulisan.
- **JSON bila bentuknya benar-benar lentur;** kolom terstruktur bila disaring/diagregasi rutin. Jangan menyimpan JSON karena malas memodelkan.

## Anti-pola

- ❌ Bawaan selalu Postgres untuk aplikasi sederhana (SQLite sering cukup — dan untuk edge 1GB, yang benar).
- ❌ Melewatkan indeks, atau `SELECT *` di produksi.
- ❌ N+1: mengambil daftar lalu mengueri per baris — gabungkan atau muat berkelompok.
- ❌ Mengubah skema produksi tanpa backup terverifikasi dan tanpa jalur pulih (database toko & billing: read-only di luar alur rilis resmi).
