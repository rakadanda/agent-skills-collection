# Audit Profil Google Business — Lawan 3 Pemenang Map Pack

Mengaudit listing Google sebuah bisnis bidang demi bidang melawan tiga bisnis yang memenangkan map pack untuk layanan utama + kotanya, memeringkat celahnya menurut faktor relevance–distance–prominence, dan menyusun draf postingan profil. Dua pemakaian: (1) TB Pilar Utama sendiri — listing-nya belum punya rating/ulasan sementara Roma Bangunan 4,9 (285 ulasan); (2) jasa untuk bisnis-bisnis di dataset Direktori Google (57 bisnis Subang–Purwakarta tanpa website). Pasangan alami skill Operator Direktori Google.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `boring-marketing-google-business-profile`, hulu: Boring Marketing, MIT) — diadaptasi 29 Nov 2026. Kunci API opsional versi asal (Firecrawl/Zernio) DIBUANG — penarikan data memakai konektor Places + `browser.search` sesuai playbook Operator Direktori Google. Skrip brand-context Claude Code dari versi asal dibuang; konteks diambil dari berkas workspace user.

## Prinsip

Untuk sebagian besar pencarian lokal, hal pertama yang dilihat pelanggan adalah tiga bisnis di peta — dan profil yang memutuskan siapa ketiganya. Selesai berarti: perbandingan yang bisa dijalankan ulang bulan depan, daftar perbaikan terperingkat singkat dengan yang berisiko dulu, dan empat draf postingan yang bisa disetujui pemilik apa adanya. Lantai metodenya tidak bisa ditawar: tidak pernah menerbitkan apa pun atas nama bisnis tanpa persetujuan pemiliknya, dan tidak pernah mengarang fakta.

## Fase 1 — Tetapkan pencarian sebagaimana pelanggan mencari

- **Layanan utama**: yang mendatangkan panggilan paling bernilai, bukan kata terluas. (TB Pilar Utama: "toko bangunan" sebagai cek utama, "toko material" sebagai cek kedua.)
- **Kota utama + 2–3 titik pencarian**: pusat kota, sekitar basis bisnis, satu wilayah bernilai tinggi yang ingin digarap. Map pack berubah mengikuti lokasi pencari — tiga teratas dari toko bukan yang dilihat pelanggan 10 km jauhnya.
- **Query**: kata layanan saja, "[layanan] near me"/"terdekat", "[layanan] [kota]".
- **Menangkap map pack**: hasil pencarian web jarang menampilkan map pack apa adanya. Jalur yang tersedia di sini: tarik kandidat via `browser.search` (niche + kota → place_id) lalu `/opt/hatch/bin/places details` sesuai konektor Places; lengkapi dengan tangkapan layar user dari HP di titik pencarian bila akurasi map pack harfiah dibutuhkan. Catat query, titik, tanggal, perangkat untuk tiap tangkapan — itu jadi baris cek-ulang di keluaran.
- PELAJARAN KERAS (dari Operator Direktori Google, terverifikasi 29 Nov 2026): konektor mengembalikan `rating: null`/0 ulasan untuk hampir semua toko Indonesia. Verifikasi silang rating & isi ulasan lewat agregator yang mengutip Google dan tandai sumbernya; jangan menyimpulkan "tidak ada rating" dari konektor saja.

## Fase 2 — Baca empat profil pada bidang yang sama

Profil bisnis + 3 pemenang map pack (dari titik utama), bidang yang sama persis:

- nama tampil, kategori utama, rating & jumlah ulasan;
- laju ulasan (tanggal 10 ulasan terbaru → ulasan/bulan) dan porsi 20 ulasan terakhir yang dibalas pemilik;
- foto (perkiraan jumlah, tanggal terbaru, foto pekerjaan nyata vs stok);
- tanggal postingan terbaru;
- jam buka, termasuk tampil "buka sekarang"/24 jam atau tidak;
- layanan yang terdaftar dan atribut yang tampil;
- halaman yang dibuka tombol website (beranda, halaman layanan, atau halaman kota) dan kecocokannya dengan layanan + kota;
- jarak dari titik pencarian.

Kategori sekunder tidak tampil di profil publik — untuk bisnis sendiri, baca dari editor profil (langkah user/bukti tangkapan layar). Bidang yang tidak teramati dicatat sekali di catatan sumber, jangan ditebak.

## Fase 3 — Cek yang bisa menghilangkan profil atau panggilan (SEBELUM pertumbuhan)

- **Nama cocok dengan papan nama dunia nyata.** Kata kunci/kota yang disisipkan ke nama melanggar pedoman Google dan mengundang suspensi.
- **Alamat.** Bisnis yang melayani di lokasi pelanggan menyembunyikan alamat dan mendaftarkan area layanan dalam batas Google. Kantor virtual & PO Box tidak diperbolehkan.
- **Setiap nomor telepon di profil menjangkau orang yang melacaknya** — nomor utama, nomor tambahan, nomor di dalam deskripsi/teks layanan, nomor WhatsApp toko. (TB Pilar Utama: WhatsApp toko 081575674673 — pastikan nomor yang sama tampil konsisten di listing.)
- **Tautan website membawa parameter pelacakan** (`?utm_source=google&utm_medium=organic&utm_campaign=gbp`); tanpanya, kunjungan profil tercatat sebagai trafik langsung.
- **Setiap tombol berfungsi** — klik tombol website/pesan/arah; tombol bawaan bisa muncul tanpa diatur pemilik dan sebagian mengarah ke galat.
- **Pesan terjawab.** Tombol Pesan di Maps mengarah ke kanal apa dan siapa yang menjawab, secepat apa. Pesan tak terjawab = lead hilang.
- **Edit usulan (suggested edits) sampai ke seseorang** — pemilik punya jendela singkat untuk menerima/menolak sebelum Google bisa menerbitkannya; cek siapa penerima notifikasinya.
- **Jam buka, termasuk jam libur, cocok kenyataan.**

