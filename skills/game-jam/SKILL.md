# Game Jam / Deadline Bounty (Kirim Dulu, Sempurnakan Kemudian)

Mengubah tema + deadline tetap jadi game terkirim yang bisa dimainkan. Kondisi menangnya adalah build yang terpasang sebelum tutup, bukan game yang pertama dibayangkan. Ini pasangan deadline untuk `prototype-fast` (eksperimen tanpa deadline) dan gerbang make.fun kita — pelajaran pahitnya nyata: entri bagus yang masih staged saat deadline lewat nilainya nol.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; jalur publish itch/steam aslinya dipotong (bukan kanal kita), konteksnya diganti bounty make.fun. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Ambil aturannya sebelum tema turun: brief/halaman bounty dibaca utuh — kriteria, format submit, zona waktu deadline (simpan dalam WIB + UTC, jangan percaya ingatan), apa yang boleh disiapkan duluan.
- Siapkan yang diizinkan aturan: proyek kosong yang terbukti bisa di-build/submit, input, dan pipeline verifikasi jalan sebelum konten ada.
- Tema jadi satu kalimat. Keluarkan ±10 ide cepat, lalu commit ke satu — ide kedua terbaik yang selesai mengalahkan ide terbaik yang staged.
- Scope mengikuti jam, direncanakan mundur dari deadline: satu mekanik inti, satu hook, sisanya triase fitur (wajib / bila waktu / buang). Loop belum bisa dimainkan di sepertiga pertama jam = potong sekarang, bukan nanti.
- Vertical slice dulu: mulai → main → menang/kalah → restart, dengan primitif. Juice (`game-feel`) mengalikan keseruan; ia tak bisa menciptakannya — poles sesudah loop seru.
- Cadangkan ±20% jam terakhir untuk pengiriman: build, verifikasi, tangkapan layar/deskripsi, submit. Export+zip+halaman memakan 1–3 jam dan biasanya dihitung nol.
- **Submit awal, lalu perbarui selagi diizinkan.** Build bekerja yang terkirim jauh sebelum tutup adalah asuransi; penyempurnaan sesudahnya bonus. (Di make.fun: patuhi mandat submit langsung bounty gratis + cek countdown terbaru sebelum tiap submit.)
- Verifikasi pada build hasil export, bukan editor: unzip ke folder bersih di luar proyek, mainkan sampai restart, cek soft-lock, daftar isi paket (index.html di level atas, tak ada berkas sisa), baca ulang aturan terhadap build.
- Aset tak berlisensi/AI dari web bisa melanggar aturan jam/bounty: catat sumber tiap aset; musik/font/sprite hasil scrape adalah risiko diskualifikasi, bukan jalan pintas.
- Rencana dan potongan dicatat di berkas (brief, timeline, triase) agar keputusan scope tak diulang tiap sesi.
