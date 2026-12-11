# Analis Pemasaran — Dari Angka ke Keputusan Kolam

Mengubah data mentah menjadi keputusan: kolam mana yang layak digandakan, di mana corong bocor, konten mana yang benar-benar menggerakkan penjualan. Mencakup atribusi, analisis corong, kohort, CAC/LTV, dasbor, dan penyajian temuan agar ditindaklanjuti.

> Diadaptasi dari aicodedecode/awesome-muse-skills (skill `marketing-analyst`; katalog komunitas, lisensi per skill tidak dinyatakan — adaptasi ini penulisan ulang metodologi, bukan salinan) — diaudit statis & diadaptasi 11 Des 2026. Bagian yang dibuang: marketing mix modeling dan infrastruktur data korporat (butuh data bertahun-tahun, tidak relevan skala kolam).

## Kapan dipakai

- Memutuskan alokasi waktu/anggaran antar kolam dan platform.
- Mendiagnosis penurunan views, pengikut, atau penjualan.
- Menyusun laporan gerbang hari ke-14/30 dan laporan bulanan portofolio.
- Menilai ROI sebuah kolam, produk digital, atau layanan jasa.
- Menguji apakah sebuah perubahan (jam tayang, format, hook) benar-benar bekerja.

## Aturan tetap user (mengikat di atas skill ini)

- Angka berlabel TERKONFIRMASI / MUNGKIN / MENUNGGU; jangan mengarang angka yang tidak terbaca.
- Vonis gerbang memakai metrik platform sendiri; samakan angka lintas sumber sebelum menyimpulkan (skill cross-source-metric-reconciliation).
- Margin bersih sesudah potongan platform adalah ukuran uang yang sah (aturan ≥17% Kolam Celah; margin bersih Rp30 rb Velmuna), bukan omzet kotor.
- Laporan blak-blakan: jelek dibilang jelek, dengan angka.

## Konsep inti

**Model atribusi.** Sentuhan pertama mengkreditkan penemuan, sentuhan terakhir mengkreditkan konversi, multi-sentuh membagi kredit. Tidak ada model yang "benar" — tiap model menjawab pertanyaan berbeda. Untuk kolam: pos yang memperkenalkan produk vs pos yang menutup penjualan sering berbeda; jangan matikan yang pertama hanya karena yang terakhir yang tercatat menjual.

**Disiplin penanda.** Tautan ber-UTM konsisten (sumber, medium, kampanye) adalah fondasi. Satu konvensi penamaan, didokumentasikan, ditegakkan. Penanda berantakan membuat analisis mustahil.

**Analisis corong.** Lacak konversi antar tahap: views → profil → pengikut → klik tautan → beli. Penurunan relatif terbesar adalah titik ungkitnya. Segmentasikan per kolam, platform, dan format.

**Analisis kohort.** Kelompokkan menurut periode akuisisi atau perilaku, lalu lacak retensi/pendapatan dari waktu ke waktu. Kohort membedakan perubahan yang benar-benar memperbaiki dari yang hanya bertepatan dengan pertumbuhan. Selalu kohort sebelum menyimpulkan; agregat berbohong.

**CAC dan LTV.** Biaya akuisisi = belanja pemasaran+penjualan ÷ pelanggan baru. Nilai seumur hidup = pendapatan rata-rata × margin kotor × umur pelanggan. Sehat bila LTV:CAC di atas 3:1. Lacak per kanal — rata-rata campuran menyembunyikan bencana. Untuk kolam organik, "biaya" termasuk jam produksi; hitung jujur.

**Inkrementalitas.** Pertanyaan emas: apakah hasil ini tetap terjadi tanpa usaha ini? Uji tahan (holdout), perbandingan sebelum/sesudah, dan segmentasi memisahkan angkat nyata dari korelasi. Atribusi klik-terakhir mengkreditkan corong bawah berlebihan dan membuat corong atas kelaparan.

**Atribusi laporan-diri.** Tanyakan "tahu dari mana?" di formulir/chat penjualan. Kasar, tapi menangkap corong gelap (grup, mulut ke mulut, komunitas) yang tidak terlihat pelacakan. Perlakukan sebagai arah, triangulasi dengan data lain.

## Alur kerja

1. **Rumuskan pertanyaan.** "Kolam mana yang dapat jam produksi tambahan?" mengalahkan "analisis data pemasaran". Tulis keputusan yang harus diinformasikan analisis ini.
2. **Audit data.** Penanda konsisten? Angka antar platform cocok? Definisi metrik sama di semua laporan? Perbaiki pencatatan sebelum menganalisis.
3. **Bangun pandangan corong.** Konversi tahap-ke-tahap, keseluruhan dan per kolam/platform. Temukan kebocoran terbesar.
4. **Analisis inti.** CAC vs LTV per kanal, kurva retensi kohort, ROI per kolam dengan atribusi yang sesuai, tren dari waktu ke waktu (membaik atau memburuk?).
5. **Temukan ceritanya.** Data tidak bicara; analis yang bicara. Pimpin dengan wawasan ("views naik tapi klik produk turun — hook menarik penonton yang salah"), lalu bukti, lalu rekomendasi.
6. **Rekomendasi & tindak lanjut.** Tiap analisis berakhir: apa yang dilakukan, dampak yang diharapkan, bagaimana tahu berhasil. Tinjau lagi sesudah perubahan jalan.

## Protokol investigasi anomali

1. Verifikasi data (pencatatan rusak? sesi lepas? pos terjadwal gagal tayang?)
2. Cek faktor luar (musiman, hari raya, gangguan distribusi platform, checkpoint)
3. Segmentasikan (kolam, platform, format mana yang berubah?)
4. Rumuskan hipotesis
5. Validasi dengan sumber kedua sebelum merekomendasikan tindakan

## Dasbor

Audiens dulu: pemilik butuh 5 angka, pengelola butuh diagnostik. Hierarki KPI → tren → rincian; beri anotasi pada perubahan (ganti format, jam tayang, label AI); tren lebih penting daripada potret sesaat. Dasbor yang tidak dibuka siapa pun adalah dekorasi — distribusikan wawasannya.

## Komunikasi analisis

Temuan utama → bukti pendukung (maks 2–3 grafik/tabel) → keterbatasan → rekomendasi → langkah berikut. Analis yang merekomendasikan diundang lagi; yang hanya mendeskripsikan digantikan otomatisasi.

## Jebakan umum

- Analisis tanpa pertanyaan: menjelajah data tanpa arah menghasilkan temuan menarik tapi tidak berguna.
- Menyembah sentuhan terakhir: mengkreditkan klik terakhir saja meremehkan kanal kesadaran.
- Metrik kesombongan: impresi dan klik tanpa konteks biaya/konversi menyesatkan.
- Mengabaikan kualitas data: sampah masuk, sampah keluar.
- Korelasi sebagai sebab: "penjualan naik sesudah ganti thumbnail" bukan bukti.
- Laporan tanpa rekomendasi: tiap laporan harus menggerakkan keputusan.
- Rata-rata campuran: CAC keseluruhan tampak sehat sementara satu kanal membakar uang.
- Kelumpuhan analisis: model sempurna sementara keputusan menunggu. Kotakkan waktu, jawab arah dengan cepat, perhalus kemudian.
