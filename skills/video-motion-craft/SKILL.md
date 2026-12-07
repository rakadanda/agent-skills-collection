---
name: "video_motion_craft"
description: "Skill kerajinan gerak video dari kode: Remotion untuk motion graphics/reel/intro/promo dari nol, plus FFmpeg + Whisper lokal untuk edit footage nyata (potong hening/jump-cut, transkripsi, caption terbakar, overlay teks, trim, speed). Memuat 12 aturan anti-'video AI murahan' yang tidak bisa ditawar. Diadaptasi dari vibegameengine/video-motion-craft (MIT). Pakai sebelum menulis baris pertama kode video atau mengedit video apa pun di kolam kita."
---

# Video Motion Craft — Kerajinan Gerak Video dari Kode (Remotion + FFmpeg)

> **CATATAN ADAPTASI LOKAL (7 Des 2026):** Diadaptasi (ditulis ulang, bukan salinan berkas) dari vibegameengine/video-motion-craft (MIT; sebagian materi turunannya Apache-2.0, atribusi di THIRD-PARTY-NOTICES.md repo asal — sebagian case law-nya sendiri diturunkan dari video-shotcraft). Audit statis BERSIH PENUH: ke-7 skrip repo dibaca tuntas — wrapper ffmpeg/ffprobe lokal murni, transkripsi via biner Whisper lokal, generator SFX sintesis lokal (WAV: whoosh/pop/tick/bass/pad) — nol panggilan jaringan, nol kredensial, nol promosi tertanam. Pemasangan sempat tertahan flag risiko eksekusi sistem pada hasil clone; user menyetujui eksplisit 7 Des 2026 15:20 WIB. Karena flag itu, adaptasi ini berbentuk SKILL.md tulisan ulang yang memuat metodologi + inti perintah ffmpeg-nya; skrip repo TIDAK disalin dan TIDAK dijalankan.
> **BANNER KONTEKS AKUN INI (WAJIB):** generate video AI langsung (text-to-video gerak penuh) **DIBLOKIR permanen untuk akun ini (403 wilayah) — jangan dicoba, jangan dijanjikan**. Jalur produksi video akun ini = render kode (Remotion/FFmpeg, Ken Burns) + TTS + ffmpeg. Skill ini memang murni jalur itu: bottleneck video bagus bukan di kode, melainkan di kerajinan geraknya — easing linear, fade opacity saja, entrance serentak, latar fill datar, dan keheningan adalah tampang "video AI murahan" yang wajib dicegah skill ini.
> **Peta pakai di kolam kita:** otomasi edit harian semua kolam — potong hening rekaman/voiceover, caption terbakar untuk Reel/Shorts, overlay teks, intro/promo motion-graphics, dan disiplin gerak untuk render Remotion/FFmpeg (MVR, Kok Bisa, Moms and Babies, Legenda Malam, video produk afiliasi).

## Pilih Rute Dulu

| Yang diminta | Rute |
|---|---|
| Video dari nol: intro, reel, promo, judul, animasi logo | **Remotion** (motion graphics dari kode) |
| Video yang sudah ada: trim, potong hening, bakar caption/teks, ubah speed | **FFmpeg** (lokal, tanpa jaringan) |
| Footage yang perlu dibungkus: intro + grade + grain + caption di atasnya | **Hibrida** — footage sebagai layer `<OffthreadVideo>` di dalam Remotion |
| Trailer game / showcase aplikasi / rekaman layar | Tangkap materi BERSIH dulu (tanpa antarmuka), UI dan teks jadi layer terpisah saat edit |
| Video dipotong mengikuti satu trek musik | **Beat-sync dulu** — grid ketukan harus lulus penerimaan sebelum storyboard ada |

Kasus campuran ("edit screencast ini, beri intro"): satu putaran FFmpeg atas footage dulu, baru Remotion di atas klip jadinya.

## 12 Aturan yang Tidak Bisa Ditawar (anti "video AI murahan")

Berlaku untuk SETIAP komposisi. Melanggar satu aturan boleh bila disengaja, tetapi setiap pelanggaran ditulis di README proyek: aturan nomor berapa, dan kenapa.

