# Penulis Instruksi Goal (Goal Instruction Writer)

Mengubah permintaan kabur menjadi instruksi Goal yang bisa dijalankan agen tanpa menebak arti sukses, progres, atau berhenti — lengkap dengan bukti penerimaan, kendali drift, dan gerbang fase. Ini lapisan perumusan untuk sistem Goals user (horizon 730 hari, gerbang 14/30 hari per kolam): Goal yang kontraknya jelas tidak melebar diam-diam di tengah jalan.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `goal-instruction-writer`, hulu: wu736139669/goal-instruction-writer, MIT) — diadaptasi 29 Nov 2026. Berkas referensi pendamping versi asal tidak diadaptasi; metode inti dari SKILL.md asal ditulis ulang di sini.

## Kapan dipakai

- Merancang, memperbaiki, atau mengaudit Goal multi-tahap (bukan prompt sekali jalan).
- Kriteria penerimaan, cakupan, irama verifikasi, atau aturan berhenti masih ambigu.
- Mengubah checklist/brief proyek menjadi Goal tanpa memperluas cakupannya.

Mode: **Draft** (dari nol), **Refine** (menutup celah Goal yang ada), **Audit** (mencari ambiguitas & pengulangan tak berbatas), **Convert** (checklist → Goal), **Preview** (tampilkan loop & gerbang dulu, tanpa mengeksekusi apa pun).

## Metode

### 1. Kontrak tiga lapis — lapis Goal
Satu kalimat hasil akhir yang bisa diamati: artefak/perilaku/keputusan apa yang akan ADA saat selesai. Lalu konkretkan:
- **Baseline:** keadaan sekarang; sumber/revisi mana yang otoritatif.
- **Cakupan:** apa yang boleh berubah, apa yang dibekukan.
- **Kriteria penerimaan:** pemeriksaan teramati yang terikat bukti — bukan aktivitas ("terus bekerja" bukan kriteria).
- **Dependensi & wewenang:** tool, akses, dan gerbang keputusan pemilik yang boleh/tidak boleh dilintasi agen.
- **Deliverable:** berkas/keputusan/laporan yang diserahkan.

Untuk Goal validasi/pilot/peluncuran, tetapkan **ambang bukti umpan balik** sejak awal: apa yang dihitung sebagai umpan balik, berapa respons non-penulis minimum, dan jendela waktunya. Satu hasil per Goal; hasil yang tak berkaitan dipisah jadi Goal sendiri. Ganti kata kerja kabur ("perbaiki", "tangani", "selesaikan") dengan hasil terukur.

### 2. Cegah drift — Goal Anchor
Sebelum iterasi pertama, bekukan **Goal Anchor** ringkas: kalimat hasil, ID kriteria, cakupan beku, fase saat ini. Anchor adalah invarian: temuan baru boleh mengubah rencana, tidak boleh diam-diam mengubah hasil/kriteria/wewenang. Perubahan hanya lewat keputusan pemilik yang tercatat sebagai versi Goal baru.

Di setiap iterasi, catat tiga tautan SEBELUM bertindak: (1) kriteria sasaran yang dimajukan aksi ini, (2) delta bukti yang diharapkan bila berhasil, (3) alasan aksi ini di dalam batas beku. Setelah verifikasi, klasifikasikan: `ON_TARGET` (kriteria bergerak), `SIDE_QUEST` (berguna tapi tak dibutuhkan — parkir di daftar tunda, jangan lebarkan loop), `DRIFTED` (mengubah goal/cakupan tanpa izin atau ambang tanpa-progres tercapai — berhenti dan luruskan).

Gerbang fase tiap 3–5 iterasi, di setiap milestone, dan sebelum aksi mahal/ireversibel: baca ulang Anchor, bandingkan keadaan kini vs baseline, tandai kriteria terbuka/terverifikasi, tinjau daftar tunda, pilih SATU aksi berikutnya yang terjustifikasi.

### 3. Batas tunggu & berhenti yang legal
Nyatakan batas iterasi yang pas: timebox, anggaran tool/token/biaya, atau jumlah percobaan. Definisikan keadaan berhenti yang sah: selesai-terverifikasi, terblokir (sebut pemblokirnya), butuh keputusan pemilik, atau anggaran habis. Menunggu pihak luar harus berbatas — sebut apa yang ditunggu, sampai kapan, dan apa yang terjadi sesudahnya. Jangan pernah melaporkan anggaran habis/error sebagai sukses.

### 4. Preview dulu untuk pekerjaan besar
Untuk Goal multi-tahap, mahal, ireversibel, atau sangat tidak pasti: tampilkan pratinjau loop (unit kerja pertama, cabang sukses/gagal, bukti progres, cek drift, gerbang fase, keadaan berhenti) dan tunggu konfirmasi user sebelum menulis Goal final. Pratinjau bukan izin eksekusi dan tidak boleh menimbulkan efek samping.

## Pagar

- Skill ini merancang kontrak instruksi; ia tidak memberi akses, izin, atau persetujuan eksternal — itu tetap dari user dan sistem Muse.
- Tanya hanya pertanyaan yang jawabannya mengubah tujuan, wewenang, bukti penerimaan, atau keadaan berhenti; sisanya nyatakan sebagai asumsi dan lanjut.
- Verifikasi harus proporsional: cek mahal tidak diulang penuh di tiap iterasi bila bukti lama masih berlaku.
