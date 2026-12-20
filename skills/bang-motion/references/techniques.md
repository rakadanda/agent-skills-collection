# Teknik — resep efek yang sudah teruji

Resep generik; angka titik awal terbukti enak, bukan hukum. Font, warna,
konten milik brand user. Ini aturan dan pilihan; kode persis dan tabel
panjang di berkas detail akhir — buka saat membangun/memilih varian.

## 1. Tipografi hidup — resep yang berhasil vs yang gagal

A kaku: KAPITAL SEMUA, font lebar 800, selalu tengah, stagger sama, tanpa
penekanan/variasi ukuran. B hidup: sentence case 500, SATU kata kunci
ditekankan, tanda baca terpisah, ukuran/arah bergantian, sebagian kalimat
di dekat objeknya, gelap bergantian terang.

> **Peringatan bentuk.** Di opener B sorotannya pill biru mengembang dari
> kiri dengan sparkle di sudutnya. Itu TANDA TANGAN proyek itu, bukan
> aturan. Yang jadi aturan hanya: kalimat punya penekanan. Sorotan kata
> adalah SATU cara dan OPSIONAL — banyak opener baik tanpa sorotan sama
> sekali (kata per kata redup → penuh, ukuran, jeda, ikon/UI di samping
> kata). Bila dipakai, BENTUK dipilih di style brief, konsisten dalam satu
> video, tidak wajib di setiap kalimat; ORNAMEN (bintang, titik, garis
> kilat) opsional dan diturunkan dari bentuk brand. Dua proyek berbeda
> dengan pill + bintang yang sama = menyalin kulit.

Menu penekanan (satu per video; `tanpa` pilihan sah): `tanpa` (redup →
penuh/ukuran/jeda/ikon), `pill` (blok mengembang dari kiri), `under`
(garis bawah menggambar), `marker` (stabilo miring transparan), `box`
(kotak garis tipis), `color` (hanya warna kata), `strike` (coret lalu kata
pengganti). Rasa dan kecocokan tiap varian: berkas detail menu.

CSS/markup/JS persis (`.line` sm/md/lg/xl + `.ink`, `.ch`, `.hl`,
`inUp`/`inLeft`/`outUp`/`outLeft`, `mark()`, `popDot`): detail kode.
Ingat: hanya `.txt` di-split per huruf; sorotan/tanda baca tween sendiri.
Urutan bersorotan: masuk teks → 0,4–0,6 dtk `mark(hl)` → `popDot` 0,25 dtk
setelahnya HANYA bila bertanda baca. Tanpa sorotan hapus `.hl`; tanpa tanda
baca hapus `.txt2` (default judul/klaim).

**Aturan keras tipografi (dari kegagalan A):**

1. Sentence case, bobot 500–600. KAPITAL SEMUA + bobot 800 + font lebar
   hanya untuk SATU adegan penekanan, bukan semua.
2. Sorotan OPSIONAL, diputuskan di style brief. Bila dipakai: satu bentuk
   per video, tak wajib tiap kalimat, beda dari proyek sebelumnya, ornamen
   tak default. Bila tidak: urutan kata, ukuran/bobot, redup → penuh, jeda,
   objek di samping. Kalimat datar tanpa penekanan tetap ditolak.
3. Dua adegan berturut-turut tidak boleh sama dalam ukuran (sm/md/lg/xl),
   arah masuk (inUp/inLeft), dan posisi (tengah / dekat objek / kiri-atas).
4. Kalimat panjang dipecah dua baris dengan bobot berbeda (500 lalu 600),
   atau baris kedua jadi `.txt2` yang pop menyusul.
5. Judul/klaim/frase pendek DEFAULT TANPA TITIK (terutama ≤ 4 kata). Tanda
   baca hanya bila mengubah arti/irama: `?` pertanyaan sungguhan, titik gaya
   dua kalimat pendek disengaja, `!` sangat jarang; konsisten dari style
   brief. Bila dipakai, elemen terpisah muncul terakhir (`.txt2`+`popDot`) —
   jangan tambah titik hanya karena ada `popDot`.
6. Teks yang menempel pada objek (mockup, kartu) diposisikan di sisinya
   (`.pos` + left/top), bukan dipaksa ke tengah di atas objek.

