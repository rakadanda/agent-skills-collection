# Pembangun Kontrak Freelance (Freelance Contract Builder)

Membantu menyusun kontrak jasa freelance beserta syarat umum (CGV/SKP) dan perlindungan kekayaan intelektual — kerangka klausul esensial, bukan nasihat hukum.

> Diadaptasi dari vantaflow/claude-skills-collection (skill `client-contract-builder`, MIT; naskah asal Prancis) — diadaptasi 29 Nov 2026 dengan PEMOTONGAN: rujukan hukum Prancis (SIRET, art. L441-10, RGPD/eIDAS, indeks SYNTEC) dibuang dan diganti padanan umum konteks Indonesia (identitas usaha/NPWP, UU PDP, tanda tangan elektronik UU ITE, penyelesaian sengketa musyawarah/arbitrase/pengadilan). Untuk kontrak bernilai besar atau berklausul eksklusivitas, selalu sarankan telaah pengacara.

## Kapan dipakai

- "Buatkan kontrak freelance/perjanjian jasa", "klausul", "syarat & ketentuan klien", "perlindungan HKI atas hasil kerja".

## Pilih jenis perjanjian

| Situasi | Jenis yang disarankan |
|---|---|
| Misi pendek, lingkup tetap | Kontrak harga tetap (forfait) |
| Misi panjang / tak pasti | Tarif harian + surat perintah kerja bulanan |
| Banyak misi berulang | Perjanjian induk + surat perintah per misi |
| Berbagi info rahasia sebelum tanda tangan | NDA terlebih dahulu |
| Subkontrak untuk klien akhir pihak ketiga | Kontrak subkontrak (sebutkan pemberi kerja) |

## Alur kerja (8 langkah)

1. **Kumpulkan info awal** — identitas hukum lengkap kedua pihak, jenis & durasi misi, nilai forfait/tarif harian + mata uang, tanggal mulai & tonggak, hasil yang diharapkan + kriteria penerimaan, apakah NDA/perjanjian induk sudah ada.
2. **Rumuskan objek & lingkup secara presisi** — objek terdelimitasi; selalu daftar eksplisit yang DIKECUALIKAN untuk mencegah scope creep.
3. **Klausul keuangan** — pola forfait: total tetap; faktur bertahap (mis. 30% tanda tangan, 40% tengah, 30% serah terima); tempo pembayaran (mis. 30 hari); denda keterlambatan yang wajar dan dinyatakan. Pola tarif harian: hari tambahan hanya lewat adendum/perintah tambahan yang ditandatangani SEBELUM dikerjakan.
4. **Hasil, tonggak, berita acara penerimaan** — definisikan format keluaran tiap hasil; tetapkan batas waktu validasi klien (mis. 10 hari kerja) — lewat batas itu, penerimaan dianggap terjadi. Lampirkan templat berita acara penerimaan sederhana.
5. **Kekayaan intelektual: serah terima BERSYARAT pembayaran lunas** — penyedia mempertahankan semua hak atas hasil kerja sampai pembayaran penuh; setelah lunas, hak ekonomi dialihkan ke klien. Cadangan: komponen generik yang sudah ada sebelumnya (pustaka internal, snippet, kerangka sendiri) tetap milik penyedia; klien mendapat lisensi pakai non-eksklusif tak dapat dicabut atas komponen itu dalam rangka layanan ini. Bila hasil dibantu AI, nyatakan eksplisit kepemilikan dan alat yang dipakai (menghindari sengketa pengalihan HKI).
6. **Klausul perlindungan wajib** — pembatasan tanggung jawab (kerugian tidak langsung dikecualikan; tanggung jawab langsung dibatasi sebesar total nilai kontrak), kerahasiaan (selama misi + mis. 3 tahun sesudahnya; kecuali info yang sudah publik), non-solicitation (selama misi + 12 bulan; ganti rugi forfait bila dilanggar), pengakhiran (pemberitahuan tertulis 15/30 hari; pekerjaan selesai & tervalidasi ditagih pro-rata; hasil dalam proses tetap milik penyedia sampai dibayar).
7. **Syarat umum (SKP) sebagai lampiran** — diterima SEBELUM kontrak utama ditandatangani: identitas penyedia, lingkup berlaku, pemesanan & penawaran, harga & pembayaran, penyerahan & penerimaan, HKI, jaminan & tanggung jawab, data pribadi (UU PDP: pengendali, masa simpan; lampirkan perjanjian pemrosesan data bila misi menyentuh data pribadi klien), mediasi & hukum yang berlaku.
8. **Telaah & kirim** — tanda tangan elektronik yang sah (UU ITE), arsipkan salinan bertanda tangan (≥ 5 tahun). Untuk kontrak besar/eksklusif: sarankan telaah pengacara.

## Anti-pola (wajib dicegah)

- Mulai misi tanpa kontrak bertanda tangan → nol perlindungan. Blokir awal kerja sampai tanda tangan.
- Pengalihan HKI tanpa jaminan pembayaran → klien memakai hasil tanpa membayar. Syaratkan pelunasan.
- Batas validasi klien tak terdefinisi → proyek menggantung. Tetapkan batas + penerimaan diam-diam (tacit).
- Tanpa plafon tanggung jawab → eksposur melebihi nilai kontrak. Plafonkan 100% nilai kontrak.
- NDA ditandatangani SETELAH info sensitif bertukar → tak berguna. NDA sebelum briefing teknis.
- Klausul non-kompetisi terlalu luas → berisiko batal. Batasi 12 bulan, wilayah/sektor spesifik.
