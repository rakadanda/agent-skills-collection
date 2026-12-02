# Analisis Kerentanan Smart Contract Ethereum — Audit Defensif dengan Slither & Mythril

Metodologi audit keamanan smart contract Solidity SEBELUM deployment: analisis statis cepat dengan Slither (90+ pola detektor lewat representasi antara) dikombinasikan analisis simbolik dengan Mythril (symbolic execution + SMT solving untuk jalur eksekusi kompleks), lalu triase dan korelasi temuan menjadi laporan audit. Sifatnya defensif murni — membaca dan menilai kode kontrak, bukan mengeksploitasi kontrak yang hidup. Relevan sebagai bekal dari eksperimen token user: kontrak yang sudah ter-deploy bersifat immutable dan memegang aset nyata, jadi audit pra-deploy adalah satu-satunya titik murah untuk menangkap kelas bug yang historically merugikan miliaran dolar di DeFi.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `analyzing-ethereum-smart-contract-vulnerabilities`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.DS-01 & PR.DS-02 (perlindungan data dan perangkat lunak), ID.RA-01 (penilaian risiko); klasifikasi temuan memakai registri SWC (Smart Contract Weakness Classification).

## ⚠️ GERBANG OTORISASI

Audit hanya kontrak yang user tulis sendiri, miliki, atau diberi izin tertulis untuk mengaudit. Analisis bersifat baca-saja terhadap kode sumber. Menguji temuan terhadap kontrak mainnet milik pihak ketiga dengan transaksi nyata berada di luar cakupan skill ini — untuk kontrak asing, jalur yang sah adalah membaca kode terverifikasi secara statis dan melaporkan lewat program bug bounty/disclosure pemiliknya (gerbang bb-methodology berlaku).

## Kapan dipakai

- Gerbang pra-deploy: sebelum kontrak apa pun diterbitkan ke testnet/mainnet.
- Tinjauan kode kontrak yang akan menerima dana pengguna atau hak administratif.
- Membaca kontrak pihak ketiga yang akan user integrasikan/interaksi (due diligence defensif).

## Kelas kerentanan utama (rujukan SWC)

- **SWC-107 Reentrancy** — panggilan eksternal sebelum pembaruan state memungkinkan penarikan berulang.
- **SWC-101 Integer overflow/underflow** — aritmetika tanpa pemeriksaan (sebagian besar teratasi kompiler Solidity ≥0.8, tetap periksa blok `unchecked`).
- **SWC-106 Unprotected SELFDESTRUCT** & **SWC-112 Delegatecall ke callee tak tepercaya** — jalur pengambilalihan/penghancuran kontrak.
- **SWC-115 Otorisasi lewat tx.origin**, **SWC-104 Unchecked call return value**, **SWC-113 DoS dengan failed call**.
- **SWC-116/120 Nilai blok sebagai waktu & sumber keacakan lemah** — manipulasi oleh penambang/validator.
- Kontrol akses hilang/terbalik pada fungsi administratif — tidak selalu bernomor SWC, selalu kritis.

## Metode

### Langkah 1 — Persiapan & pemetaan permukaan
1. Kumpulkan kode sumber persis versi yang akan di-deploy, versi kompiler (solc) yang dikunci, dan daftar dependensi.
2. Petakan permukaan: fungsi eksternal/publik, fungsi yang memindahkan nilai, fungsi administratif (owner/role), dan semua panggilan eksternal (call/delegatecall/transfer) — di sinilah temuan serius bersembunyi.
3. Catat asumsi kepercayaan: siapa owner, apakah ada proxy/upgradeability, oracle apa yang dipercaya.

### Langkah 2 — Analisis statis dengan Slither
Jalankan Slither atas proyek kontrak; keluaran JSON disimpan sebagai artefak audit. Slither cepat (detik) sehingga cocok sebagai gerbang CI pada setiap perubahan kode. Baca hasilnya per detektor, bukan sebagai skor tunggal.

### Langkah 3 — Analisis simbolik dengan Mythril
Jalankan Mythril untuk jalur yang sulit dijangkau analisis statis: reentrancy lintas fungsi, overflow pada jalur bersyarat, dan pelanggaran assertion. Mythril lebih lambat — batasi kedalaman/lingkup ke kontrak inti dan fungsi pemindah nilai. Atur versi solc agar cocok dengan proyek (manajemen versi kompiler adalah bagian dari langkah ini).

