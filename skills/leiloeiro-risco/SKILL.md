# Penilai Risiko Lelang & Jual-Beli Tertekan (Auction Risk Scorer)

Mengalihkan metode skor risiko lelang properti Brasil (skor 40 poin, uji tekan 4 skenario, ROI tertimbang risiko) ke konteks umum: menilai properti/barang yang dijual lewat lelang, eksekusi, atau jual-cepat di Indonesia — sebelum user menaruh uang. Inti yang dipertahankan dari versi asal justru kerendahan hatinya: skor adalah heuristik tanpa kalibrasi probabilitas, dan dokumen esensial yang hilang MEMBLOKIR rekomendasi berapa pun skornya.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `leiloeiro-risco`, komunitas, Risk safe di katalog) — diadaptasi 29 Nov 2026. Adaptasi ramping lintas konteks: rujukan pasal Brasil (CPC/IPTU/ITBI) dibuang, diganti padanan pemeriksaan umum Indonesia (sertifikat, IMB/PBG, tunggakan, status huni, sengketa) yang wajib diverifikasi ke sumber resmi/ahli setempat.

## Kapan dipakai
- User mempertimbangkan ikut lelang properti (KPKNL/bank), membeli tanah/rumah "harga miring", atau aset sitaan untuk jaringan properti syariahnya.
- Menilai penawaran jual-cepat yang diskonnya tidak wajar.

## Metode — skor 40 (heuristik, bukan probabilitas)
Nilai tiap baris 0–maks; "tidak terverifikasi" = pendings, BUKAN nol risiko:
1. **Legalitas & dokumen (maks 12):** sertifikat & kesesuaian nama, tidak dalam sengketa/blokir, perizinan bangunan, kesesuaian peruntukan.
2. **Beban keuangan tersembunyi (maks 10):** tunggakan pajak/iuran, utang yang mengikuti aset, biaya balik nama & eksekusi.
3. **Kondisi & okupansi (maks 8):** masih dihuni pihak lain, kondisi fisik, akses jalan/utilitas.
4. **Pasar & likuiditas (maks 10):** harga pembanding nyata di area itu, waktu jual wajar, kedalaman permintaan (konteks lokal user: Pagaden Barat/Subang & Jabodetabek berbeda jauh — jangan campur pembanding).

**Uji tekan 4 skenario:** lancar / terlambat kosong / biaya membengkak / harga jual turun — hitung ROI tiap skenario dengan arus kas bertanggal, sesudah semua biaya & pajak, horizon yang sama antar-skenario.

## Pagar
- Dokumen esensial hilang/tidak bisa diperiksa → vonis "JANGAN BID" tanpa memandang skor.
- Angka diskon/ROI dari penyelenggara lelang adalah klaim pihak berkepentingan: verifikasi ke pembanding independen.
- Sebelum bid sungguhan: wajib tinjauan ahli hukum/notaris setempat — skill ini alat saring awal, bukan nasihat hukum final.
