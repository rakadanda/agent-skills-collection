# Validasi TPM Measured Boot & Attestation — Membuktikan Rantai Boot Utuh

Metodologi verifikasi integritas boot berbasis TPM 2.0: membaca Platform Configuration Register (PCR), memutar ulang log peristiwa boot, memverifikasi quote bertanda tangan, dan membangun baseline nilai emas (golden values) untuk attestation armada. Ini sisi defensif murni dari keamanan firmware — mendeteksi perubahan rantai boot (termasuk kelas bootkit) dengan bukti kriptografis, bukan menembus boot. Bekal jangka panjang untuk user: attestation adalah cara menjawab "apakah mesin ini boot dengan firmware/kernel yang disetujui?" sebelum mesin itu dipercaya memegang kunci atau data.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `validating-tpm-measured-boot-attestation`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.PS-01 (integritas platform); MITRE ATT&CK T1542 (Pre-OS Boot) sebagai kelas ancaman yang dideteksi — skill ini berada di sisi deteksinya.

## ⚠️ GERBANG OTORISASI

Operasi TPM hanya pada sistem milik sendiri atau yang user diberi izin tertulis untuk menilai. Sebagian operasi TPM bersifat destruktif atau bisa mengunci perangkat (membersihkan TPM, mengambil kepemilikan, mendefinisikan indeks NV) — operasi semacam itu di luar cakupan rutin skill ini dan butuh persetujuan eksplisit terpisah. Alur bawaan di bawah bersifat baca & verifikasi.

## Konsep inti

- **Measured boot**: setiap tahap rantai boot meng-hash tahap berikutnya dan *extend* hasil itu ke PCR sebelum menyerahkan kendali. PCR tidak bisa di-set sembarangan — hanya bisa di-extend (`baru = hash(lama || pengukuran)`) — jadi nilai akhir PCR adalah ringkasan anti-utak-atik dari semua yang dieksekusi.
- **Peta PCR (profil firmware TCG)**: PCR 0–7 firmware UEFI & konfigurasinya (PCR 7 khusus menangkap kebijakan Secure Boot), PCR 8–9 bootloader→kernel, PCR 10 pengukuran runtime IMA di Linux.
- **Dua verifikasi yang saling melengkapi**: (1) validasi lokal — putar ulang log peristiwa dan buktikan ia mereproduksi nilai PCR yang hidup; (2) attestation jarak jauh — TPM menandatangani quote atas PCR terpilih dengan Attestation Key (AK) dan nonce segar, verifier memeriksa tanda tangan + digest secara independen.

## Kapan dipakai

- Postur Zero Trust: memastikan perangkat boot tepercaya sebelum diberi akses/kunci.
- Deteksi penyimpangan rantai boot (PCR drift) pada mesin penting.
- Membangun baseline nilai emas untuk attestation armada/server.

## Metode

### Langkah 1 — Konfirmasi TPM dan baca PCR saat ini
Verifikasi TPM 2.0 hadir dan dapat dibaca dengan perangkat standar (tpm2-tools). Baca nilai PCR aktif (bank SHA-256) dan simpan sebagai potret awal beserta waktu dan identitas mesin.

### Langkah 2 — Putar ulang log peristiwa
Putar ulang log pengukuran firmware (di Linux: log biner pengukuran BIOS yang diekspos kernel) dan bandingkan PCR hasil hitung-ulang dengan PCR hidup dari Langkah 1. Ketidakcocokan berarti log dan PCR tidak sepakat — indikasi utak-atik atau log basi — dan selisihnya menunjuk tahap boot yang berubah.

### Langkah 3 — Buat kunci attestation (AK)
Buat primary key dan AK di dalam TPM. AK adalah identitas penandatangan quote; perlakukan pendaftaran AK (enrollment) sebagai peristiwa tepercaya: catat public part AK pada mesin yang sudah terverifikasi manual.

### Langkah 4 — Hasilkan dan verifikasi quote
1. Sisi attestor: minta quote atas PCR terpilih dengan nonce segar dari verifier (nonce mencegah replay quote lama).
2. Sisi verifier: periksa tanda tangan dan digest PCR secara independen (alur tpm2_quote / tpm2_checkquote pada versi asal). Keluar bersih + digest cocok = quote autentik, segar, dan tidak diubah di tengah jalan.

