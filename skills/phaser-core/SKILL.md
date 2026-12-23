# Phaser Core (Web Game 2D)

Fondasi game Phaser: satu `Phaser.Game`, satu Scene per layar, aset dimuat per scene, aturan game dipisah dari scene yang menggambar. Jalur utama game 2D make.fun bounty (web) bila butuh scene/fisika/input bawaan; untuk renderer ringan tanpa itu pakai `pixijs-rendering`, untuk 3D pakai suite `threejs-*`.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; router/skrip asing dipotong. Dinilai ulang & dipasang 23 Des 2026: kemarin dilewati sebagai engine asing, ternyata relevan untuk bounty game web make.fun.

## Prinsip & langkah

- Baca versi terpasang dulu (`package.json`/lockfile): Phaser 3 dan 4 mirip tapi beda API efek/mask; proyek baru target Phaser 4.x, versi terkunci jangan dimigrasi tanpa diminta.
- Aturan (skor, giliran, inventaris, AI) di modul JS/TS polos yang bisa dites `node --test`; Scene hanya menggambar + meneruskan input. Ini yang membuat bug bounty bisa dibuktikan tanpa membuka browser.
- Satu config game: `type: Phaser.AUTO`, ukuran + mode `scale` responsif, parent canvas jelas. Dua canvas = `new Phaser.Game` jalan dua kali (hot reload/remount).
- Satu subclass Scene per layar, key unik. Reset state run di `init()` — instance scene dipakai ulang, field konstruktor bocor antar-restart.
- Pindah layar pakai kata kerja yang tepat: `start` (ganti), `launch`/`run` (paralel, mis. HUD), `sleep`/`wake`, `switch`. Operasi scene antre — state yang dibaca persis sesudah `start` masih basi.
- HUD skor/nyawa = scene paralel; UI teks berat (form, daftar) lebih enak HTML di atas canvas (butuh DOM container di config).
- Data lintas scene lewat registry/event; tulis pertama memicu `setdata`, berikutnya `changedata-<key>` — HUD harus merender nilai awal saat dibuka, bukan menunggu perubahan.
- Aset `undefined` di `create()` = belum diantre di `preload()` atau key salah. Layar hitam tanpa error = tak ada scene mulai / canvas ukuran nol.
- Pixel art buram = nyalakan `pixelArt: true` (matikan antialias + round pixel).
- Verifikasi: build/type-check lolos, tes modul aturan, lalu jalankan build asli di browser — cek error halaman, request gagal, screenshot; restart dua kali dan pastikan skor/state bersih. Pasangan: `phaser-arcade-physics`, `web-game-playtest`, `game-feel`.
