# Paket Klip Veo (Gambar + Prompt)

Pakai skill ini setiap kali user ingin video gerak penuh gaya Veo. Generate video bawaan Muse terblokir permanen untuk wilayah akun ini (403, terkonfirmasi 23 Nov 2026) — jangan coba lagi. Pola yang disepakati user 26 Nov 2026: Muse menyiapkan gambar + prompt, generate dijalankan dari akun Google user (atau oleh Muse lewat API bila kuncinya sudah terpasang), Muse merakit dan menerbitkan hasilnya.

## Isi paket (selalu lengkap tiga bagian)

- **Gambar diam**: satu gambar vertikal 9:16 resolusi tinggi dengan komposisi persis adegan yang diminta (subjek utama jelas, ruang gerak untuk objek sekunder, latar dengan depth of field). Simpan di folder kerja topiknya dan kirim berkasnya sebagai lampiran, bukan sekadar tautan.

- **Prompt gerak**: satu blok prompt berbahasa Inggris siap salin dengan anatomi tetap: gerakan subjek utama (spesifik, perlahan, realistis), gerakan objek sekunder, gerakan kamera (mis. slow push-in), cahaya dan gaya (photorealistic, daylight, shallow depth of field), penjaga konsistensi ("keep the subject's face and pattern consistent"), dan negatif eksplisit: no morphing, no new objects, no people (bila tidak diminta), no text, no watermark.

- **Langkah generate**: instruksi singkat sesuai jalur yang dipilih (lihat di bawah), termasuk rasio 9:16 dan perintah mengembalikan berkas MP4 hasil generate ke chat ini untuk perakitan.

## Jalur generate dan biayanya

- **Flow dengan kredit langganan user** (Google AI Plus = 200 kredit Flow/bulan; tarif per generate: Lite 10, Fast 20, Quality 100 kredit → setara ±20/10/2 klip per bulan). Dua cara eksekusi: user menekan generate sendiri di aplikasi Gemini/Flow, atau Muse mengoperasikan Flow lewat Chrome PC user pada jendela Senin–Sabtu 07.00–16.00 WIB.

- **API Gemini** (hanya bila user sudah membuat API key + billing dan menempelkannya lewat tautan aman): Muse mengeksekusi penuh dari mesinnya. Tarif per detik, hanya tertagih bila berhasil: Lite $0,05–0,08 (klip 8 detik ≈ $0,40–0,64), Fast $0,10–0,12 (≈ $0,96), Standard $0,40 (≈ $3,20 di 1080p). Langganan Gemini TIDAK termasuk kuota API; keduanya dompet terpisah.

- Rekomendasikan Lite untuk uji format dan draf, Fast untuk tayang reguler, Standard hanya untuk konten yang sudah terbukti angkanya. Ingatkan biaya dengan jujur sebelum produksi massal; jangan membelanjakan kredit/uang user tanpa pola yang disepakati.

## Batasan teknis yang harus disampaikan apa adanya

- Satu generate Veo maksimal 8 detik (pilihan 4/6/8 detik). Video lebih panjang dibangun dengan menyambung klip: generate lanjutan dari frame terakhir atau fitur Extend (±7 detik per sambungan), lalu Muse yang menyambung, memberi musik, dan merapikan transisi di ffmpeg.

- Bila generate belum memungkinkan (kredit habis, kunci belum ada, di luar jendela PC), tawarkan versi slideshow Ken Burns dari gambar yang sama dan sebut formatnya dengan jujur sebagai slideshow gambar bergerak — bukan video AI gerak penuh.

- Setelah MP4 hasil generate diterima: periksa durasi dan isinya, tambahkan musik/subtitle sesuai standar channel tujuan, lalu terbitkan mengikuti aturan programnya (jendela unggah browser, slot daypart, gerbang evaluasi).
