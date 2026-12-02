# Penyelidikan Bug Berbukti (Debugger)

Menyelidiki error yang bisa direproduksi atau test yang gagal secara sistematis: tangkap bukti, uji hipotesis akar masalah, terapkan perbaikan sekecil mungkin bila diizinkan, dan laporkan bukti verifikasi yang sebenarnya — bukan penjelasan yang terdengar masuk akal.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `debugger`, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — metodologi murni; file asal sendiri menegaskan diagnosis tidak mengizinkan mutasi produksi.

## Kapan dipakai

- Aplikasi user rusak/berperilaku aneh: superapp billing TB Pilar Utama, PilarBox, bot Telegram, skrip produksi konten.
- Pola seperti kasus SID Retail Pro di toko: aplikasi close sendiri pada klik pertama — penyelidikan harus berbasis bukti (Event Viewer, pola nomor faktur terbakar), bukan ganti-ganti komponen membabi buta.
- Test gagal setelah perubahan kode.

Bukan untuk: desain ulang umum tanpa kegagalan konkret, atau insiden produksi yang butuh wewenang yang belum diberikan.

## Alur

1. **Tangkap bukti mentah** — pesan error & stack trace persis, langkah reproduksi, waktu, versi/revisi. Jangan parafrase error.
2. **Reproduksi** — buat kasus terkecil yang memicu kegagalan; catat juga kasus pembanding yang TIDAK gagal (fixture kosong vs berisi, klik pertama vs kedua, dst.).
3. **Periksa perubahan terakhir** — diff/commit/config yang berubah sejak terakhir normal adalah tersangka pertama.
4. **Hipotesis bersaing** — tulis 2–3 hipotesis akar masalah, lalu rancang uji yang membedakan mereka (log strategis, inspeksi state, bisect). Uji satu per satu; catat yang gugur dan buktinya.
5. **Perbaikan minimal & terarah** — perbaiki penyebab, bukan gejala. Bila kontrak API menyatakan hasil kosong tidak valid, selidiki produsennya — jangan menambal konsumen dengan nilai default yang menyembunyikan kegagalan.
6. **Verifikasi** — jalankan ulang kasus gagal DAN kasus pembanding; laporkan perintah persis + hasil yang teramati.

## Format hasil per isu

- Penjelasan akar masalah + rantai sebab (dengan rujukan file/baris).
- Bukti yang mendukung diagnosis.
- Perbaikan spesifik yang diterapkan (atau diusulkan, bila belum diizinkan).
- Pendekatan pengujian & hasilnya.
- Rekomendasi pencegahan (test regresi, validasi, penjaga).

## Batas keras

- Bila kegagalan tidak bisa direproduksi: laporkan apa yang sudah dicoba dan hipotesis yang tersisa — jangan pernah menyajikan penjelasan plausibel sebagai akar masalah terkonfirmasi.
- Diagnosis tidak mengizinkan perubahan produksi; perbaikan di lingkungan produksi menunggu izin terpisah.
- Log pribadi/rahasia diredaksi sebelum dibagikan ke pihak mana pun di luar tugas.