1. **Easing linear tidak ada.** Setiap `interpolate()` memakai kurva, entrance lebih memilih `spring()`. Selalu `extrapolateLeft/Right: "clamp"` — dua-duanya.
2. **Entrance menganimasikan 2–3 properti sekaligus** (opacity + translateY + scale). Fade sendirian DILARANG.
3. **Stagger semuanya.** Daftar, kata, kartu, sinar: jeda 3–6 frame. Tidak ada dua elemen masuk pada saat yang sama.
4. **Exit ada dan lebih cepat dari entrance** (±10 frame melawan ±20).
5. **Lima lapisan di setiap adegan**, bawah ke atas: mesh latar → aset → grafik/tipografi → color grade → grain + vignette. Fill datar bukan latar.
6. **Setiap still kena Ken Burns** (scale 1→1.08 + pan). Video memakai `<OffthreadVideo>`, jangan pernah `<Video>`.
7. **Benda diam tetap bernapas**: apa pun yang di layar >2 detik diberi micro-motion gelombang sine.
8. **Timing diturunkan dari `fps`** lewat `useVideoConfig()`. Tidak ada angka frame telanjang.
9. **Satu `theme.ts` per proyek** (warna, easing, preset spring, font). Kode hex atau kurva easing di dalam komponen = kesalahan.
10. **Render → ekstrak frame → LIHAT → perbaiki → render ulang.** Render yang belum diverifikasi mata tidak boleh dikirim. Ini langkah pipeline, bukan saran.
11. **Render deterministik**: `Date.now()` dan `Math.random()` DILARANG; pseudo-random memakai seed tetap (mulberry32, seed diturunkan dari index). Frame yang tidak bisa direproduksi membuat pemeriksaan tak berarti.
12. **Materi dari game/aplikasi ditangkap bersih** — tanpa antarmukanya — dan antarmuka + teks dipasang sebagai layer terpisah di edit. HUD yang terbakar ke rekaman berarti syuting ulang untuk setiap bahasa dan setiap perubahan timing.

## Alur Kerja

### 0. Bingkai pekerjaan
Putuskan: durasi, fps (30 default; 60 hanya untuk gerak cepat berat), dimensi (1080×1920 reel/Shorts, 1920×1080 landscape), aset yang sudah ada (gambar, footage, audio, logo), proyek baru atau edit proyek lama, **dan dalam berapa bahasa video dibutuhkan**. Bahasa diputuskan di sini, bukan di akhir: bahasa menentukan perlu-tidaknya clean plate (aturan 12) dan parametrisasi locale komposisi. Mengetahui ada bahasa kedua setelah edit selesai = membangun ulang materi.

Mengedit proyek lama: baca `src/` utuh dulu, temukan theme-nya (atau buat), **perbaiki pelanggaran 12 aturan di atas** — baru tambah apa pun yang baru.

**Musik sudah dipilih → kerjakan beat-sync DULU.** Grid ketukan lulus penerimaan sebelum storyboard ada. Storyboard dulu lalu ditempelkan ke trek = pasti kerja ulang.

### 1. Setup Remotion
```bash
npm install remotion @remotion/cli react react-dom
# sesuai kebutuhan: @remotion/transitions @remotion/motion-blur @remotion/google-fonts @remotion/captions
```
Satu `src/theme.ts` per proyek (salin pola theme lalu sesuaikan palet ke merek). Struktur: `src/index.ts` (registerRoot) → `src/Root.tsx` (Composition) → `src/scenes/*.tsx` → `src/components/*.tsx`. Aset user di `public/`, dimuat lewat `staticFile()`.

Tidak ada audio? Itu **bukan** alasan mengirim video bisu: sintesis kit SFX WAV minimal secara lokal (whoosh, pop, tick, bass, pad) — tanpa unduhan apa pun.

### 2. Storyboard sebelum kode
Tulis daftar shot SEBELUM menulis kode: urutan, durasi, isi frame, teknik, caption, transisi, SFX. Satu teknik (fly-in / stacking / page turn) menjadi **pahlawan tepat satu shot di seluruh video**. Shot atau tagline yang berulang dipotong.

Ritme adegan: **HIT → tahan (15–20 frame diam) → bangun → HIT.** Sesuatu harus bergerak dalam 15 frame pertama. Jangan pernah >90 frame tanpa elemen visual baru.

### 3. Bangun
Pola komponen yang dipakai ulang: mesh latar, grade, grain, vignette, KenBurns, pengungkapan kata per kata, stagger, counter angka, spark, transisi, parallax, caption. Warna, tipografi, komposisi mengikuti theme — bukan selera per komponen.

