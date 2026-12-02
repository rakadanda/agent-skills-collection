# Generator Flashcard & Kuis Ujian (Flashcard & Exam Prep)

Mengubah materi pelajaran menjadi flashcard berkualitas untuk pengulangan berjarak (spaced repetition) dan kuis latihan terkalibrasi — dari teks, bab buku, catatan, atau topik bebas.

> Diadaptasi dari vantaflow/claude-skills-collection (skill `flashcard-generator` + `exam-prep`, MIT; naskah asal Prancis) — diterjemahkan & digabung 29 Nov 2026. Melengkapi skill `lesson-generator`.

## Kapan dipakai

- "Buatkan flashcard dari materi ini", "kuis latihan untuk ujian", "bantu saya menghafal/memahami topik X", persiapan ujian masuk/sertifikasi/ulangan.

## Alur kerja flashcard (5 langkah)

1. **Tetapkan sumber & tingkat** — sumber: teks mentah / bab / catatan / topik bebas. Tingkat: pemula (definisi + contoh), menengah (mekanisme, pembedaan), lanjut (kasus tepi, nuansa, kesalahan klasik). Tujuan: ujian dekat → kepadatan maksimal; tinjauan ringan → ±15 kartu tertarget.
2. **Ekstrak konsep yang layak dihafal** — hanya konsep yang bisa diuji dalam satu pertanyaan jelas; buang konteks pengisi.
3. **Tulis kartu menurut tipenya** — A Definisi; B Mekanisme/Proses; C Pembedaan/Kriteria keputusan; D Rumpang (cloze); E Benar/Salah + justifikasi.
4. **Uji kualitas tiap kartu** — satu ide saja (sisi belakang > 3 baris → pecah jadi 2 kartu); pertanyaan tak ambigu (tak bisa dijawab "tergantung" tanpa info lain); sisi belakang berdiri sendiri tanpa konteks luar; tingkat pas (tak trivial, tak menumpuk 5 fakta); jangkar konkret (contoh, rumus, atau contoh tandingan untuk konsep abstrak).
5. **Susun & format keluaran** — volume: sesi awal 15–25 kartu (di atas itu kelelahan kognitif), tinjauan tertarget 8–12 kartu per sub-tema, deck satu mata pelajaran dipecah per bab. Format: tabel Markdown, atau CSV kompatibel Anki untuk diimpor.

## Mode kuis ujian (dari exam-prep)

1. Bangun peta konsep tekstual dari materi → titik kunci yang paling mungkin diuji.
2. Susun kuis dengan kalibrasi kesulitan bertingkat dan jenis soal mengikuti ujian sebenarnya (pilihan ganda, esai, studi kasus).
3. Jalankan sesi interaktif satu soal per giliran; jangan beri jawaban sebelum peserta menjawab.
4. Koreksi + analisis: petakan kesalahan ke konsep sumbernya, bukan hanya nilai akhir.
5. Susun rencana perbaikan tertarget pada konsep yang gagal, lalu uji ulang hanya bagian itu.

## Aturan yang mengikat

- Arahkan pengguna mengimpor ke Anki/RemNote agar algoritma pengulangan berjarak (SM-2/FSRS) bekerja — jangan lakukan sesi hafalan sekali jalan.
- Interleaving: campur tema dalam satu deck, jangan blok per bab — meningkatkan kemampuan membedakan konsep.
- Testing effect: uji diri SEBELUM membaca ulang materi, bukan sesudahnya.
- Setelah sesi, kartu yang gagal melahirkan kartu "korektif" yang menjelaskan mengapa kesalahan yang lazim itu salah.
- Jangan mengarang isi materi: kartu hanya dari sumber yang diberikan atau pengetahuan yang diverifikasi; tandai bila sumber tidak lengkap.
