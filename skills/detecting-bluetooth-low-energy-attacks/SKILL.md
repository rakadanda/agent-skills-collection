# Deteksi Serangan Bluetooth Low Energy (BLE) — Pemantauan & Asesmen Pasif

Metodologi mendeteksi dan menganalisis serangan terhadap perangkat Bluetooth Low Energy: pemantauan iklan (advertising) dan koneksi, enumerasi GATT untuk audit permukaan, analisis tangkapan paket, serta deteksi spoofing dan pola man-in-the-middle. Versi asal juga memuat pengujian replay aktif dan pemecahan enkripsi BLE (crackle) — kedua bagian itu **DIPOTONG** dari adaptasi ini: yang dipertahankan adalah deteksi, pemantauan pasif, dan audit baca-saja atas perangkat sendiri. Nilai jangka panjang untuk user: perangkat IoT dan periferal BLE makin banyak di rumah/toko, dan kemampuan membedakan perilaku BLE normal dari anomali adalah keterampilan asesmen defensif.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `detecting-bluetooth-low-energy-attacks`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.IR-01 (ketahanan infrastruktur), DE.CM-01 (pemantauan berkelanjutan), ID.AM-03 (inventaris aset); MITRE ATT&CK T1011.001, T1557, T1040, T1200 sebagai konteks teknik lawan yang dideteksi.

## ⚠️ GERBANG OTORISASI

Pemantauan dan enumerasi hanya terhadap perangkat milik sendiri atau lingkungan yang user diberi izin tertulis untuk menilai. Menangkap lalu lintas BLE pihak ketiga di ruang publik dan menganalisis isinya dapat melanggar hukum privasi/penyadapan. Enumerasi GATT bersifat aktif terhadap perangkat sasaran — perlakukan seperti pemindaian: hanya perangkat sendiri/diizinkan. Pengujian replay dan pemecahan enkripsi tidak termasuk cakupan adaptasi ini sama sekali.

## Kapan dipakai

- Inventarisasi dan penilaian postur perangkat BLE sendiri (IoT, kunci pintar, sensor, periferal).
- Investigasi dugaan gangguan/spoofing BLE di lingkungan sendiri.
- Pemantauan berkelanjutan untuk indikator serangan BLE di area sensitif.

## Metode

### Langkah 1 — Penemuan lingkungan BLE (pasif)
1. Pindai iklan BLE di lingkungan sendiri pada jendela representatif; catat alamat, nama, UUID layanan yang diiklankan, dan kekuatan sinyal tiap perangkat.
2. Pisahkan perangkat yang dikenal (inventaris sendiri) dari yang tidak dikenal — perangkat tak dikenal yang persisten adalah temuan awal.
3. Untuk pemantauan lebih dalam di lingkungan sendiri, sniffer BLE khusus (kelas Ubertooth One / nRF sniffer) dapat menangkap lalu lintas iklan & koneksi secara pasif untuk analisis lanjutan.

### Langkah 2 — Enumerasi GATT untuk audit (perangkat sendiri saja)
Pada perangkat milik sendiri, enumerasi layanan, karakteristik, dan deskriptor GATT memakai klien BLE standar (rujukan asal: pustaka bleak). Yang dinilai:
- Karakteristik yang bisa dibaca dan mengekspos konfigurasi, versi firmware, atau data sensitif tanpa pemasangan (pairing) yang aman.
- Karakteristik yang bisa ditulis tanpa autentikasi pada fungsi yang seharusnya terlindungi.
- Mode pemasangan yang lemah (Just Works pada perangkat yang menangani fungsi sensitif) sebagai temuan postur — dicatat, bukan dieksploitasi.

### Langkah 3 — Analisis tangkapan paket
Analisis tangkapan (Wireshark/tshark, filter protokol BLE) untuk: urutan pemasangan dan metode yang dinegosiasikan, permintaan koneksi yang tidak biasa, dan pola lalu lintas yang menyimpang dari baseline perangkat. Fokusnya membaca bukti, bukan menyuntikkan paket.

### Langkah 4 — Deteksi spoofing & man-in-the-middle (pola indikator)
Waspadai indikator berikut pada pemantauan berkelanjutan:
- Data iklan yang sama/terkloning muncul dari alamat perangkat (BD_ADDR) yang berbeda.
- Sidik jari data iklan perangkat dikenal berubah tanpa pembaruan firmware yang sah.
- Siklus sambung/putus cepat berulang pada saluran yang sama.
- UUID layanan ganda dari alamat berbeda, atau permintaan pemasangan tak terduga di luar jendela pemakaian normal.
- Perubahan parameter koneksi yang tidak dapat dijelaskan oleh perilaku aplikasi pendamping.

