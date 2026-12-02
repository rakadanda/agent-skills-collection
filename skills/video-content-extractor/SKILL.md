# Ekstraktor Isi Video via Frame & OCR (Video Content Extractor)

Mengubah video MP4 (rekaman layar, presentasi, tutorial) menjadi laporan Markdown yang bisa dicari: metadata + frame berkala + teks hasil OCR per cap waktu. Untuk "membaca" isi video yang tidak punya subtitle — mis. merekam ulang materi kompetitor, dokumentasi SID, atau rekaman tutorial untuk bank riset.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `video-content-extractor`, 274326424/video-content-extractor, komunitas, Risk safe di katalog) — diadaptasi 29 Nov 2026. POTONG: instruksi mengambil skrip eksternal dari repo asal dibuang — metode di sini memakai ffmpeg/ffprobe/Tesseract yang sudah tersedia di VM Muse, tanpa mengunduh/menjalankan kode pihak ketiga. Pemrosesan 100% lokal, tanpa jaringan (sesuai catatan keamanan versi asal).

## Kapan dipakai
- Mengekstrak teks yang tampil di video presentasi/kuliah/rekaman layar yang user miliki/hak aksesnya.
- Membuat transkrip visual kasar saat audio tidak tersedia/tidak jelas.

## Metode
1. **Metadata dulu (ffprobe):** durasi, resolusi, codec, ukuran — tentukan interval dari durasi & kecepatan perubahan visual.
2. **Pilih interval:** slide lambat 30–60 dtk; konten cepat berubah 10–15 dtk. Interval terlalu rapat = ratusan frame duplikat & OCR lambat; perkirakan jumlah frame SEBELUM jalan dan batasi.
3. **Ekstrak frame (ffmpeg)** sebagai JPEG bercap waktu ke folder keluaran khusus di workspace/tmp — video asal tidak diubah/dihapus.
4. **OCR per frame (Tesseract):** bahasa sesuai isi (ind/eng; paket bahasa harus terpasang — verifikasi `tesseract --list-langs`), mode segmentasi bawaan dulu, cadangan otomatis bila kosong. Hasil garbled → catat sebagai tak terbaca, jangan ditebak.
5. **Susun laporan:** metadata + daftar cap waktu → teks OCR (dedup baris yang sama antar-frame berurutan) + tautan frame-nya. Beri label jelas: ini OCR sampling, BUKAN transkrip lengkap — teks sesaat di antara interval bisa terlewat.

## Batas
- Hanya untuk video yang user berhak memprosesnya. Tidak mengekstrak audio/speech-to-text (itu jalur transcribe terpisah).
- Cek ruang disk sebelum interval rapat pada video panjang.
