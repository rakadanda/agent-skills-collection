# Analisis Statis Aplikasi Android dengan MobSF — Asesmen APK Tanpa Eksekusi

Metodologi asesmen keamanan aplikasi Android secara statis memakai Mobile Security Framework (MobSF): APK/AAB diperiksa tanpa dijalankan untuk menemukan rahasia tertanam keras (hardcoded secrets), izin berlebihan, komponen terekspos, kriptografi lemah, dan cacat level kode. Langsung relevan untuk bekal programmer user — sebagai gerbang keamanan sebelum rilis aplikasi sendiri (mis. aplikasi toko/kasir Android) dan sebagai keterampilan audit aplikasi pihak ketiga yang akan dipasang di perangkat kerja.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-android-app-static-analysis-with-mobsf`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.PS-01 (keamanan platform/perangkat lunak), PR.AA-05 (akses & autentikasi), ID.RA-01 (penilaian risiko), DE.CM-09 (pemantauan komputasi); rujukan temuan OWASP MASVS/MSTG dan CWE (mis. CWE-312 penyimpanan teks terang, CWE-798 kredensial tertanam).

## ⚠️ GERBANG OTORISASI

Analisis hanya untuk aplikasi yang user bangun sendiri, miliki, atau diberi izin tertulis untuk mengaudit. Menganalisis APK pihak ketiga untuk mengekstrak kredensial/token aktif di dalamnya di luar izin adalah penyalahgunaan — temuan semacam itu pada aplikasi asing dilaporkan sebagai kerentanan lewat jalur yang sah, bukan dipakai.

## Kapan dipakai

- Gerbang pra-rilis: sebelum APK aplikasi sendiri diterbitkan atau diserahkan ke klien.
- Audit berkala aplikasi internal (inventaris izin, SDK pihak ketiga, rahasia bocor di repo).
- Sebagai langkah pertama asesmen aplikasi seluler — statis dulu; analisis dinamis (runtime) adalah skill dan gerbang terpisah.

## Metode

### Langkah 1 — Siapkan MobSF lokal
1. Jalankan MobSF sebagai layanan lokal/terisolasi (bawaan: `http://localhost:8000`); jangan unggah APK sensitif ke instans publik pihak ketiga.
2. Ambil API key dari instans sendiri dan simpan sebagai variabel lingkungan (`MOBSF_API_KEY`), jangan tertanam di skrip atau repo.
3. Catat hash (SHA-256) APK yang dianalisis agar laporan terikat ke artefak persis itu.

### Langkah 2 — Unggah dan pindai
Alur API MobSF (ke instans sendiri): unggah berkas (`/api/v1/upload`) → picu pemindaian (`/api/v1/scan`) → ambil laporan JSON (`/api/v1/report_json`) dan PDF (`/api/v1/download_pdf`) untuk arsip. Pemindaian bersifat statis: dekompilasi manifest & kode, analisis sertifikat penandatanganan, dan pencocokan pola kerentanan — aplikasi tidak dieksekusi.

### Langkah 3 — Triase temuan (urutan periksa manual)
MobSF menghasilkan banyak temuan; yang wajib ditriase manusia lebih dulu:
1. **Rahasia tertanam**: kunci API, token, kata sandi, URL basis data di kode/string — verifikasi apakah kunci itu hidup dan punya hak apa; kunci hidup = rotasi segera, bukan sekadar dihapus dari kode.
2. **Penyimpanan tidak aman**: data sensitif di SharedPreferences teks terang, SQLite tanpa enkripsi, atau penyimpanan eksternal.
3. **Komponen terekspos**: activity/service/receiver/provider yang `exported` tanpa perlindungan izin — permukaan serangan IPC.
4. **Jaringan**: lalu lintas teks terang diizinkan, validasi sertifikat dinonaktifkan, pinning tidak ada pada aplikasi yang memproses data sensitif.
5. **Kriptografi lemah**: mode ECB, MD5/SHA-1 untuk keamanan, kunci/IV tertanam.
6. **Izin**: izin yang diminta vs. yang benar-benar dipakai — selisihnya adalah risiko privasi dan penolakan toko aplikasi.
7. **Skor MobSF** dipakai sebagai ringkasan, bukan vonis: skor bagus tidak meniadakan satu temuan kritis yang terverifikasi.