## 1b. Kontras: latar tunduk pada teks

Kegagalan: 96 batang cahaya putih dengan bloom aditif lebih terang daripada
judulnya → huruf putih kehilangan tepi, latar ramai tanpa kontras.

- **Kantong teks**: di area teks, luminance latar ≤ 25 % (gelap) untuk teks
  putih, atau ≥ 80 % (terang) untuk teks ink. Bila latar ramai, letakkan
  `.pocket` (radial-gradient gelap 55 % → transparan) di bawah teks dan
  nyalakan bersama teksnya.
- **Elemen latar apa pun** (partikel, bentuk, tekstur, garis): warna dari
  palet sisi GELAP (bukan putih), opacity ≤ .35 di dalam kantong teks,
  elemen terang terlihat ≤ 40, ukuran kecil. Bloom threshold tinggi
  (≥ .55) dan hanya untuk objek — bukan lapisan latar (lihat juga §6).
- **Uji cepat**: potret frame saat judul penuh, ubah ke grayscale; ada
  bagian latar seterang huruf = latar terlalu ramai. Semua teks
  disembunyikan, latar harus terasa TENANG, bukan "menarik".
- **Irama gelap–terang**: selang-seling adegan gelap dan terang (mis. kartu
  "kertas" terang teks ink) — kontras antar adegan lebih kuat daripada
  efek apa pun di dalam adegan.

## 2. Motion blur berarah — `feGaussianBlur` SVG

`filter: blur()` CSS mengabur ke segala arah → terlihat "tidak fokus".
Motion blur AE mengabur SEARAH gerak: `feGaussianBlur` menerima
`stdDeviation="x y"` terpisah, sumbu ikut arah gerak (horizontal:
`${v} ${v*0.08}`), tween 30→0 saat masuk, 0→50 saat keluar. Kotak filter
dilebarkan (x/y −70 %, width/height 240 %) supaya ekor tidak terpotong.
Pasang saat tween mulai, LEPAS saat selesai (`filter:'none'`) — elemen
yang terus memakai filter SVG dirasterisasi ulang tiap frame, mahal.
Kode: berkas detail kode.

## 3. Kamera: push-through (opsional, termotivasi)

Transisi menu §4c, jatah ±1 per video, hanya termotivasi (§4b). Rig
`#world`: dorong MASUK ke teks pergi (`power2.in`), cut, tarik MUNDUR dari
teks baru oversized (`power3.out`). Lompatan scale di cut tak terlihat
(frame kosong/light leak) — teknik filmnya. `transformOrigin` = POSISI TEKS
(tengah hero; ~'50% 22%' teks di atas). Sinkron `camZ` WebGL menambah
kedalaman; rig DOM membawa rasa "kamera". Kode: detail kode.

## 3b. Ukuran shot — kamera ke elemen (supaya tidak statis)

"Zoom in-out" berarti **pergantian ukuran shot**: kamera mendekat ke satu
elemen yang sedang bercerita, lalu mundur lagi. Napas kamera beberapa
persen (§4b) hampir tidak terlihat — lapisan dasar, bukan jawaban bila
video terasa statis.

- **Wide**: seluruh komposisi; banyak elemen atau teks lebar dibaca
  bersama. **Medium close-up**: elemen utama + sedikit konteks, target
  mengisi kira-kira sepertiga sampai setengah frame. **Close-up**: satu
  elemen/detail mengisi sebagian besar frame; penekanan, momen aksi, detail
  kecil yang harus terbaca. Skala dihitung dari ukuran elemen, bukan angka
  tetap.
- Fokus = pusat elemen yang *sedang* bercerita (teks baru, benda tiba,
  tombol diklik, detail disebut). Kamera menyambut, bukan mengejar.
- Shot mengikuti ketukan isi: dekat A → wide → dekat B. Variasikan ukuran;
  dua shot sama berturut-turut datar.
- Dua tempo: **perpindahan shot** (ringkas, in-out) dan **push pelan saat
  menahan** (sine) supaya hold tidak mati. Cut boleh langsung close-up;
  video boleh dibuka close-up; penutup ditahan tetap push pelan.
- Jangan bolak-balik lebih cepat dari sempat membaca. Teks muncul setelah
  kamera tiba.
