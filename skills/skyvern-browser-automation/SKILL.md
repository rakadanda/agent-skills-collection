# Otomasi Browser Terkontrol (Skyvern Browser Automation)

Metodologi menjalankan otomasi browser secara aman dan terverifikasi: rencanakan langkah, jalankan pada sesi yang sudah login, verifikasi hasil dari bukti halaman, dan berhenti saat keadaan tidak pasti. Di lingkungan Muse, pekerjaan browser hidup dijalankan lewat browser Muse (cloud/PC sesuai aturan user), bukan CLI pihak ketiga.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `skyvern-browser-automation`, hulu Skyvern-AI/skyvern) — diadaptasi 29 Nov 2026. **POTONGAN:** seluruh bagian kredensial versi asal dibuang — perintah menyimpan kata sandi/kartu ke vault Skyvern, `browser login --credential-id`, dan pengiriman tangkapan layar + data halaman + kredensial ke penyedia cloud Skyvern. Yang dipertahankan hanya disiplin alur & verifikasinya.

## Kapan dipakai

- Tugas browser berulang yang langkahnya jelas: memeriksa daftar konten Studio, menjadwalkan, membaca status, mengisi formulir non-kredensial.
- Merancang alur otomasi sebelum dijalankan manual, agar langkah dan titik verifikasinya eksplisit.

## Metode

1. **Tulis alur dulu:** tujuan, halaman awal, langkah bernomor, dan kondisi berhenti. Satu alur = satu tujuan.
2. **Sesi yang sudah login saja.** Otomasi hanya bekerja di sesi yang sudah masuk (mis. sesi Google cloud browser yang sudah terautentikasi). Bila sesi tidak login: berhenti, catat pemblokir sesi, laporkan — jangan pernah mencoba login, memasukkan kata sandi, kode OTP, atau alur pemulihan.
3. **Langkah kecil + verifikasi per langkah:** setelah tiap aksi, baca keadaan halaman (judul, elemen kunci, pesan sukses) sebelum lanjut. Tangkapan layar/boolean model adalah bukti pendukung, bukan bukti transaksi diterima — cari konfirmasi eksplisit dari situsnya.
4. **Anti-duplikat:** sebelum membuat/mengunggah/mengirim sesuatu, periksa daftar yang ada (pola duplicate-check Studio). Pengiriman yang hasilnya tidak pasti direkonsiliasi dulu, bukan diulang buta.
5. **Catat hasil** per langkah agar alur bisa diulang dan diaudit.

## Pagar keras

- Tidak menyimpan, mengetik, atau meminta kata sandi, OTP, kartu, atau kredensial apa pun di dalam otomasi.
- Tidak melewati CAPTCHA/login wall dengan kredensial curian atau layanan pihak ketiga; CAPTCHA yang muncul dalam tugas yang sah diselesaikan lewat jalur browser yang tersedia atau diserahkan ke user.
- Tidak mengirim data halaman/tangkapan layar user ke layanan AI pihak ketiga di luar yang sudah dipakai Muse.
- Tindakan yang mengubah keadaan di luar (kirim, beli, terbit) mengikuti mandat & persetujuan yang berlaku untuk tugas itu — otomasi tidak memperluas izin.
