# Honeytoken & Canarytoken — Umpan Defensif untuk Deteksi Fidelitas Tinggi

Metodologi menanam artefak umpan (honeytoken/canarytoken) di aset sendiri: kredensial palsu, berkas umpan, URL web-bug, nama DNS unik, dan token infrastruktur yang tidak punya pemakaian sah apa pun — sehingga interaksi apa pun dengannya adalah sinyal intrusi yang hampir bebas positif palsu. Memakai proyek sumber terbuka Canarytokens dari Thinkst (layanan publik canarytokens.org atau instans self-hosted). Langsung berguna untuk aset user: token di repo kode, di berkas konfigurasi server toko, atau di dokumen yang bila dibuka orang asing langsung memberi tahu.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `deploying-honeytokens-and-canarytokens`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: MITRE D3FEND — Decoy File (D3-DF), Decoy User Credential (D3-DUC), dan teknik Honeytoken; NIST CSF DE.CM-01 (pemantauan berkelanjutan). Dari sisi ATT&CK, token yang terpicu umumnya membuktikan aktivitas akses/modifikasi material autentikasi lawan (mis. T1556) jauh sebelum gerakan lateral selesai.

## ⚠️ GERBANG OTORISASI

Aset deception adalah kontrol defensif yang dipasang di lingkungan SENDIRI. Menanam token, kredensial umpan, atau honeypot di infrastruktur yang tidak user miliki/administrasikan — atau untuk menjebak pihak ketiga — dapat melanggar hukum penyalahgunaan komputer dan privasi. Tanam hanya di aset milik sendiri atau yang secara eksplisit diizinkan untuk diinstrumentasi, dan arahkan semua data peringatan lewat kanal pemantauan yang disetujui. Jangan pernah menaruh artefak umpan di repo publik.

## Konsep inti

- Token tidak punya pemakaian sah: **peringatan itu sendiri adalah komprominya**. Berbeda dari deteksi tanda tangan/anomali, tidak ada "lalu lintas normal" yang perlu disaring.
- Setiap token terikat pada **memo** unik yang mencatat di mana ia ditanam — peringatan tanpa memo tidak bisa ditindaklanjuti.
- Kanal peringatan: email dan/atau webhook ke sistem pemantauan yang benar-benar dibaca orang/sistem.

## Kapan dipakai

- Deteksi fidelitas tinggi di segmen miskin telemetri: berbagi berkas, brankas kredensial, repo kode, akun cloud.
- Memvalidasi bahwa penyerang yang mencapai host/dokumen mahkota benar-benar terdeteksi, bukan hanya terhalang di perimeter.
- Menangkap pembuangan kredensial (credential dumping) dan persiapan pencurian data/ransomware.

## Metode

### Langkah 1 — Pilih permukaan & jenis token
Petakan dulu aset mahkota dan jalur yang akan dilewati penyerang, lalu pilih jenis token per permukaan:
- **Token HTTP/web-bug**: URL unik yang berbunyi saat dibuka — untuk wiki, halaman internal, dokumen daring.
- **Token DNS**: nama host unik yang berbunyi saat di-resolve — tripwire tingkat resolver, bekerja bahkan sebelum koneksi HTTP.
- **Kredensial cloud umpan**: kunci API palsu (mis. format AWS) yang berbunyi saat dipakai terhadap API penyedia — untuk ditanam di tempat pemburu kredensial akan melihat (berkas konfigurasi di host terpantau).
- **Dokumen umpan**: dokumen Word/PDF yang berbunyi saat dibuka — untuk deteksi pencurian data.
- **Token infrastruktur**: token API layanan (mis. Slack), kubeconfig umpan, sertifikat login cloud umpan.
- **Kredensial AD umpan** (bila ada direktori): akun decoy yang tidak pernah dipakai sah.

### Langkah 2 — Infrastruktur peringatan
Dua pilihan: (a) layanan publik Canarytokens — cepat, tetapi metadata token melewati pihak ketiga; (b) self-hosted (proyek canarytokens-docker dari Thinkst) — kendali penuh, butuh domain & server sendiri. Untuk aset serius, self-hosted adalah bawaan yang disarankan. Siapkan kanal peringatan (email/webhook) dan uji end-to-end sebelum menanam apa pun.