### Langkah 5 — Baseline nilai emas & pemantauan drift
1. Tangkap nilai PCR emas pada mesin rujukan yang tepercaya (firmware/kernel versi yang disetujui).
2. Pada setiap host, bandingkan PCR dari quote terverifikasi dengan baseline. Setiap penyimpangan wajib bisa dijelaskan oleh peristiwa sah yang tercatat (pembaruan firmware/kernel) — penyimpangan tanpa penjelasan = insiden.
3. Setelah pembaruan sah, baseline diperbarui lewat proses persetujuan, bukan otomatis.

### Langkah 6 — (Opsional) Sealing ke kebijakan PCR
Segel rahasia (mis. kunci disk) ke kebijakan PCR sehingga hanya terbuka bila keadaan boot cocok dengan baseline. Uji unseal pada keadaan baik DAN keadaan berubah agar perilaku gagalnya dipahami sebelum produksi.

### Langkah 7 — (Opsional) Pengukuran runtime IMA (PCR 10)
Tinjau daftar pengukuran IMA untuk melihat eksekutabel apa saja yang dimuat sejak boot — pelengkap forensik saat PCR 0–9 bersih tetapi dicurigai ada muatan runtime.

## Kriteria validasi

- Log peristiwa mereproduksi PCR hidup (Langkah 2 bersih).
- Quote lolos verifikasi tanda tangan + nonce segar.
- Semua PCR dalam lingkup cocok dengan baseline emas, atau penyimpangannya terdokumentasi sebagai pembaruan sah.

## Jebakan umum

- Membandingkan PCR antar mesin dengan versi firmware berbeda dan menganggap selisihnya serangan — baseline per konfigurasi, bukan global.
- Memperbarui baseline otomatis setelah update tanpa verifikasi — meniadakan nilai attestation.
- Mengabaikan nonce: quote tanpa kesegaran bisa diputar ulang dari boot lama yang bersih.
- Melakukan operasi TPM destruktif (clear/ownership) sebagai "langkah pemecahan masalah".

## Batas

- Skill ini metodologi verifikasi saja; tidak ada skrip dari repo asal yang dibundel — gunakan tpm2-tools sesuai dokumentasi resminya.
- Skill ini tidak mencakup bypass Secure Boot, serangan terhadap TPM, atau analisis bootkit ofensif; wilayah itu ditolak — yang diambil hanya deteksi & attestation-nya.

## Catatan penerapan untuk kolam user

- Penerapan realistis terdekat: PC toko dan mesin kerja user — verifikasi bahwa rantai boot tidak berubah setelah perawatan, penggantian komponen, atau pembaruan firmware.
- Perangkat berdaya rendah di ekosistem user (mis. STB yang dipakai ulang sebagai server kasir) umumnya tidak punya TPM diskrit; jangan memaksakan attestation ke perangkat yang tidak mendukungnya — gunakan kontrol kompensasi (boot terverifikasi sederhana, integritas berkas, akses Tailscale).
- Baseline emas disimpan di luar mesin yang diattestasi; baseline yang disimpan di mesin yang sama dengan yang diperiksa tidak membuktikan apa-apa.
- Setiap pembaruan firmware/BIOS yang sah akan mengubah PCR — jadwalkan pembaruan baseline sebagai bagian dari prosedur pembaruan itu sendiri agar drift sah tidak berulang kali memicu insiden.
- Untuk satu-dua mesin, validasi lokal (Langkah 1–2 dan 5) sudah memberi sebagian besar nilai; attestation jarak jauh penuh baru sepadan saat ada armada atau verifier terpisah.

## Daftar periksa cepat

- [ ] Sistem milik sendiri / izin tertulis; tidak ada operasi TPM destruktif yang direncanakan
- [ ] PCR bank SHA-256 terbaca dan potret awal tersimpan bertanggal
- [ ] Putar ulang log peristiwa mereproduksi PCR hidup (atau selisihnya terjelaskan)
- [ ] AK terdaftar pada mesin yang terverifikasi manual
- [ ] Quote memakai nonce segar dari verifier dan lolos verifikasi tanda tangan + digest
- [ ] Baseline emas berasal dari mesin rujukan tepercaya dan disimpan di luar host yang diattestasi
- [ ] Setiap drift PCR punya penjelasan terdokumentasi (pembaruan sah / insiden)
- [ ] Prosedur pembaruan baseline terikat pada prosedur pembaruan firmware/kernel
