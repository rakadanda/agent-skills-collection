# Backtesting Strategi (Backtesting)

Menguji strategi trading pada data historis secara jujur — membasmi bias yang membuat backtest berbohong, memodelkan biaya secara realistis, dan menilai apakah keunggulan itu nyata atau kebetulan.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `backtesting`, MIT) — diadaptasi 29 Nov 2026. Melengkapi skill `invariant-property-testing-sc` (pengujian properti) untuk konteks strategi pasar. Materi edukasi, BUKAN nasihat keuangan.

## Kapan dipakai

- Menguji strategi sebelum mempertaruhkan modal.
- Backtest terlihat "terlalu bagus untuk jadi kenyataan".
- Mendiagnosis mengapa kinerja live kalah jauh dari backtest.

## Alur kerja

1. **Basmi bias sebelum menjalankan apa pun** — survivorship (nama delisting WAJIB ada di universe), look-ahead (data hanya dipakai saat benar-benar tersedia: sinyal dari data penutupan kemarin, eksekusi di pembukaan hari ini), selection (strategi dispesifikasi SEBELUM diuji).
2. **Modelkan biaya secara jujur** — komisi, spread bid-ask, slippage yang membesar seiring ukuran dan menipisnya likuiditas (model dampak akar-kuadrat dari tingkat partisipasi), biaya pinjam untuk short. Kebanyakan "keunggulan" terbitan lebih kecil dari biaya realistis.
3. **Bagi data sebelum melihatnya** — in-sample untuk pengembangan, out-of-sample untuk validasi, dan satu hold-out terakhir yang disentuh tepat satu kali.
4. **Walk-forward** — fit ulang pada jendela bergulir, uji pada periode tepat sesudahnya. Satu fit in-sample tak mengatakan apa pun tentang strategi yang akan dijalankan ke depan.
5. **Koreksi pengujian berganda** — bila 40 varian diuji, yang terbaik tampak bagus karena kebetulan. Nilai-p yang tak disesuaikan dengan jumlah percobaan bukanlah nilai-p.
6. **Uji tekanan** — goyangkan parameter. Strategi yang hanya bekerja pada lookback 14 hari dan gagal di 13 atau 15 hari meniru derau, bukan efek.

## Aturan yang mengikat

- Rasio Sharpe di atas 2 pada strategi sederhana di pasar likuid adalah bug, bukan penemuan. Cari biasnya.
- Kesalahan paling umum = look-ahead, dan biasanya tak disengaja (memakai harga penutupan untuk keputusan intraday; memakai angka laporan pada tanggal akhir periode, bukan tanggal terbit).
- Periode out-of-sample yang sudah dilihat lalu disesuaikan lalu dilihat lagi sudah menjadi in-sample — validasi habis.
- Laporkan periode terburuk, bukan hanya rata-rata: drawdown maksimum dan DURASINYA menentukan apakah strategi bisa dijalani manusia. Jurang in-sample → out-of-sample (mis. Sharpe 1,12 → 0,54) adalah hal yang lazim, bukan pengecualian.

## Keluaran

- Metrik kinerja NETO biaya, hasil out-of-sample yang dilaporkan apa adanya, dan vonis beralasan: keunggulan nyata / belum terbukti / artefak bias.
