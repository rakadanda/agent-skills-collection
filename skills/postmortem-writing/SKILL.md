# Penulisan Postmortem Tanpa Menyalahkan (Postmortem Writing)

Menulis postmortem insiden yang blameless: kronologi faktual, akar masalah sistemik, dan butir tindakan yang benar-benar mencegah kejadian berulang — bukan mencari kambing hitam. Relevan untuk insiden produksi user: SID Retail Pro yang close sendiri di toko, crash aplikasi billing, kegagalan rilis, atau layanan PilarBox mati di jam dagang.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `postmortem-writing`, komunitas, Risk: none di katalog) — diadaptasi 29 Nov 2026. Vonis audit: AMAN (panduan penulisan murni, tanpa perintah/teknologi wajib).

## Kapan dipakai

- Sesudah insiden nyata: aplikasi toko crash berulang, data transaksi terganggu, rilis rusak, channel/halaman terkena pembatasan.
- Bukan untuk: gangguan sepele sekali lewat tanpa dampak, atau "postmortem" yang tujuannya menghukum orang — itu bukan postmortem.

## Prinsip

- **Blameless**: fokus pada sistem, proses, dan celah penjagaan — bukan individu. Orang bertindak masuk akal dengan informasi yang mereka punya saat itu; tanyakan kenapa sistem membiarkan kesalahan itu berdampak.
- **Pemicu**: dampak ke pelanggan/pendapatan, durasi di atas ambang, atau kegagalan berulang dengan pola sama (mis. crash SID tiap pagi = pola, bukan kebetulan).
- **Kronologi dulu, tafsir kemudian**: fakta berurutan waktu (zona waktu dinyatakan) dipisahkan dari analisis.

## Struktur dokumen

1. **Ringkasan eksekutif**: apa yang terjadi, dampaknya, status kini — 3–5 kalimat.
2. **Kronologi**: garis waktu deteksi → respons → pemulihan, jam persis.
3. **Analisis akar masalah**: apa yang terjadi, kenapa terjadi (rantai sebab sistemik, bukan berhenti di "salah klik"), diagram/alur sistem bila membantu.
4. **Deteksi**: apa yang bekerja, apa yang tidak, celah deteksi (kenapa tidak ketahuan lebih awal — contoh berjalan: pola nomor faktur terbakar di SID adalah bukti kronologi yang menemukan tersangka).
5. **Respons**: yang bekerja, yang bisa diperbaiki.
6. **Dampak**: pelanggan, bisnis (transaksi hilang/tertunda), teknis.
7. **Pelajaran**: yang berjalan baik, yang salah, dan "di mana kita beruntung" (dampak bisa lebih buruk).
8. **Butir tindakan**: tiap butir punya pemilik, tenggat, dan kriteria selesai yang bisa diverifikasi; utamakan perbaikan yang menghilangkan kelas kejadian, bukan sekadar "lebih hati-hati".
9. **Lampiran**: data pendukung, insiden terkait, rujukan.

## Pagar

- Jangan menuliskan kredensial, kunci, atau data pribadi pelanggan di postmortem; rujuk lokasinya saja.
- Butir tindakan tanpa pemilik/tenggat = bukan tindakan, hanya harapan — tandai sebagai celah dokumen.
- Postmortem dibagikan untuk belajar; bahasa yang menyalahkan orang dibuang saat peninjauan.
