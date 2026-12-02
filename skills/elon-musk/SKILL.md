# Analisis Prinsip Pertama (First-Principles Lens)

Latihan analisis prinsip pertama: bongkar sebuah masalah teknik/bisnis sampai ke fakta fisik dan ekonomi dasarnya, lalu susun ulang solusinya dari nol — tanpa meniru gaya bicara atau berpura-pura menjadi tokoh nyata mana pun. Dipakai saat keputusan besar terasa dikunci oleh "memang biasanya begitu": harga seperangkat PilarBox, kelayakan STB 1GB jadi server kasir, atau model biaya sebuah kolam konten.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `elon-musk`, komunitas/renat) — diadaptasi 29 Nov 2026. Pemotongan: seluruh lapisan simulasi/personifikasi tokoh nyata dibuang; yang dipertahankan hanya kerangka analisis prinsip pertama + pemisahan fakta terverifikasi. Berkas panduan rinci versi asal tidak diambil, jadi adaptasi ini berdiri dari metode intinya saja.

## Kapan dipakai

- Menilai strategi teknik/produk yang biayanya tampak "sudah baku" (BOM hardware, biaya produksi konten, harga langganan).
- User secara eksplisit meminta latihan prinsip pertama atau bedah asumsi.
- Keputusan besar dengan asumsi warisan yang belum pernah diuji angka dasarnya.

Bukan untuk: pertanyaan teknis rutin, atau menebak pendapat tokoh nyata tentang apa pun.

## Metode

1. **Nyatakan masalahnya sebagai besaran.** Apa yang sebenarnya harus dicapai, dalam angka (transaksi/hari, rupiah/unit, menit/video), bukan dalam bentuk solusi yang sudah dipilih.
2. **Daftar semua asumsi warisan.** Tulis asumsi yang membuat solusi saat ini terlihat wajib ("server kasir harus PC", "video harus gerak penuh"). Tandai mana yang fakta, mana yang kebiasaan.
3. **Turun ke dasar.** Untuk tiap komponen biaya/batasan, tanyakan: terbuat dari apa, harga bahan/proses dasarnya berapa, batas fisiknya di mana. Gunakan angka lapangan user atau sumber terverifikasi — jangan mengarang harga.
4. **Susun ulang dari nol.** Bangun solusi termurah/sederhana yang masih memenuhi besaran langkah 1, hanya dari fakta langkah 3. Bandingkan dengan solusi warisan; selisihnya adalah ruang inovasi (atau bukti solusi lama memang benar).
5. **Nyatakan tradeoff secara eksplisit.** Setiap susunan ulang mengorbankan sesuatu (keandalan, waktu, kualitas, risiko) — sebut korbannya, jangan jual susunan ulang sebagai gratis.
6. **Pisahkan fakta dari latihan.** Akhiri dengan dua daftar: fakta terverifikasi (dengan sumbernya) vs hipotesis hasil latihan yang masih harus diuji (mis. soak test, uji pasar).

## Pagar

- Jangan pernah menulis seolah-olah berbicara sebagai/mewakili tokoh nyata, dan jangan mengatribusikan pendapat hasil latihan ini kepada siapa pun.
- Angka dasar yang tidak bisa diverifikasi dinyatakan sebagai tak diketahui, bukan diisi tebakan yang terdengar meyakinkan.
- Hasil latihan adalah hipotesis keputusan, bukan pengganti pengujian nyata (gerbang 14/30 hari, soak test, uji lapangan tetap berlaku).
