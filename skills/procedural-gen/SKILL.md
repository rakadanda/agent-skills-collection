# Procedural Generation (Seed Deterministik)

Membuat level/terrain/drop dari aturan + seed. Sifat terpenting: **determinisme** — satu seed menghasilkan satu dunia yang sama, bug bisa di-replay, pemain bisa berbagi seed, daily challenge adil. Skill ini pemilik algoritma + validasinya; genre (`roguelike`, `card-game`) memutuskan apa yang digenerate.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; contoh engine Godot/Unity dipersempit ke web/Roblox. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Miliki randomness-nya: satu RNG ber-seed dibuat sendiri dan diteruskan ke semua fungsi yang mengacak. RNG global di tengah generasi = dunia tak bisa direproduksi begitu urutan panggilan berubah.
- Turunkan sub-seed per sistem (layout, loot, dekorasi, per lantai) agar menambah satu roll dekorasi tak mengacak ulang layout.
- Pilih teknik sesuai isi: terrain kontinu = noise; ruangan+koridor = BSP/penempatan ruangan lalu sambung; gua = cellular automata; pola ubin terkendala = WFC. Jangan satu teknik untuk semua.
- Generate ke data polos dulu (grid int, daftar ruangan), terpisah dari rendering — bisa dites headless dan di-sweep ribuan seed tanpa membuka game.
- Validasi SETIAP hasil: flood-fill konektivitas dari spawn, spawn aman (tak ada musuh/bahaya di radius awal), jalan ke exit ada, kunci tak terkunci di balik pintunya sendiri. Hasil tak valid = generate ulang dengan seed turunan, bukan ditambal manual.
- Drop table berbobot: roll murni menghasilkan rentetan kering; untuk rate terjamin pakai bag/pity timer.
- Tuning dengan seed tetap agar tiap perubahan parameter terlihat, lalu sweep banyak seed untuk distribusi.
- Verifikasi: sweep ≥200 seed, nol kegagalan, jumlah peta unik mendekati jumlah seed; jalankan lagi di proses baru (urutan set/dict ter-hash bisa beda antar-proses) dan bandingkan digest. Seed yang dibagikan/disimpan: kunci output pertama PRNG dalam tes agar tak berubah saat library update. Mainkan beberapa seed bernama termasuk satu yang belum pernah dilihat saat tuning.
- Jebakan: iterasi set/dict string lalu memilih acak (urutan tak stabil), seed dari `hash()` bahasa (berbeda antar-run), satu RNG dipakai generasi + combat (lantai berubah karena jumlah tembakan).
