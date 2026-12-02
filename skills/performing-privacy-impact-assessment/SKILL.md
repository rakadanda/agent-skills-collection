# Penilaian Dampak Privasi (PIA/DPIA) — Diterapkan pada UU PDP Indonesia

Alur penilaian dampak privasi untuk aktivitas pemrosesan data pribadi di usaha user: data pelanggan & piutang TB Pilar Utama, akun kasir/pengguna superapp billing dan tenant-tenantnya, data pelanggan PilarBox, serta kanal konten yang mengumpulkan data audiens. Metode asal berakar pada DPIA GDPR Pasal 35, NIST Privacy Framework (metode PRAM), dan panduan ICO — di sini dipetakan ulang ke kewajiban UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP): penilaian dampak adalah kewajiban eksplisit UU PDP untuk pemrosesan berisiko tinggi, dan hasilnya menjadi bukti akuntabilitas pengendali data.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-privacy-impact-assessment`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026. Pemetaan framework asal: NIST CSF GV.PO-01, PR.DS-01, GV.OC-05; MITRE ATT&CK T1078, T1190, T1059 (konteks ancaman atas data yang dinilai). Kerangka metode: NIST Privacy Framework/PRAM, GDPR Pasal 35 (DPIA) & panduan ICO sebagai asal, diterapkan ke UU PDP Indonesia (terutama kewajiban penilaian dampak pemrosesan berisiko tinggi, dasar hukum pemrosesan, hak subjek data, dan pemberitahuan kebocoran paling lambat 3×24 jam).

## Kapan dipakai

- Meluncurkan sistem/fitur baru yang memproses data pribadi (billing multi-kasir & multi-tenant, aplikasi kasir, program loyalitas, formulir pelanggan).
- Mengubah pemrosesan yang ada secara berarti: vendor/prosesor baru, data dipindah ke cloud, kategori data baru, transfer ke luar negeri.
- Menyusun atau menyegarkan inventaris pemrosesan (ROPA versi UU PDP: catatan aktivitas pemrosesan).
- Menilai apakah sebuah pemrosesan termasuk **berisiko tinggi** sehingga penilaian dampak WAJIB menurut UU PDP: pemrosesan data spesifik (a.l. data keuangan pribadi, kesehatan, biometrik, data anak), pengambilan keputusan otomatis berdampak signifikan, pemantauan sistematis berskala besar, penggabungan data, atau transfer lintas negara.

## Fase 1 — Inventaris aktivitas pemrosesan (ROPA)

Satu entri per aktivitas, lengkap sebelum menilai apa pun:

- Nama & tujuan pemrosesan (satu kalimat, spesifik — "untuk penagihan piutang", bukan "untuk bisnis").
- Pengendali & prosesor: siapa menentukan tujuan (user/usahanya), siapa memproses atas perintah (vendor cloud, penyedia pembayaran, platform).
- Kategori data: umum (nama, alamat, nomor HP) vs spesifik/sensitif menurut UU PDP (keuangan pribadi, kesehatan, biometrik, genetik, catatan kejahatan, data anak, data lain yang diatur UU).
- Subjek data: pelanggan, kasir/karyawan, pengguna tenant, anak (kanal anak = perhatian khusus), dsb.
- **Dasar hukum pemrosesan** menurut UU PDP: persetujuan; kewajiban kontraktual; kewajiban hukum; kepentingan sah (vital); tugas kepentingan umum; atau kepentingan yang sah dengan uji keseimbangan. Tulis yang mana + buktinya (mis. teks persetujuan versi tanggal berapa).
- Masa retensi per kategori + cara penghapusan; tujuan sekunder apa pun dinyatakan, bukan disembunyikan.

## Fase 2 — Peta aliran data

Petakan perjalanan data dari kumpul sampai hapus; risiko privasi paling sering bersembunyi di perpindahan:

1. **Pengumpulan** — titik masuk (formulir, aplikasi kasir, impor), data apa saja, apakah yang dikumpulkan melebihi yang perlu (minimisasi).
2. **Pemrosesan** — sistem & orang yang menyentuh, transformasi/agregasi, keputusan otomatis apa pun.
3. **Penyimpanan** — lokasi (perangkat toko, STB PilarBox, cloud — negara mana), enkripsi saat diam & transit, siapa punya akses.
4. **Pembagian** — pihak ketiga & sub-prosesor, dasar pembagiannya, ada/tidaknya perjanjian pemrosesan data, transfer lintas negara (UU PDP mensyaratkan perlindungan setara/kesepakatan/persetujuan — catat mekanismenya).
5. **Penghapusan** — pemicu (akhir retensi, permintaan subjek), metode, dan bukti/log penghapusan.

## Fase 3 — Skoring risiko privasi

Nilai tiap aktivitas pada 10 dimensi (skala kemungkinan × dampak 1–5 per dimensi, mengikuti matriks asal NIST PRAM/ICO; total menentukan prioritas remediasi):

1. Minimisasi data — pengumpulan berlebih di luar tujuan.
2. Pembatasan tujuan — pemakaian sekunder tanpa dasar hukum.
3. Transfer lintas negara — tanpa pengaman yang sah.
4. Keputusan otomatis — profil/pengambilan keputusan tanpa pengawasan manusia & jalur keberatan.
5. Hak subjek data — ketidakmampuan memenuhi akses, koreksi, penghapusan, portabilitas, penarikan persetujuan.
6. Risiko pihak ketiga — celah kepatuhan prosesor & rantai sub-prosesor.
7. Kontrol keamanan — enkripsi, akses, kesiapan tanggap kebocoran.
8. Retensi — menyimpan melampaui kebutuhan/kewajiban.
9. Pengelolaan persetujuan — persetujuan tidak sah, ambigu, atau tidak bisa ditarik semudah diberikan.
10. Pemberitahuan kebocoran — ketidakmampuan mendeteksi & memberitahu **paling lambat 3×24 jam** sejak diketahui (kewajiban UU PDP kepada otoritas & subjek data terdampak).

Skrining cepat kewajiban DPIA/penilaian dampak penuh: jawab ya/tidak — data spesifik? skala besar? pemantauan sistematis? keputusan otomatis berdampak? subjek rentan (anak)? teknologi baru? transfer lintas negara? menggabungkan dataset? Satu "ya" kuat atau beberapa "ya" lemah → lakukan penilaian penuh, jangan berhenti di skrining.

## Fase 4 — Pemeriksaan keselarasan UU PDP (pengganti pemeriksaan GDPR/CCPA asal)

- [ ] Dasar hukum tiap aktivitas tertulis & buktinya tersimpan.
- [ ] Pemberitahuan privasi (privacy notice) tersedia saat pengumpulan: identitas pengendali, tujuan, dasar hukum, retensi, hak subjek, kontak.
- [ ] Persetujuan (bila jadi dasar): eksplisit, spesifik, terekam, bisa ditarik; untuk anak — persetujuan orang tua/wali.
- [ ] Prosedur hak subjek data berjalan: akses, koreksi, penghapusan, pembatasan, portabilitas, keberatan — dengan batas waktu jawab yang ditetapkan internal dan penanggung jawab bernama.
- [ ] Pejabat/Fungsi Pelindungan Data Pribadi (DPO versi UU PDP) ditunjuk bila wajib (pemrosesan untuk layanan publik, pemantauan sistematis skala besar, atau data spesifik skala besar) — dan bijaksana ditunjuk walau belum wajib saat tenant SaaS mulai memproses data pihak lain.
- [ ] Perjanjian tertulis dengan tiap prosesor: hanya memproses atas instruksi, keamanan setara, pemberitahuan kebocoran segera, persetujuan sebelum sub-prosesor.
- [ ] Rencana tanggap kebocoran: deteksi → penilaian → pemberitahuan ≤ 3×24 jam → dokumentasi; sudah dilatih minimal simulasi meja.
- [ ] Untuk peran ganda billing SaaS: pisahkan jelas posisi sebagai **pengendali** (data pengguna tenant) vs **prosesor** (data pelanggan milik tenant) — kewajiban & kontraknya berbeda.

## Fase 5 — Rencana remediasi & laporan

- Rencana remediasi berperingkat: tindakan, risiko yang ditangani, pemilik, tenggat. Risiko tinggi tanpa remediasi yang mungkin → pemrosesan tidak dilanjutkan/diubah desainnya (privacy by design: kurangi data, pendekkan retensi, batasi akses — bukan menambah dokumen).
- Laporan penilaian: inventaris + peta aliran + skor per dimensi + hasil periksa UU PDP + rencana remediasi + keputusan akhir (lanjut / lanjut bersyarat / berhenti) bertanda tangan pemilik sebagai pengendali.
- Tinjau ulang saat ada perubahan berarti (prosesor baru, kategori data baru, insiden) dan berkala tahunan.

## Pemetaan asal → UU PDP (agar tidak salah kutip kerangka)

| Konsep asal (GDPR/NIST PF) | Padanan penerapan di sini |
|---|---|
| DPIA (GDPR Pasal 35) | Penilaian dampak pelindungan data pribadi untuk pemrosesan berisiko tinggi (UU PDP) |
| Lawful basis (GDPR Pasal 6) | Dasar hukum pemrosesan UU PDP: persetujuan, kontraktual, kewajiban hukum, kepentingan vital, tugas publik, kepentingan sah |
| Data subject rights | Hak subjek data UU PDP: informasi, akses, koreksi, penghapusan, tarik persetujuan, keberatan atas keputusan otomatis, portabilitas |
| Pemberitahuan kebocoran 72 jam (GDPR) | **3×24 jam** sejak diketahui (UU PDP) — jangan memakai angka GDPR dalam prosedur |
| DPO (GDPR) | Pejabat/Fungsi Pelindungan Data Pribadi (UU PDP) |
| SCC/transfer mechanism | Syarat transfer lintas negara UU PDP: perlindungan setara, kesepakatan yang mengikat, atau persetujuan subjek |

## Batas

- Skill ini alat penilaian & dokumentasi internal, bukan nasihat hukum; untuk sengketa, sanksi, atau pemrosesan berisiko sangat tinggi, libatkan konsultan hukum/privasi Indonesia. Angka tenggat yang disebut (3×24 jam) mengikuti UU PDP; verifikasi peraturan pelaksana terbaru sebelum mengandalkannya dalam kontrak.
- Penilaian dilakukan atas pemrosesan usaha user sendiri (dan, untuk tenant, sebatas peran yang disepakati tertulis). Jangan menilai/mengaudit data pribadi pihak ketiga tanpa dasar.
- Skill ini dokumen metodologi: kode "engine" Python dari repo asal TIDAK dibundel (di berkas asal pun ia contoh pemanggilan modul yang tidak disertakan). Hasil audit statis atas skill asal: **AMAN** — `scripts/agent.py` murni mesin skoring lokal; tidak ditemukan panggilan jaringan, akses kredensial/.env/.ssh, persistensi, sudo/chmod, obfuskasi, atau piping remote-ke-shell di seluruh pohon berkasnya.
