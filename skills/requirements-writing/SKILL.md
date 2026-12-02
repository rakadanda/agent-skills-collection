# Penulisan Kebutuhan Terverifikasi — Pola EARS (Requirements Writing)

Menulis dan meninjau kebutuhan (requirements) yang tidak ambigu, tunggal, dan bisa diuji lulus/gagal, memakai pola kalimat EARS. Dipakai untuk spesifikasi fitur superapp billing TB Pilar Utama, PilarBox Kasir, bot Telegram, dan produk digital lain — supaya "selesai" punya arti yang bisa dibuktikan, bukan dirasakan.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `requirements-writing`, hulu JG Systems Consulting, CC-BY-4.0; metode EARS dari Mavin et al. 2009, panduan mutu sejalan materi domain publik NASA SE) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — teks murni, risk none di katalog, tanpa prasyarat tool/API.

## Kapan dipakai
- Menulis spesifikasi fitur baru (mis. mode offline kasir, antrean nomor faktur server, cetak thermal) sebelum dibangun.
- Meninjau dokumen kebutuhan/PRD yang sudah ada: mencari ambiguitas dan kebutuhan majemuk.
- Mengubah keluhan/keinginan user menjadi kriteria penerimaan yang bisa dites.

## Gerbang dua pertanyaan
Setiap kebutuhan harus lolos: **(1) Apakah ini perlu? (2) Bisakah saya menulis test lulus/gagal untuk ini?** Gagal salah satu = tulis ulang atau buang.

Sembilan sifat mutu: perlu, tepat (apa, bukan bagaimana), tidak ambigu, lengkap, tunggal (satu kebutuhan per kalimat), layak, terverifikasi, benar, sesuai format.

## Pola EARS (pilih menurut pemicunya)
- **Ubiquitous** (selalu berlaku): "Sistem `<nama>` harus `<respons>`."
- **Event-driven** (When): "Ketika `<pemicu>`, sistem `<nama>` harus `<respons>`."
- **State-driven** (While): "Selama `<keadaan>`, sistem `<nama>` harus `<respons>`."
- **Optional-feature** (Where): "Di mana `<fitur aktif>`, sistem `<nama>` harus `<respons>`."
- **Unwanted-behaviour** (If/Then): "Jika `<kondisi buruk>`, maka sistem `<nama>` harus `<respons>`." — untuk kegagalan & keselamatan (mis. listrik padam di tengah transaksi).
- **Complex**: gabungan keadaan + peristiwa, tetap satu respons.

Contoh terapan: "Ketika kasir menekan Simpan dalam mode offline, sistem PilarBox harus menyimpan transaksi ke antrean lokal dan menampilkan nomor sementara." / "Jika listrik padam saat commit SQLite, maka sistem harus memulihkan ke keadaan konsisten terakhir saat menyala kembali."

## Katalog cacat (pass terpisah saat review)
Ambiguitas, kebutuhan majemuk (dua "dan" = dua kebutuhan), desain yang menyusup (menyebut solusi, bukan kebutuhan), kata lemah ("cepat", "mudah", "cukup", "sebaiknya", "dll."), tidak bisa diverifikasi, tanpa alasan/rasional. Obat standarnya: pecah, ukur, atau hapus.

## Verifiabilitas & ketertelusuran
- Tetapkan metode verifikasi saat menulis: **Test / Analysis / Inspection / Demonstration**.
- Respons harus terukur: nilai + satuan + toleransi + kondisi ("p95 < 500 ms pada 6 transaksi/menit di B860H").
- Jaga ketertelusuran dua arah: kebutuhan ← kebutuhan bisnis di atasnya, → bukti verifikasi di bawahnya.
- Bedakan verifikasi ("membangun dengan benar") dari validasi ("membangun hal yang benar").

## Batas
Sintaks terstruktur mengurangi ambiguitas, tidak menghilangkannya — kebutuhan yang ambigu secara substansi tetap harus didiskusikan, bukan sekadar diformat ulang. Skill ini untuk kebutuhan perilaku/fungsional, bukan metodologi elisitasi lengkap.
