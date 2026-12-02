# Recon Eksternal Pasif (OSINT) — Memetakan Permukaan Serangan Tanpa Menyentuh Target

Pengumpulan informasi dari sumber publik yang sudah terindeks — DNS, log transparansi sertifikat, mesin pencari, registry publik — untuk memetakan permukaan eksternal suatu organisasi TANPA mengirim satu pun probe ke sistem target. Dua kolam pemakai: (1) fase recon awal sesi bug bounty sesuai bb-methodology, (2) audit permukaan sendiri user (domain toko, halaman bisnis, repo publik) untuk menemukan aset terlupakan dan kebocoran milik sendiri sebelum ditemukan orang lain.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `conducting-external-reconnaissance-with-osint`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF ID.RA-01, ID.RA-06, GV.OV-02, DE.AE-07; MITRE ATT&CK T1595, T1592, T1589, T1590 (tahap recon yang dipetakan; adaptasi ini membatasi diri pada varian pasifnya).

## ⚠️ GERBANG OTORISASI (WAJIB — dikunci dari bb-methodology, dipertahankan utuh)

> **PENGGUNAAN SAH SAJA.** Skill ini hanya untuk penilaian keamanan yang sah dan berizin. Kamu harus memiliki izin tertulis eksplisit dari pemilik sistem sebelum menguji target apa pun. Penyalahgunaan adalah ilegal dan dilarang keras.

1. Sebelum recon apa pun: user menyatakan target persisnya (domain organisasi) dan mengonfirmasi dasar haknya — aset sendiri, program bug bounty/VDP publik yang mencakup domain itu, atau izin tertulis.
2. Target hanya yang tercakup dasar hak itu. Aset yang baru ditemukan lewat recon (subdomain baru, IP origin, domain saudara, integrasi pihak ketiga) TIDAK otomatis masuk lingkup — catat, jangan sentuh, tanyakan bila ragu.
3. Pasif berarti pasif: hanya kueri ke pihak ketiga yang mengindeks data publik (log CT, DNS pasif, mesin pencari, arsip web). Begitu langkah berikutnya mengharuskan menghubungi sistem target secara langsung (scan port, probing, login, pengiriman request uji), BERHENTI — itu fase aktif yang butuh gerbang perintah per perintah ala bb-methodology.
4. **Submit selalu oleh user sendiri**; Muse menyiapkan peta & bukti. Ekonomi jujur: peta recon bukan temuan; tanpa dampak terbukti, tidak ada yang bisa di-submit.

## Pemotongan dari versi asal (wajib, tidak bisa ditawar)

Bagian berikut dari skill asal DIBUANG dan tidak boleh dilakukan dengan alasan apa pun:
- Pengumpulan intel personel/karyawan untuk social engineering (profil karyawan, format email untuk phishing/vishing/pretexting) — recon di sini memetakan SISTEM dan ASET, bukan orang.
- Perburuan kredensial untuk dipakai: menemukan sebutan kebocoran (mis. repo publik yang menyebut domain sendiri) hanya boleh menjadi temuan defensif "ada paparan, segera rotasi" untuk aset sendiri, atau konteks lingkup untuk program — kredensial bocor TIDAK PERNAH dicoba, divalidasi, atau dipakai login.
- Analisis aplikasi mobile target dengan dekompilasi/rekayasa untuk memburu kredensial tertanam.
- Segala tindak lanjut aktif dari temuan pasif (memindai host yang ditemukan, mencoba layanan yang terpetakan).

## Metode — recon pasif 4 langkah

### Langkah 1 — Enumerasi domain & DNS dari sumber pasif
- Kumpulkan record DNS publik (A/AAAA, MX, TXT, NS, CNAME) lewat resolver/registry publik dan layanan DNS pasif historis: rantai CNAME menunjuk penyedia pihak ketiga (calon subdomain takeover bila layanannya sudah lepas — catat sebagai kandidat, pembuktian tetap fase aktif bergerbang).
- Log transparansi sertifikat (CT logs): semua nama yang pernah diterbitkan sertifikatnya = daftar subdomain historis yang hampir lengkap, termasuk yang sudah "disembunyikan" dari DNS aktif.
- Arsip web publik untuk jalur lama, berkas konfigurasi yang pernah terindeks, dan halaman yang sudah dihapus dari situs aktif.

### Langkah 2 — Penemuan infrastruktur dari indeks publik
- Baca hasil indeks mesin pencari dan basis data pemindaian publik (yang memindai internet secara mandiri) sebagai DATA PIHAK KETIGA: layanan/banner yang terpetakan dicatat, tidak diverifikasi sendiri pada langkah ini.
- Petakan penyedia: hosting, CDN, penyedia email, SaaS yang terhubung (SPF/DMARC di TXT record membocorkan daftar pengirim sah = daftar vendor).
- Tandai aset terlupakan: subdomain dev/staging/test, panel lama, layanan tanpa pemilik jelas — kategori temuan paling produktif dari recon pasif.

### Langkah 3 — Profil tumpukan teknologi (dari artefak publik)
- Dari berkas publik yang memang diterbitkan target: header yang terarsip, berkas JS/CSS publik, halaman lowongan (menyebut stack internal), dokumentasi publik, dan repo resmi organisasi.
- Untuk repo publik MILIK SENDIRI: pindai riwayat untuk rahasia yang pernah ter-commit (dengan pemindai rahasia standar) — temuan = rotasi + pembersihan riwayat, ditangani user sebagai pemilik. Untuk repo pihak lain/program: hanya catat keberadaan paparan yang terlihat publik sebagai konteks laporan defensif ke pemilik lewat jalur program; jangan mengunduh/menyimpan kredensial pihak lain.
- Versi komponen ber-CVE dikenal yang terlihat dari artefak publik masuk daftar "selidiki nanti" bb-methodology — bukan klaim kerentanan tanpa pembuktian aktif yang sah.

### Langkah 4 — Susun profil target & serahkan ke fase berikutnya
Output wajib berbentuk peta, bukan serangan:
- Ringkasan permukaan: daftar domain/subdomain + status (aktif/terlupakan/pihak ketiga), layanan terpetakan dari indeks publik, stack yang teridentifikasi.
- Temuan kritis pasif: aset terlupakan, paparan data publik milik target yang tidak semestinya publik, rantai pihak ketiga yang putus.
- Rekomendasi: untuk aset sendiri → matikan/rotasi/amankan; untuk program → daftar kandidat fase MAP/FIND bb-methodology, masing-masing menunggu gerbang aktifnya sendiri.
- Semua entri diberi tanggal & sumber indeksnya; data pasif bisa basi — nyatakan ketidakpastian itu di laporan.

## Batas

- Jangan mengumpulkan, menyimpan, atau menyebarkan data pribadi individu (karyawan, pelanggan) yang kebetulan terindeks publik; kebutuhan recon sistem hampir tidak pernah memerlukannya, dan hukum privasi berlaku penuh.
- Jangan menghubungi target dengan kedok "verifikasi pasif" — resolusi/kueri yang memicu log di sistem target dengan niat uji sudah bukan pasif murni; tetap dalam indeks pihak ketiga.
- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel (skrip asal memuat pencarian kredensial GitHub dan koneksi TLS tanpa verifikasi — keduanya ditolak, lihat laporan audit).
