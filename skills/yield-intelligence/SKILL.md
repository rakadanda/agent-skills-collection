# Analisis Pendapatan Pasif Berbasis Skenario (Yield Intelligence)

Membandingkan sumber pendapatan pasif (obligasi pemerintah, ETF dividen, REIT, saham preferen) secara jujur berbasis data primer bertanggal, lalu menyusun skenario alokasi ilustratif menuju target pendapatan bulanan — sebagai bahan riset perencanaan, bukan rekomendasi personal.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `yield-intelligence`, komunitas, hulu IntuiTek, MIT) — diadaptasi 29 Nov 2026. Audit: POTONG — server MCP pihak ketiga versi asal (api.intuitek.ai, tanpa autentikasi) DIBUANG seluruhnya; hanya alur mandiri berbasis riset sumber primer yang dipertahankan.

## Pagar keras (kategori finance)

- Ini metodologi **perencanaan/analisis** saja: BUKAN nasihat investasi personal, BUKAN eksekusi transaksi, tidak ada pembelian/penjualan atas nama user, tidak ada janji hasil.
- Angka harus berasal dari sumber primer (penerbit/otoritas) dengan tanggal "per tanggal" tertulis; tanpa data segar, sajikan kerangka kosong — jangan mengisi dari ingatan.
- Konteks user Indonesia: sesuaikan instrumen & pajak ke yurisdiksi yang benar-benar relevan (mis. SBN/obligasi negara, reksa dana pendapatan tetap, dividen saham IDX) dan nyatakan asumsi pajak/biaya secara eksplisit; jangan memindahkan asumsi akun AS (Roth IRA dsb.) ke perencanaan Indonesia.

## Kapan dipakai

- User bertanya berapa modal yang dibutuhkan untuk target pendapatan pasif bulanan tertentu.
- Membandingkan kelas aset pendapatan (imbal hasil vs risiko) sebagai bahan keputusan yang user ambil sendiri.

## Alur

1. **Kumpulkan parameter** — target pendapatan/bulan, modal tersedia, toleransi risiko (konservatif/sedang/agresif), horizon & kebutuhan likuiditas, yurisdiksi/pajak. Tanya hanya yang hilang dan menentukan.
2. **Pindai kelas aset dengan ukuran yang sebanding** — catat yield dari sumber primer bertanggal. Jangan mencampur ukuran berbeda seolah setara: yield-to-maturity obligasi ≠ SEC yield reksa dana/ETF ≠ yield distribusi trailing. Pisahkan pendapatan dari pengembalian modal (return of capital); jangan menahunkan satu distribusi tak biasa sebagai prakiraan andal. Klasifikasikan instrumen dengan benar sebelum membandingkan.
3. **Bandingkan risiko secara eksplisit** — durasi, kredit/gagal bayar, penurunan nilai ekuitas, risiko call/reinvestasi, mata uang, likuiditas, biaya, konsentrasi. Rumus "yield × penalti karangan" BUKAN ukuran imbal hasil teradjustasi risiko yang terkalibrasi; jangan melabeli instrumen apa pun "risiko nol".
4. **Bangun skenario, bukan satu jawaban** — dengan asumsi yield tahunan `y_i`, bobot `w_i` (total 1), modal C: pendapatan kotor tahunan termodel = C × Σ(w_i·y_i); ekuivalen bulanan = dibagi 12, dengan catatan tanggal pembayaran nyata bisa tak teratur dan pendapatan bisa turun. Sertakan skenario penurunan distribusi. Bila target tidak tercapai dalam batas risiko user, tunjukkan kekurangan (shortfall) — jangan memusatkan ke yield tertinggi demi mengejar angka.
5. **Sajikan** — tabel perbandingan (aset | yield + tanggal sumber | risiko utama | pendapatan/bulan per satuan modal) + 2–3 skenario alokasi ilustratif berlabel jelas "ilustratif, sebelum pajak/biaya, tidak dijamin".

## Anti-pola

- Mengejar yield tertinggi tanpa memeriksa keberlanjutan dividen/distribusi.
- Mengabaikan risiko durasi obligasi jangka panjang saat suku bunga naik.
- Menyajikan satu "portofolio optimal" — yang ada hanya skenario dengan asumsi tertulis.
