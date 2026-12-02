# Protokol Falsifikasi (Falsify)

Protokol berpikir ilmiah untuk pertanyaan kompleks, ambigu, atau berisiko tinggi: rumuskan hipotesis yang BISA disalahkan, coba patahkan, baru simpulkan dengan keyakinan terkalibrasi. Pasangan alami deep-research-framework (riset) dan cross-source-metric-reconciliation (angka).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `falsify`, komunitas) — diadaptasi 29 Nov 2026. Vonis audit: AMAN (protokol penalaran murni; versi asal sendiri menyatakan tanpa perintah shell, tanpa jaringan, tanpa akses kredensial). Berkas referensi mental-models & ledger dari repo asal tidak dibundel; inti 5 tahap dipertahankan.

## Hukum besi

**Tidak ada vonis tanpa hipotesis yang dapat difalsifikasi.** Untuk klaim empiris, sebutkan pengamatan apa yang akan mengubah kesimpulan. Jawaban yakin tanpa jalur pematahan = tebakan berbaju lab. Pengecualian jujur: definisi, matematika murni, dan penilaian nilai memakai metode validasi lain — jangan paksakan uji falsifikasi ke semua hal.

## Pilih mode DULU (sebelum menjawab)

| Situasi | Mode | Perilaku |
|---|---|---|
| Insiden live / produksi terganggu / "bertindak sekarang" | **Insiden (OODA)** | Ikuti runbook yang berwenang; stabilkan dengan tindakan yang bisa dibalikkan + kotak waktu, BARU falsifikasi efeknya. Jangan menuntut kepastian sebelum bertindak reversibel. |
| Fakta satu-lookup / sepele / tanpa konsekuensi | **Sederhana** | Jawab singkat langsung. Tanpa protokol, tanpa label tahap. |
| Perkiraan kasar berisiko rendah & reversibel | **Nudge** | Beri estimasi + asumsi utamanya, lalu 2–3 pertanyaan tertarget. Ballpark berisiko tinggi (salahnya mahal: uang, keamanan, kapasitas produksi) → naik ke Depth. |
| Masukan kunci hilang / pertanyaan tak terfalsifikasi | **Question** | Tanya hanya masukan yang menghalangi jawaban aman; jangan menyimpulkan, jangan mengarang nilai bawaan. |
| Taruhan tinggi / gerbang kebenaran / "kenapa sistem ini gagal" / akan ditindaklanjuti | **Depth** | Jalankan 5 tahap di bawah. |

## 5 tahap (mode Depth)

0. **Baca soal**: nyatakan ulang pertanyaan sebenarnya dalam satu kalimat. Sebutkan taruhannya: siapa bertindak atas jawaban ini, dan apa akibatnya bila salah. Cek orientasi: struktur rapi ≠ benar (premis penopang yang harus diverifikasi, bukan logikanya saja); meninjau ulang penalaran sendiri tanpa sinyal eksternal TIDAK menambah bukti; pisahkan yang diinginkan dari yang diramalkan; biaya hangus tetap hangus.
1. **Aksiomatisasi**: daftarkan premis/asumsi yang menopang, tandai mana yang terverifikasi dan mana yang diwarisi begitu saja.
2. **Hipotesis**: tulis hipotesis + jalur pematahannya SEBELUM mengumpulkan bukti pendukung. Jalur falsifikasi yang ditulis sesudah vonis = buang, mulai ulang.
3. **Adversarial**: serang hipotesis sendiri — cari penjelasan saingan (disiplin dua hipotesis: hanya mampu membayangkan satu penjelasan = asumsi yang belum diperiksa), cari bukti penentang terkuat, bukan yang terlemah.
4. **Verifikasi**: uji dengan sinyal eksternal nyata (data, sumber primer, pengukuran, uji lokal). Sebutkan uji/sumber apa yang mengubah keyakinan — tanpa itu keyakinan tidak naik.
5. **Konvergensi**: simpulkan dengan kalibrasi eksplisit: apa yang diketahui, apa yang tidak, kondisi apa yang membatalkan kesimpulan.

## Pagar

- Protokol mengubah CARA menyimpulkan, bukan pengetahuan; tidak bisa memproduksi bukti yang tidak ada, dan tidak boleh dipakai mengarang sumber atau angka keyakinan.
- Nilai keyakinan numerik buatan sendiri bukan reliabilitas terukur; jangan jadikan dasar otorisasi tindakan berdampak tinggi.
- Untuk kesimpulan keamanan (auth, kripto, data): vonis protokol tetap hipotesis sampai diverifikasi terhadap sistem/lingkungan nyata.
- Jangan jadikan jawaban sepele sebagai sidang tesis — Depth adalah alat, bukan kostum.
