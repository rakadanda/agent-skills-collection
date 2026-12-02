# Playbook Bug Bounty Web/API (Web/API Bounty Playbook) — VERSI POTONG

Playbook metodologi perburuan bug bounty web & API: recon aset dalam scope, peta permukaan, dan kelas kerentanan web yang dibayar program publik (IDOR, SSRF, XSS, injeksi, cacat otorisasi/logika). 

> Diadaptasi dengan PEMOTONGAN dari lydenofficial/skills (skill `web2-recon` + `web2-vuln-classes`, MIT) — diadaptasi 29 Nov 2026. **Yang dipotong permanen:** muatan payload siap-pakai, varian bypass WAF, rantai ekstraksi kredensial dari berkas bocor, dan segala teknik yang menyasar sistem di luar scope. Yang dipertahankan: struktur recon, pemetaan permukaan, dan pengetahuan kelas kerentanan untuk membaca kode & menilai kandidat.

## ⚠️ GERBANG OTORISASI (terkunci — menang atas seluruh isi skill ini)

1. **Hanya program publik** yang aturan resminya **secara eksplisit mengizinkan** pengujian, dan hanya aset yang tertulis di scope program itu. Di luar scope = berhenti, tidak disentuh. (Prinsip hukum meja kerja, registry bug bounty, 29 Nov 2026.)
2. **Meja kerja ini analisis lokal saja.** Skill ini dipakai untuk: membaca kode sumber yang dipublikasikan program, menilai kandidat, dan merencanakan pengujian. Pengujian langsung ke sistem live hanya dalam sesi yang diizinkan program untuk aset itu dan sesuai rules of engagement-nya — dan pengiriman laporan selalu langkah user.
3. Ikuti `bb-methodology` untuk disiplin sesi (gerbang otorisasi per target, maks 1–2 kelas per sesi, bukti dengan akun sendiri + data sintetis).
4. Bila legalitas sebuah program/aksi ragu: tandai **RAGU**, jangan dikerjakan.

## Alur recon (pasif dulu, dalam scope)

1. **Intake scope**: salin daftar aset masuk/keluar + aturan program dari registry. Aset yang ditemukan recon TIDAK otomatis masuk scope — catat, jangan sentuh, sampai terdaftar.
2. **Pemetaan pasif**: log transparansi sertifikat, DNS pasif, arsip web, indeks pencari, repo publik program (dokumentasi API, changelog, issue) — selaras skill OSINT defensif.
3. **Peta permukaan**: endpoint, peran/identitas uji, objek milik pengguna (kandidat IDOR), masukan yang mencapai sistem lain (kandidat SSRF/injeksi), unggahan berkas, alur pembayaran/kuota (kandidat logika bisnis & race).
4. **Pilih 1–2 kelas per sesi** berdasarkan permukaan, bukan menyapu semua kelas.

## Kelas kerentanan yang dibayar (pengetahuan penilaian)

- **IDOR / otorisasi rusak**: objek pengguna lain terjangkau dengan mengganti pengenal; cek eksistensi-vs-kepemilikan; peran rendah mengakses fungsi peran tinggi.
- **SSRF**: parameter URL yang diambil server; nilai hanya bila mencapai layanan internal yang mengembalikan data — ping DNS saja bukan dampak.
- **Injeksi (SQL/NoSQL/SSTI/perintah)**: masukan mencapai interpreter; bukti = data nyata terbaca, bukan pesan error saja.
- **XSS tersimpan/refleksi**: bukti = eksekusi dalam konteks sesi pengguna lain, bukan `alert(1)` pada diri sendiri.
- **Cacat logika bisnis & race condition**: kuota/kupon/saldo yang bisa dipakai berlebih lewat konkurensi atau urutan langkah yang dilompati.
- **Pengungkapan informasi sensitif**: berkas konfigurasi/debug yang terekspos di aset dalam scope — laporkan sebagai temuan pengungkapan; **jangan** memakai kredensial apa pun yang ditemukan untuk masuk lebih dalam (di luar izin; catat, berhenti, laporkan).
- **Kontrol akses API**: endpoint tanpa autentikasi yang seharusnya privat; kunci API tertanam di aset publik program.

## Penilaian & pelaporan

Setiap kandidat melewati `bb-presubmit-kill-gate` (8 pertanyaan) sebelum ditulis; penulisan mengikuti `bb-report-writing-standard` (CONFIRMED vs NOT EXECUTED). Bukti web yang sah: akun uji milik sendiri + data sintetis; jangan pernah menyentuh data pengguna nyata.