- Rig `CAM {s, fx, fy}` + `shot()`/`cutTo()`/`frameOn(el, fill)` +
  `applyCam` berklem tepi: berkas detail kode. Satu sistem skala per
  pembungkus: adegan memakai `shot()` jangan sekaligus men-tween `scale`
  `#world` dari `breathe()`/push-through; tumpuk napas di dalam `applyCam`.
  Starter explainer: `look()` = shot ke titik, `home()` = wide. Dunia/latar
  lebih luas dari frame (overscan) supaya klem tepi tidak mengunci shot.
- Elemen dunia ikut zoom; label/caption/HUD di luar rig agar tak
  membesar/terpotong. Kamera lokal per babak boleh; getaran impact di
  pembungkus terpisah.
- Periksa puncak tiap shot: teks tak terpotong, tepi dunia tak tersingkap.
  Raster cukup tajam untuk close-up (resolusi ≥ skala × ukuran tampil).

## 4. Pan 3D menyusur kalimat

1 (maks 2) segmen istimewa: kalimat LEBIH LEBAR dari frame, kamera
menyusurinya, kata bangun saat dilewati. `x` pivot tengah; `xPercent`
−6 → −94 membawa kamera bebas lebar font; `rotateY` 10° → −10°
(`perspective`) = dolly melengkung. Kata di depan redup ~20 % menunggu,
yang dilewati tetap terang; WebGL `camX` ikut untuk paralaks. Kode: detail.

## 4b. Transisi antar adegan — hierarki yang benar

Murahan: whip translasi (gap hitam, "pindah halaman") dan spin/yaw/roll
kejut (bahasa preset editor). Urutan benar:

1. **Kamera bernapas** (fondasi, selalu aktif): rig dunia drift zoom pelan
   `sine.inOut` ±4–5 % per adegan, arah bergantian, dirantai tanpa
   lompatan. Tidak pernah diam, tidak pernah menyentak. Hanya lapisan
   dasar — tidak terbaca sebagai "zoom in-out"; untuk itu §3b.
2. **Koreografi elemen beririsan**: elemen lama keluar (cepat, `power2.in`,
   blur berarah) SAMBIL elemen baru masuk — irisan waktunya yang membuat
   perpindahan hidup, bukan efek kameranya.
3. **Object wipe**: ornamen menyapu DEKAT lensa menutup frame di cut. z ≈
   (camZ − 3), scale ~2× tinggi frame pada jarak itu, diagonal
   `power1.inOut` ~1 dtk, puncak di cut, arah bergantian. Tween lama pada
   properti ornamen sama membunuh wipe — cek overlap.
4. **Zoom termotivasi**: push-through sebagai TRANSISI (±1 per video)
   HANYA bila ada alasannya — menyelam ke layar mockup, masuk lubang logo.
   Zoom tanpa motivasi = efek kejut. Jatah ini khusus zoom transisi:
   kamera mendekat ke area UI yang diklik lalu mundur adalah bahasa demo,
   tidak dihitung jatah (§8).

Element-driven exit tetap bagus: elemen lama terbang MELEWATI lensa (scale
~2.2 + blur + stagger), kamera menyusul halus tanpa lompatan.

### 4c. Menu transisi — bukan balok persegi yang menyapu

Balok datar raksasa melintas miring = aneh, murah, mudah terulang; yang
berhasil memakai kedalaman. Satu video minimal DUA jenis, minimal SATU
berkedalaman, wipe ≤ dua kali:

1. **Push-through 3D** — `camThrough` + lapisan `translateZ` berbeda
   (perspective 1400px), lapisan depan lewat lebih cepat. Menyelam.
2. **Kartu/objek berputar masuk** — `rotateY` −35° → 0 dari kedalaman, yang
   lama pergi sebaliknya. Premium, taktil.
3. **Objek melewati lensa dengan KETEBALAN** — logo ekstrusi/kartu
   kaca/tile 3D membesar 1 → 2,5×, blur berarah, frame tertutup sesaat.
4. **Sapuan cahaya** — light leak/bloom menutup 40–60 % frame di cut,
   bukan 100 %. Lembut.
5. **Mask reveal bentuk brand** — adegan baru lewat lubang logo/huruf yang
   membesar (`clip-path`/`mask`).
