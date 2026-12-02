# Riset Pengguna (User Research)

Merencanakan, menjalankan, dan mensintesis riset pengguna yang menghasilkan bukti perilaku — bukan opini: panduan wawancara, uji kegunaan (usability test), dan sintesis transkrip menjadi temuan.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `user-research`, MIT) — diadaptasi 29 Nov 2026. Untuk funnel dan metrik gunakan `product-analysis`; untuk catatan rapat biasa gunakan skill meeting-notes.

## Kapan dipakai

- Menulis panduan wawancara pengguna.
- Merencanakan uji kegunaan.
- Mensintesis transkrip wawancara menjadi temuan.

## Alur kerja

1. **Tanyakan keputusan apa yang diberi makan riset ini** — riset tanpa keputusan melekat adalah hobi. Keputusan menentukan siapa yang diajak bicara dan apa yang ditanyakan.
2. **Tanya masa lalu, bukan masa depan** — "Ceritakan terakhir kali Anda perlu melakukan X" menghasilkan bukti. "Maukah Anda memakai fitur yang melakukan X?" menghasilkan kesopanan. Tak ada yang bisa memprediksi perilakunya sendiri, dan semua orang menjawab ya.
3. **Minta ceritanya, lalu gali** — apa yang terjadi, apa yang Anda lakukan, apa yang terjadi berikutnya, apa yang Anda lakukan saat itu tak berhasil. Jalan pintas (workaround) yang mereka bangun adalah temuannya.
4. **Dalam uji kegunaan: beri tugas, lalu diam** — "Beli yang merah, ukuran sedang." Lalu jangan bicara. Setiap petunjuk yang diberikan menghancurkan data yang dicari.
5. **Sintesis LINTAS peserta, bukan di dalam peserta** — keluhan satu orang adalah anekdot; perilaku yang sama pada lima dari delapan peserta adalah temuan.
6. **Laporkan perilaku, pisahkan dari opini** — "enam dari delapan peserta berhenti di formulir alamat" adalah bukti; "peserta bilang formulirnya membingungkan" adalah laporan tentang yang mereka katakan.

## Aturan yang mengikat

- Jangan pernah bertanya "maukah Anda memakai ini?" Jawabannya selalu ya dan tak berarti apa-apa. Tanya apa yang terakhir mereka lakukan dan berapa biayanya.
- Workaround adalah sinyal terkuat dalam riset pengguna: pengguna yang membangun spreadsheet untuk melakukan yang seharusnya dilakukan produk Anda telah memberi tahu persis apa yang harus dibangun — dan membuktikan mereka mau berusaha untuk mendapatkannya.
- Lima sampai delapan peserta menyingkap sebagian besar masalah kegunaan. Di luar itu temuan berulang; jangan menunda riset menunggu sampel besar.
- Pisahkan observasi dari interpretasi dalam catatan: "mengklik 'Lanjut' tiga kali" adalah observasi; "bingung dengan tombolnya" adalah interpretasi, dan bisa salah. Saat kata dan perbuatan bertentangan, perbuatan adalah kebenaran.

## Keluaran

- Temuan berbasis perilaku teramati, tema yang didukung banyak peserta, dan rekomendasi bertingkat keyakinan — siap menjadi masukan validasi produk (pasangkan dengan `market-validator`).
