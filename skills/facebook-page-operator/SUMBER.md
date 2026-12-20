# Sumber — facebook-page-operator

Adaptasi terpotong, ditulis ulang Bahasa Indonesia konteks Moms/Radinda/MVR
(20 Des 2026), dari konsep ramkesh430/facebook-agent-skill (MIT):
https://github.com/ramkesh430/facebook-agent-skill — modul yang diambil
konsepnya saja: fb-post (linter See more/bait/link/hashtag), fb-reel
(skor hook + beat sheet), fb-page (rubrik Halaman 100 poin), fb-audit/
fb-viral (outlier multiple vs median + shares-per-reach dari angka manual),
fb-reply/fb-comment (taksonomi triase komentar).
**Tidak dikloning, tidak ada kode repo asing yang disalin**; skill dan semua
helper di `~/workspace/tools-konten/facebook/` ditulis sendiri dari
spesifikasi scan:
`~/workspace/proactivity/scan-skill-facebook-20des2026/bagian-a-skill-repo.md`,
`bagian-b-tools.md` (analyzer CSV Insights), `bagian-c-helper.md` (H1–H6).

Yang sengaja dibuang dari pack asal: folder `automation/` (GitHub Actions +
Graph API posting + token Halaman), fb-boost, fb-live, fb-dm, leksikon bait
Nepali (diganti bait Bahasa Indonesia; polling MVR sah dikecualikan).
Alasan: Chrome PC manual, pengelola checkpoint, label AI native toleransi
nol, aturan token/kredensial user, promosi ditahan (akar dulu).

Lisensi konsep asal MIT; atribusi ini memenuhi syarat lisensinya. Helper
lokal milik sendiri, stdlib Python, tanpa jaringan/API key/binary.