6. **Whip blur berarah** — dunia bergeser 120–200 px + blur 18 px, 0,3 dtk,
   arah berganti. Energik.
7. **Rack focus** — lama diblur & diperkecil ke belakang, baru tajam dari
   depan. Naratif.
8. **Koreografi beririsan tanpa cut** — lama keluar cepat, baru sudah
   masuk, kamera bernapas terus. Mengalir.
9. **Ganti latar di balik #1–#5** — gelap↔terang/blok warna saat frame
   tertutup. Segmen baru.

Ditolak default: balok datar penuh frame, garis tipis menyapu, satu jenis
di semua cut. Wipe hanya objek bermakna berkedalaman. Transisi tanpa cut
dibawa objek (keluar layar, match cut, tarik mundur, tangan penjemput,
menembus simbol, parade mendorong, putar tipis → kartu warna, halaman
bertumpuk, titik tumbuh, wadah mekar/menyusut, hasil menjauh jadi kalimat,
zoom UI, meredup berganti, hapus-ketik): `opener-konsep.md` → "Menu transisi yang dibawa benda".
Medan warna yang MENJADI latar berikutnya (logo tetap, berbalik warna di
garis medan) bukan balok dekoratif: boleh ≤ dua kali.

## 5. Light leak transisi

Bukan garis cahaya menyapu (murahan), tapi bola cahaya lembut merembes dari
tepi, bergantian kiri/kanan: div bulat ±2400px, radial-gradient inti terang
→ transparan, `blur(64px)`, `mix-blend-mode:screen`, **lapisan PALING
ATAS** (di atas vignette; cahaya di depan lensa, bukan properti dunia).
Masuk `sine.in` 40 % durasi → keluar `sine.out` 60 %; drift diagonal pelan;
warnai aksen brand.

## 6. Glow yang benar

**Glow di semua judul = kusam dan norak.** Judul putih penuh +
`text-shadow: 0 4px 28px rgba(0,0,0,.5)` saja. Glow untuk OBJEK produk:
tile/kartu (rim terang + inner glow dari bawah), mockup, ornamen, bar
spektrum. Elemen realistis TANPA glow. Bloom threshold ≥ 0.5; di bawah itu latar
mekar dan frame putih.

## 7. Latar Three.js

Satu bahasa latar, bukan satu-satunya (§7b). Lapisan belakang ke depan,
semua diikat `state`: nebula fbm `NormalBlending` (JANGAN additive),
debu 1000–1500 Points, grid lantai fade sebelum horizon, ornamen 3D
ekstrusi berbevel (Basic material flat = PPT; goyang sumbu Y sinus ±0.55
rad, jangan putar penuh), tunnel partikel pendek gelap-sedang, bloom
`UnrealBloomPass(.75–.95, .7, .52)`, kamera WebGL dolly + sway + shake
beat. Angka dan alasan tiap lapisan: berkas detail menu/latar. Gradient
murah tambahan: div `mix-blend-mode:screen` radial-gradient aksen di
bawah-tengah, DI DALAM rig `#world`.

## 7b. Latar terang & pergantian latar antar adegan

Contoh diterima: gelap masalah → terang solusi → gelap penekanan → blok
CTA. CONTOH, bukan templat: terang bisa gradien dua warna, pastel blob,
blok solid, kertas bertekstur, foto bergradasi. CSS `.paper` + JS
pergantian: detail kode.

Kapan berganti: di style brief — mood/topik berubah, brand warna-warni
menuntut ritme, atau aksi layar mengubahnya (toggle, benda menutup lensa,
ikon memenuhi frame). Satu mood boleh satu warna, tetapi latar tetap
BERGERAK (§7c). Tidak sah: gelap otomatis karena starter, pergantian tanpa
pemicu, cross-fade tanpa sebab. Berganti di cut/ketukan, di balik
wipe/benda, atau akibat aksi; teks `.ink`, `.pocket` mati di terang,
vignette 0,3–0,4, bloom mati.

## 7c. Menu gerak latar — "gerak tiap detik" bukan benda melintas