### 4. Suara
Suara dikerjakan **setelah** gambar terkunci; mengubah durasi satu shot berarti membangun ulang seluruh tabel SFX. Cue dipaku relatif terhadap awal shot (`SHOTS.x.from + offset`), tidak pernah sebagai angka telanjang. Pola kalimat suara yang terbukti: riser → impact → sparkle; dampak di lapisan elemen, bukan guncangan seluruh frame.

### 5. Render
```bash
npx remotion render src/index.ts <CompId> out/video.mp4 --codec h264 --crf 16 --overwrite
```
Lupa `--overwrite` lalu memeriksa berkas lama adalah satu jam yang klasik hilang.

### 6. Penerimaan (tidak pernah dilompati)
Ekstrak frame dan **lihat satu per satu**:
```bash
for f in 15 45 90 150; do
  npx remotion still src/index.ts <CompId> out/check_$f.png --frame $f --overwrite
done
```
Bila ffmpeg sistem tersedia, ekstrak juga dari mp4 jadi untuk memverifikasi encode: `ffmpeg -v error -ss 1.5 -i out/video.mp4 -frames:v 1 check.png`.

Lalu telusuri checklist peninjauan butir demi butir dengan nomor frame sebagai bukti. **Tinjauan pertama tidak pernah diserahkan ke user** — mata pembuat sudah lelah, dan "kelihatan bagus secara umum" tanpa nomor frame bukan tinjauan.

## Jalur FFmpeg + Whisper (edit footage nyata — semua lokal)

Fungsi wrapper yang dirancang repo asal, beserta inti perintahnya (jalankan langsung, tanpa skrip repo):

- **Trim** — potong kepala/ekor klip: `ffmpeg -ss <awal> -to <akhir> -i in.mp4 -c copy out.mp4`. Waspada jebakan `-c copy`: potongan bisa kehilangan trek video bila keyframe tidak sejajar — verifikasi hasil dengan `ffprobe` (durasi + daftar stream) setiap kali.
- **Jump-cut / potong hening** — deteksi hening lalu buang: `ffmpeg -i in.mp4 -af silencedetect=noise=-35dB:d=0.4 -f null -` untuk memetakan segmen hening, lalu potong & sambung segmen bicara (filter `select`/`concat` atau segmentasi dua langkah). Inilah pemotong jeda untuk voiceover dan rekaman bicara.
- **Transkripsi** — biner `whisper` lokal atas audio klip menghasilkan SRT (unduhan model terjadi di dalam tool Whisper itu sendiri bila pertama kali dipakai, bukan bagian dari alur kita). SRT hasil transkripsi adalah bahan caption dan bahan cek naskah.
- **Caption terbakar** — bakar SRT ke gambar: `ffmpeg -i in.mp4 -vf "subtitles=caption.srt:force_style='FontSize=22,PrimaryColour=&HFFFFFF,Outline=2'" -c:a copy out.mp4` (butuh ffmpeg ber-libass — mesin kita punya). Untuk Shorts/Reel: teks besar, kontras, aman dari zona UI platform.
- **Overlay teks** — teks bebas di posisi/timing tertentu: filter `drawtext` dengan fontfile eksplisit, `box=1` bila perlu latar, dan ekspresi `enable='between(t,a,b)'` untuk jendela tampil.
- **Orkestrasi edit** — rantai baku satu klip: trim → jump-cut → transkripsi → caption/overlay → verifikasi ffprobe + ekstrak frame. Urutan ini tidak dibalik: caption selalu dari audio FINAL.

## Mode Kegagalan yang Aktif Dihindari

- **Emoji sebagai ikon.** Ter-render sebagai glyph platform berwarna penuh, mengabaikan palet, merusak aturan satu warna pahlawan, dan tenggelam di latar. Gambar glyph dengan CSS/SVG warna theme, atau verifikasi setiap emoji terhadap frame hasil ekstrak.
- **`gap`/`margin` dalam `em` di samping type besar.** `em` mengacu ke font-size PARENT (biasanya 16px), bukan ukuran teksnya — di samping wajah 150px gap-nya keluar nyaris nol. Di flex container sekitar type besar, pakai px saja.
- **Satu komponen raksasa** alih-alih potongan yang bisa dipakai ulang dan berbagi theme.
- **`durationInFrames` komposisi tidak cocok isi adegan** → udara mati.
- **Font sistem di headline.** Selalu muat display face lewat `@remotion/google-fonts` atau `@font-face` + `staticFile`.
- **Mendeskripsikan hasil dengan kata-kata** alih-alih merendernya dan melihatnya.
