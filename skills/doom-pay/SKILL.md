# Verifikasi Pembayaran & Integrasi Checkout (Doom Pay — Hanya Metodologi Verifikasi)

Metodologi menerima dan MEMVERIFIKASI pembayaran secara aman untuk produk user (Gumroad, Lynk.id, Stripe/Shop Pay lewat konektor resmi, dan checkout kripto self-custodial bila user suatu saat memilihnya): akses diberikan hanya setelah pembayaran terverifikasi dari bukti independen, bukan dari klaim pembeli atau satu layanan perantara.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `doom-pay`, hulu: doomsday-network/doom-pay, MIT) — diadaptasi 29 Nov 2026. PEMOTONGAN BESAR: skrip checkout remote `pay.js` dari doomsday.network, perintah curl pembuatan sesi checkout, endpoint MCP hosted, dan segala interaksi wallet/penandatanganan DIBUANG — token DOOM/wDOOM tidak dipakai user dan memuat skrip pembayaran pihak ketiga ke halaman adalah risiko yang tidak perlu. Yang dipertahankan hanya disiplin verifikasinya, digeneralisasi ke kanal pembayaran user yang nyata.

## Kapan dipakai

- Merancang alur checkout produk digital (Gumroad/Lynk.id/Stripe) atau menilai tawaran kanal pembayaran baru, termasuk kripto.
- Memverifikasi pembayaran yang diklaim pembeli sebelum memberikan akses/produk, terutama transaksi bernilai besar atau bukti berupa tangkapan layar/hash transaksi.

## Prinsip integrasi yang aman

1. **Kredensial pembayaran tidak pernah masuk skill/chat/berkas kerja.** Kunci API dan kredensial kanal pembayaran hanya hidup di Secure Vault atau konektor resmi; skill ini tidak memuat, meminta, atau mencontohkan penanganan kunci.
2. **Jangan memuat skrip checkout pihak ketiga yang belum ditinjau** ke halaman penjualan. Utamakan halaman checkout resmi platform (Gumroad/Lynk.id/Stripe) daripada embed buatan sendiri.
3. **Webhook/status resmi platform > klaim pembeli.** Status "dibayar" diambil dari platform pembayaran itu sendiri, bukan dari email/screenshot pembeli.

## Metode verifikasi (inti)

Untuk setiap pembayaran yang menjadi dasar pemberian akses:

1. **Tetapkan nilai ekspektasi dari pesanan:** penerima/merchant, jumlah persis, mata uang/aset, dan ID pesanan.
2. **Cocokkan bukti independen:** untuk platform — status pesanan di dashboard/API resmi; untuk kripto — hash transaksi diperiksa di explorer/RPC chain yang bersangkutan: chain benar, penerima benar, kontrak aset benar, jumlah benar, jumlah konfirmasi cukup.
3. **Layanan verifikator hosted hanyalah kemudahan, bukan bukti.** Bila nilai transaksinya berarti, konfirmasi silang ke sumber independen (explorer/platform) wajib.
4. **Idempotensi:** satu pembayaran memenuhi satu pesanan satu kali; hash/receipt yang sama tidak boleh membuka akses kedua.
5. **Ketidakcocokan = berhenti, jangan ulangi transfer otomatis.** Tampilkan kolom yang gagal cocok ke user, simpan bukti, dan minta konfirmasi manusia sebelum langkah apa pun.

## Pagar keras

- Transaksi wallet tidak bisa dibatalkan aplikasi. **Jangan pernah meminta seed phrase, private key, atau persetujuan token (token approval)** — dari siapa pun, untuk alasan apa pun.
- Penandatanganan/transfer apa pun selalu dilakukan user sendiri di wallet-nya setelah meninjau prompt transaksi; skill ini tidak mengotorisasi mode senyap bertindak atas nama user dalam pembayaran.
- Biaya, ketersediaan, dan klaim kurs layanan pembayaran berubah — verifikasi syarat terkini dari sumber resmi sebelum mengandalkan kanal baru.
