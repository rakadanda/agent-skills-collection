# Phaser Arcade Physics

Gerak + tabrakan sprite Phaser Arcade: kotak/circle axis-aligned, tanpa rotasi tabrakan, tanpa joint. Cukup untuk platformer, shooter 2D, top-down — format mini-game bounty make.fun yang paling sering. Butuh engsel/pegas/lereng/poligon berputar = Matter.js (mesin terpisah, body-nya tak pernah bertabrakan dengan Arcade).

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026 untuk bounty game web make.fun.

## Prinsip & langkah

- Nyalakan dunia dengan debug gambar dulu (`arcade: { debug: true }`) selama membangun; matikan sebelum submit. Hitbox yang terlihat menghemat jam menebak.
- Body dibuat lewat factory fisika (`this.physics.add.sprite` dinamis, `staticGroup` untuk tanah/platform). Sprite dari `this.add.sprite` tak punya body — diam saja.
- Gerakkan body lewat velocity/acceleration/gravity, jangan menulis x/y langsung (menembus tabrakan).
- Daftarkan tiap `collider` (memisahkan body) dan `overlap` (hanya memicu) SEKALI di `create()`; mendaftarkan di `update()` melipatgandakan pasangan dan memperlambat game.
- Pakai group agar satu collider menutupi banyak objek; pool proyektil dengan `maxSize`, dan saat habis pakai wajib disable+hide — disembunyikan saja membuat pool kering.
- `onFloor()` selalu false = tak ada yang diinjak: collider dengan tanah belum terdaftar. Platform terdorong pemain = platformnya dinamis, jadikan statis. Body statis yang dipindah tetap bertabrakan di tempat lama sampai di-refresh.
- Peluru cepat menembus dinding tipis: Arcade tanpa swept collision — tebalkan dinding, batasi kecepatan, atau cek garis tembak manual.
- Drag tak bekerja saat tombol ditahan: drag hanya di sumbu berakselerasi nol; atur maxVelocity untuk rasa berhenti.
- Lompat berulang saat tombol ditahan: baca `JustDown` tiap update sebelum cek lantai (pasangan rasa lompat: `platformer` — coyote time, jump buffer).
- Verifikasi: build lolos; di game berjalan tunggu mendarat, tahan lompat (tak boleh lompat lagi saat mendarat), tembak melebihi ukuran pool, lihat hitbox debug. Pasangan: `phaser-core`, `physics-tuning`, `level-design`.
