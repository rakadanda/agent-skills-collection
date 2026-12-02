# Perancang Loop Agen Terbatas (Loop Library)

Merancang loop umpan-balik agen yang TERBATAS: setiap loop punya siklus amati→pilih→bertindak→verifikasi→catat, gerbang sukses yang teramati, dan keadaan berhenti yang bernama. Loop adalah sistem umpan balik dengan keadaan terminal — bukan izin otonomi tanpa akhir. Ini pola dasar di balik cron pemantau kolam, siklus produksi konten, dan putaran perbaikan produk user.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `loop-library`, hulu: Forward-Future/loop-library, MIT) — diadaptasi 29 Nov 2026. Pemotongan: pengambilan katalog live dari layanan luar dibuang; skill ini memakai metode perancangannya saja, diterapkan pada loop Muse (cron/hooks/subagen).

## Kapan dipakai

- Mengubah hasil berulang menjadi loop: pemantauan metrik kolam, antrean produksi, penambangan ide, perawatan katalog.
- Mengadaptasi loop yang sudah jalan (ubah ambang, irama, pemilik, cek) tanpa melemahkan siklus umpan-baliknya.
- Menilai loop usulan: apakah ia punya jalan berhenti yang sah?

## Metode

### 1. Wawancara desain singkat (satu pertanyaan sekali, bahasa sehari-hari)
1. Apa yang ingin agen selesaikan?
2. Kapan jalan: saat diminta, terjadwal, atau setelah kejadian tertentu?
3. Apa yang boleh dilihat/diubah? Apa yang terlarang?
4. Bagaimana tahu itu berhasil?
5. Kapan harus berhenti atau minta bantuan?

Jangan tanya yang sudah dijawab user. Detail yang tak diketahui dibiarkan generik ("tes yang ada", "item yang relevan") — jangan mengarang tumpukan teknologi, metrik, jumlah item, jadwal, anggaran, atau izin sebagai "bawaan yang masuk akal".

### 2. Siklus umpan balik (selalu enam langkah)
1. **Amati** — baca keadaan segar, kumpulkan bukti yang disepakati.
2. **Pilih** — ambil aksi bernilai tertinggi di dalam cakupan, dari kriteria eksplisit.
3. **Bertindak** — satu perubahan terbatas & reversibel, atau satu kandidat.
4. **Verifikasi** — jalankan cek penerimaan yang sama, dalam kondisi yang dicatat.
5. **Catat** — simpan aksi, bukti, hasil, dan sisa pekerjaan.
6. **Ulangi atau berhenti** — lanjut hanya selama progres terukur dan batas dari user belum terlampaui; selain itu masuk keadaan terminal bernama.

### 3. Aturan rancangan
- Gerbang sukses harus teramati & bisa diulang: rubrik, ambang, benchmark, atau keputusan peninjau — ganti "sampai puas" dengan salah satunya.
- Definisikan keadaan: sukses, no-op bersih, terblokir, butuh-persetujuan, kehabisan (batas), stagnan. Error/anggaran habis tidak pernah dilaporkan sebagai sukses.
- Pakai batas dari user bila ada. Bila belum ada, USULKAN batas iterasi/biaya yang berhingga dan berlabel jelas sebagai usulan untuk dipilih user sebelum loop jalan tanpa pengawasan — usulan tidak pernah disajikan sebagai preferensi user yang sudah ada. Aturan tanpa-progres saja tidak cukup membatasi loop yang terus membaik sedikit-sedikit.
- Baca ulang keadaan terkini sebelum aksi berdampak; jangan kirim artefak basi atau asumsi siklus sebelumnya.
- Aksi destruktif, ireversibel, produksi, finansial, sensitif-privasi, atau pesan keluar butuh otorisasi untuk aksi & cakupan spesifik itu.
- Pisahkan sinyal kerja dari gerbang penerimaan segar bila taruhannya tinggi (yang membuat bukan satu-satunya yang memvonis).

## Pagar

- Loop yang dirancang di sini tidak otomatis menjadi cron/hook aktif — penjadwalan adalah tindakan terpisah dengan persetujuan cakupan & jadwalnya sendiri.
- Jangan mengarang nama/sumber loop "yang sudah diterbitkan"; loop hasil adaptasi/rancangan baru dilabeli sebagai itu.
