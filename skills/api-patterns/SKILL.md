# Pola & Keputusan Desain API (API Patterns)

Kerangka memilih gaya API dan menjaga konsistensinya: REST vs GraphQL vs tRPC, format respons, versioning, autentikasi, dan rate limiting. Pasangan keputusan dari skill `api-and-interface-design` yang sudah ada: skill itu soal kontrak & stabilitas antarmuka, skill ini soal pilihan pola per konteks.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `api-patterns`, komunitas) — diadaptasi 29 Nov 2026. Berkas-berkas rujukan per topik dari versi asal tidak disertakan di katalog; adaptasi ini merangkum pohon keputusannya sebagai metodologi mandiri.

## Kapan dipakai

- Mendesain API baru: API multi-kasir superapp billing TB Pilar Utama, API PilarBox (Go + SQLite), bot Telegram, atau integrasi antarlayanan.
- Menentukan format respons/error dan strategi versioning sebelum endpoint pertama ditulis.
- Meninjau API yang sudah jalan karena format respons tidak konsisten atau klien mengeluh.

## Pohon keputusan gaya API

- **REST** — default untuk API publik/antar-sistem, sumber daya jelas, klien beragam (web, Android, perangkat kasir). Pilihan utama untuk superapp & PilarBox.
- **GraphQL** — hanya bila klien benar-benar butuh bentuk data fleksibel per layar dan tim sanggup menanggung kompleksitas skema, caching, dan batas query. Jangan untuk API perangkat sederhana.
- **tRPC / RPC sejenis** — hanya monorepo TypeScript ujung-ke-ujung dengan klien tunggal terkendali; tidak untuk API yang dikonsumsi pihak lain.

Jangan default ke REST tanpa alasan, dan jangan memilih GraphQL karena tren — catat konsumen API-nya dulu, baru gayanya.

## Aturan pola (REST)

- Nama sumber daya = kata benda jamak, tanpa kata kerja di jalur (`/faktur`, bukan `/getFaktur`); aksi yang bukan CRUD dinyatakan sebagai sub-sumber daya atau endpoint aksi yang eksplisit.
- Format respons konsisten: satu amplop (envelope) untuk sukses dan satu format error untuk semua endpoint — kode error stabil, pesan manusiawi, tanpa membocorkan detail internal/stack trace.
- Pagination wajib untuk daftar (cursor lebih aman daripada offset untuk data yang berubah); sertakan total hanya bila murah.
- Versioning direncanakan sejak awal (jalur `/v1/` paling sederhana dan eksplisit); perubahan yang mematahkan = versi baru, bukan perubahan diam-diam.
- Autentikasi sesuai konsumen: token sesi untuk kasir/manusia, kunci API terbatas-lingkup untuk mesin-ke-mesin; tidak ada kredensial di URL.
- Rate limiting sejak hari pertama (token bucket / sliding window) terutama endpoint publik dan endpoint yang memicu biaya.
- Dokumentasikan dengan OpenAPI untuk API yang dikonsumsi tim/perangkat lain.

## Checklist sebelum desain dikunci

- [ ] Konsumen API sudah dinamai (siapa, perangkat apa)?
- [ ] Gaya API dipilih untuk konteks ini, dengan alasan tertulis?
- [ ] Format sukses & error konsisten dan dicontohkan?
- [ ] Strategi versioning dan pagination ditetapkan?
- [ ] Autentikasi & rate limiting direncanakan?
- [ ] Dokumentasi (OpenAPI) masuk rencana?

## Anti-pola

Kata kerja di endpoint REST • format error berbeda per endpoint • membocorkan error internal ke klien • tanpa rate limiting di endpoint publik • mengubah kontrak tanpa versi baru.
