# Uji Beban k6 (k6 Load Testing)

Merancang dan membaca uji beban HTTP/API dengan k6 untuk membuktikan kapasitas sebelum dijual — kasus utama: gerbang PilarBox Kasir (target 500 transaksi/hari, ledakan desain 6 transaksi/menit, soak test 1.000 transaksi/hari) dan API superapp billing TB Pilar Utama.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `k6-load-testing`, komunitas) — diadaptasi 29 Nov 2026. Vonis audit: POTONG ringan — contoh autentikasi asal dipertahankan hanya sebagai pola akun uji sintetis; pagar lingkup & izin target dari file asal dipertahankan penuh.

## Kapan dipakai
- Membuktikan server kasir Go+SQLite di B860H sanggup menahan beban desain sebelum gerbang jual.
- Uji regresi performa setelah perubahan skema/indeks/laporan.
- Membandingkan dua versi dengan skenario yang sama persis.

## Sebelum menjalankan (wajib)
Konfirmasi tertulis: target & lingkungan persis (lokal/dev — BUKAN endpoint publik pihak ketiga), batas atas VU/laju/durasi, jendela waktu, kondisi berhenti, efek samping hilir, dan pembersihan data uji. Mulai dari 1 VU. Contoh skrip bukan izin menekan endpoint mana pun. Mengunggah hasil ke layanan cloud k6 butuh izin tersendiri (biaya + data keluar).

## Metode
1. **Skenario realistis, bukan asal ramai.** Modelkan campuran nyata toko: mayoritas baca katalog/harga, sebagian kecil tulis penjualan (1 penjualan = 1 commit), sesekali laporan — laporan tanpa indeks adalah tersangka leher botol yang sebenarnya.
2. **Threshold sebagai gerbang.** Tetapkan sejak awal, mis. `http_req_duration: p(95)<500ms`, `http_req_failed: rate<1%`. Checks saja tidak menggagalkan run — threshold pada checks yang menentukan lulus/gagal fungsional.
3. **Data uji sintetis.** Akun & produk fixture khusus uji beban; jangan memakai kredensial akun sungguhan atau data pelanggan. Alokasi pengguna uji harus sebanding dengan konkurensi — pemakaian ulang modulo yang ceroboh mengacaukan hasil autentikasi.
4. **Naik bertahap:** smoke (1 VU) → beban desain → ledakan (burst) → soak (durasi panjang). Catat di titik mana latensi/ error mulai naik dan sumber daya apa yang jenuh (CPU, disk, WAL checkpoint).
5. **Baca hasil per endpoint**, bukan hanya rata-rata global; p95/p99 jalur penjualan yang menentukan rasa di kasir.

## Pagar
- Tidak ada uji beban ke layanan pihak ketiga (marketplace, API pembayaran, situs orang lain) — itu bisa dianggap serangan dan melanggar ketentuan mereka.
- Hentikan run saat threshold keselamatan jebol atau target menunjukkan gangguan nyata di luar rencana.
- Hasil uji di mesin uji tidak otomatis berlaku untuk B860H; angka final harus dari perangkat sasaran atau yang setara.
