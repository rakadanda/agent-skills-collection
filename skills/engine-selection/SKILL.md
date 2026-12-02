# Pemilihan Mesin Game (Game Engine Selection)

Memilih mesin/framework game berdasarkan target pengiriman, model interaksi, dan kendala tim — mesin melayani jenis game-nya, bukan sebaliknya. Dipakai sebelum implementasi, bukan sesudah terlanjur membangun.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `game-development/engine-selection`, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — tabel keputusan murni, tanpa kode/instalasi. Kategori berdampak rendah untuk user saat ini: relevan bila kolam konten anak (Kiki) atau produk digital berkembang ke game web edukasi interaktif.

## Kapan dipakai

- Memulai proyek game/mini-game apa pun (mis. game web edukasi anak pendamping channel Kiki, mini-game promosi produk digital) dan harus memilih tumpukan dulu.
- Membandingkan runtime yang sudah terlanjur diusulkan seseorang.

## Lima pertanyaan kecocokan (jawab dulu)

1. **Platform**: web, mobile, PC, konsol, VR?
2. **Loop utama**: aksi/fisika, bergiliran (turn-based), cabang naratif, manajemen/UI, campuran?
3. **Presentasi**: canvas layar-penuh, chrome DOM/UI, atau keduanya?
4. **Rantai alat**: tanpa-build/ESM cukup, atau bundler + editor boleh?
5. **Penulisan konten**: kode saja, atau desainer butuh editor (Twine/Ink/Godot/Unity)?

## Pola arsitektur

| Pola | Kapan | Contoh |
|---|---|---|
| Cangkang mesin penuh | Game ADALAH canvas/scene-nya | Phaser, Godot, Unity, Kaplay sebagai akar aplikasi |
| Renderer + logika sendiri | Butuh daya gambar, gameplay milik sendiri | PixiJS, Three.js + sistem sendiri |
| Cangkang hibrida + tamu | UI/teks padat + tantangan spasial sesekali | Shell DOM; mesin canvas dipasang di viewport/modal saja |
| Runtime naratif | Prosa bercabang adalah produknya | Ink, Twine; chrome di-host terpisah |
| Konten-sebagai-data | Level/event ditulis sebagai paket data | JSON/YAML + pemuat tipis; mesin opsional |

## Pohon keputusan web (ringkas)

- Kebanyakan DOM/panel/form/teks → hibrida: shell sendiri + tamu canvas (Canvas/WebGL mentah → Kaplay → Phaser → PixiJS); bila cabang cerita → Ink/Twine di-host di DOM.
- Game 2D layar-penuh → fitur gameplay lengkap: Phaser; perenderan/kustom: PixiJS atau Canvas mentah untuk cakupan mungil; prototipe cepat: Kaplay.
- Game 3D layar-penuh → mesin penuh + XR: Babylon.js; berfokus render/ringan: Three.js.
- Non-web: PC indie sumber-terbuka → Godot; tim besar multi-platform → Unity.

## Anti-pola

- Memilih Unity/Godot untuk perkakas browser yang kebanyakan form → pakai DOM/hibrida.
- Memaksa Ink menjalankan simulasi real-time banyak entitas → alat naratif untuk cabang, kode simulasi untuk jam & entitas.
- Menjadikan Phaser "seluruh aplikasi" padahal UI sekelilingnya HTML → viewport tamu hibrida.
- Mengoptimalkan WebGPU sejak hari pertama → kirim WebGL dulu, tambah WebGPU + fallback bila perlu.

## Batas

- Nama versi pada contoh berubah cepat — verifikasi rilis stabil resmi, ekspor target, kompatibilitas plugin, dan lisensi sebelum mengunci tumpukan.
- Uji prototipe mekanik inti + ukuran hasil kirim; label kecocokan subjektif bukan benchmark. Keputusan akhir tetap bergantung keterampilan tim dan kendala pengiriman.
