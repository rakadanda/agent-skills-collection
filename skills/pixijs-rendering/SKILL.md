# PixiJS Rendering (Web Game 2D Ringan)

Renderer game PixiJS 8: Application async, aset lewat `Assets`, scene graph `Container`, loop ticker, event pointer. PixiJS hanya menggambar — tak ada scene/fisika/input-mapping bawaan; loop, manajer layar, dan tabrakan ditulis sendiri. Pilih ini untuk playable/bounty 2D ringan yang tak butuh mesin Phaser (bundle lebih kecil, kontrol penuh); butuh itu semua = `phaser-core`.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026 untuk bounty game web make.fun.

## Prinsip & langkah

- Baca versi terpasang: v8 mengubah boot, loading, Graphics, event — contoh v7 menyesatkan. Proyek baru target 8.x.
- Boot async: `const app = new Application(); await app.init({...})` lalu append canvas. Konstruktor v8 tak menerima opsi; lupa `await` = canvas kosong/error membaca `canvas`/`screen`.
- Muat sebelum membangun: `await Assets.load(...)` atau bundle manifest per layar. `Texture.from(url)` di v8 hanya membaca cache Assets — belum dimuat = tekstur kosong.
- Display list dari `Container` per lapisan (world, efek, HUD); urutan anak = urutan gambar. `addChild` ke Sprite/Graphics/Text sudah deprecated.
- Satu callback ticker untuk logika, diskalakan `ticker.deltaMS/1000` detik. Argumen callback adalah Ticker-nya (bukan angka delta) — salah baca = NaN, tak ada yang bergerak. Gerak tak diskalakan delta = kecepatan tergantung frame rate.
- Input per objek: `eventMode='static'` lalu `on('pointerdown', ...)`. Drag: satu pointer per drag, konversi koordinat layar ke lokal parent dulu agar titik pegang tak lompat di world berskala; dengarkan move/up di stage agar drag tak lepas di tepi objek; uji lepas di luar, sentuhan kedua tak boleh mengganggu.
- Ganti layar = bersihkan: `destroy()` yang dibuang + `Assets.unload()` yang tak dipakai; `removeChild` saja tak membebaskan GPU, memori tumbuh antar-level.
- Pixel art buram: scaleMode nearest di TextureStyle. WebGPU hanya preferensi — selalu ada fallback WebGL, jangan tulis kode WebGPU-only untuk bounty.
- Verifikasi: build lolos; di browser cek backend renderer, jumlah anak >0, ticker jalan, canvas bukan 0×0, tanpa error; lihat screenshot — display list benar dengan tekstur hilang tetap tampak kosong.