Kegagalan umum: produk berbeda sama-sama batang cahaya melesat samping —
aturan gerak dibaca sempit, alasan dicarikan dari produk. Pilih di style
brief dari 12 bahasa di detail (tekstur + napas; gradien berpindah; blob;
grain hidup; sapuan cahaya sekali/segmen; bentuk berputar; partikel naik;
grid bernapas; teks hantu; foto Ken Burns; aliran horizontal HANYA tema
kecepatan — sudah dua proyek berturut, hindari kecuali cara jelas baru;
medan warna bergantian), berbeda dari proyek sebelumnya. Satu bahasa per
opener (dua bila latar berganti), baris "gerak latar" terpisah dari "tanda
tangan gerak". Berlaku WebGL §7 (nebula drift #1, debu naik #7, tunnel #11).
Latar tak pernah diam; pergantian warna (§7b) boleh di atasnya.

## 7d. Menu permukaan latar — gradien, cahaya, tekstur (jangan flat)

Aturan kantong teks (§1b) bukan perintah latar flat satu warna. Menu
permukaan (dari token palet, nilai bebas diubah; CSS di detail kode):
a. glow horizon gelap,
b. duotone diagonal, c. mesh terang blob, d. spotlight + tint, e. langit
berlapis, f. tekstur + tint, g. grainy gradient. Flat satu warna hanya
arah "poster color-block" (beri grain/tekstur halus) dan "flat pop
berfoto" (medan flat berganti cepat, selalu diisi bentuk/objek bergerak).
Setiap latar ≥ 2 lapis (dasar + cahaya/tekstur/blob); warna dari palet
tema, bukan hitam/putih murni.

**Grainy gradient**: gradien jenuh lembut + butiran halus merata — cetak/
analog, dither anti-banding. Gradien di BENTUK, tepi tajam isi lembut;
palet 2–3 warna berjauhan di dasar gelap; butiran monokrom seluruh frame;
gerak tenang. Resep, opacity, encode (`-crf 10–12 -tune grain`, periksa
MP4): detail kode. Kantong teks tetap diuji; teks kecil boleh di atas
grain. Kulit, bukan kerangka — konsep dari `opener-konsep.md`.

## 7e. Menu gaya render objek — satu keluarga per video

Pilih satu keluarga per video, atau dua bila pergantiannya dijadikan momen
(bentuk flat berputar ternyata benda 3D). Mencampur tanpa alasan terasa
kumpulan aset stok. Keluarga: flat solid; flat + titik warna; soft 3D/clay;
glossy 3D; kaca/bola bercahaya; isometrik; logam/marmer realistis; garis
neon di gelap; ilustrasi karakter flat. Ciri, cara web, dan kecocokan tiap
keluarga: tabel di berkas detail menu/latar. Objek realistis paling efisien
dari generator/render 3D lalu dianimasikan sebagai lapisan (parallax,
masuk/keluar, DOF palsu) — jangan memaksa Three.js bila hasilnya jauh di
bawah. Gaya render ditulis di style brief, berbeda dari proyek sebelumnya.

## 8. Tile ikon & mockup UI

**Tile ikon** (SATU opsi menyajikan fitur, bukan default — menu lengkap
`opener-konsep.md`; jumlah mengikuti fitur, tidak selalu tiga):
rounded-square ±210px, rim border aksen terang 2px, inner glow naik dari
bawah (radial 50% 115%), ikon stroke putih 3.5–4.5 + `drop-shadow`, label
1–2 kata di bawah. Masuk `back.out(1.9)` stagger 0.15.

**Mockup UI**: bezel radius besar + layar `overflow:hidden`; isi FONT &
WARNA PRODUK ASLI — dinilai "aplikasinya", bukan dekorasi. Elemen hidupnya
dari sumber data sama dengan latar 3D. Masuk sebagai OBJEK (naik dari
bawah, rotateY ±10–24° `perspective`), bukan kolom layout. Lengkap:
`opener-konsep.md` "Animasi UI untuk app & SaaS".

**Kamera mengikuti interaksi UI**: UI penuh dengan hanya kursor bergerak =
rekaman layar diam, klik kecil tak terbaca. Bila klik penting untuk cerita:

1. **Dekati sebelum klik**: 0,3–0,5 dtk sebelum kursor tiba, zoom target
   (scale 1,4–2,2, `power2.inOut` 0,6–0,9 dtk), target di atas tengah.
2. **Klik terbaca**: kursor berhenti ±0,2 dtk, tombol .92 → 1, sorot tipis,
   kamera nyaris diam.
