# Card Game (Mesin Aturan Kartu & Deckbuilder)

Memiliki mesin aturan permainan kartu: zona, draw, biaya, resolusi efek, reward, matematika keseimbangan — termasuk struktur run roguelike deckbuilder. Genre bounty yang kuat karena seluruh permainan adalah data + aturan yang bisa dites tanpa grafis. Tiru idenya, jangan pernah kartunya (Slay the Spire/Balatro/Hearthstone/Magic hanya kerangka angka acuan).

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Sebut game acuannya dan kunci kerangkanya tertulis sebelum membuat kartu apa pun: ukuran deck, tangan/draw, sumber daya, akhir giliran. Acuan angka: deckbuilder draw 5, 3 energi, buang tangan; Balatro tangan 8 main ≤5, 4 hands/3 discards per blind; TCG mana 1→10, tangan disimpan.
- Model zona dan kartu sebagai data: tiap instance kartu ber-id unik dan berada di tepat satu zona setiap saat. Kartu di dua zona / hilang = pindah dilakukan add-lalu-remove atau hapus berdasarkan nilai bukan id.
- Kartu yang sedang dimainkan parkir di zona "limbo" selama resolusi, agar efek draw tak mengocoknya kembali ke draw pile.
- Pilih model resolusi: stack (terakhir masuk selesai duluan, untuk TCG responsif) atau antrean (untuk deckbuilder). Urutan pipeline skor (gaya Balatro: base → multiplier → ...) dikunci tertulis; urutan berubah antar-run biasanya karena trigger dikumpulkan dari hash map — urutkan secara eksplisit.
- Anggaran kekuatan per sumber daya: tetapkan baseline (mis. 1 energi ≈ X damage/block) dan hargai semua kartu terhadapnya; kartu di atas anggaran harus membayar dengan syarat/kelemahan.
- Matematika deck: tiap kartu tambahan mengencerkan deck (peluang kartu tertentu di tangan 5 bisa dihitung); waktu siklus = ukuran deck ÷ draw per giliran. Shuffle yang bias = sort dengan komparator acak / tukar indeks sembarang — pakai Fisher–Yates dengan RNG ber-seed milik game, bukan RNG global yang juga dipakai partikel/AI (replay & undo meleset).
- Loop reward deckbuilder: sesudah tiap pertarungan tawarkan 3 kartu, pilih 1 atau skip — skip harus sah agar deck ramping tetap strategi.
- Musuh PvE menunjukkan niat berikutnya (intent): itulah yang membuat permainan kartu PvE jadi puzzle perencanaan, bukan tebakan.
- Trigger A→B→A berputar selamanya: batasi kedalaman resolusi (mis. 100) dan laporkan sebagai bug data.
- Verifikasi sebagai tes berangka: konservasi kartu di semua zona sesudah tiap aksi, shuffle deterministik dari seed, distribusi draw sesuai hitungan, tak ada trigger melebihi batas.