### Langkah 5 — Pemantauan berkelanjutan & pelaporan
1. Tetapkan baseline: daftar perangkat sah + sidik jari iklannya + pola koneksi normal.
2. Peringatkan pada: perangkat baru persisten, kloning alamat, perubahan sidik jari, dan indikator Langkah 4.
3. Laporan per temuan: perangkat & alamat, indikator yang teramati dengan bukti tangkapan, penilaian (spoofing / perangkat asing / perubahan sah), dan rekomendasi (pembaruan firmware, mode pemasangan yang lebih kuat, segmentasi/pembatasan fungsi BLE, penggantian perangkat yang tidak bisa diamankan).

## Format keluaran

Inventaris BLE + baseline, daftar indikator teramati dengan bukti, dan tabel temuan–dampak–rekomendasi. Nyatakan eksplisit batas cakupan: jendela & lokasi pemantauan, dan bahwa pengujian aktif (replay/pemecahan enkripsi) tidak dilakukan.

## Jebakan umum

- Menganggap setiap perangkat asing sebagai serangan — lingkungan padat memang bising; baseline dan persistensi yang membedakan.
- Mengabaikan alamat privat yang berotasi (RPA): perangkat sah modern memang berganti alamat; kenali lewat sidik jari iklan dan perilaku, bukan alamat mentah saja.
- Melakukan enumerasi GATT pada perangkat orang lain "sekadar melihat" — itu interaksi aktif, masuk gerbang otorisasi.
- Melaporkan kelemahan pemasangan sebagai "terbukti bisa dibobol" tanpa pengujian — laporkan sebagai temuan postur dengan tingkat keyakinan yang jujur.

## Batas

- Skill ini metodologi deteksi/pemantauan saja; tidak ada skrip dari repo asal yang dibundel.
- Bagian yang DIPOTONG dari versi asal: pengujian replay (menyuntikkan ulang perintah tertulis ke perangkat) dan analisis pemecahan enkripsi BLE dengan crackle — keduanya pengujian ofensif aktif dan tidak dibawa ke adaptasi ini.

## Catatan penerapan untuk kolam user

- Lingkungan terdekat user: periferal dan perangkat pintar di rumah/toko (printer, sensor, kunci/akses) — inventaris BLE berkala adalah cara murah mengetahui perangkat apa saja yang sebenarnya memancarkan sinyal di area sensitif.
- Printer dan perangkat kasir berkemampuan BLE di toko layak masuk inventaris: karakteristik yang terbuka tanpa pemasangan aman adalah temuan postur nyata untuk perangkat yang menangani transaksi.
- Baseline cukup diperbarui saat ada perangkat baru atau renovasi area; jangan menjadikannya proyek pemantauan permanen tanpa kebutuhan.
- Temuan pada perangkat yang tidak bisa diperbarui firmware-nya dijawab dengan penempatan dan pembatasan fungsi (matikan BLE bila tidak dipakai), bukan dengan pengujian ofensif terhadapnya.
- Simpan tangkapan bukti hanya untuk temuan yang dilaporkan, dan hanya dari lingkungan sendiri — tangkapan lalu lintas pihak ketiga tidak disimpan.

## Daftar periksa cepat

- [ ] Lingkungan & perangkat yang dipantau milik sendiri / diizinkan tertulis
- [ ] Inventaris BLE awal selesai; perangkat tak dikenal persisten ditandai
- [ ] Enumerasi GATT hanya pada perangkat sendiri dan hasilnya dinilai sebagai postur
- [ ] Baseline sidik jari iklan perangkat sah tersimpan bertanggal
- [ ] Indikator spoofing/MITM diperiksa terhadap baseline, bukan kesan sesaat
- [ ] Rotasi alamat privat (RPA) diperhitungkan sebelum menyimpulkan kloning
- [ ] Laporan menyatakan batas cakupan dan bahwa pengujian aktif tidak dilakukan
- [ ] Temuan dijawab dengan perbaikan postur (firmware, mode pemasangan, penempatan), bukan pengujian ofensif
