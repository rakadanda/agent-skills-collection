# Purple Team Atomic Testing — Validasi Deteksi Terukur per Teknik ATT&CK

Metodologi latihan purple team berbasis Atomic Red Team: memilih uji atomik kecil yang terpetakan ke teknik MITRE ATT&CK, menjalankannya secara terkendali di lingkungan yang diizinkan, mengorelasikan hasilnya dengan telemetri tim biru (SIEM/EDR, aturan Sigma), dan mengubah selisihnya menjadi peta cakupan deteksi (ATT&CK Navigator) serta antrean perbaikan detection engineering. Tujuan akhirnya selalu pertahanan: mengukur apa yang terlihat dan apa yang lolos. Versi asal sangat operasional (perintah eksekusi atomik per teknik, termasuk bootstrap unduh-jalankan jarak jauh) — adaptasi ini mempertahankan metodologi validasinya saja dan **membuang seluruh perintah eksekusi serta muatan uji mentah**; eksekusi uji apa pun tunduk pada gerbang otorisasi di bawah dan dokumentasi resmi Atomic Red Team.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-purple-team-atomic-testing`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: MITRE ATT&CK (pemilihan teknik & Navigator), MITRE D3FEND (Executable Denylisting, Execution Isolation, File Metadata Consistency Validation, Content Format Conversion, File Content Analysis — sebagai kontrol pembanding), NIST CSF ID.RA-01, DE.AE-07, GV.OV-02.

## ⚠️ GERBANG OTORISASI (WAJIB — mengikuti bb-methodology, tidak bisa ditawar)

> **PENGGUNAAN SAH SAJA.** Uji atomik meniru perilaku penyerang. Jalankan hanya pada sistem milik sendiri atau dengan izin tertulis eksplisit pemilik sistem, idealnya di lab/host uji terisolasi dengan snapshot yang bisa dipulihkan.

Sebelum uji apa pun dijalankan:
1. User menyatakan host/lingkup uji persisnya.
2. User mengonfirmasi otorisasi tertulis dan jendela waktunya.
3. Uji persis yang akan dijalankan (teknik + nomor uji) ditunjukkan beserta efek dan langkah pembersihannya.
4. Konfirmasi eksplisit user dalam percakapan saat ini ditunggu.

Aturan keras: tidak ada bootstrap unduh-jalankan jarak jauh (pola unduh string lalu eksekusi dari internet DIBUANG dari versi asal); kerangka uji dipasang dari sumber resmi yang terverifikasi. Setiap uji wajib punya langkah cleanup yang diverifikasi selesai. Tim biru/pemilik sistem diberi tahu sesuai kesepakatan latihan (dekonfliksi), kecuali latihan memang dirancang buta atas persetujuan tertulis.

## Kapan dipakai

- Memvalidasi apakah EDR/SIEM benar-benar mendeteksi teknik yang diklaim tercakup.
- Membangun peta cakupan ATT&CK berbasis bukti (bukan klaim vendor) untuk laporan berkala.
- Memprioritaskan pekerjaan detection engineering: teknik berisiko tinggi yang belum terlihat lebih dulu.

## Metode

### Langkah 1 — Pilih teknik dari risiko, bukan dari katalog
1. Mulai dari profil ancaman & temuan asesmen yang relevan dengan lingkungan (teknik yang realistis untuk sektor dan permukaan user).
2. Untuk tiap teknik terpilih, catat kontrol D3FEND/deteksi yang DIHARAPKAN bekerja — hipotesis ini ditulis sebelum uji dijalankan.
3. Batasi satu sesi ke sejumlah kecil teknik terkait; cakupan dangkal di semua teknik tidak menghasilkan apa-apa.

### Langkah 2 — Siapkan lingkungan uji
Host uji terisolasi/snapshot, logging kerangka uji diaktifkan, dan jalur pengumpulan telemetri (SIEM/EDR) dipastikan merekam host itu. Verifikasi jam sistem sinkron antara host uji dan SIEM — korelasi tanpa jam yang selaras adalah tebakan.

### Langkah 3 — Jalankan uji atomik terpilih (di bawah gerbang)
Jalankan uji per teknik sesuai dokumentasi resmi Atomic Red Team pada host uji, satu per satu, dengan mencatat waktu mulai/selesai yang presisi untuk tiap uji. Hentikan sesi pada efek samping apa pun di luar host uji. Jalankan cleanup tiap uji dan verifikasi artefaknya hilang sebelum lanjut.

### Langkah 4 — Validasi deteksi di SIEM
Untuk setiap uji, periksa tiga lapis:
1. **Telemetri**: apakah peristiwa mentahnya terekam (proses, berkas, jaringan, autentikasi)?
2. **Deteksi**: apakah aturan (mis. Sigma) atau analitik vendor memicu peringatan?
3. **Respons**: apakah peringatan sampai ke antrean yang dipantau dengan konteks yang cukup untuk ditindaklanjuti?
Klasifikasikan hasil per uji: Terdeteksi penuh / Telemetri ada tanpa peringatan / Tidak terlihat sama sekali. Selisih antarlapis menentukan jenis perbaikan: instrumentasi, aturan deteksi, atau proses respons.

### Langkah 5 — Analisis kesenjangan cakupan
Susun hasil menjadi layer ATT&CK Navigator: teknik teruji berwarna menurut hasil Langkah 4. Teknik yang belum teruji ditandai sebagai "belum diketahui", BUKAN diasumsikan tercakup. Laporan kesenjangan mengurutkan perbaikan berdasarkan risiko teknik × ketiadaan visibilitas.

### Langkah 6 — Loop validasi deteksi
1. Tim biru memperbaiki instrumentasi/aturan untuk kesenjangan prioritas.
2. Uji yang sama dijalankan ulang (gerbang berlaku lagi) untuk membuktikan perbaikan bekerja — perbaikan tanpa uji ulang adalah klaim, bukan bukti.
3. Hasil uji ulang memperbarui layer Navigator; siklus ini dapat dijadwalkan berkala (bulanan per versi asal) sebagai pipeline validasi berkelanjutan pada host uji khusus.

## Format keluaran

Per sesi: daftar teknik + hipotesis kontrol, tabel hasil per uji (klasifikasi tiga lapis + bukti waktu/telemetri), layer Navigator, dan antrean perbaikan terurut risiko beserta status uji ulangnya.

## Kriteria validasi

- Setiap uji punya hipotesis tertulis sebelum dijalankan dan cleanup terverifikasi sesudahnya.
- Klasifikasi hasil didukung bukti telemetri bertanda waktu, bukan kesan operator.
- Teknik tak teruji dilaporkan sebagai belum diketahui.

## Jebakan umum

- Menjalankan uji di host produksi tanpa snapshot dan tanpa jendela persetujuan.
- Menghitung "peringatan muncul" sebagai sukses tanpa memeriksa apakah telemetri mentahnya lengkap untuk investigasi.
- Memakai hasil satu host uji sebagai klaim cakupan seluruh armada dengan konfigurasi berbeda.
- Melewatkan uji ulang setelah perbaikan deteksi.

## Batas

- Skill ini metodologi validasi saja: tidak ada perintah eksekusi atomik, muatan uji, atau skrip dari repo asal yang dibundel di sini.
- Eksekusi uji selalu lewat dokumentasi resmi Atomic Red Team di bawah gerbang otorisasi di atas; di luar gerbang, skill ini hanya dipakai untuk perencanaan & analisis hasil.

## Catatan penerapan untuk kolam user

- Skala realistis untuk kolam user adalah lab kecil: satu VM uji terisolasi yang mewakili konfigurasi mesin kerja/toko, bukan armada perusahaan.
- Pasangan alaminya adalah skill perencanaan engagement red team (Kelompok F juga): perencanaan menetapkan lingkup & ROE, skill ini menjalankan loop validasinya.
- Mulai dari sedikit teknik yang paling relevan dengan permukaan user (eksekusi skrip, persistensi sederhana, akses kredensial) dan buktikan telemetri antivirus/EDR bawaan benar-benar merekamnya — hasilnya sering mengejutkan dan langsung bisa ditindaklanjuti.
- Layer Navigator hasil sesi disimpan bertanggal; nilai utamanya adalah perbandingan antarwaktu (apakah cakupan membaik setelah perbaikan), bukan potret sekali jadi.
- Jangan menjalankan uji atomik di PC toko yang dipakai operasional — selalu di VM/host uji dengan snapshot.
