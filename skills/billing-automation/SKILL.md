# Otomasi Billing & Langganan (Billing Automation)

Merancang sistem penagihan otomatis yang benar sejak awal: paket & harga, siklus langganan, faktur, pemulihan pembayaran gagal (dunning), prorata, dan pajak. Ini skill rujukan utama saat fase SaaS superapp billing TB Pilar Utama dibangun — aplikasi yang sama yang hari ini dipakai toko sendiri akan dijual sebagai langganan ke toko ritel lain.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `billing-automation`, komunitas) — diadaptasi 29 Nov 2026. Versi asal menunjuk berkas playbook eksternal yang tidak disertakan; adaptasi ini metodologi mandiri, teks murni.

## Kapan dipakai

- Merancang/meninjau billing langganan superapp TB Pilar Utama (paket bulanan/tahunan, masa percobaan, perpanjangan, pembatalan).
- Menyiapkan skema tagihan PilarBox Kasir (langganan Rp 79 rb/bln, early adopter Rp 49 rb dikunci).
- Menangani pembayaran gagal, perubahan paket di tengah siklus (prorata), atau faktur otomatis untuk produk digital berbayar.

Bukan untuk: faktur penjualan toko sehari-hari (itu domain aplikasi kasir/SID), atau penetapan harga itu sendiri (pakai skill `pricing`).

## Metode

### 1. Kunci definisi paket dulu
Paket, harga, interval (bulanan/tahunan), aturan prorata, masa tenggang, dan kebijakan pembatalan ditulis eksplisit sebelum kode. Harga yang sudah dijanjikan (mis. early adopter dikunci) tidak boleh berubah diam-diam oleh logika prorata.

### 2. Petakan siklus hidup langganan
Status minimal: `trial → aktif → lewat jatuh tempo (past_due) → ditangguhkan → batal → berakhir`. Setiap transisi punya pemicu, efek akses fitur, dan pesan ke pelanggan. Tidak ada status "menggantung" tanpa jalan keluar otomatis.

### 3. Faktur & pembayaran
- Nomor faktur resmi diterbitkan server, unik, tidak dipakai ulang — selaras aturan superapp (nomor resmi server, antrean offline).
- Pembayaran gagal masuk antrean retry terjadwal (mis. hari ke-1, 3, 7) dengan pemberitahuan bertahap (dunning): sopan → tegas → pemberitahuan penangguhan. Jangan menangguhkan pada kegagalan pertama.
- Setiap percobaan dan hasil dicatat di ledger; rekonsiliasi ledger vs mutasi pembayaran adalah cek wajib sebelum laporan dianggap final.

### 4. Prorata & perubahan paket
Naik paket: kenakan selisih proporsional sisa periode. Turun paket: berlaku di periode berikutnya kecuali kebijakan tertulis menyatakan lain. Semua aturan prorata diuji dengan contoh angka manual sebelum dipakai.

### 5. Pajak & kepatuhan
Modelkan kewajiban pajak per wilayah (di Indonesia: PPN bila berlaku) sebagai konfigurasi, bukan angka tertanam di kode. Verifikasi kewajiban aktual sebelum rilis produksi — skill ini bukan nasihat pajak.

### 6. Uji di sandbox, selalu
Uji seluruh siklus (daftar → bayar → gagal → retry → prorata → batal) dengan pembayaran uji. **Jangan pernah menagih pelanggan sungguhan di lingkungan uji.**

## Pagar

- Tidak ada penagihan nyata, refund, atau perubahan harga live tanpa persetujuan user untuk tindakan spesifik itu.
- Data pembayaran pelanggan tidak disimpan di berkas skill/log; gunakan token dari penyedia pembayaran.
- Angka langganan yang sudah terbit (mis. harga PilarBox) hanya berubah lewat keputusan user, bukan "optimasi" otomatis.
