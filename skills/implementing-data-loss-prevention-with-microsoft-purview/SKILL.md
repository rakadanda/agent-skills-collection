# Proteksi Data & Pencegahan Kebocoran (DLP) Skala UMKM — Klasifikasi, Aturan, Simulasi Dulu

Metode melindungi data usaha dari keluar ke pihak yang salah: data penjualan & piutang TB Pilar Utama, data pelanggan superapp billing (termasuk data milik tenant), daftar harga & data supplier, dan kredensial akun. Skill asal memakai Microsoft Purview enterprise (lisensi M365 E5, PowerShell, endpoint DLP) — di sini kerangka berpikirnya yang dipertahankan (taksonomi label, tipe info sensitif, kebijakan bertahap simulasi→penegakan, peninjauan insiden) dan diterapkan dengan alat yang benar-benar tersedia di skala user: izin akses aplikasi, aturan berbagi, dan kebiasaan kerja yang bisa diaudit.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `implementing-data-loss-prevention-with-microsoft-purview`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026. Pemetaan framework asal: NIST CSF PR.DS-01, PR.DS-02, PR.DS-10, GV.PO-01; MITRE ATT&CK T1486, T1530, T1537, T1048, T1573 (jalur eksfiltrasi & penyalahgunaan data yang dicegah metode ini). PEMOTONGAN dari asal: seluruh cmdlet PowerShell Purview, skrip Graph API, dan ketergantungan lisensi E5/Intune dibuang — diganti penerapan setara skala UMKM di Bagian 3.

## Kapan dipakai

- Memetakan data usaha apa yang tidak boleh keluar, ke mana ia boleh mengalir, dan siapa yang boleh menyentuhnya.
- Sebelum memberi akses aplikasi/file ke kasir baru, staf, vendor, atau tenant; dan saat staf keluar.
- Setelah kejadian data terkirim ke alamat/pihak yang salah, atau ditemukan salinan data usaha di tempat pribadi (HP pribadi, email pribadi, flashdisk tak tercatat).
- Menyiapkan jawaban nyata atas kewajiban keamanan UU PDP untuk data pribadi pelanggan (bersanding dengan skill `performing-privacy-impact-assessment`).

## Bagian 1 — Taksonomi klasifikasi (tulang punggung semua aturan)

Tanpa label, tidak ada aturan yang bisa ditegakkan. Empat tingkat cukup untuk skala user:

| Label | Contoh isi | Aturan bawaan |
|---|---|---|
| **Publik** | Katalog, harga ecer yang memang dipasarkan, konten promosi | Boleh dibagikan ke siapa pun |
| **Internal** | Prosedur toko, jadwal, daftar harga partai untuk mitra terverifikasi | Hanya orang dalam & mitra bernama; tidak diposting publik |
| **Rahasia** | Data penjualan harian, piutang & identitas pelanggan, data supplier & harga beli, laporan keuangan | Akses per peran; tidak ke email/penyimpanan pribadi; ekspor tercatat |
| **Sangat Rahasia** | Kredensial & kunci API, kata sandi vault, kunci penandatanganan, data pribadi spesifik (UU PDP), cadangan database mentah | Akses pemilik + nama-nama yang ditulis eksplisit; tidak keluar perangkat yang ditunjuk; setiap akses tercatat |

Setiap berkas/dataset penting diberi label secara eksplisit (nama berkas/folder, header dokumen, atau catatan di inventaris data) — label yang hanya "di kepala pemilik" tidak dihitung.

## Bagian 2 — Tipe info sensitif versi konteks user

Aturan deteksi (manual maupun pola regex sederhana di alat yang mendukung) disetel ke format Indonesia & usaha ini:

- NIK (16 digit), NPWP, nomor rekening bank, nomor kartu pembayaran (jangan pernah disimpan bila tidak wajib — tokenisasi lewat penyedia pembayaran).
- Nomor HP + nama + alamat pelanggan bila muncul bersamaan (= data pribadi yang bisa mengidentifikasi).
- Pola internal: kode/nama supplier + harga beli, nomor faktur & total piutang, kredensial dalam bentuk apa pun (kata sandi, token, kunci API, frasa pemulihan).
- Data tenant di superapp billing: data pelanggan MILIK tenant diperlakukan minimal Rahasia, dan tidak pernah dipakai lintas tenant untuk tujuan apa pun.

## Bagian 3 — Kontrol per saluran keluar (pengganti endpoint DLP enterprise)

Untuk tiap saluran, tetapkan: siapa boleh, label apa yang boleh, dan apa buktinya.

1. **Aplikasi billing/kasir** — hak ekspor (Excel/PDF) hanya peran pemilik/pendamping; kasir tidak punya tombol ekspor data pelanggan; setiap ekspor masuk log (siapa, kapan, rentang apa). Mode offline: antrean sinkron terenkripsi di perangkat, bukan berkas bebas.
2. **Email & pesan instan** — data Rahasia tidak dikirim sebagai lampiran bebas; gunakan tautan berkas berizin & berumur, bukan salinan. Alamat tujuan di luar daftar mitra = berhenti & periksa (kebocoran terbanyak berasal dari salah alamat, bukan peretas).
3. **Penyimpanan cloud pribadi** — dilarang untuk label Rahasia ke atas; akun penyimpanan usaha terpisah dari akun pribadi, MFA aktif.
4. **USB & cetak** — cadangan ke media lepas hanya terenkripsi dan tercatat (media apa, isi label apa, disimpan di mana); cetakan berisi data pelanggan tidak meninggalkan toko.
5. **Perangkat pribadi staf** — akses data Rahasia dari HP pribadi hanya lewat aplikasi resmi dengan sesi yang bisa dicabut (lihat skill IAM/OAuth); staf keluar → sesi dicabut & akses dirotasi di hari yang sama.
6. **Berbagi ke vendor/prosesor** — hanya data minimum untuk tugasnya, dengan perjanjian tertulis (lihat Fase 4 skill PIA), dan akses ditutup saat pekerjaan selesai.

