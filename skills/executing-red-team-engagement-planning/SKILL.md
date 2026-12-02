# Perencanaan Engagement Red Team — Lingkup, Rules of Engagement, dan Persetujuan

Kerangka perencanaan engagement red team yang defensif-berbingkai: mendefinisikan lingkup, Rules of Engagement (ROE), profil ancaman, jalur komunikasi, dan prosedur berhenti darurat SEBELUM pengujian ofensif apa pun dimulai, lalu menghasilkan brief engagement untuk persetujuan pemangku kepentingan. Untuk kolam user, skill ini adalah lapisan perencanaan & tata kelola di atas gerbang otorisasi bug bounty — bukan panduan eksekusi serangan. Semua muatan operasional serangan dari versi asal (katalog skenario serangan, daftar tool ofensif, metrik hasil panen kredensial) DIBUANG.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `executing-red-team-engagement-planning`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: MITRE ATT&CK (dipakai hanya untuk memilih profil ancaman yang akan divalidasi pertahanannya); NIST CSF ID.RA-01 (penilaian risiko), GV.OV-02 (pengawasan tata kelola), DE.AE-07 (analisis kejadian keamanan).

## ⚠️ GERBANG OTORISASI (WAJIB — mengikuti bb-methodology, tidak bisa ditawar)

> **PENGGUNAAN SAH SAJA.** Perencanaan ini hanya untuk penilaian keamanan yang sah dan berizin tertulis eksplisit dari pemilik sistem. Tanpa izin itu, dokumen ini berhenti sebagai templat kosong.

Sebelum aktivitas pengujian apa pun direncanakan menjadi tindakan:
1. User menyatakan target persisnya: sistem, rentang IP, akun, atau sumber daya.
2. User mengonfirmasi otorisasi tertulis dan lingkup yang diizinkan.
3. Perintah/tindakan persis yang akan dijalankan ditunjukkan dan efeknya dijelaskan.
4. Konfirmasi eksplisit user dalam percakapan saat ini ditunggu.

Aturan kolam user: pembuktian lokal/terkendali sebisa mungkin; submit laporan selalu oleh user sendiri; tidak ada janji hasil.

## Kapan dipakai

- Sebelum engagement red team / purple team / assumed-breach apa pun dimulai.
- Saat mengubah permintaan "uji keamanan" yang samar menjadi lingkup tertulis yang bisa disetujui dan diaudit.
- Saat menyusun brief untuk pemilik aset (mis. aset sendiri user: server toko, aplikasi kasir) agar pengujian pihak ketiga tidak keluar jalur.

## Metode

### Fase 1 — Pra-engagement (definisi & persetujuan)
1. **Jenis engagement**: full-scope, assumed-breach, objective-based, atau purple team — tulis eksplisit; jenis menentukan apa yang dihitung sebagai temuan (lihat tabel mode di bb-methodology).
2. **Objektif bisnis**: rumuskan sebagai hasil yang bisa dicapai penyerang ("membuktikan jalur dari titik masuk X ke data Y"), bukan daftar tool.
3. **Lingkup**: aset di dalam lingkup, aset yang secara eksplisit DI LUAR lingkup (pihak ketiga, IP origin, sistem produksi kritis), jendela waktu, dan batas laju.
4. **Otorisasi tertulis**: penandatangan, tanggal, dan mekanisme perpanjangan/pencabutan izin.

### Fase 2 — Pemodelan ancaman (defensif-berbingkai)
1. Pilih profil ancaman dari MITRE ATT&CK berdasarkan aktor yang relevan dengan sektor target (bukan berdasarkan teknik yang "menarik").
2. Petakan profil itu ke pertanyaan validasi pertahanan: "kontrol apa yang seharusnya menghentikan/mendeteksi langkah ini?" — setiap teknik terpilih wajib punya kontrol pembanding.
3. Teknik yang tidak punya pemilik kontrol di sisi biru tidak masuk rencana; engagement ini mengukur pertahanan, bukan memamerkan serangan.

### Fase 3 — Rules of Engagement (ROE)
Dokumen ROE wajib memuat:
- **Larangan keras**: tindakan yang tidak boleh dilakukan dalam kondisi apa pun (mengganggu layanan, menyentuh data pengguna nyata, persistensi di luar jendela uji, eksfiltrasi data asli — bukti cukup dengan data kanari/sintetis).
- **Prosedur berhenti darurat (emergency stop)**: kata/kode berhenti, siapa yang berwenang menghentikan, dan langkah pemulihan.
- **Rencana komunikasi**: kontak utama kedua pihak, kanal eskalasi insiden, jadwal check-in, dan prosedur dekonfliksi (agar aktivitas uji tidak disalahartikan sebagai serangan nyata oleh tim biru/SOC — dan sebaliknya, serangan nyata tidak dianggap aktivitas uji).
- **Penanganan temuan kritis**: jalur pelaporan segera bila ditemukan kerentanan berdampak tinggi atau bukti kompromi yang sudah ada sebelumnya.
- **Kredensial & akses uji**: akun uji khusus per engagement, dicabut saat engagement selesai.

