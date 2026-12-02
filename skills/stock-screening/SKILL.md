# Saringan Saham (Stock Screening)

Membangun saringan (screen) yang mempersempit universe saham menjadi daftar pendek yang layak ditinjau manual — filter, bukan keputusan beli.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `stock-screening`, MIT) — diadaptasi 29 Nov 2026. Materi edukasi metodologi, BUKAN nasihat keuangan; keluaran saringan bukan rekomendasi beli.

## Kapan dipakai

- Membangun saringan sistematis untuk kandidat saham (termasuk saham BEI/IDX).
- Saringan menghasilkan ratusan nama, atau nol nama.
- Menilai apakah kriteria saringan benar-benar membedakan, atau hanya meniru masa lalu.

## Alur kerja

1. **Definisikan universe dulu** — lantai likuiditas dan kapitalisasi pasar. Saringan yang mengembalikan saham mikro tak likuid yang tak bisa ditransaksikan = mengembalikan derau.
2. **Pilih kriteria yang punya mekanisme** — setiap filter harus punya alasan *mengapa* ia bekerja, dinyatakan SEBELUM diuji. "Skornya bagus di backtest" bukan mekanisme; itu tanda bahaya.
3. **Sedikit kriteria** — 3 sampai 6. Tiap filter tambahan menaikkan peluang saringan meniru masa lalu (overfitting), bukan menangkap efek nyata.
4. **Ambang di angka bulat yang bisa dipertahankan** — ambang pertumbuhan 23,7% itu hasil fitting; 20% itu penilaian. Yang pertama tak bertahan di luar sampel.
5. **Periksa bias** — apakah universe historis memuat perusahaan yang sudah delisting/bangkrut? Bila tidak, hasil hanya mengukur yang selamat (survivorship bias). Gunakan data point-in-time: angka laporan keuangan dipakai sejak tanggal diterbitkan, bukan tanggal akhir periode (look-ahead bias).
6. **Peringkat, lalu tinjau manual** — saringan menghasilkan kandidat; keputusan dibuat analisis terpisah. Saringan tidak tahu *mengapa* sebuah saham murah.

## Aturan yang mengikat

- Saringan yang mengembalikan 300 nama belum menyaring; yang mengembalikan nol sudah overfit. Bidik jumlah yang benar-benar akan ditinjau (umumnya 10–40).
- Saham murah biasanya murah karena alasan. Tugas saringan hanya menemukan kandidat; menentukan apakah alasannya fatal adalah pekerjaan berikutnya.
- Jangan mengoptimasi ulang saringan setelah periode buruk — itu menyesuaikannya ke rezim terbaru, rezim yang paling kecil kemungkinannya berlanjut.
- Survivorship bias sendirian lazim menyumbang 1–4 poin persentase return tahunan semu pada backtest naif; keunggulan sebesar itu sering kali hanyalah biasnya.

## Keluaran

- Saringan yang mengembalikan 10–40 nama, tiap kriteria dibenarkan oleh mekanisme.
- Daftar pendek berperingkat untuk tinjauan manual (pasangkan dengan skill `earnings-analysis` dan `backtesting`).
