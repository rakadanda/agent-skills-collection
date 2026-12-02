# Operator Direktori Google

Playbook mengubah direktori bisnis Google (Maps/Places) menjadi uang dan intelijen: dataset lead, laporan tambang keluhan, peta prospek untuk produk sendiri, dan bahan konten kolam. Aset dasarnya gratis — yang membayar adalah bisnis yang terdaftar di dalamnya.

## Prinsip inti

- Google tidak membayar kita; bisnis yang terdaftar di Maps yang membayar. Direktori = basis data lead hidup: nama, kategori, alamat, nomor bisnis, jam buka, rating, jumlah ulasan, dan kolom website (terisi/kosong).
- Datanya sendiri hanya bahan baku. Nilai lahir dari bentuk jadinya: daftar tersaring, laporan intelijen, peta prospek, atau jasa yang menempel pada daftar itu.
- Dahulukan pemakaian untuk produk user sendiri (PilarBox Kasir, TempoKu, JanjiKu, produk RAB, Set Dekor) sebelum menjual datanya sebagai komoditas — tiketnya beda kelas.
- Pisahkan selalu dua kelas hasil: yang 100% bisa dieksekusi Muse (produksi data/intelijen/konten) dan yang berhenti di langkah user (akun, pembayaran masuk, penarikan, persetujuan penjualan). Laporkan kelasnya dengan jujur, jangan dicampur.

## Cara menarik data (konektor Places)

- Alur resmi di lingkungan ini: `browser.search` dengan query niche + kota untuk mendapatkan place_id numerik, lalu `/opt/hatch/bin/places details <id...>` (pakai `--summary` untuk daftar, detail penuh bila perlu ulasan). Baca `/opt/hatch/connectors/places/CONNECTOR.md` sebelum mulai.
- PELAJARAN KERAS (terverifikasi 29 Nov 2026): untuk toko Indonesia, konektor mengembalikan `rating: null` dan 0 ulasan hampir selalu. Jangan menyimpulkan "tidak ada rating" dari konektor — verifikasi silang rating & teks ulasan lewat agregator yang mengutip Google (ulastempat, tokoterdekat, dsb.) dan tandai sumbernya di laporan.
- Status website "kosong" didefinisikan ketat: pada ringkasan detail tidak ada tautan bertipe `website`. Tautan sosial bawaan listing (fb_page, ig_account, ig_explore_place) BUKAN website.
- Baris yang tidak terverifikasi ditulis apa adanya ("tidak terbaca" / "belum terverifikasi") — jangan pernah mengarang nomor telepon, rating, atau isi ulasan.
- Hasil penarikan adalah kandidat dari pencarian niche+kota, bukan sensus lengkap satu kabupaten. Nyatakan cakupannya di setiap deliverable.
- Jaga volume penarikan wajar per niche/kota (wilayah abu-abu ToS Google); jangan merancang ide yang menuntut penarikan brutal jutaan baris.

## Menu monetisasi (sumber kebenaran)

- Bank lengkap: `~/workspace/research_notes/bank-100-ide-direktori-google-20261129.md` — 100 ide, 10 kategori × 10, masing-masing dengan pembayar, kisaran harga patokan, dan langkah eksekusi.
- Saringan 100% Muse: `~/workspace/research_notes/ide-100-persen-claude-20261129.md` — 28 dari 100 lolos tanpa satu pun langkah user (semua Konten Kolam, sebagian besar Riset Keputusan Sendiri + Magnet & Funnel, sebagian Senjata Produk Sendiri). Semua ide jualan langsung gugur dari saringan ini karena uangnya melewati akun/pembayaran/persetujuan user — produksinya tetap bisa Muse kerjakan, ujung penjualannya yang bukan.
- Riset dasar & peringkat kecepatan: `~/workspace/research_notes/riset-monetisasi-direktori-google-20261129.md`.
- Urutan eksekusi bawaan: (1) tambang keluhan niche-kota, (2) dataset bisnis tanpa website, (3) website 1 halaman berpratinjau, (4) peta prospek produk sendiri, (5) basis data niche di Lynk.id. Langkah 1–2 berbagi bahan baku yang sama; kerjakan berurutan, jangan paralel buta.

## Playbook deliverable

### Dataset bisnis tanpa website
- Saring emas: website kosong + bisnis aktif (ulasan ≥20 bila terbaca, atau bukti aktivitas lain). Niche prioritas: bengkel, salon/barber, kontraktor/renovasi, jasa margin tinggi per pekerjaan.
- Keluaran: tabel per niche — nama, alamat ringkas, nomor bisnis publik, rating/jumlah ulasan (atau "tidak terbaca"), status website. Contoh jadi: `~/workspace/dataset-bisnis-tanpa-website-subang-purwakarta.md` (57 bisnis: bengkel 27, salon/barber 25, kontraktor 5).
- Pasangannya: pratinjau website 1 halaman yang sudah jadi menaikkan konversi jauh di atas pesan penawaran generik — tawarkan menunjukkan, bukan menjelaskan.

### Laporan tambang keluhan
- Tarik ulasan bintang ≤3 satu niche di satu wilayah, kelompokkan: harga tidak transparan, pelayanan, stok, pengiriman, kualitas barang, pembayaran, jam buka/info tidak akurat, parkir/akses, lain-lain. Satu ulasan boleh masuk >1 kategori.
- Sertakan: tabel per toko (rating, jumlah ulasan, keluhan terbanyak), total per kategori, kutipan asli pendek per kategori, dan bagian "peluang untuk bisnis user" berisi satu langkah penangkal konkret per kategori teratas.
- Jujur soal lantai data: bila teks ulasan rendah yang tertangkap sedikit, sebut itu lantai minimum, bukan potret penuh; lengkapi dengan sinyal struktural (jam buka mustahil, tutup di hari ramai, peringatan nomor palsu). Contoh jadi: `~/workspace/tambang-keluhan-toko-bangunan-subang.md` — temuan terbesarnya justru posisi user sendiri: listing TB Pilar Utama tanpa rating & tanpa ulasan, sementara Roma Bangunan 4,9 (285 ulasan).

### Peta prospek produk sendiri
- PilarBox Kasir → toko bangunan & ritel per kabupaten; TempoKu → grosir/distributor/toko tempo; JanjiKu → usaha jasa berbasis janji temu; produk RAB → kontraktor & pemborong; Set Dekor → toko dekor/hadiah untuk konsinyasi.
- Keluaran per prospek: nama, kota, nomor bisnis, satu baris alasan cocok. Daftar ini TIDAK dijual — dipakai sendiri.

### Konten kolam dari Maps
- Tambang topik: rating terburuk/terbaik, nama tempat teraneh, permata tersembunyi per kota, keluhan paling absurd — bahan Kok Bisa Nusantara, Atlas, Lagi Rame. Patuhi standar diferensiasi antar-platform dan aturan kata kunci YouTube yang berlaku.

## Kepatuhan (tidak bisa ditawar)

- Hanya data kontak BISNIS yang memang dipublikasikan listingnya; tidak ada data pribadi perorangan.
- Outreach selalu personal dan volume rendah; pengiriman massal = nomor diblokir WhatsApp dan reputasi rusak.
- Tanpa ulasan palsu, tanpa engagement palsu, tanpa janji penghasilan ke calon pembeli data/jasa.
- Tidak ada promosi berbau kripto/koin atau penawaran bisnis lewat channel anak (Kiki Nyanyi, Kenapa Ya?) — firm.
- Harga yang ditulis di materi riset adalah patokan pasar, selalu ditandai sebagai patokan, bukan janji hasil.