## Bagian 4 — Siklus kebijakan: simulasi dulu, tegakkan kemudian

Pelajaran terpenting dari asal, dipertahankan persis: **jangan pernah menegakkan aturan baru langsung di mode blokir.**

1. **Mode pantau (simulasi)** ±2 minggu: aturan hanya mencatat kejadian yang *akan* melanggar. Tinjau: berapa yang benar-benar risiko, berapa yang kebiasaan kerja sah yang belum terpetakan.
2. **Mode peringatan**: pengguna diberi tahu & diminta alasan saat melanggar; alasan yang sah menjadi pengecualian terdokumentasi, bukan celah diam-diam.
3. **Mode tegak**: blokir untuk label Sangat Rahasia lebih dulu, lalu Rahasia. Pelanggaran berulang dari orang yang sama = masalah akses/proses, ditangani sebagai peninjauan hak akses, bukan sekadar teguran.
4. **Tinjau insiden berkala** (bulanan cukup): pola kejadian, positif palsu, saluran baru yang muncul (aplikasi AI, layanan unggah baru) → perbarui Bagian 3.

## Bagian 5 — Daftar periksa mulai cepat

- [ ] Inventaris data: dataset utama terdaftar dengan label Bagian 1 & pemiliknya.
- [ ] Ekspor data pelanggan/piutang hanya untuk peran bernama; log ekspor aktif.
- [ ] Tidak ada kredensial di dokumen/chat/berkas bersama — semua di vault; yang pernah tersebar dirotasi.
- [ ] Cadangan database terenkripsi, tercatat medianya, dan uji pulih berhasil (cadangan yang tidak bisa dipulihkan = bukan proteksi).
- [ ] Prosedur staf keluar: cabut sesi, rotasi rahasia bersama, ambil kembali media & akses — di hari yang sama.
- [ ] Satu halaman aturan berbagi ditempel/dibagikan ke semua yang memegang data Rahasia.

## Respons saat kebocoran benar-benar terjadi

1. **Tahan penyebaran**: cabut tautan/izin berbagi, cabut sesi akun yang mengirim, minta penerima yang dikenal menghapus & konfirmasi tertulis.
2. **Nilai isi**: label apa, data siapa saja, kewajiban apa yang terpicu — data pribadi pelanggan dalam jumlah berarti masuk jalur tanggap kebocoran UU PDP (penilaian & pemberitahuan ≤ 3×24 jam, lihat skill PIA).
3. **Perbaiki penyebabnya di sistem**, bukan hanya menegur orangnya: alamat tujuan bisa salah karena daftar mitra tidak terpelihara; ekspor bisa bocor karena peran terlalu luas. Ubah kontrol Bagian 3 yang gagal.
4. **Catat sebagai insiden** di register risiko (skill NIST 800-30): kejadian nyata menaikkan bukti kemungkinan untuk penilaian berikutnya.

## Batas

- Ini kerangka proteksi organisasi kecil, bukan pengganti platform DLP enterprise: tidak ada pemindaian konten otomatis lintas aplikasi di skala ini; deteksi bertumpu pada kontrol akses, log ekspor, dan tinjauan berkala. Bila usaha/tenant tumbuh sampai butuh Purview/DLP sejati, taksonomi & tipe info di sini menjadi spesifikasi konfigurasinya.
- Pemantauan aktivitas staf dibatasi pada sistem & data usaha, proporsional, dan diberitahukan — bukan pengawasan perangkat/komunikasi pribadi.
- Hasil audit statis atas skill asal: **POTONG** — tidak ditemukan muatan berbahaya (tidak ada eksfiltrasi ke pihak ketiga, persistensi, atau obfuskasi); `scripts/agent.py:24-49` mengambil token ke endpoint resmi Microsoft (`login.microsoftonline.com`) dengan `client_secret` tenant pemanggil, dan `:300` menerimanya lewat argumen CLI (praktik kurang bersih — terlihat di riwayat shell — alasan tambahan skrip tidak dibawa). Yang dibuang: seluruh otomatisasi Purview/PowerShell/Graph + prasyarat lisensi E5; yang dipertahankan: taksonomi label, tipe info sensitif, siklus simulasi→penegakan, dan peninjauan insiden.
- Aturan label tidak menggantikan kewajiban hukum: retensi & hak subjek data mengikuti penilaian UU PDP, bukan selera label.
- Skill pendamping: klasifikasi di sini menjadi masukan Fase 1–2 `performing-privacy-impact-assessment` (inventaris & aliran data) dan risiko kebocoran dinilai di `conducting-cyber-risk-assessment-with-nist-800-30`; perlindungan teknis berkas/kunci mengikuti `performing-cryptographic-audit-of-application`.
- Taksonomi label ditinjau saat dataset/jenis usaha baru muncul (produk digital, data tenant, kanal baru) — label yang tidak lagi cocok diam-diam berhenti ditegakkan orang.
- Tidak ada pemantauan tersembunyi: staf yang memegang data diberi tahu aturan & pencatatan apa yang berjalan; aturan yang dirahasiakan tidak akan dipatuhi dan tidak etis ditegakkan.
