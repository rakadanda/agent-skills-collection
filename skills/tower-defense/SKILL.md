# Tower Defense (Loop, Wave & Ekonomi)

Memiliki loop TD: jalur, wave, tower, targeting, dan ekonomi yang mengikatnya. Pertanyaan keseimbangan intinya: apakah DPS yang mampu dibeli pemain mengimbangi HP yang dikirim tiap wave — desain kedua kurva bersama dan cek angkanya sebelum playtest. Genre bounty web yang terbukti awet dan seluruhnya berbasis data.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; skrip pemeriksa kurva aslinya TIDAK dibawa (audit statis: tak mengeksekusi skrip asing) — cek kurvanya ditulis ulang sebagai langkah hitung di bawah. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Pilih model peta: jalur tetap (kontrol pacing penuh, default bounty) atau maze (tower membentuk jalur — wajib validasi penempatan tak memutus jalan ke markas, pakai `game-ai` untuk A*/flow field).
- Tower, musuh, wave sebagai data. Tiap tower punya peran (DPS satu target, AoE, slow, anti-udara...) dan tiap peran punya musuh yang meng-counter-nya, atau satu tower memenangkan segalanya.
- Kurva bersama: HP musuh per wave tumbuh geometris (mulai ±1,12–1,18×/wave), pendapatan tumbuh mengimbanginya. Cek kurva sebelum playtest: untuk tiap wave hitung tekanan = total HP wave ÷ (DPS yang mampu dibeli dari pendapatan kumulatif × waktu tempuh jalur); wave 1 tekanan ±0,5–0,7 (mengajar, bukan menguji), wave akhir mendekati 1 tanpa melewatinya. Late-game mustahil/sepele = kurva HP dan pendapatan diatur terpisah.
- Ekonomi: bounty kill = pendapatan utama awal, bonus selesai wave tumbuh belakangan; musuh lolos memakan nyawa DAN bounty-nya (kalau tidak, membiarkan lolos bisa optimal); refund jual 50–80%; bunga tabungan opsional dan dibatasi (snowball); upgrade bersaing gold-per-DPS dengan tower baru, tier menurun agar "tall" dan "wide" sama-sama sah; panggil wave lebih awal = bonus emas sebanding waktu yang dilewati.
- Targeting per tower: first (default), last, strongest, weakest, closest. Default "closest" mengabaikan musuh yang akan lolos — jangan.
- Perkenalkan tiap tipe musuh baru satu wave sebelumnya (preview komposisi wave berikutnya) dan sendirian dulu sebelum dicampur, agar counter-nya terasa bisa dipelajari.
- Pacing: fase bangun singkat antar-wave; ramp monoton melelahkan — selingi spike dan breather. Spawn spacing dihitung jam game, bukan frame (mesin lambat menggeser timer).
- Gerak musuh: bawa sisa jarak melewati waypoint; berhenti di tiap sudut membuat musuh cepat melambat/overshoot di tikungan.
- Verifikasi berangka: tabel tekanan per wave, tak ada wave tak terjangkau ekonominya, penempatan maze tak pernah memutus jalur, satu strategi tower tunggal gagal di wave counter-nya.