### Langkah 3 — Buat token dengan memo yang disiplin
Setiap pembuatan token mencatat: jenis, memo (lokasi tanam persis + tujuan), kanal peringatan, pemetaan D3FEND, tanggal tanam, dan penanggung jawab. Pembuatan lewat API frontend Canarytokens (layanan publik atau instans sendiri) menghasilkan token + kunci auth untuk melihat riwayat picuan.

### Langkah 4 — Tanam secara meyakinkan dan aman
- Tempatkan artefak di lokasi yang realistis bagi penyerang tetapi tidak terjangkau alur kerja sah (berkas umpan jangan sampai dibuka staf sendiri dalam pekerjaan normal — sepakati penanda internal agar tim tidak memicu peringatan sendiri).
- Kredensial umpan tidak boleh punya hak apa pun di sistem nyata; nilainya hanya sebagai tripwire.
- Jangan tanam di repo publik, cadangan yang tersebar tak terkendali, atau perangkat pribadi pihak lain.

### Langkah 5 — Inventarisasi & validasi
1. Simpan inventaris lokal semua token: id, memo, lokasi, jenis, pemetaan D3FEND, status.
2. Validasi tiap token dengan memicunya sendiri secara terkendali (buka URL, resolve DNS, pakai kunci umpan terhadap API penyedia dari jaringan uji) dan pastikan peringatan tiba di kanal yang benar dengan memo yang benar.
3. Token yang tidak berbunyi saat uji = belum terpasang; jangan dihitung sebagai cakupan.

### Langkah 6 — Operasional peringatan
- Setiap picuan diperlakukan sebagai insiden sampai terbukti pemicuan internal yang sah (uji validasi terjadwal, kesalahan staf yang terkonfirmasi).
- Tinjau inventaris berkala: token di aset yang sudah dipensiunkan dicabut; permukaan baru ditambah tokennya.
- Ukur cakupan deception per segmen (berapa permukaan mahkota yang punya tripwire), bukan jumlah token mentah.

## Kriteria validasi

- Setiap token teruji berbunyi dan peringatannya sampai dengan memo yang benar.
- Inventaris lengkap dan mutakhir; tidak ada token yatim tanpa pemilik.
- Kredensial umpan terverifikasi tidak memiliki hak nyata apa pun.

## Jebakan umum

- Menanam tanpa memo disiplin — peringatan datang, tidak ada yang tahu token itu di mana.
- Artefak umpan terlalu mudah terjangkau pekerjaan sah sehingga tim sendiri terus memicunya dan peringatan mulai diabaikan.
- Memakai layanan publik untuk token pada aset yang metadatanya sendiri sensitif.
- Menganggap token sebagai pengganti deteksi lain — honeytoken adalah tripwire pelengkap, bukan cakupan penuh.

## Batas

- Skill ini metodologi defensif saja; tidak ada skrip dari repo asal yang dibundel.
- Hanya untuk aset sendiri/diizinkan per gerbang di atas; tidak ada penggunaan untuk menjebak, melacak, atau memprofilkan pihak ketiga di luar insiden keamanan pada aset sendiri.

## Catatan penerapan untuk kolam user

- Titik mulai termurah: token dokumen dan token URL di tempat yang akan disentuh pencuri data lebih dulu (folder cadangan, dokumen "daftar harga/kredensial" umpan di server toko), plus token di repo kode untuk menangkap kebocoran repo.
- Cadangan basis data toko (backup SID) adalah aset mahkota: token umpan di sekitar lokasi cadangannya memberi peringatan dini sebelum pencurian sebenarnya terjadi.
- Peringatan canarytoken hanya berguna bila kanalnya benar-benar dipantau — arahkan webhook/email ke kanal yang user baca setiap hari, dan uji picu berkala (mis. bersamaan dengan uji pemulihan cadangan).
- Jangan mencampur token uji dan token produksi dalam satu inventaris tanpa penanda; picuan uji yang tidak ditandai mengikis kepercayaan pada peringatan asli.
- Untuk aset yang diakses banyak staf (PC toko bersama), sepakati penanda internal artefak umpan agar staf tidak sengaja memicunya, tanpa membuat umpannya terlihat oleh penyerang.