### Langkah 4 — Pisahkan positif palsu
MobSF menandai pola (mis. kata `password` sebagai nama variabel) yang bukan kerentanan. Setiap temuan HIGH/CRITICAL wajib diverifikasi dengan membaca kode konteksnya sebelum masuk laporan; tandai yang gugur sebagai positif palsu beserta alasannya.

### Langkah 5 — Integrasi CI/CD (untuk aplikasi sendiri)
1. Jadikan pemindaian langkah pipeline pada setiap build rilis.
2. Tetapkan ambang: build gagal bila ada temuan kritis terverifikasi atau skor di bawah ambang yang disepakati tim (versi asal memakai scorecard API untuk ini).
3. Simpan laporan JSON per rilis agar regresi keamanan antarversi terlihat.

## Format keluaran

Laporan per APK: identitas artefak (nama paket, versi, hash), ringkasan skor, tabel temuan terverifikasi (kelas CWE/MASVS, lokasi, dampak, perbaikan), daftar positif palsu yang digugurkan, dan status gerbang (lolos / lolos bersyarat / gagal).

## Jebakan umum

- Melaporkan keluaran MobSF mentah tanpa triase — merusak kredibilitas laporan.
- Mengunggah APK berisi rahasia produksi ke layanan pemindai daring pihak ketiga.
- Menganggap analisis statis cukup: statis tidak melihat perilaku runtime (kebocoran saat berjalan, pinning yang benar-benar ditegakkan) — nyatakan batas ini di laporan.
- Memindai APK hasil unduhan acak lalu memakai kredensial yang ditemukan "untuk membuktikan" — di luar gerbang.

## Batas

- Skill ini metodologi saja; skrip otomasi API dari repo asal tidak dibundel — panggil API MobSF instans sendiri sesuai dokumentasi resminya.
- Tidak mencakup bypass pinning, instrumentasi runtime, atau eksploitasi komponen — itu wilayah pengujian dinamis berizin terpisah, bukan gerbang pra-rilis ini.

## Catatan penerapan untuk kolam user

- Terapkan sebagai gerbang sebelum setiap rilis aplikasi Android user (termasuk jalur Add to Home Screen / pembungkus aplikasi toko bila suatu saat dibungkus menjadi APK).
- Untuk aplikasi kasir yang menangani data pelanggan dan harga asli toko, temuan penyimpanan teks terang dan komponen terekspos diperlakukan sebagai pemblokir rilis, bukan catatan.
- Simpan laporan JSON per versi di repo proyek (di luar berkas APK-nya) agar pertanyaan "kapan celah ini masuk?" bisa dijawab dari riwayat.
- Bila suatu saat menerima APK dari pihak ketiga untuk dipasang di perangkat toko, pemindaian statis adalah langkah minimum sebelum pemasangan — terutama memeriksa izin dan endpoint jaringan yang dihubungi.
- Kunci API yang ditemukan tertanam di aplikasi sendiri hampir selalu berarti kunci itu harus dirotasi dan dipindah ke sisi server, bukan sekadar disembunyikan lebih baik.

## Daftar periksa cepat

- [ ] APK berasal dari sumber yang diizinkan untuk diaudit; hash SHA-256 tercatat
- [ ] MobSF berjalan di instans sendiri (lokal/terisolasi), bukan layanan publik
- [ ] API key MobSF dari variabel lingkungan, tidak tertanam di berkas apa pun
- [ ] Laporan JSON + PDF diarsipkan dan terikat ke hash artefak
- [ ] Semua temuan HIGH/CRITICAL ditriase manual (terverifikasi / positif palsu + alasan)
- [ ] Rahasia tertanam yang hidup sudah dirotasi, bukan hanya dihapus dari kode
- [ ] Status gerbang dinyatakan: lolos / lolos bersyarat / gagal
- [ ] Batas analisis statis (tanpa runtime) tertulis di laporan
