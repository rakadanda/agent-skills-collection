# Roguelike (Struktur Run & Seed)

Memiliki run-nya: isi satu run, apa yang selamat dari kematian, cara giliran dan seed bekerja, dan jaminan yang harus dipenuhi lantai hasil generate. Generatornya dari `procedural-gen`; skill ini memutuskan apa yang harus dihasilkan dan memeriksanya. Deckbuilder roguelike masuk `card-game`, RPG karakter persisten bukan di sini.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Tetapkan tipenya dulu: tradisional (turn-based, grid, permadeath ketat, run panjang) vs roguelite (real-time, meta-progression, run pendek) — untuk bounty hampir selalu roguelite pendek; aksi moment-to-moment-nya pinjam genre aksinya (`platformer` dsb.).
- Bentangkan run: 3–4 act/biome, tiap act berakhir boss/gerbang, dengan pilihan jalur di antaranya. Run bounty dipadatkan: satu sesi selesai dalam hitungan menit, bukan jam.
- Pisahkan state run (dihapus saat mati) dari state profil (disimpan). Putuskan permadeath ketat vs meta-progression sebelum menulis save.
- Seed semuanya dari satu seed run dengan sub-seed per lantai/per keperluan. Seed sama tapi lantai 3 beda = satu RNG dipakai generasi dan combat. Seed beda antar-run build sama = seed diturunkan dari `hash()` bahasa yang tak stabil.
- Urutan giliran turn-based: energy scheduler dengan sedikit kecepatan diskret (50/100/200; rasio ganjil seperti 110 memberi musuh gerakan ekstra tiap sepuluh giliran tanpa penjelasan). Biaya aksi 100 energi untuk gerak/serang/pakai item; ubah biaya aksinya (serangan berat 150), bukan menambah kecepatan. Beri energi di pass-nya sendiri — menambah di dalam loop yang mengembalikan aktor siap pertama membuat aktor pertama bertindak selamanya.
- Angka awal: radius FOV 6–9 ubin (ruangan terang terlihat penuh; FOV harus simetris — "kamu melihat dia, dia tak melihatmu" adalah bug), spawn out-of-depth ±5% sampai 3 level lebih dalam, tak ada monster dalam 6–8 ubin dari titik tiba (giliran pertama tak boleh memutuskan run).
- Meta-progression: opsi baru dulu (karakter, item di pool, pilihan awal) sebelum boost stat datar — boost datar membuat act awal sepele dan run jadi grind. Sesudah kemenangan pertama: tangga kesulitan bertumpuk (gaya Ascension/Heat). Daily run: satu seed per hari UTC, satu percobaan, leaderboard bersama.
- Gerbang tiap lantai hasil generate dengan cek penerimaan `procedural-gen` (terhubung, exit terjangkau, spawn aman) sebelum pemain melihatnya.
- Verifikasi berangka: seed sama = run sama persis di proses baru, scheduler adil untuk kecepatan sama, distribusi spawn sesuai desain pada sweep seed.