## Fase 4 — Peringkat celah

Google menamai tiga faktor peringkat lokal: **relevance, distance, prominence** — dan tidak ada yang bisa membayar peringkat lebih baik. Ikat tiap celah ke satu faktor (atau ke konversi), peringkat menurut daya ungkit:

1. **Risiko Fase 3** — profil tersuspensi atau nomor tak terlacak mengalahkan segalanya.
2. **Relevance** — kategori utama vs 3 pemenang adalah bidang berdaya ungkit tertinggi bila salah; lalu kategori sekunder yang sama-sama dipakai pemenang, daftar layanan, dan kecocokan halaman tujuan tombol website. Mengubah kategori utama bisa memicu verifikasi ulang — ubah sekali, dengan sengaja.
3. **Prominence** — laju ulasan vs pemenang (ucapkan polos: "mereka ±9/bulan, kita 0"), porsi balasan pemilik, lalu rating. Foto pekerjaan nyata & profil aktif menumbuhkan kepercayaan.
4. **Konversi** — jam, foto pekerjaan nyata, deskripsi, pesan, penawaran nyata.
5. **Kebiasaan** — postingan & foto berkala; nilai dari views/panggilan, bukan klaim peringkat.

**Distance dinamai, tidak dilawan.** Bisnis yang jauh dari pusat kota mungkin tak terjangkau map pack pusat — katakan, fokuskan kerja map pack ke area sekitar basis. Jangan pernah menyarankan alamat kedua yang tidak benar-benar ditempati bisnis.

Maks 10 celah, satu baris per celah: temuan vs 3 pemenang, perbaikannya, usahanya, dan apakah pedoman resmi Google menopangnya atau ini pengalaman praktisi. Kompetitor yang melanggar aturan (nama berisi kata kunci, alamat palsu) bisa dilaporkan lewat "Sarankan edit"/formulir redressal Google — laporkan fakta, simpan tangkapan layar, jangan janjikan hasilnya.

## Fase 5 — Tulis empat postingan (draf — pemilik yang menerbitkan)

Satu postingan per minggu selama sebulan, dibangun dari bisnisnya, bukan kalender generik:

- **Cerita pekerjaan**: pekerjaan nyata terakhir — kota, masalah, yang ditemukan & diperbaiki, foto dari pekerjaan itu.
- **Pencegahan musiman**: terikat musim setempat (musim hujan: atap bocor, drainase, cat eksterior).
- **Pertanyaan nyata terjawab**: diambil dari panggilan/chat/ulasan pelanggan.
- **Penawaran**: hanya bila ada penawaran nyata dengan syarat & tanggal akhir nyata.

Aturan tiap postingan: pendek dengan inti di dua baris pertama (pratinjau memotong sisanya); tanpa nomor telepon di teks (Google bisa menolak — pakai tombol Telepon); satu tombol aksi ke halaman yang cocok + parameter pelacakan; brief foto pekerjaan nyata; tanpa daftar kota. Saring foto dari wajah, nomor rumah, plat, dokumen sebelum diunggah. Cek diam-diam tiap draf: benar (dari pekerjaan/penawaran nyata), spesifik (menamai masalah & tempat), satu aksi, foto nyata, aman kebijakan. Gagal → tulis ulang, maks dua putaran; tampilkan hanya yang lulus.

## Format keluaran

Dokumen audit (±1.200–2.500 kata termasuk 4 postingan):
1. Judul audit + tanggal + tujuannya.
2. Tabel perbandingan: bisnis vs 3 pemenang, hanya bidang yang berbeda atau menggerakkan panggilan.
3. Risiko Fase 3.
4. Daftar celah terperingkat (maks 10).
5. Empat postingan: jenis, teks, tombol, tautan, brief foto.
6. Cek-ulang bulan depan: layanan, kota, titik, query, perangkat yang dipakai — supaya bidang yang sama dibaca dengan cara yang sama.
7. Yang perlu dikonfirmasi pemilik: fakta yang menjadi tumpuan perbaikan/postingan.
8. Sumber & asumsi (maks 10 baris): tangkapan bertanggal, bidang tak teramati, yang hilang.

Simpan di folder kerja Direktori Google user; di chat sampaikan 3 celah teratas + risiko + berkas tersimpan + langkah berikutnya. Fakta GBP berubah cepat — refresh klaim faktual (batas karakter, jendela edit, dsb.) dari sumber resmi Google saat audit dijalankan, jangan mengandalkan angka dari dokumen ini.
