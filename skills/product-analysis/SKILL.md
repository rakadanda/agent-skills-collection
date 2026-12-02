# Analisis Produk & Funnel (Product Analysis)

Menganalisis kinerja produk dan memutuskan apa yang dibangun berikutnya: memilih metrik yang mencerminkan nilai, analisis funnel dan retensi, membedakan sinyal dari derau, dan memprioritaskan berdasarkan bukti.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `product-analysis`, MIT) — diadaptasi 29 Nov 2026. Untuk wawancara dan uji kegunaan gunakan `user-research`.

## Kapan dipakai

- "Kenapa pendaftaran turun minggu lalu?" / "Apakah fitur ini berhasil?" / "Apa yang harus dibangun berikutnya?"
- Menyiapkan analitik produk dan membaca retensi/funnel.

## Alur kerja

1. **Pilih metrik yang mencerminkan nilai yang diterima** — bukan pendaftaran, bukan page view, bukan "engagement". Tindakan apa yang berarti pengguna mendapat yang ia cari? Itulah metriknya.
2. **Lihat retensi sebelum akuisisi** — produk dengan ember bocor tak butuh lebih banyak air. Bila retensi minggu-4 hanya 8%, belanja akuisisi dituang ke lubang.
3. **Segmentasi sebelum menyimpulkan** — angka agregat menyembunyikan segalanya. Kurva retensi datar bisa jadi dua kohort: satu bertahan 60%, satu 2%. Respons yang dibutuhkan keduanya sama sekali berbeda. Segmentasi minimum: kanal akuisisi, kohort, kasus pakai, ukuran perusahaan — dan dalam praktik kami: tindakan pertama pada sesi pertama (aktivasi).
4. **Temukan titik jatuhnya, lalu temukan sebabnya** — funnel memberi tahu DI MANA pengguna pergi, tak pernah MENGAPA. Sebabnya butuh rekaman sesi, tiket dukungan, atau bertanya langsung (skill `user-research`).
5. **Bedakan gerakan dari derau** — perubahan 6% minggu-ke-minggu pada basis kecil adalah derau. Sebelum menyatakan tren, periksa apakah perubahan melampaui varians normal.
6. **Rekomendasikan sesuatu yang spesifik** — dengan dampak yang diharapkan dan cara mengetahui apakah ia berhasil.

## Aturan yang mengikat

- Metrik kesombongan (vanity) naik apa pun yang terjadi: total pengguna terdaftar, page view kumulatif, pendapatan sejak peluncuran hanya bisa naik. Metrik yang tak bisa turun tak bisa memberi tahu apa pun.
- Retensi adalah metrik produk. Segala hal lain — akuisisi, aktivasi, pendapatan — adalah hilir dari apakah orang kembali.
- Kurva retensi kohort yang mendatar telah menemukan product-market fit untuk kohort itu; yang menuju nol belum, sebagus apa pun angka awalnya.
- Contoh baku: retensi minggu-4 agregat 22% bisa menyembunyikan 71% (membuat proyek + mengundang rekan di sesi pertama), 24% (membuat proyek sendiri), dan 3% (hanya melihat-lihat) — tidak ada "masalah retensi"; yang ada masalah aktivasi pada 55% pendaftar yang tak membuat apa pun.

## Keluaran

- Metrik nilai dan posisinya, titik kegagalan spesifik di funnel atau kohort spesifik yang churn, dan rekomendasi prioritas terukur.