### Langkah 4 — Triase & korelasi
1. Gabungkan temuan kedua alat; temuan yang dilaporkan keduanya naik prioritas.
2. Untuk setiap temuan: verifikasi manual dengan membaca kode — apakah jalur itu benar-benar bisa dicapai, oleh peran apa, dan apa dampaknya terhadap dana/hak? Temuan yang tidak tercapai atau tanpa dampak ditandai positif palsu beserta alasannya.
3. Peringkatkan: Kritis (dana/hak bisa diambil), Tinggi (DoS permanen, penguncian dana), Sedang, Rendah, Informatif.
4. Temuan yang alat lewatkan adalah risiko nyata: tinjauan manual atas fungsi pemindah nilai dan kontrol akses tetap wajib — alat melengkapi, bukan menggantikan, pembacaan manusia.

### Langkah 5 — Laporan audit
Per kontrak: identitas (alamat/commit hash kode, versi kompiler), cakupan & metode, tabel temuan terverifikasi (SWC, lokasi, skenario dampak, perbaikan yang disarankan — mis. pola checks-effects-interactions & reentrancy guard untuk SWC-107), daftar positif palsu, dan pernyataan eksplisit atas permukaan yang TIDAK terjangkau analisis (batasan kedalaman simbolik, dependensi eksternal).

## Format keluaran

Laporan audit sesuai Langkah 5 + status gerbang: layak deploy / layak setelah perbaikan kritis ditutup & diaudit ulang / tidak layak.

## Jebakan umum

- Menjalankan alat lalu melaporkan keluaran mentah tanpa triase manual.
- Mengaudit kode yang berbeda dari yang di-deploy (beda commit/versi kompiler).
- Melewatkan konteks proxy/upgradeability — bug sering hidup di logika inisialisasi dan storage layout, bukan fungsi utama.
- Menganggap "Slither bersih" sebagai bukti aman; cakupan detektor terbatas pada pola yang dikenal.

## Batas

- Skill ini metodologi audit baca-saja saja; tidak ada skrip dari repo asal yang dibundel — jalankan Slither/Mythril dari dokumentasi resminya.
- Tidak ada eksploitasi, PoC transaksi terhadap kontrak hidup pihak ketiga, atau teknik pengurasan dana dalam cakupan skill ini.

## Catatan penerapan untuk kolam user

- Konteks user adalah eksperimen token masa lalu dan bekal programmer — bukan penerbitan kontrak bernilai nyata; perlakukan skill ini sebagai keterampilan audit baca & nilai, dengan standar bukti yang sama seperti code review biasa.
- Bila kelak menilai kontrak pihak ketiga sebelum berinteraksi (mis. sebelum memakai protokol DeFi), audit statis atas kode terverifikasi + riwayat audit publik adalah uji tuntas minimum; hasil "pernah diaudit" tanpa laporan yang bisa dibaca tidak dihitung.
- Untuk kontrak yang ditulis sendiri sebagai latihan, jalankan kedua alat di testnet/CI dan perlakukan setiap temuan kritis sebagai pemblokir — kebiasaan ini yang membedakan audit dari sekadar menjalankan alat.
- Simpan keluaran mentah kedua alat bersama laporan triase: nilai audit ada pada keputusan triasenya, dan keputusan itu harus bisa diperiksa ulang.
- Jangan pernah menguji temuan terhadap kontrak mainnet pihak ketiga dengan dana nyata "untuk memastikan" — pembuktian cukup dari pembacaan kode dan simulasi lokal.

## Daftar periksa cepat

- [ ] Kode yang diaudit = commit & versi kompiler yang persis akan di-deploy
- [ ] Permukaan terpetakan: fungsi pemindah nilai, fungsi administratif, semua panggilan eksternal
- [ ] Slither dijalankan; keluaran JSON diarsipkan
- [ ] Mythril dijalankan pada kontrak inti dengan versi solc yang cocok
- [ ] Setiap temuan ditriase manual: tercapai / tidak, oleh peran apa, dampaknya apa
- [ ] Temuan diklasifikasikan SWC dan diperingkatkan keparahannya
- [ ] Konteks proxy/upgradeability & inisialisasi ditinjau manual
- [ ] Status gerbang dinyatakan; temuan kritis menutup gerbang sampai diaudit ulang
- [ ] Permukaan yang tidak terjangkau analisis dinyatakan terbuka di laporan
