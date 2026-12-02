# Pengoptimal Konteks & Token (ZipAI Optimizer)

Teknik menghemat jendela konteks saat bekerja di sesi Muse yang panjang: pangkas keluaran tool yang bising, baca berkas besar secara kerangka dulu, dan jaga prefiks prompt tetap stabil — tanpa mengorbankan bukti yang dibutuhkan untuk keputusan. Berguna untuk sesi riset besar, audit kode superapp billing, dan pekerjaan multi-agen yang rawan compaction.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `zipai-optimizer`, komunitas) — diadaptasi 29 Nov 2026. Pemotongan: gaya telegrafik ekstrem ("maks 15 kata", buang tata bahasa) dan larangan filler total dibuang — laporan ke user tetap bahasa wajar; yang dipertahankan hanya teknik pemangkasan konteksnya.

## Kapan dipakai

- Keluaran tool/log mulai mendominasi konteks (build log, hasil grep besar, dump JSON).
- Membaca berkas sumber besar (>300 baris) di repo TB Pilar Utama / PilarBox.
- Sesi panjang yang mendekati batas konteks dan kualitas jawaban mulai turun.

## Metode

1. **Ekstrak traceback saja.** Dari log error/build: ambil pernyataan error + 3–5 baris konteks di sekitarnya; buang log info, progres, dan tugas yang berhasil. Jangan pernah memotong stacktrace secara membabi buta sampai akar error hilang.
2. **Baca kerangka dulu (AST-lite).** Untuk berkas besar, daftar dulu deklarasinya (`grep -nE "^(class|def|async def|function|const|let|var)"` atau padanan bahasanya), lalu baca rentang baris yang relevan saja — termasuk badan fungsi, jalur error, dan berkas pendukung yang memang dibutuhkan.
3. **Padatkan data terstruktur.** JSON/YAML besar: buang whitespace, komentar, dan field tak terpakai; larik besar yang akan ditanya ubah ke daftar key-value/CSV padat.
4. **Stabilkan prefiks.** Susun konteks: instruksi tetap & aturan inti di depan, materi dinamis (riwayat terbaru, keluaran tool terakhir) di belakang. Jangan selipkan variabel dinamis di tengah blok statis — prefiks yang stabil lebih mudah dipakai ulang.
5. **Pakai ulang, jangan baca ulang.** Isi berkas yang sudah dimuat dan belum berubah tidak dibaca ulang; baca ulang hanya bila berkas berubah, terpotong, atau konteksnya diragukan.
6. **Edit bedah.** Ubah berkas dengan penggantian lokal/hunk tunggal, jangan cetak ulang seluruh berkas; gabungkan edit yang tersebar dalam satu berkas ke satu operasi berurutan.

## Pagar

- Pemangkasan BUKAN bukti peninjauan: bila cakupan tugas menuntut baca penuh (audit, review keamanan), baca penuh.
- Jangan terapkan mode hemat saat brainstorming/kreatif — fase ide butuh keluaran longgar.
- Filter grep bisa melewatkan konteks di luar batasnya; bila hasil terasa janggal, perluas rentang sebelum menyimpulkan.
- Jangan menelan diff/log raksasa utuh: ambil hunk/relevan saja, tapi nyatakan apa yang tidak ditinjau.
