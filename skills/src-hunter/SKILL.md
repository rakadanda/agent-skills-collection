# Pemburu SRC Lima Fase (SRC Hunter) — Di Bawah Gerbang Otorisasi

Alur berburu kerentanan bug bounty/SRC lima fase (intake → recon → enumerasi → hunt → report) dengan kotak waktu prioritas. Skill ini TIDAK berdiri sendiri: ia hanya lapisan urutan kerja di atas gerbang otorisasi `bb-methodology` yang terkunci.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `pentest-tools/src-hunter`, hulu: zhaoxuya520/reverse-skill, risk: offensive) — diadaptasi 29 Nov 2026. PEMOTONGAN BERAT: semua playbook serangan terperinci (payload terstruktur, varian bypass WAF, teknik smuggling/race/DoS), kamus kredensial default, playbook pascapen­etrasi intranet, dan integrasi tool MCP pihak ketiga DIBUANG. Yang dipertahankan: urutan lima fase, disiplin bukti, dan kerangka laporan.

## Gerbang otorisasi (WAJIB, sebelum fase apa pun)

Selaras penuh dengan `bb-methodology` (~/workspace/custom-skills/bb-methodology/SKILL.md) — bila ada konflik, bb-methodology yang menang:

- Target HANYA program bug bounty/SRC publik atau aset dengan izin tertulis yang bisa ditunjukkan. Tanpa bukti otorisasi tertulis → berhenti di fase 1, tidak ada pemindaian.
- Muse membuktikan temuan secara LOKAL di akun/aset sendiri bila memungkinkan; **user sendiri yang men-submit** laporan ke program.
- Di luar scope program (domain/IP/aplikasi/endpoint yang dikecualikan, layanan pihak ketiga) = wilayah terlarang, bukan "kesempatan".
- Dampak dibuktikan seminimal mungkin: tanpa mengunduh data pengguna lain, tanpa DoS, tanpa persistensi, tanpa bergerak lateral. Bukti konsep berhenti di titik yang cukup membuktikan kerentanan.

## Lima fase

### Fase 1 — Intake
Kumpulkan dari halaman program: scope masuk, scope keluar, aturan (tingkat bayaran, jendela disclosure, kebijakan retest, safe harbor), akun uji/header penanda yang disediakan program. Putuskan kotak waktu: ±6 jam → tipe temuan berpeluang tinggi saja; seharian → tambah paparan informasi/aset; periode fokus program → spektrum penuh yang diizinkan.

### Fase 2 — Recon pasif
Pengumpulan tanpa mengirim paket uji ke target: log transparansi sertifikat, arsip web publik, indeks mesin pencari, data DNS/ASN publik. Hasilnya peta aset kandidat — belum ada yang diuji.

### Fase 3 — Enumerasi aktif (hanya dalam scope tertulis)
Inventarisasi aset yang hidup di dalam scope, sidik jari teknologi, dan permukaan serangan. Setiap teknik aktif tunduk pada batas laju & aturan program; bila program membatasi otomasi, ikuti batas itu.

### Fase 4 — Hunt
Uji per kategori kerentanan (otorisasi/IDOR, injeksi, SSRF, XSS, logika bisnis, konfigurasi terekspos) dengan prioritas nilai: dampak kendali penuh > tulis berkas > bypass autentikasi > injeksi > pengungkapan informasi. Disiplin bukti: setiap klaim temuan punya langkah reproduksi yang bisa diulang, tangkapan/HAR seperlunya, dan catatan kontrol yang seharusnya ada tapi hilang. Klaim tanpa bukti yang bisa dijangkau = bukan temuan.

### Fase 5 — Report
Kerangka tiga bagian: (1) judul presisi — endpoint + jenis kerentanan, ≤80 karakter; (2) langkah reproduksi yang bisa dieksekusi ulang peninjau; (3) dampak bisnis + saran perbaikan + vektor CVSS 4.0 bila relevan. Laporan diserahkan ke user; user yang men-submit.

## Batas

- Skill ini tidak memuat payload, bypass, atau kredensial contoh apa pun — dan tidak boleh dilengkapi dari sumber luar tanpa audit ulang.
- Ekonomi bug bounty dinyatakan jujur (kemungkinan besar $0 selama berbulan-bulan di awal); jangan menjanjikan bayaran.
- Temuan di luar program berizin (mis. tidak sengaja menemukan data terekspos pihak ketiga) dilaporkan ke user, bukan dieksploitasi.
