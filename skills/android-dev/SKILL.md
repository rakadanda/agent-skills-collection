# Pengembangan Aplikasi Android (Android Dev)

Panduan keputusan & kualitas untuk membangun aplikasi Android — native Kotlin, cross-platform (Flutter/React Native/KMM), atau hybrid — dari pemilihan stack sampai rilis. Konteks user: aplikasi TB Pilar Utama saat ini web (PC via browser, Android via Add to Home Screen) dan versi mandiri Android adalah fase lanjutan superapp billing/PilarBox; skill ini dipakai saat fase itu dibuka atau saat menilai aplikasi pendamping kasir.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `android-dev`, komunitas) — diadaptasi 29 Nov 2026. Berkas panduan rinci (`references/detailed-guide.md`) dari repo asal tidak ikut dibundel; adaptasi ini metodologi mandiri dari kerangka seksinya.

## Kapan dipakai

- Memilih stack Android untuk produk baru (pendamping kasir, aplikasi pelanggan toko, klien PilarBox).
- Menyiapkan arsitektur, strategi testing, pipeline rilis, atau men-debug crash/performa aplikasi Android yang sudah ada.

## Metode

### 1. Pemilihan stack (keputusan pertama, jangan dibalik)
- **Native Kotlin + Jetpack Compose** — performa & akses API perangkat terbaik; biaya: hanya Android.
- **Flutter** — satu basis kode Android+iOS, UI konsisten; biaya: ukuran aplikasi & jembatan native untuk fitur khusus (printer thermal/bluetooth, scanner — relevan untuk kasir: uji dukungan plugin-nya lebih dulu).
- **React Native / KMM** — bila tim/ekosistem sudah di sana.
- Untuk kebutuhan user saat ini: uji dulu apakah PWA/web cukup (keputusan berdiri: web dulu, APK kemudian). Native hanya bila ada kebutuhan perangkat keras atau Play Store yang nyata.

### 2. Arsitektur
- Pisahkan UI, domain, data (repository pattern); satu arah aliran data; state eksplisit.
- Mode offline adalah syarat, bukan fitur, untuk aplikasi kasir: antrean lokal + sinkronisasi saat jaringan kembali, nomor resmi dari server.

### 3. Kualitas & pengujian
- Tangani error sebagai jalur utama: jaringan putus, penyimpanan penuh, izin ditolak.
- Strategi uji berlapis: unit (logika), integrasi (database/sinkron), uji perangkat nyata untuk fitur perangkat keras (cetak, scan) — emulator tidak cukup.

### 4. Build & rilis
- Versioning disiplin, build rilis terpisah dari debug, periksa kebijakan Play Console TERKINI sebelum submit (ambang & syarat berubah).
- Snippet dari sumber mana pun adalah pola arsitektur, bukan aplikasi utuh: sesuaikan nama paket, versi dependensi, izin, dan pengungkapan privasi ke proyek nyata.

## Batas

- Hanya Android; bukan panduan iOS/App Store.
- Tidak menggantikan QA perangkat, tinjauan keamanan, atau tinjauan privasi/hukum sebelum rilis produksi.
