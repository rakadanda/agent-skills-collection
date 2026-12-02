# Pola Arsitektur Backend (Architecture Patterns)

Kerangka memilih dan menerapkan pola arsitektur backend — Clean Architecture, Hexagonal (Ports & Adapters), dan Domain-Driven Design — berdasarkan kompleksitas domainnya, bukan mode. Dipakai untuk keputusan struktural superapp billing TB Pilar Utama (domain faktur/piutang/stok yang kaya aturan) dan PilarBox (Go + SQLite di hardware 1GB, yang justru menuntut kesederhanaan), supaya pola yang dipilih sepadan dengan masalahnya.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `architecture-patterns`, komunitas, risk: none di katalog) — diadaptasi 29 Nov 2026. Berkas playbook pendamping versi asal tidak diambil; metode ditulis ulang dari prinsip pola-pola tersebut dan konteks proyek user.

## Kapan dipakai

- Merancang sistem backend baru, memecah monolit, atau menetapkan standar arsitektur tim/proyek.
- Memigrasikan kode yang terikat ketat (logika bisnis menempel di handler/DB) menjadi bisa diuji.
- Menilai apakah sebuah modul layak dipecah menjadi layanan terpisah.

Bukan untuk: refactor kecil terlokalisasi, atau pekerjaan frontend murni.

## Metode

1. **Klarifikasi batas domain, kendala, dan target skala.** Aturan bisnis apa yang kompleks & sering berubah? Kendala keras apa yang ada (offline wajib, RAM 1GB, satu berkas SQLite, multi-kasir tersinkron)? Pola dipilih SESUDAH ini jelas.
2. **Pilih pola sesuai kompleksitas domain:**
   - **Domain sederhana (CRUD dominan):** arsitektur berlapis sederhana cukup — jangan bayar harga DDD untuk formulir di atas tabel.
   - **Clean Architecture:** logika bisnis di pusat (use case/entitas), dependensi mengarah ke dalam; framework, DB, dan UI adalah detail di tepi. Tepat bila aturan bisnis harus hidup lebih lama dari pilihan teknologinya dan harus bisa diuji tanpa DB.
   - **Hexagonal (Ports & Adapters):** inti aplikasi berbicara lewat port; adapter mengganti dunia luar (SQLite ↔ server jauh, printer thermal ↔ PDF, online ↔ antrean offline). Tepat untuk superapp billing: mode offline dan ganti perangkat adalah pergantian adapter, bukan penulisan ulang inti.
   - **DDD (taktis):** entitas, value object, agregat dengan invarian eksplisit, repository, domain event — hanya untuk sub-domain inti yang aturannya kaya (faktur & nomor resmi server, piutang bertahap, harga ecer/partai). Sub-domain pendukung cukup pola ringan.
3. **Definisikan batas modul, antarmuka, dan aturan dependensi** secara tertulis (modul A tidak boleh mengimpor modul B; komunikasi lintas batas lewat kontrak — lihat api-and-interface-design & openapi-spec-generation).
4. **Pekerjaan peka-kegagalan:** bandingkan transaksi+outbox, saga eksplisit, dan kerangka eksekusi tahan-lama (durable execution) sebelum memilih. State workflow yang tersimpan membantu pemulihan, tapi efek samping eksternal tetap butuh idempotensi, rekonsiliasi, dan kompensasi. Timbang kompleksitas operasional & infrastruktur yang sudah ada — untuk PilarBox 1GB, solusi paling sederhana yang memenuhi syarat keandalan menang.
5. **Rencana migrasi bertahap + cek validasi:** langkah inkremental yang selalu menyisakan sistem berjalan, dengan pemeriksaan di tiap langkah (tes kontrak, gerbang soak), bukan penulisan ulang big-bang.

## Pagar

- Jangan memecah ke microservices karena pola ini menyebutnya: untuk skala user saat ini, monolit modular yang batasnya tegas hampir selalu benar; pemecahan layanan adalah keputusan berbasis bukti beban/organisasi.
- Setiap keputusan pola dicatat sebagai keputusan arsitektur (konteks, pilihan, konsekuensi) supaya bisa ditinjau ulang saat bukti berubah.
- Skill ini kerangka keputusan, bukan pengganti validasi implementasi nyata.
