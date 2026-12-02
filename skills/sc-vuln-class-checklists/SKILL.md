# Checklist Audit per Kelas Kerentanan Smart Contract (SC Vuln-Class Checklists)

Checklist tinjauan manual terstruktur per kelas kerentanan untuk pass audit kontrak: kontrol akses, reentrancy, manipulasi oracle/harga, pinjaman kilat, proxy/upgrade, panggilan eksternal tak dicek, aritmetika, validasi masukan, logika bisnis. Dipakai mengarahkan mata saat membaca kode setelah alat otomatis (Slither/Mythril) jalan.

> Konsolidasi penulisan ulang metodologi dari LHKong7/smart-contracts-audit-skills (10 skill audit per kelas; lisensi tidak dinyatakan di repo asal — adaptasi ini penulisan ulang ringkas dengan atribusi, BUKAN salinan) — diadaptasi 29 Nov 2026. **Skrip pemindai regex dari repo asal TIDAK diadaptasi** (POTONG): meja kerja memakai Slither/Mythril yang jauh lebih kuat. Pasangan: `web3-audit-playbook`, `oracle-price-feed-audit`, `bb-presubmit-kill-gate`.

## Kontrol akses

- Cek hilang: fungsi sensitif tanpa modifier dan tanpa `require(msg.sender == ...)`. Klasik. (Termasuk: perlindungan di wrapper, tapi fungsi internal yang juga eksternal tak terlindungi.)
- Cek salah/lemah: peran yang salah (fungsi `guardian` bisa dipanggil `minter` mana pun), perbandingan terbalik/off-by-one, otorisasi `tx.origin` (bisa dipancing), cek membaca nilai yang dikendalikan pemanggil.
- Kebingungan pemanggil: otorisasi membandingkan nilai yang disuplai pemanggil (kolom `sender` di calldata — pola Balancer V2 `op.sender`); otorisasi rusak di bawah `delegatecall`; ERC-2771 `_msgSender()` memercayai forwarder tak terverifikasi; otorisasi berbasis tanda tangan tanpa nonce/domain (replay).

## Reentrancy

- Panggilan eksternal sebelum update state (pelanggaran C-E-I) — panggilan keluar saat saldo/akuntansi belum ditulis, sehingga panggilan balik melihat saldo lama.
- Single-function: re-entri rekursif ke fungsi yang sama saat state setengah terupdate.
- Cross-function: callback masuk ke fungsi *lain* yang membaca state belum terupdate; `nonReentrant` di satu fungsi tidak menolong fungsi lainnya.
- Cross-contract/multi-modul: callback menelusuri beberapa kontrak yang berbagi state.
- Read-only reentrancy: view yang dibaca protokol lain saat state tak konsisten di tengah panggilan keluar.

## Manipulasi oracle / harga

- Harga spot dari cadangan DEX (`getReserves`/`balanceOf`/`getAmountsOut`) — bisa digerakkan pinjaman kilat/blok yang sama.
- Staleness hilang: `latestAnswer`/`latestRoundData` tanpa cek `updatedAt` terhadap penundaan maksimum.
- Kelengkapan round hilang: `answer` tanpa verifikasi `answeredInRound`/`roundId`/`answer > 0`.
- TWAP jendela pendek / pool tipis.
- Sumber tunggal tanpa agregasi. (Detail penuh: `oracle-price-feed-audit`.)

## Pinjaman kilat (flash loan)

- Manipulasi oracle spot/blok-sama untuk menilai jaminan/saham/swap.
- Kepercayaan pada saldo/ukuran posisi pemanggil (diskon/tier/hak dari saldo yang dipinjam sesaat).
- Pembelian suara tata kelola & manipulasi snapshot satu blok.
- Matematika saham/akuntansi yang mengasumsikan masukan terbatas (cabang deposan-pertama, skala ekstrem).
- Pembulatan terarah yang teramplifikasi pada skala pinjaman.
- Ambang likuidasi/jaminan di atas state yang bisa dimanipulasi (likuidasi-diri).

## Proxy & upgrade

- Upgrade tak terlindungi: `upgradeTo`/`_authorizeUpgrade`/`upgrade()` tanpa otorisasi (atau peran salah).
- Proxy belum terinisialisasi: `initialize()` belum dipanggil — penyerang memanggil duluan, menjadi owner, lalu upgrade.
- Initializer publik tanpa modifier `initializer`, bisa dipanggil siapa pun kapan pun.
- Re-inisialisasi: `reinitializer` disalahgunakan; kepemilikan/konfigurasi ter-reset pasca-upgrade.
- Tabrakan layout storage antar versi; `selfdestruct`/delegatecall ke implementasi tak tepercaya.

## Kelas pendukung (ringkas)

- **Panggilan eksternal tak dicek**: nilai balik transfer/call diabaikan; token non-standar (fee-on-transfer/rebasing) diperlakukan standar; `call` tanpa batas gas/cek sukses.
- **Aritmetika**: overflow di konteks unchecked/versi lama; pemotongan (truncation) berantai; urutan perkalian-pembagian yang mengikis nilai; desimal tak konsisten antar token.
- **Validasi masukan**: alamat nol tak dicek pada fungsi kritis; array tak terbatas (DoS gas); parameter yang dikendalikan pengguna dipakai sebagai alamat tujuan transfer.
- **Logika bisnis**: invariant protokol dilanggar tanpa satu pun cek lokal dilanggar — buktikan dengan `invariant-property-testing-sc`.
