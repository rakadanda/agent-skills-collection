# Manajemen Risiko Trading (Risk Management & Position Sizing)

Menetapkan batas yang mencegah periode kalah menjadi periode terakhir — dan menegakkannya secara mekanis, karena saat batas itu paling penting adalah saat kita paling ingin melanggarnya. Termasuk penentuan ukuran posisi (position sizing).

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `risk-management` + inti `position-sizing`, MIT) — diadaptasi 29 Nov 2026. Materi edukasi metodologi, BUKAN nasihat keuangan. Untuk tinjauan eksposur portofolio lihat `portfolio-review`.

## Kapan dipakai

- Menetapkan batas risiko untuk strategi atau akun.
- Di tengah drawdown: memutuskan apakah ukuran harus dikecilkan.
- Sebelum masuk trade: memeriksa trade terhadap aturan (gerbang pra-trade).
- Menentukan ukuran posisi dari jarak stop dan anggaran risiko.

## Alur kerja

1. **Tetapkan batas saat tenang** — risiko maksimum per trade (patokan umum 1% ekuitas), eksposur total maksimum, eksposur per sektor (mis. 30%), risiko agregat posisi berkorelasi (mis. 4%), drawdown maksimum sebelum de-risking. Tuliskan. Harus diputuskan sebelum diuji pasar.
2. **Ukuran posisi dari stop, bukan dari keyakinan** — ukuran = (ekuistas × % risiko × pengali drawdown) ÷ jarak stop. Trade tanpa stop = risiko tak terdefinisi = DITOLAK di gerbang.
3. **Definisikan circuit breaker drawdown** — jadwal mekanis, mis.: DD 5% → pengali 0,75; 10% → 0,50; 15% → 0,25; 20% → 0 (BERHENTI total, tinjau strateginya, bukan pasarnya).
4. **Agregasi risiko berkorelasi** — posisi satu sektor/faktor/tema adalah satu risiko. Jumlahkan.
5. **Gerbang setiap trade** — periksa terhadap semua batas SEBELUM masuk, secara mekanis: stop terdefinisi? risiko dolar ≤ batas saat ini? eksposur sektor sesudahnya ≤ batas? risiko berkorelasi agregat ≤ batas? rilis laba ≤ 2 hari (risiko gap tak terukur)? Checklist yang dibuka setelah posisi masuk bukan gerbang.
6. **Hormati stop** — stop adalah risikonya. Menggeser stop menjauh setelah masuk mengubah kerugian terdefinisi menjadi tak terdefinisi — cara paling umum akun hancur.
7. **Tinjau aturannya, bukan hasilnya** — trade yang mengikuti aturan dan kalah adalah trade bagus; trade yang melanggar aturan dan menang adalah trade buruk, dan akan diulangi.

## Aturan yang mengikat

- Menggeser stop = dosa utama. Stop ditaruh di titik tesis salah; menggesernya berarti tesis salah dan kita tetap bertahan.
- Circuit breaker harus mekanis: dalam drawdown, penilaian terganggu tepat saat paling dibutuhkan — untuk itulah aturan ada.
- Kecilkan ukuran DI DALAM drawdown, bukan setelah pulih. Mempertaruhkan persentase yang sama dari akun yang lebih kecil sudah merupakan pengurangan; memotong persentasenya juga adalah yang menghentikan compounding kerugian.
- Korelasi bukan angka statis — ia melonjak saat pasar jatuh, tepat saat diversifikasi yang diandalkan berhenti ada.
- Batas yang dilanggar saat tak nyaman bukanlah batas; ia preferensi. Lacak kepatuhan pada aturan TERPISAH dari laba-rugi — hanya satu dari keduanya yang ada di kendali kita.

## Keluaran

- Lulus/gagal per batas untuk trade yang diusulkan, pengurangan ukuran yang diwajibkan bila ada, dan alasan penolakan yang dinyatakan eksplisit.
