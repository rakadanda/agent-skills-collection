---
name: audit-channel-risk
description: "Audit risiko demonetisasi dan kebijakan channel YouTube/Facebook konten AI: label AI, orisinalitas, pola repetitif, klaim, dan kesiapan monetisasi — checklist lokal tanpa layanan berbayar."
---

# audit-channel-risk — Audit Risiko Channel AI

Channel kita faceless + AI. Risiko terbesarnya bukan views kecil, melainkan
kehilangan hak monetisasi karena konten dinilai tidak orisinal/repetitif atau
label AI bolong. Audit ini memeriksa itu sebelum gerbang monetisasi, bukan sesudah kena.

## Kapan dipakai

- Sebelum mengajukan monetisasi / sesudah channel mendekati syarat.
- Tiap gerbang 14/30 hari, dan sesudah perubahan format besar.
- Sesudah ada teguran/peringatan platform di kolam mana pun (periksa semua).

## Yang diperiksa

1. **Label AI native**: tiap upload AI terceklist disclosure native platform
   (YouTube `containsSyntheticMedia`, Facebook label Konten AI, IG/TikTok setara).
   Teks caption TIDAK dihitung. Antrean terjadwal belum berlabel diperbaiki
   sebelum tayang, prioritas tanggal terdekat. Toleransi nol.
2. **Orisinalitas**: naskah, visual, dan suara hasil karya sendiri/berlisensi
   bersih. Stok generik + TTS tanpa nilai tambah (riset, struktur, komentar)
   adalah pola yang dinilai tidak orisinal. Musik hanya dari pustaka berlisensi
   platform/Pixabay dengan sertifikat tersimpan; TTS tanpa izin monetisasi
   (mis. Edge TTS) tidak jadi fondasi katalog.
3. **Repetisi**: judul, thumbnail, dan struktur yang sama persis berulang
   (pola "Why Was X Abandoned?" 76 karakter × belasan video) menaikkan risiko
   konten repetitif sekaligus membunuh klik. Variasikan pola judul dan janji.
4. **Klaim**: kesehatan, keuangan, dan janji hasil tanpa dasar = risiko kebijakan
   + kepercayaan. Fakta dua sumber, label TERKONFIRMASI/MUNGKIN/MENUNGGU,
   tanpa klaim medis mutlak, tanpa susu formula di Moms, disclosure afiliasi
   (termasuk Paid partnership Facebook sebelum tayang — tidak bisa ditambah sesudah).
5. **Hak cipta**: tidak reupload, tidak potong video orang lain, tidak lagu
   berhak cipta, tidak mengubah rekaman orang lain. Referensi pola boleh,
   materinya dibuat ulang penuh versi sendiri.
6. **Kesiapan monetisasi**: jarak subs/jam tayang dari data resmi (`yt.py` untuk
   subs/views; jam tayang hanya dari Studio, tidak diestimasi), verifikasi
   nomor HP untuk thumbnail custom, identitas/pembayaran adalah bagian user.
7. **Ketergantungan sesi**: channel yang hanya bisa diakses lewat satu sesi/
   pengelola adalah risiko operasional (checkpoint = semua jadwal macet).
   Admin cadangan dan jalur CLI/API dicatat per channel.

## Keluaran audit

Per channel: vonis AMAN / PERBAIKI / BERHENTI, temuan berbukti (video/slot
mana), perbaikan yang bisa dieksekusi tanpa PC didahulukan, dan yang menunggu
user disebut satu-satu. Temuan tanpa bukti tidak ditulis sebagai risiko pasti.

## Aturan keras kita

- Jangan bantah tuduhan AI penonton; caption jujur "simulasi realistis,
  bukan kejadian asli" untuk simulasi.
- Perbaikan metadata tidak menyentuh jadwal/label AI yang sudah benar.
- Audit tidak menjanjikan lolos monetisasi; keputusan platform di luar kita.

## Tambahan dari TubeLabHQ (MIT, 23 Des 2026, MCP dipotong)
- Sinyal kehilangan iklan channel seformat sebagai peringatan dini: format yang sama kehilangan monetisasi di channel lain = risiko format kita.
- Views besar like sangat kecil = curigai trafik berbayar, jangan jadikan bukti permintaan.
