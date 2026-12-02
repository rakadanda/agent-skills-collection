# Forensik Database SQLite — Baca-Saja di Atas Salinan

Metode memeriksa database SQLite secara forensik: membaca struktur internal (halaman B-tree, freelist, WAL) untuk memulihkan catatan yang sudah dihapus dan merekonstruksi riwayat, TANPA mengubah berkas asli. Konteks user: database penjualan SID Retail Pro di PC toko (dan backup SQL-nya), database SQLite aplikasi kasir PilarBox (Go + SQLite), serta database browser (riwayat unduhan/login) saat menyelidiki insiden — misalnya membuktikan transaksi apa yang hilang/diubah, atau dari mana berkas berbahaya diunduh.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-sqlite-database-forensics`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF RS.AN-03, DE.AE-02, RS.MA-01; MITRE ATT&CK T1005 (data dari sistem lokal), T1074 (staging data), T1119 (pengumpulan otomatis), T1070 (penghapusan indikator), T1059 (interpreter perintah/skrip) — teknik-teknik itu konteks buktinya, bukan yang dilakukan pemeriksa.

## Aturan mengikat (gerbang forensik)

1. **Jangan pernah membuka berkas asli dengan alat tulis.** Selalu bekerja di atas SALINAN. Membuka SQLite asli dengan `sqlite3` biasa saja bisa memicu checkpoint WAL dan menimpa bukti.
2. Catat hash (SHA-256) berkas asli SEBELUM menyalin, dan hash salinan sesudahnya; keduanya harus sama. Catat sumber, waktu pengambilan (dengan zona waktu), dan siapa yang mengambil — rantai bukti sederhana satu halaman.
3. Buka salinan dengan mode baca-saja (`sqlite3 "file:salinan.db?mode=ro"` atau opsi immutable bila WAL tidak perlu dibaca) supaya alat tidak menulis apa pun.
4. Berkas pendamping adalah bukti tersendiri: salin juga `-wal` dan `-journal`/`-shm` apa adanya, jangan biarkan aplikasi pemilik database berjalan saat penyalinan (checkpoint akan mengubah isinya).
5. Semua pemulihan catatan terhapus bersifat indikatif: baris dari freelist/WAL bisa parsial atau tertimpa sebagian — laporkan sebagai "pulih sebagian/diduga", bukan fakta utuh, dan silangkan dengan sumber kedua (struk, backup, log) sebelum dipakai mengambil keputusan.

## Kapan dipakai

- Menyelidiki selisih data penjualan: transaksi/baris yang hilang, diubah, atau terhapus dari database SID/aplikasi kasir.
- Memulihkan riwayat dari database browser (urls, downloads) untuk menelusuri asal lampiran/berkas mencurigakan sesudah insiden phishing.
- Memeriksa database aplikasi (chat, kasir) dari salinan cadangan untuk kronologi kejadian.
- BUKAN untuk "memperbaiki" database produksi — pemulihan forensik menghasilkan laporan & berkas hasil pulih terpisah; database produksi dipulihkan dari backup, bukan dari hasil carving.

## Dasar struktur yang perlu dipahami

- Header 100 byte pertama: magic `SQLite format 3\0`, ukuran halaman (offset 16), jumlah halaman freelist (offset 36) — freelist > 0 = ada halaman berisi data terhapus yang mungkin bisa dipulihkan.
- Tipe halaman B-tree: interior tabel 0x05, leaf tabel 0x0D (isi catatan sebenarnya), interior indeks 0x02, leaf indeks 0x0A; halaman overflow untuk catatan besar.
- Tiga tempat sisa data terhapus bersembunyi:
  1. **Freelist** — halaman yang dibebaskan utuh saat catatan/tabel dihapus; isinya bertahan sampai dipakai ulang.
  2. **WAL** — frame transaksi yang belum ter-checkpoint; sering berisi versi baris SEBELUM diubah/dihapus, lengkap dengan riwayat perubahannya.
  3. **Ruang tak terpakai di dalam halaman aktif** — sisa sel terhapus di antara larik penunjuk sel dan area isi sel, plus freeblock di dalam halaman.

## Alur pemeriksaan

### Langkah 1 — Akuisisi aman
- Matikan aplikasi pemilik database. Salin berkas `.db` + `-wal` + `-journal` ke folder bukti bertanggal. Hitung & catat SHA-256 ketiganya. Set salinan hanya-baca bila sistem berkas mendukungnya.

### Langkah 2 — Pemeriksaan permukaan (salinan, baca-saja)
- Buka dengan DB Browser for SQLite atau `sqlite3` mode `ro`: daftar tabel, skema, jumlah baris aktif, `PRAGMA integrity_check` (di salinan) untuk kesehatan struktur.
- Catat anomali permukaan dulu sebelum menggali: celah nomor urut/faktur, stempel waktu di luar jam operasional, baris dengan nilai tak wajar. (Pola celah nomor faktur persis yang pernah ditemukan pada data SID toko.)

### Langkah 3 — Analisis WAL
- Bila `-wal` ada dan tidak kosong: inventarisasi frame-nya (header WAL 32 byte; tiap frame = header 24 byte + satu halaman data). Frame dengan nomor halaman sama yang berurutan = versi-versi berbeda dari halaman itu = riwayat perubahan baris di dalamnya.
- Cara praktis: salin pasangan db+wal ke berkas kerja kedua, buka agar checkpoint terjadi TERKENDALI di salinan itu, lalu bandingkan isi tabel sebelum vs sesudah untuk melihat baris yang tertimpa.

### Langkah 4 — Pemulihan freelist & ruang tak terpakai
- Baca header untuk jumlah halaman freelist; ikuti rantai trunk→leaf freelist dan ekstrak isi mentah halaman leaf ke berkas terpisah untuk ditelaah (string yang terbaca, fragmen baris).
- Periksa ruang tak terpakai pada halaman leaf tabel yang relevan dengan insiden (tabel transaksi, bukan semua tabel) — di sinilah sisa baris yang baru dihapus biasanya masih terbaca.
- Hasil pemulihan ditulis ke berkas LAPORAN/DB hasil pulih yang terpisah, tidak pernah ditimpa kembali ke salinan bukti.

### Langkah 5 — Dekode stempel waktu
Format waktu berbeda per sumber; jangan menebak — identifikasi dari skema & rentang nilainya:
- Unix epoch (detik/milidetik sejak 1970) — umum di aplikasi kasir & Android.
- Chrome/WebKit: mikrodetik sejak 1601-01-01 (kurangi 11.644.473.600 detik untuk ke Unix).
- Mozilla PRTime: mikrodetik sejak Unix epoch.
- Mac Absolute Time: detik sejak 2001-01-01.
Semua waktu bukti dicatat dalam UTC lalu dikonversi ke WIB saat pelaporan, dengan format asalnya disebutkan.

### Langkah 6 — Pelaporan
Laporan memuat: identitas berkas (nama, ukuran, hash), metode per bagian (aktif/WAL/freelist), tabel temuan (baris aktif vs pulih vs hanya-di-WAL), daftar baris pulih yang relevan dengan insiden, dan tingkat keyakinan per temuan. Contoh pola keluaran asal memisahkan persis seperti itu — pertahankan pemisahannya, jangan campur baris pulih ke hitungan baris aktif.

## Database yang sering relevan

| Sumber | Berkas | Tabel kunci |
|---|---|---|
| Chrome/Chromium | `History` | urls, visits, downloads |
| Firefox | `places.sqlite` | moz_places, moz_historyvisits |
| WhatsApp (Android) | `msgstore.db` | messages, chat_list |
| Aplikasi kasir PilarBox | db aplikasi (SQLite) | transaksi & item (sesuai skema app) |
| SID Retail Pro | backup/ekspor databasenya | faktur & item penjualan (sesuai skema SID) |

## Pemotongan dari versi asal

- Skrip Python pemarser halaman dari repo asal (`scripts/agent.py`, `scripts/process.py`) dan contoh skrip freelist/WAL di badan skill TIDAK dibawa — adaptasi ini metodologi + pemeriksaan dengan alat standar (sqlite3 mode ro, DB Browser); menulis pemarser sendiri hanya bila alat standar mentok, dan tetap di atas salinan.
- Alat komersial enterprise (Belkasoft, Axiom) dikeluarkan dari syarat; disebut hanya sebagai opsi bila kasusnya naik kelas.
- Contoh keluaran asal yang berisi unduhan perkakas penyerang (mimikatz dsb.) tidak dibawa; pola format laporannya saja yang dipertahankan.

## Batas

- Baca-saja & di atas salinan, selalu. Satu-satunya pengecualian checkpoint adalah pada salinan kerja kedua di Langkah 3, dan itu disengaja + dicatat.
- Temuan forensik database adalah bahan investigasi internal; bila akan dipakai untuk sengketa/pelaporan resmi, jaga rantai bukti (hash + catatan akuisisi) sejak langkah pertama — tanpa itu nilainya turun jadi sekadar dugaan.
- Jangan membuka database yang diduga berisi kredensial curian pihak ketiga; berhenti di metadata & struktur, dan eskalasikan lewat playbook respons insiden.
