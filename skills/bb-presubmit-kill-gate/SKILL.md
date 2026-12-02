# Gerbang Bunuh Pra-Kirim Bug Bounty (Pre-Submit Kill Gate)

Saringan 8 pertanyaan sebelum sebuah kandidat temuan boleh naik menjadi laporan. Satu jawaban salah = BERHENTI: bunuh kandidatnya, lanjut ke target berikutnya. Melindungi rasio validitas akun user — laporan "N/A" merusak reputasi, "Informative" netral, hanya yang lolos 8 gerbang ini yang dikirim. Pasangan: `bb-methodology` (gerbang otorisasi sesi) dan `triaging-vulnerabilities-with-ssvc-framework` (pengurutan kandidat alat); skill ini adalah gerbang terakhir sebelum penulisan laporan (`bb-report-writing-standard`).

> Diadaptasi dari lydenofficial/skills (skill `triage-validation`, MIT) — diadaptasi 29 Nov 2026. Disesuaikan ke meja kerja user: pembuktian lokal saja, pengiriman oleh user.

## Kapan dipakai

- Setiap kandidat (dari Slither/Mythril, tinjauan manual, atau fuzzing) sebelum ditulis sebagai laporan.
- Saat ragu apakah sebuah perilaku adalah bug yang dibayar atau sekadar hygiene.

## 8 pertanyaan (berurutan — satu gagal = bunuh)

**Q1. Bisakah aktor menyerang ini SEKARANG, langkah demi langkah?**
Tulis templatnya sampai konkret: prasyarat akun, aksi persis (fungsi/endpoint + parameter), hasil yang didapat, dampak dunia nyata, biaya waktu/modal. Untuk kontrak: urutan panggilan fungsi + status awal yang dibutuhkan. Bila langkah aksinya tidak bisa ditulis konkret → **BUNUH**.

**Q2. Apakah dampaknya ada di daftar dampak yang diterima program?**
Buka halaman program (registry): petakan ke daftar "Impacts in Scope" / tabel hadiah. Memetakan ke daftar pengecualian → **BUNUH**.

**Q3. Apakah akar masalahnya di aset dalam scope?**
Kontrak/domain persis ada di daftar scope, versi terdeploy (bukan hanya sumber GitHub bila program menuntut deployed), bukan layanan pihak ketiga yang hanya dipakai target. Di luar scope → **BUNUH**.

**Q4. Apakah butuh akses privileged yang tidak bisa didapat penyerang secara realistis?**
"Admin bisa melakukan X" = risiko sentralisasi = **BUNUH** di hampir semua program. "Non-admin bisa X yang seharusnya hanya admin" = valid. Butuh akun korban yang sudah terkompromi / akses fisik → umumnya **BUNUH** atau turunkan jauh.

**Q5. Apakah ini sudah diketahui atau perilaku yang disengaja?**
Cek: laporan terpublikasi program, issue/PR repo, changelog, dokumentasi desain/spec, daftar known-issue program, audit yang diterbitkan. Terdokumentasi sebagai disengaja/diketahui → **BUNUH**.

**Q6. Bisakah dampak dibuktikan melampaui "secara teknis mungkin"?**
Kontrak: PoC fork lokal yang benar-benar menggerakkan nilai (bukan sekadar "fungsi bisa dipanggil"). Web: data pengguna lain benar-benar terbaca, bukan sekadar status 200. Hanya "mungkin" → **TURUNKAN** tingkat keparahan, jangan bunuh — dan jangan kirim sebelum bukti naik kelas.

**Q7. Apakah ini kelas bug yang dikenal-tidak-valid?**
Daftar jangan-kirim (tanpa rantai dampak nyata): gas optimization, ketidaktepatan event/log, best-practice tanpa dampak, isu teoretis tanpa jalur eksploitasi, perilaku yang mengandalkan pihak tepercaya terkompromi, illikuiditas sementara sesuai model kepercayaan, temuan khusus peran privileged. Ada di daftar tanpa rantai → **BUNUH**.

**Q8. Identitas & reproduksibilitas.**
Catat: siapa yang menemukan (sesi/identitas uji), apakah reproduksi bekerja dari akun tanpa hak apa pun (unprivileged murni), dan apakah PoC bisa dijalankan ulang peninjau persis seperti tertulis. Tidak bisa direproduksi ulang → **BUNUH** (atau kembali ke pembuktian).

## Keluaran

Untuk tiap kandidat catat satu baris: `LOLOS 8/8 → tulis laporan` atau `GUGUR di Q<n> — <alasan satu kalimat>`. Keputusan harus bisa diperiksa ulang dari arsip keluaran alat + catatan ini.