### Fase 4 — Dokumentasi dan persetujuan
1. Susun brief engagement: lingkup, objektif, profil ancaman + kontrol pembanding, ROE lengkap, linimasa, dan kriteria keberhasilan (termasuk kriteria "pertahanan terbukti bekerja").
2. Brief ditandatangani pemilik aset sebelum fase eksekusi apa pun dijadwalkan.
3. Selama engagement: log keputusan harian (apa yang diuji, hasil observasi defensif, penyimpangan dari rencana).
4. Penutup: laporan memetakan setiap aktivitas ke (a) teknik ATT&CK, (b) kontrol yang diharapkan bekerja, (c) hasil: terdeteksi / terhenti / lolos — plus rekomendasi perbaikan kontrol. Uji negatif dilaporkan sebagai observasi berkondisi, bukan sertifikasi aman.

## Kriteria validasi rencana

- Lingkup dan daftar luar-lingkup tertulis dan disetujui.
- Setiap teknik terpilih punya kontrol pembanding dan pemilik kontrol.
- ROE memuat larangan keras, prosedur berhenti darurat, dan jalur dekonfliksi.
- Tidak ada satu pun langkah eksekusi serangan di dalam dokumen rencana — eksekusi diatur dokumen terpisah di bawah gerbang otorisasi bb-methodology.

## Jebakan umum

- Merencanakan dari katalog tool, bukan dari objektif dan kontrol.
- ROE lisan — yang tidak tertulis tidak berlaku saat insiden.
- Lupa dekonfliksi: tim biru membuang waktu mengejar "serangan" yang ternyata uji resmi.
- Memasukkan metrik ofensif (jumlah kredensial terpanen dsb.) sebagai ukuran sukses — ukuran sukses engagement ini adalah cakupan validasi kontrol.

## Batas

- Skill ini dokumen perencanaan saja: tidak ada skrip, katalog skenario serangan, atau daftar tool ofensif dari repo asal yang dibawa.
- Domain red-teaming lain di repo asal (C2, relay, eksploitasi AD, evasi) TIDAK diadaptasi — ditolak sebagai tradecraft ofensif murni.

## Catatan penerapan untuk kolam user

- Pasangan wajibnya adalah bb-methodology: skill ini merencanakan, bb-methodology mengatur disiplin eksekusi dan gerbangnya.
- Untuk aset sendiri user (server toko, aplikasi kasir, akun-akun konten), engagement yang realistis adalah purple-team skala kecil: lingkup sempit, ROE tertulis, dan fokus validasi deteksi — bukan simulasi aktor negara.
- Brief engagement yang sudah disetujui disimpan bersama catatan asetnya agar engagement berikutnya mulai dari baseline, bukan dari nol.
- Bila pemilik aset dan penguji adalah orang yang sama (aset sendiri), ROE tetap ditulis: fungsinya berubah menjadi daftar periksa keselamatan dan batas berhenti, bukan formalitas.
- Hasil perencanaan yang baik bisa dibaca orang non-teknis pemilik bisnis: bila brief tidak bisa dijelaskan dalam bahasa sederhana, lingkupnya belum matang.

## Daftar periksa cepat

- [ ] Jenis engagement tertulis dan menentukan apa yang dihitung temuan
- [ ] Objektif dirumuskan sebagai hasil bisnis, bukan daftar tool
- [ ] Daftar di-dalam-lingkup dan di-luar-lingkup eksplisit dan disetujui tertulis
- [ ] Setiap teknik terpilih punya kontrol pembanding + pemilik kontrol
- [ ] ROE memuat larangan keras, prosedur berhenti darurat, dan kontak eskalasi
- [ ] Prosedur dekonfliksi dengan tim biru/SOC disepakati
- [ ] Jalur pelaporan temuan kritis & bukti kompromi yang sudah ada disiapkan
- [ ] Akun uji khusus dibuat dan jadwal pencabutannya ditetapkan
- [ ] Brief ditandatangani sebelum eksekusi apa pun dijadwalkan
