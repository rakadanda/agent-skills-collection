# Penjelas Lightning Channel Factories (Lightning Factory Explainer)

Menjelaskan konsep Bitcoin Lightning Network — khususnya channel factories dan protokol SuperScalar — dengan bahasa yang bisa diikuti non-spesialis: UTXO bersama, pohon Decker–Wattenhofer, timeout, dan tradeoff penskalaan Layer 2 tanpa soft fork. Berguna sebagai bahan riset/konten edukasi kripto yang akurat, bukan sebagai panduan operasional keuangan.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `lightning-factory-explainer`, komunitas) — diadaptasi 29 Nov 2026. Penjelasan konseptual saja; seluruh pagar keuangan user di bawah ini mengikat dan tidak ada di versi asal.

## Kapan dipakai

- Menjelaskan/menulis materi edukasi tentang Lightning Network, channel factories, atau penskalaan Bitcoin.
- Menilai klaim teknis pihak ketiga tentang solusi onboarding Lightning massal.

Bukan untuk: membuka channel, menjalankan node dengan dana, memilih wallet kustodial, atau saran investasi.

## Inti konsep (kerangka penjelasan)

- **Masalahnya:** setiap channel Lightning klasik butuh transaksi on-chain; miliaran pengguna tidak muat di ruang blok Bitcoin.
- **Channel factory:** banyak pihak berbagi satu UTXO on-chain dan mengelola banyak channel di dalamnya secara off-chain — satu jejak on-chain untuk banyak channel.
- **SuperScalar:** pendekatan factory berlapis memakai pohon Decker–Wattenhofer (struktur timeout bertingkat) agar peserta bisa keluar sepihak (unilateral exit) tanpa kerja sama semua pihak, dengan jendela waktu yang aman.
- **Tradeoff yang wajib disebut:** likuiditas terkunci, kebutuhan liveness/watchtower, kompleksitas dibanding channel biasa, dan asumsi kepercayaan per desain. Penjelasan yang hanya menjual kelebihan = tidak lolos.

## Cara menjelaskan

1. Mulai dari masalah penskalaan, bukan dari nama protokol.
2. Satu analogi konkret (mis. satu rekening bersama dengan banyak sub-buku) lalu petakan kembali ke UTXO dan timeout.
3. Akhiri dengan "apa yang belum terbukti di produksi" — status riset vs pemakaian nyata dibedakan tegas.

## Pagar keras (aturan user, tidak bisa ditawar)

- **Tidak menerima, meminta, menyimpan, atau menangani private key / seed phrase siapa pun — dalam bentuk apa pun.**
- **Tidak ada trading memecoin atau transaksi kripto otonom dengan dana user.**
- Skill ini tidak menjalankan node, tidak membuka channel, tidak menyentuh dana; murni penjelasan & riset.
- Klaim teknis dari materi promosi proyek diperlakukan sebagai klaim belum terverifikasi sampai ada sumber teknis primer.
