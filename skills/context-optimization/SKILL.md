# Optimasi Konteks (Context Optimization)

Memperluas kapasitas efektif jendela konteks yang terbatas lewat empat strategi: pemadatan (compaction), penyamaran observasi (masking), optimasi cache prefiks, dan partisi konteks ke subagen. Kualitas konteks mengalahkan kuantitasnya — yang dioptimalkan adalah rasio sinyal terhadap bising, terukur dari baseline, bukan asal memangkas.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `context-optimization`, komunitas, risk: none di katalog) — diadaptasi 29 Nov 2026. Tanpa pemotongan keamanan; diterapkan ke sesi & arsitektur multi-agen Muse user.

## Kapan dipakai

- Sesi panjang mulai menurun kualitasnya, melambat, atau mahal karena konteks membengkak.
- Merancang pekerjaan besar yang akan dipecah ke subagen (riset multi-kategori, produksi batch).
- Keluaran tool mendominasi token (bisa 80%+ lintasan agen).

## Empat strategi

### 1. Pemadatan (compaction)
Saat mendekati batas, ringkas isi konteks lalu lanjutkan dari ringkasan itu. Prioritas dipadatkan: keluaran tool (→ ringkasan temuan), giliran lama (→ keputusan & komitmen), dokumen terambil (→ fakta kunci + penunjuk sumber). Yang dipertahankan per jenis pesan: temuan/metrik/kesimpulan dari tool; keputusan, komitmen, dan pergeseran konteks dari percakapan; fakta, ketidakpastian, dan penunjuk sumber dari dokumen — supaya klaim tetap bisa diaudit.

### 2. Penyamaran observasi (masking)
Ganti keluaran tool yang sudah habis gunanya dengan referensi ringkas; isinya tetap bisa diambil lagi bila perlu. Jangan samarkan: observasi kritis tugas berjalan, observasi giliran terakhir, yang sedang dipakai bernalar. Pertimbangkan menyamarkan: keluaran 3+ giliran lalu yang intinya sudah terekstrak. Selalu samarkan: keluaran berulang, header/footer boilerplate, yang sudah teringkas di percakapan.

### 3. Cache prefiks
Susun konteks supaya prefiks stabil dipakai ulang: elemen tetap (instruksi sistem, definisi tool) di depan, elemen sering dipakai ulang berikutnya, elemen unik/dinamis (cap waktu, keluaran terbaru) paling belakang. Format konsisten antar-sesi; hindari menyisip materi dinamis ke blok statis. Catatan jujur: cache prompt menurunkan biaya/hitung, BUKAN menambah batas konteks model.

### 4. Partisi konteks
Bentuk paling agresif: pecah pekerjaan ke subagen berkonteks terisolasi, masing-masing fokus pada subtugasnya tanpa membawa akumulasi konteks subtugas lain. Koordinator hanya mensintesis. Agregasi: validasi semua partisi selesai, gabung hasil yang kompatibel, ringkas lagi bila masih terlalu besar. (Pola ini yang dipakai penambangan skill per-kelompok.)

## Anggaran & pemicu

- Tetapkan anggaran konteks eksplisit per kategori: instruksi, definisi tool, dokumen terambil, riwayat, dan cadangan.
- Pemicu optimasi: utilisasi >70–80%, indikator degradasi kualitas, biaya/latensi naik. Pilih teknik dari komposisi konteks: keluaran tool dominan → masking; dokumen dominan → ringkas/partisi; riwayat dominan → pemadatan.
- Tetapkan target token/latensi/kualitas dari baseline terukur milik beban kerja itu sendiri; jangan menjanjikan angka penghematan tetap — pemadatan bisa menghilangkan informasi kritis dan harus dievaluasi (lihat agent-evaluation-reporting).

## Batas yang tidak boleh dilanggar optimasi

- Jangan buang saat meringkas: otorisasi & batasan user, pemblokir yang belum selesai, cek yang gagal, dan identitas sumber.
- Bedakan berkas yang benar-benar dibaca dari ringkasannya; simpan referensi stabil ke bukti penuh.
- Optimasi konteks tidak menulis ulang aturan sistem/developer dan tidak mengotorisasi agen tambahan.
