---
name: "cinematic_video"
description: "Skill produksi video motion-graphics sinematik dari kode (Remotion + skor musik numpy + ffmpeg): brief satu baris menjadi film naratif edukasi / kisah merek / retrospektif yang terverifikasi fakta, dengan QA tata letak otomatis. Diadaptasi dari mylxsw/cinematic-video-skill (MIT). Pakai saat user minta video edukasi naratif, kisah perusahaan/produk, dokumenter pendek motion-graphics, atau video eskalasi gaya Kok Bisa / Never Finished yang dirender dari kode — bukan generate video AI."
---

# Cinematic Video — Film Naratif dari Kode (Remotion)

> **CATATAN ADAPTASI LOKAL (7 Des 2026):** Diadaptasi dari mylxsw/cinematic-video-skill (MIT, © mylxsw) — hasil audit statis BERSIH: SKILL.md + 6 references murni metodologi; template tools semua lokal (sintesis musik numpy, QA probe Remotion, mux ffmpeg). Satu-satunya aktivitas jaringan ada di `template/tools/setup.sh`: `npm i` (registry npm resmi), `uv pip install numpy scipy fonttools brotli pillow` (PyPI resmi), dan unduh 3 font dari github.com/google/fonts — semua sumber resmi dan transparan, tidak ada ekfiltrasi/kredensial/obfuskasi. `references/` dan `template/` disalin apa adanya; folder `examples/openai-2015-2026/` ikut sebagai pola konkret (41 adegan, 6 babak, timeline bersumber).
> **BANNER KONTEKS AKUN INI (WAJIB):** generate video AI langsung (text-to-video gerak penuh) **DIBLOKIR permanen untuk akun ini (403 wilayah) — jangan dicoba, jangan dijanjikan**. Skill ini memang TIDAK memakai generate AI sama sekali: semua frame dirender dari kode (React/Remotion), musik disintesis dari timeline yang sama (numpy), perakitan via ffmpeg. Inilah jalur produksi video yang hidup di akun ini, sejajar Ken Burns + TTS dan Lemo-Opuscar. Bila film butuh narasi suara, pakai jalur TTS akun ini (Indonesia: TTS bawaan; Inggris: TTS bawaan + post-processing) dan mux sebagai trek terpisah — jangan mengganti skor numpy kecuali brief memintanya.
> **Peta pakai di kolam kita:** video edukasi naratif panjang (Kok Bisa Nusantara / How on Earth?!), retrospektif & kisah (Never Finished), kisah merek/produk dan video profil usaha (TB Pilar Utama, Pilar Digital). Bahasa on-screen mengikuti brief user (Indonesia/Inggris), bukan default repo (Inggris/Mandarin).

## Inti Metode

Sutradarai seperti sutradara film, bangun seperti insinyur: `video/src/timeline.json` adalah **satu-satunya sumber kebenaran** — urutan adegan, durasi (detik), level intensitas, kartu babak, dan tahun pada progress bar hidup di sana. Mesin gambar (Remotion) dan generator musik (numpy) sama-sama membaca berkas itu, jadi potongan jatuh di garis birama dan musik menguat persis saat gambar menguat. Tidak ada yang tayang sebelum **probe tata letak otomatis = FAILS 0** DAN **pemeriksaan mata manusia (contact sheet)** sama-sama lulus.

## Pipeline (7 Fase)

Baca `SKILL.md` ini dulu, lalu buka reference fase yang sedang dikerjakan:

| Fase | Reference |
|---|---|
| 1–2 Brief, riset, verifikasi fakta | `references/research.md` |
| 3 Cerita, babak, pacing | `references/story-and-pacing.md` |
| 4 Sistem visual & arketipe adegan | `references/visual-system.md` |
| 5 Skor & desain suara | `references/music.md` |
| 6 QA tata letak (crop/tumpang tindih) | `references/qa.md` |
| 7 Render, kirim, revisi, jebakan | `references/render-and-ops.md` |

### Fase 1 — Kunci Brief
Tentukan sebelum menulis apa pun (tanya user hanya yang mengubah pekerjaan, sisanya default + laporkan asumsinya): subjek + **tanggal akhir = hari ini** (bukan cutoff model — riset celahnya di Fase 2), nada, bahasa on-screen, palet warna merek asli subjek (cari, jangan tebak), panjang (padat 2–3 menit; "detail/panjang" = 7–8 menit ±40 adegan), deliverables.

### Fase 2 — Riset & Verifikasi Fakta (NON-NEGOSIASI)
- Setiap tanggal, angka, dan klaim di layar wajib punya sumber yang benar-benar dicek: halaman resmi subjek → Wikipedia → pers bereputasi; agregator/SEO hanya petunjuk.
- Klaim sepihak/belum terverifikasi independen → atribusikan di teks layar dan tandai ke user.
- Presisi yang bisa dipertahankan: pakai bulan (`2015.12`) bila sumber beda hari.
- Putuskan sadar apa yang DIBUANG (mis. gugatan/produk gagal di film bernada optimistis) dan laporkan daftar buangan itu ke user agar bisa dibatalkan.
- Simpan daftar terverifikasi sebagai dokumen timeline dengan timecode film + URL sumber.

