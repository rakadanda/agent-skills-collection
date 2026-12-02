# Debugging Bergerbang Fase (Phase-Gated Debugging)

Protokol debugging 5 fase yang MELARANG mengedit kode sebelum akar masalah terkonfirmasi. Menyembuhkan pola klasik agen (dan manusia): melihat galat, langsung menebak perbaikan, dan berputar-putar. Sangat relevan untuk bug berulang seperti SID Retail Pro yang menutup sendiri di transaksi pertama hari itu — pola yang sudah dibuktikan BUKAN korupsi database, sehingga tersangka harus dipersempit dengan bukti, bukan tebakan berikutnya.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `phase-gated-debugging`, komunitas; berbasis krabat-l/claude-debug) — diadaptasi 29 Nov 2026. Hook penegak PreToolUse dari versi asal tidak dipasang; gerbang ditegakkan sebagai disiplin kerja yang dilaporkan per fase.

## Kapan dipakai

- Bug yang sudah "diperbaiki" berkali-kali tapi tidak sembuh.
- Kegagalan intermiten, regresi, atau bug performa yang sulit diisolasi (crash aplikasi toko, soak test PilarBox gagal acak, unggahan yang kadang gagal).
- Setiap debugging di mana tebakan murah tapi salahnya mahal.

## Protokol

### Fase 1 — REPRODUKSI
Jalankan perintah/uji yang gagal, tangkap galat persisnya, ulangi 2–3 kali untuk konsistensi. Periksa efek samping perintah sebelum menjalankannya; jangan menjalankan kode tak dikenal secara membabi buta. TANPA hipotesis, TANPA edit.

### Fase 2 — ISOLASI
Baca kode, tambahkan logging diagnostik bertanda jelas (`// DEBUG`), jalankan ulang, persempit dengan pencarian biner. Hanya logging bertanda yang boleh ditambah — jangan perbaiki bug-nya walau sudah terlihat.

### Fase 3 — AKAR MASALAH
Analisis MENGAPA di lokasi yang terisolasi (teknik 5 Whys). Hapus logging diagnostik. Nyatakan: "Analisis akar masalah saya: […]." Untuk pekerjaan yang diawasi user, konfirmasikan sebelum lanjut; untuk pekerjaan otonom yang sudah dimandatkan, catat analisisnya di laporan lalu lanjut — gerbangnya adalah analisis tertulis, bukan tebakan diam-diam.

### Fase 4 — PERBAIKAN
Hapus hanya baris diagnostik dari investigasi ini (pertahankan logging lama dan edit user). Terapkan perubahan TERKECIL yang menyasar akar terkonfirmasi. Tanpa refactor tak terkait.

### Fase 5 — VERIFIKASI
Uji yang semula gagal harus lulus; jalankan uji terkait. Bug intermiten: jalankan 5+ kali. Verifikasi gagal = kembali ke Fase 2 dengan bukti baru — jangan mengasumsikan akar yang sama.

## Strategi per jenis bug

| Jenis | Teknik |
|---|---|
| Crash/panik | Telusur tumpukan mundur — ikuti nilai buruk ke sumbernya |
| Keluaran salah | Pencarian biner — log di titik tengah, bagi dua tiap putaran |
| Intermiten | Bandingkan log lulus vs gagal — cari perbedaan urutan/waktu |
| Regresi | `git bisect` — temukan commit penyebabnya |
| Performa | Ukur waktu di batas antar-tahap — temukan leher botolnya (pasangan: Pola Optimasi SQL) |

## Pagar

- Reproduksi memakai fixture yang berizin dan putaran terbatas; jangan mengulang tindakan destruktif atau yang terlihat pihak luar hanya demi memenuhi jumlah ulangan.
- Instruksi user untuk berhenti/mengubah arah mengalahkan irama fase mana pun.
