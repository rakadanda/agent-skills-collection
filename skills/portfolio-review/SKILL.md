# Tinjauan Portofolio (Portfolio Review)

Menentukan portofolio sebenarnya bertaruh pada apa — yang kerap bukan yang dikira pemiliknya. Dua puluh nama bisa jadi satu taruhan terkonsentrasi, dan daftar posisi tidak akan memberitahukannya.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `portfolio-review`, MIT) — diadaptasi 29 Nov 2026. Materi edukasi metodologi, BUKAN nasihat keuangan. Batas drawdown dan aturan stop diatur skill `risk-management`, bukan di sini.

## Kapan dipakai

- Tinjauan berkala kepemilikan dan eksposur.
- Setelah drawdown, untuk memahami pendorong sebenarnya.
- Sebelum menambah posisi: melihat dampaknya ke keseluruhan.
- Menilai apakah diversifikasi itu nyata atau hanya nama.

## Alur kerja

1. **Hitung jumlah posisi efektif** — 20 nama dengan korelasi rata-rata 0,85 bukanlah 20 taruhan. Jumlah efektif (varians tertimbang rata-rata ÷ varians portofolio) menunjukkan berapa taruhan independen yang benar-benar dipegang; biasanya jauh lebih kecil dari hitungan nama.
2. **Agregasi per sektor DAN per faktor** — eksposur sektor terlihat; eksposur faktor (portofolio yang seluruhnya growth berdurasi panjang, apa pun label sektornya) biasanya tidak.
3. **Temukan taruhan tersembunyi** — sepuluh nama di sektor berbeda yang semuanya bergantung pada masukan yang sama (suku bunga, harga minyak, satu pelanggan) adalah SATU taruhan. Matriks korelasi menyingkapnya; daftar posisi menyembunyikannya. Kelompokkan posisi dengan korelasi > 0,70 sebagai satu klaster.
4. **Atribusi return** — apa yang benar-benar mendorong kinerja? Portofolio naik 12% dengan 11 poin dari satu posisi berarti prosesnya belum tervalidasi; satu posisi yang tervalidasi.
5. **Bandingkan dengan tesis** — apakah portofolio mengekspresikan pandangan yang dimaksud? Portofolio bertesis "value" yang eksposur faktornya momentum telah menyimpang.
6. **Uji tekanan** — apa yang terjadi pada portofolio ini saat pasar turun 20%, suku bunga bergerak 200bp, atau rotasi sektor?

## Aturan yang mengikat

- Korelasi naik saat krisis: portofolio yang tampak terdiversifikasi dalam keadaan normal bisa menjadi satu posisi tepat saat paling penting.
- Beta pasar 1,42 adalah keputusan leverage, disengaja atau tidak. Kebanyakan portofolio tak pernah dihitung betanya.
- Posisi yang tak ditinjau setahun adalah posisi yang alasannya sudah dilupakan. Turunkan ulang tesisnya, atau keluar.
- Bandingkan terhadap benchmark yang relevan: mengalahkan pasar dengan risiko tiga kali lipat bukan keahlian.

## Keluaran

- Eksposur sebenarnya (klaster korelasi, beta faktor, jumlah posisi efektif, bobot 5 teratas), selisih antara taruhan yang dimaksud dan yang aktual, serta risiko konsentrasi yang tak terlihat di daftar posisi.