### Fase 3 — Cerita
Cold open → judul → 4–6 babak (kartu babak 4 detik) → finale (impact grid, kurva rekap, manifesto) → outro. Satu babak = satu ide, bukan rentang tahun. Satu adegan = satu pesan: eyebrow tanggal, headline bergambar, 2–3 kalimat isi, satu visual bukti animasi. Level intensitas 0–8 **hanya naik**. Semua teks selesai terungkap pada 40–60% adegan, lalu tahan 3–5 detik. Durasi bilangan genap (120 BPM → 1 bar = 2 detik, potongan selalu di downbeat). Adegan isi 10–14 detik.

### Fase 4 — Bangun Adegan
Salin `template/` ke folder proyek baru, jalankan `tools/setup.sh` (pakai `REUSE_NODE_MODULES` untuk hard-link instalasi Remotion yang sudah ada). Tulis `timeline.json`, implementasikan adegan di `scenes.tsx` dari 7 arketipe (cold open, title, act card, split, grid, hero, outro). Semua blok terbaca masuk primitif (`Eyebrow`, `Title`, `Body`, `Card`, `Window`) atau diberi `data-qa` agar probe bisa melihatnya. Jalankan `tools/subset_fonts.sh` SETIAP selesai mengubah teks — karakter di luar subset tampil sebagai glyph cadangan.

### Fase 5 — Skor Musik
`template/tools/music.py` = generator lengkap rhythm-first: 120 BPM, progresi I–V–vi–IV, satu lapisan per level intensitas, sinkopasi 3-3-2, bass offbeat, snare-roll build, sidechain, reverb, otomasi loudness. Sesuaikan kunci/progresi/melodi ke subjek. Wajib `tools/audio_check.py`: loudness harus naik adegan demi adegan, crest factor ≥ ±9 dB di bagian keras, transien duduk di grid 16-an. Kita tidak bisa mendengar hasilnya — **nyatakan itu di laporan dan minta user menilai rasa musiknya.**

### Fase 6 — QA Tata Letak (GERBANG KERAS)
1. **Probe otomatis:** `cd video && node qa.mjs` — render 2 still per adegan (tengah-ungkap + 1 detik sebelum potong); log `OUT/CLIP/SPILL/OVERLAP` harus berujung **FAILS 0 / N**. Cek ulang adegan yang disentuh saja: `node qa.mjs id1,id2`.
2. **Pemeriksaan mata:** `.venv/bin/python tools/contact_sheet.py b` dan `… a`, buka SETIAP lembar. Buru cacat yang probe tidak lihat: garis dekoratif memotong teks, karakter yatim sebaris sendiri, angka terpisah dari satuannya, kartu berpasangan tak sama tinggi, pointer menutupi label, setengah layar kosong.

### Fase 7 — Render, Verifikasi, Kirim
- Render di latar, tunggu PID-nya. **JANGAN** `pgrep -f`/`pkill -f` dengan pola yang juga muncul di baris perintah sendiri (menembak shell sendiri).
- Mux musik, buat salinan 720p, lalu tarik 6–8 frame dari **berkas final** dan lihat.
- Deliverables selalu: master 1080p, salinan share 720p < 50 MB, dokumen timeline bersumber.
- Revisi: backup berversi (`build/src_vN_backup`), naikkan nama output (`_v2`), dan **jalankan QA penuh lagi** walau perubahan teks "kecil" — satu karakter lebih panjang bisa membuat baris membungkus.

Jalan pintas satu perintah (setelah proyek disiapkan): `tools/build.sh NAME` = font → musik → gerbang QA → render → mux → salinan 720p.

## Prasyarat Mesin
Node 18+, ffmpeg, Python 3.10+ dengan `uv`, Chromium (diunduh Remotion). Perhatian lisensi: Remotion gratis untuk individu/tim kecil; penggunaan perusahaan besar tunduk pada lisensi perusahaan Remotion — untuk skala kolam kita saat ini tidak mengikat, tapi jangan bangun produk komersial di atasnya tanpa cek ulang.

## Aturan Operasi
1. **Fakta dulu, adegan kemudian.** Tidak ada klaim layar tanpa sumber terverifikasi (Fase 2).
2. **`timeline.json` satu-satunya sumber kebenaran.** Gambar dan musik tidak boleh membaca sumber lain.
3. **Intensitas hanya naik.** Level tidak pernah turun antar babak.
4. **QA dua gerbang atau tidak tayang.** Probe FAILS 0 DAN contact sheet lulus; render tak terverifikasi bukan deliverable.
5. **Angka dari tool, bukan tebakan.** Durasi, ukuran berkas, dan hasil QA diambil dari output nyata (ffprobe/log), bukan perkiraan.
6. **Jujur soal yang tak bisa diverifikasi.** Rasa musik dan rasa film dinyatakan sebagai penilaian user, bukan klaim lulus.
