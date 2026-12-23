# Shader Programming (Lintas Engine)

Shader berjalan per-vertex dan per-piksel di GPU. Pipeline, ruang koordinat, trik UV, dan matematika efek umum berpindah antar-engine; yang berubah hanya dialek dan nama built-in. Skill ini pemilik tekniknya (GLSL, padanan HLSL seperlunya) — untuk efek bounty web (Three.js ShaderMaterial, filter PixiJS/Phaser) di luar VFX AAA suite `threejs-aaa-vfx-builder`, dan porting efek antar-permukaan.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; rujukan skill Godot aslinya dipotong. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Sebut tahapnya: vertex memindah vertex ke clip space dan meneruskan data; fragment memutuskan warna piksel. Efek salah tahap = berjam-jam di tempat yang salah.
- Pilih satu ruang untuk matematika cahaya (world atau view) dan konversi semua vektor ke sana. Normal world-space disinari cahaya view-space adalah bug klasik "cahaya dari arah aneh".
- Gerakkan efek dengan UV (0..1), uniform (konstan per draw), dan waktu. Scrolling UV harus bebas frame-rate (waktu, bukan hitungan frame).
- Utamakan `mix`/`step`/`smoothstep`/`clamp` daripada branch pada nilai per-piksel; piksel berjalan berombongan. Sample tekstur sedikit mungkin — biasanya biaya utama.
- Pola inti: sample+tint+combine; dissolve dengan tepi menyala (noise threshold + pita tepi); fresnel rim (`pow(1-dot(N,V), k)`); vignette/outlinesadar batas quad (outline terpotong di tepi sprite bila tak ada padding).
- Normalisasi vektor hasil interpolasi — panjangnya menyusut antar-vertex sehingga `dot()` meleset.
- `smoothstep` dengan tepi terbalik tak terdefinisi di spesifikasi GLSL: balik hasilnya (`1-smoothstep(...)`), jangan balik tepinya.
- `discard` mematikan early depth test dan bisa mahal di GPU mobile tiled; alpha test/clip hanya bila perlu.
- Presisi: `mediump` untuk waktu/UV besar bergetar; pakai `highp` di fragment WebGL2. GLSL ES 3.00 menolak inisialisasi uniform di deklarasi — set default dari kode. V terbalik antar-API/tekstur: cek orientasi saat porting, jangan menebak.
- Verifikasi: kompilasi tiap berkas GLSL sebelum melihat hasil; cek ujung parameter secara numerik (dissolve di 0 = utuh, di 1 = hilang); bandingkan frame bergerak di perangkat target (VM swiftshader hanya bukti kasar, PC user penentu).