3. **Ikuti hasil**: mundur/geser ke panel berubah 0,7–1 dtk, tak melompat.
4. **Pilih**: 1–3 klik penting per babak; lain lebar/pan. UI tenang boleh
   tanpa zoom. Zoom masuk-keluar jangan lebih cepat dari ±1,5 dtk.
5. Halus, tanpa blur radial — berbeda dari zoom hentak.

Kode `camTo`/`camWide` (kursor DI DALAM `ui` supaya ikut membesar; target
bersarang dijumlahkan offset sampai `ui`): berkas detail kode.

## 9. Ketikan & angka hidup (deterministik)

Ketikan hanya untuk teks yang memang diketik di dunia konsep (pesan,
perintah, pencarian inti produk) — bukan kotak input di setiap opener.
Ketikan: tween `i: 0 → n`, `ease:'none'`, `onUpdate` memotong string —
BUKAN setInterval. Uptime/counter: `f(t) = base + (t − tStart)`, format di
render loop. Sparkline/spektrum: jumlah sinus beda frekuensi atas `t` —
murah, organik, reproducible.

## 9b. Video sebagai layer footage

Klip video bisa jadi layer seperti footage di After Effects — dipotong,
diposisikan, di-mask, di-grade, dianimasikan bersama elemen lain. Semua
starter membawa helper `clip()`.

- **Kapan**: gerak nyata sebagai bukti (rekaman layar produk, orang memakai
  produk, proses, suasana tempat), satu momen penekanan 3–8 dtk — bukan
  pengganti seluruh motion design; teks, angka, anotasi, transisi tetap
  hidup di atas/sekitar klip. Gambar diam cukup → pakai gambar.
- **Sumber** (tanyakan user, seperti foto): file user prioritas; Higgsfield
  bila disetujui (cek biaya; gambar gaya proyek lalu image-to-video); stok
  berlisensi. Faktual: klip generate dilabeli "ilustrasi/rekonstruksi";
  wajah orang nyata tidak di-generate.
- **Pola**: animasikan PEMBUNGKUS, bukan `<video>`-nya — di dalam perangkat
  (kamera menembus ke layar), di dalam wadah (kartu, bingkai membulat,
  lingkaran, huruf raksasa), belahan layar, layar penuh berlapisan
  grade/vignette/kantong kontras (§1b). Transisi seperti elemen lain.
- Format (MP4 H.264 `yuv420p` `+faststart`/WebM VP9, tanpa suara,
  720p–1080p, potong seperlunya; deliverable `index.html` + `assets/`,
  sebutkan ke user), API `clip(video, {at, in, out, rate, hold})`,
  sinkronisasi timeline (jangan `autoplay`/`loop`/`play()` sendiri;
  `OPENER.seekFrame(t)` dan `clipsReady()` untuk snap/ekspor), dan
  jaga-jaga (≤ 2–3 klip bersamaan, ekspor lebih lambat, periksa dengan
  `snap.mjs` di detik berklip): berkas detail kode.

## 10. Jebakan

Tabel lengkap di detail menu/latar. Tersering: frame putih (bloom rendah +
additive); elemen mendahului animasi (opacity di selector spesifik); edit
JS tak ngefek (cache — `Cache-Control: no-store`); flash sebelum masuk
(`opacity:0` awal di CSS `.ch`/`.hl-t`/tanda baca); scrub beda (random/
akumulasi); split salah lebar (tunggu `document.fonts.ready`); angka
menggetarkan kartu (`tabular-nums` + `min-width`); screenshot scrub
tertinggal (`OPENER.seek(t)` = pause + time + `gsap.ticker.tick()` +
`render(t)`).

## Detail Files

- `references/techniques-kode.md` — kode persis §1, §2, §3 `camThrough`,
  §3b rig shot, §4 pan 3D, §7b `.paper`, §7d permukaan + grainy gradient,
  §8 `camTo`/`camWide`, §9b format + `clip()`. Buka `muse.read` saat
  membangun efeknya.
- `references/techniques-menu-latar.md` — §1 menu penekanan, §7 latar
  Three.js, §7c 12 gerak latar, §7e gaya render, §10 jebakan lengkap.
  Buka `muse.read` saat memilih varian, membangun WebGL, atau diagnosis bug.
