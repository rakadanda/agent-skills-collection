# Changelog — Detail Rilis 2.5.0, Bagian 1 (arsip)

Arsip verbatim rincian yang diringkas di `CHANGELOG.md` untuk paruh akhir 2.5.0 (2026-11-20): mode hemat token, tanda tulisan AI, perluasan sub-skill dan autofix (740 → 790 kaidah). Buka berkas ini bila perlu menelusuri pasangan kata per kaidah, ID aturan, atau sitasi halaman sumber pada rentang itu. Angka kaidah/glosarium/sub-skill di tiap entri adalah angka pada saat itu dan sudah dilampaui rilis berikutnya; angka terkini ada di `CHANGELOG.md`.

## [2.5.0] - 2026-11-20

### Mode Hemat Token (Skill AI `Patch-Only` Default + Flag CLI `--compact` / `--only` / `--top` / `--diff` / `--extract`)

- **Skill AI & Prompt (`SKILL.md`, `PROMPT.md`):**
  - Menetapkan **Mode Hemat Ekstrem (`Patch-Only`)** sebagai format keluaran default agar agen AI hanya mengirim baris/kalimat yang disunting, poin konfirmasi (jika ada), dan 1 baris `GATE: PASS [...]` — tanpa mengulang paragraf bersih atau boilerplate daftar periksa.
  - Menyediakan opsi eksplisit `Clean-Only` (naskah bersih saja) dan `Lengkap` (format 4 blok + tabel diff beranotasi + gate 6 butir) bila diminta pengguna.
- **CLI & Mesin (`humanizer_id/engine.py`, `tests/test_compact.py`):**
  - `--compact`: keluaran ringkas 1 baris per temuan (`L<baris> [<PRIO>|<ID>] "<pola>" -> "<saran>"`) + ringkasan 1 baris.
  - `--only <prio>`: menyaring temuan berdasarkan prioritas (`HIGH`, `MEDIUM`, `LOW`, mis. `--only high,medium`).
  - `--top <N>`: membatasi ke `N` temuan teratas berurutan dari prioritas tertinggi dan mencatat jumlah temuan yang disembunyikan.
  - `--diff`: bersama `--fix`, mencetak hanya frasa/baris yang berubah alih-alih seluruh naskah.
  - `--extract`: mengekstrak hanya baris naskah yang mengandung temuan.

### Bedah Modul Pidato Persuasif & Modul Tabel/Grafik Kemendikbud (`788 -> 790` kaidah, Siklus 50)

- **Kemendikbud (Repositori ID 18566 & 19784):**
  - `TBL-001` (`[telaah]`) — urutan narasi data tabel dan grafik (judul → tren umum → rincian angka puncak/terendah/signifikan tanpa menyalin seluruh sel tabel, hlm. 18–21).
  - `PRS-001` (`[telaah]`) — kaidah teks & pidato persuasif (ajakan `mari`/`ayo`/`-lah` berbasis fakta dan pronomina inklusif `kita`, hlm. 13–15).
- Referensi baru: `references/modul-pidato-persuasif-dan-tabel-grafik.md`.

### Bedah Modul Biografi & E-Modul Teks Cerita Sejarah Kemendikbud 2020 (`785 -> 788` kaidah, Siklus 49)

- **Direktorat SMA Kemendikbud (2020, Repositori ID 19396 & 19749):**
  - `SJR-002` (regex aktif + autofix) — `responsip` → `responsif`, `ksatria` → `kesatria` (hlm. 11, 14).
  - `BIO-001` (`[telaah]`) — kebahasaan teks biografi (variasi pronomina ketiga `ia`/`dia`/`beliau` tanpa *synonym cycling* berlebih, verba pasif peristiwa, kronologi terstruktur, hlm. 8–9).
  - `SJR-001` (`[telaah]`) — batas objektivitas sejarah nonfiksi (fakta/data terverifikasi) vs sejarah fiksi (hlm. 12–14).
- Referensi baru: `references/modul-sma-biografi-sejarah-2020.md`.

### Bedah Kajian Istilah Pers (Baharman UNM) & Modul LHO / Debat Kemendikbud 2020 (`783 -> 785` kaidah, `212 -> 214` glosarium, Siklus 48)

- **Baharman (UNM, Repositori ID 11100):**
  - 2 padanan baru `jurnalistik_dan_media` (`26 -> 28`): `mass rapid transit (MRT)` → `moda raya terpadu`, `light rail transit (LRT)` → `lintas rel terpadu` (hlm. 13–14).
- **Direktorat SMA Kemendikbud (2020, Repositori ID 21641 & 21718):**
  - `LHO-004` (`[telaah]`) — aspek kebahasaan teks Laporan Hasil Observasi (verba pengelompokan, verba relasional definisi, deskripsi indrawi terukur, hlm. 17–19).
  - `DBT-001` (`[telaah]`) — ragam bahasa debat & sanggahan logis berbasis data tanpa serangan personal.
- Referensi baru: `references/baharman-surat-kabar-lho-debat-2020.md`.

### Bedah 3 Modul SMA Kemendikbud 2020: Negosiasi, Ceramah & Artikel Opini (`780 -> 783` kaidah, Siklus 47)

- **Direktorat SMA Kemendikbud (2020, Repositori ID 21604, 21752, 21928):**
  - `KAO-001` (regex aktif) — konstruksi buntung tanpa predikat `Hal ini karena ...` / `Hal tersebut karena ...` di awal kalimat → `Kondisi ini terjadi karena ...` / `Hal ini disebabkan oleh ...` (hlm. 12).
  - `KAO-002` (`[telaah]`) — ciri kebahasaan artikel opini vs karya ilmiah murni (rujukan eksplisit, adverbia frekuentatif terukur, konjungsi penata & penguat argumen, objektivitas data, hlm. 11–14).
  - `KAO-003` (`[telaah]`) — kesantunan & pasangan tuturan seimbang dalam teks negosiasi (hlm. 9–10) serta sapaan audiens & verba persuasif terukur dalam teks ceramah/pidato (hlm. 20–21).
- Referensi baru: `references/modul-sma-negosiasi-ceramah-artikel-opini-2020.md`.

### Bedah 3 Modul SMA XI Kemendikbud 2020: Teks Prosedur, Eksplanasi & Resensi (`777 -> 780` kaidah, Siklus 46)

- **Direktorat SMA Kemendikbud (2020, Repositori ID 21664, 21759, 21866):**
  - `RSN-001` (regex aktif + autofix 5 pasang) — penyerapan baku `khromosom` → `kromosom`, `rhetorika` → `retorika`, `thema` → `tema`, `hidrolik` → `hidraulik`, `seyogyanya` → `seyogianya` (hlm. 8–9).
  - `RSN-002` (`[telaah]`) — struktur & kebahasaan teks prosedur (verba imperatif `-kan`/`-i`/`-lah`, deskripsi alat/ukuran spesifik tanpa akhiran malas `dll.`/`dsb.`, hlm. 13–17).
  - `RSN-003` (`[telaah]`) — kebahasaan teks eksplanasi (partisipan non-persona + verba pasif + kausalitas/kronologis) & evaluasi berimbang teks resensi (keunggulan + kelemahan berbasis bukti).
- Referensi baru: `references/modul-sma-xi-prosedur-eksplanasi-resensi-2020.md`; `skills/humanizer-id-teknis-it/SKILL.md` dan `skills/humanizer-id-ejaan-morfologi/SKILL.md` diperbarui.

### Bedah 3 Modul SMA Kemendikbud 2020: Surat Lamaran, Editorial & Eksposisi (`773 -> 777` kaidah, Siklus 45)

- **Direktorat SMA Kemendikbud (2020, Repositori ID 21767, 19770, 19422):**
  - `SLM-001` (regex aktif + autofix) — `fotocopy` → `fotokopi`, `transkip` → `transkrip`, `ijasah` → `ijazah`, `pas photo` → `pasfoto` (hlm. 9, 11, 13).
  - `SLM-002` (regex aktif) — singkatan badan hukum `CV.` / `UD.` / `PD.` tanpa tanda titik sesuai EYD V (melengkapi `SPE-007`).
  - `SLM-003` (`[telaah]`) — kaidah surat lamaran pekerjaan (nada sopan bermartabat, rincian identitas lanjutan berhuruf awal kecil, tanda baca rincian lampiran `;` dan `.`, hlm. 9–12).
  - `EDT-001` (`[telaah]`) — pemilahan fakta terverifikasi vs opini bermodalitas & struktur tiga tahap teks editorial/eksposisi.
- Referensi baru: `references/modul-sma-surat-lamaran-editorial-eksposisi-2020.md`.

### Bedah 3 Modul SMA XI Kemendikbud 2020: Karya Ilmiah, Proposal & Makalah (`770 -> 773` kaidah, Siklus 44)

- **Direktorat SMA Kemendikbud (2020, Repositori ID 19576, 19575, 19802):**
  - `KTI-002` (`[telaah]`) — 9 ciri kebahasaan karya ilmiah (impersonal, denotatif bebas konotasi/kiasan, eksplisit, kata kerja mental objektif, hlm. 17–19).
  - `KTI-003` (`[telaah]`) — 8 ciri kebahasaan proposal (argumentatif berbasis bukti, persuasif terukur, verba tindakan metodologis, penanda keakanan/perencanaan, bebas kiasan, hlm. 9–11).
  - `KTI-004` (`[telaah]`) — pembatasan ruang lingkup topik makalah, pemilahan data primer vs sekunder, dan swasunting struktur + ejaan sebelum publikasi (hlm. 7–8).
- Referensi baru: `references/modul-sma-xi-karya-ilmiah-proposal-makalah-2020.md`.

### Bedah *Modul CPNS Surat Dinas* (Sriyanto 2018) & Lanjutan *Pengayaan Kaidah* 2017 (`765 -> 770` kaidah, `211 -> 212` glosarium, Siklus 43)

- **Drs. Sriyanto, M.M., M.Pd. (*Penggunaan Bahasa Indonesia dalam Surat Dinas*, Pusdiklat Kemendikbud 2018, hlm. 52–53, 59):**
  - `DIN-011` — larangan `Lampiran: -` dan pengulangan angka-huruf `Lampiran: 5 (lima) lembar` / `Satu (1) berkas`.
  - `DIN-012` — penggunaan `Hal:` alih-alih `Perihal:` pada kepala surat dinas.
  - `DIN-013` — larangan tanda titik/titik-hubung di akhir `Nomor:` surat dinas (`Nomor: .../2018.-`).
  - `DIN-014` (`[telaah]`) — format tanggal surat tanpa mengulang kota kop & `Tembusan:` hanya bila ada pihak ditembusi.
- **Lanjutan Oktavia, Karenisa dkk. (*Bahan Ajar Pengayaan Bahasa Indonesia*, Badan Bahasa 2017, hlm. 92, 96):**
  - `UKB-006` — `kraton` → `keraton` (aktif di autofix).
  - Glosarium `bisnis_dan_manajemen` (`66 -> 67`): `track record` → `rekam jejak`.
- Referensi baru: `references/modul-cpns-surat-dinas-sriyanto-2018.md`; `skills/humanizer-id-surat-dinas/SKILL.md` diperbarui.

### Bedah *Bahan Ajar Pengayaan Bahasa Indonesia* Badan Bahasa 2017 (`760 -> 765` kaidah, `210 -> 211` glosarium, Siklus 42)

- **Wenny Oktavia, Kaniah, Kity Karenisa dkk. (*Bahan Ajar Pengayaan Bahasa Indonesia: Latihan Merespons Kaidah dan Pemahaman Bacaan*, Badan Bahasa 2017, ISBN 978-602-437-388-7):**
  - `UKB-001` — kelewahan penanda kala ganda `kini sedang` (hlm. 74).
  - `UKB-002` — verba transitif `menyarankan` diikuti konjungsi `agar` tanpa objek langsung (hlm. 73).
  - `UKB-003` — pasangan preposisi tidak idiomatik `berbeda dari` → `berbeda dengan` (hlm. 82).
  - `UKB-004` — serapan baku `standar` alih-alih bentuk Inggris mentah `standard` (hlm. 69, aktif di autofix).
  - `UKB-005` — konjungsi temporal rangkap `setelah ..., kemudian` yang mengaburkan subjek (hlm. 78).
  - Glosarium `teknologi_dan_rekayasa` (`70 -> 71`): `timer` → `pengatur waktu` (hlm. 77).
- Referensi baru: `references/pengayaan-kaidah-ukbi-2017.md` (dilengkapi penguatan KBI XI 2018 *RAS Syndrome* & Modul Kohesi Paragraf 2020).

### Bedah *Pengindonesiaan Kata & Ungkapan Asing Ed. 2* (2005) & *Beberapa Konsep dalam Sintaksis* (1996) (`757 -> 760` kaidah, `202 -> 210` glosarium, Siklus 41)

- **Dendy Sugono, Hasan Alwi, Anton M. Moeliono (*Pengindonesiaan Kata dan Ungkapan Asing Ed. 2*, Pusat Bahasa 2005):**
  - `PKU-001` (`[telaah]`) — asas penyerapan selektif & pengutamaan bahasa Indonesia pada penamaan ruang publik/badan usaha (hlm. 2–5).
  - 8 padanan glosarium baru (`202 -> 210`): Bisnis (`60 -> 66`: `joint venture`, `franchise`, `turnover`, `down payment`, `wholesale`, `broker`) dan Teknologi (`68 -> 70`: `spreadsheet`, `developer`).
- **E. Zaenal Arifin (*Beberapa Konsep dalam Sintaksis*, Pusat Bahasa 1996, ISBN 979-459-448-0):**
  - `SNT-001` (regex aktif) — larangan preposisi `tentang`/`mengenai`/`terhadap` langsung mendahului klausa sematan `bahwa` (hlm. 22–37).
  - `SNT-002` (`[telaah]`) — pemasifan verba berobjek ganda resipien vs benefaktif & keteraturan kolokasi `N + A` (hlm. 1–9, 39–51).
- Referensi baru: `references/pengindonesiaan-ed2-dan-sintaksis-arifin.md`.

### Bedah *Juknis Bahasa Hukum* (2022) & *Menjadi Jurnalis Milenial* (2021) (`755 -> 757` kaidah, `200 -> 202` glosarium, Siklus 40)

- **Badan Bahasa (*Juknis KKLP Pembinaan dan Bahasa Hukum*, 2022, hlm. 14, 19–20):**
  - `HKT-017` (`[telaah]`) — pembedaan dua cabang ahli bahasa hukum (peraturan perundang-undangan vs peradilan/linguistik forensik; larangan menyunting teks bukti ujaran/BAP).
  - Padanan baru `hukum_dan_regulasi`: `forensic linguistics` → `linguistik forensik` (`20 -> 21`).
- **Irsyad Ridho dkk. (*Menjadi Jurnalis Milenial*, Kemendikbudristek 2021, ISBN 978-623-97764-2-8, hlm. 18–20, 32, 36):**
  - `JRN18-014` (`[telaah]`) — kelengkapan unsur 5W+1H rinci & alur sunting redaksi 4 lapis (swasunting → editor bahasa → redaktur bidang → redaktur pelaksana).
  - Padanan baru `jurnalistik_dan_media`: `doorstop interview` → `wawancara cegat` (`25 -> 26`).
- Referensi baru: `references/juknis-bahasa-hukum-2022-dan-jurnalis-milenial-2021.md`; `humanizer-id-hukum-regulasi` dan `humanizer-id-jurnalistik-media` diperbarui.

### Bedah *Pedoman Penyuntingan Naskah* Badan Bahasa 2023/2024 (`750 -> 755` kaidah, Siklus 39)

- **Setyo Untoro dkk. (*Pedoman Penyuntingan Naskah Cerita Anak*, Pusat Pembinaan Bahasa dan Sastra, Badan Bahasa 2023/2024, ISBN 978-623-118-861-8):**
  - `PPN-001` — larangan tanda tanya/seru ganda atau berulang (`?!`, `!?`, `???`, `!!!`, hlm. 64–65).
  - `PPN-002` — kapitalisasi nonkapital kata kekerabatan berpewatas posesif/demonstrativa (`pamanku`, `paman itu`, `ibuku`, `bapaknya`, hlm. 60–61; EYD V).
  - `PPN-003` — kata sandang `si`/`sang` nonkapital di tengah kalimat/judul kecuali unsur nama Tuhan (`Sang Pencipta`, hlm. 62–63).
  - `PPN-004` — ungkapan terbata-bata memakai elipsis berspasi (`Si ... si ... siapa`), bukan tanda hubung berulang (`Si-si-siapa`, hlm. 65).
  - `PPN-005` (`[telaah]`) — bentuk ulang berimbuhan pada judul (`Berjalan-jalan`), konsistensi sudut pandang pronomina paragraf, dan pembedaan resmi *Kata Pengantar*, *Sambutan*, *Prakata*, dan *Sekapur Sirih* (hlm. 62, 70, 73–76, 84–88).
- Referensi baru: `references/pedoman-penyuntingan-naskah-badan-bahasa-2024.md`; Blok `CX` ditambahkan ke `skills/humanizer-id-ejaan-morfologi/SKILL.md` dan Blok `BO` ke `skills/humanizer-id-naskah-resmi/SKILL.md`.

### Integrasi *Wikipedia:Signs of AI writing* (*WP:AISIGNS*) & Tipografi EYD V (`740 -> 750` kaidah)

- **10 kaidah baru (`AIS-001`..`AIS-010`) di `data/kalke-indonesia.json` + 8 regex aktif di `humanizer_id/matchers.py`:**
  - `AIS-001` — analisis berekor partisipial kosong (*..., menyoroti pentingnya...*, *..., memastikan integrasi yang mulus...*).
  - `AIS-002` — atribusi kabur tanpa rujukan (*para ahli berpendapat*, *banyak pengamat menilai*, *laporan industri menunjukkan*).
  - `AIS-003` — pengantar menggurui khas chatbot (*penting untuk dicatat bahwa*, *perlu diingat bahwa*, *tak dapat dipungkiri bahwa*).
  - `AIS-004` — sisa percakapan & pujian chatbot (*Tentu, berikut...*, *Pertanyaan yang bagus*, *Semoga membantu!*).
  - `AIS-005` — inflasi signifikansi & kopula promosi (*menjadi bukti nyata atas*, *berdiri sebagai simbol*, *menandai tonggak bersejarah*).
  - `AIS-006` — paralelisme negatif formulaik (*bukan sekadar X, melainkan sebuah Y*).
  - `AIS-007` — templat tantangan & prospek masa depan (*Meskipun memiliki banyak kelebihan, X menghadapi sejumlah tantangan*).
  - `AIS-008` — tanda pisah em-dash berspasi khas keluaran LLM (` — `) yang melanggar EYD V (tanda pisah tanpa spasi mengapit).
  - `AIS-009`..`AIS-010` (`[telaah]`) — *synonym cycling*, rentang semu (*false ranges*), *rule of three* mekanis, daftar ber-**boldface**, *Title Case* Inggris, dan emoji di naskah formal.
- Referensi baru: `references/wp-aisigns-indonesia.md`; Blok `BW` ditambahkan ke `skills/humanizer-id-wacana-retorika/SKILL.md`.

### Penguatan & Perluasan Sub-Skill Domain (`11 -> 14` sub-skill: 5 strata + 9 domain)

- **3 sub-skill domain baru (`version: 2.4.6`):**
  - `skills/humanizer-id-terjemahan-lokalisasi/SKILL.md` — eliminasi kalke terjemahan mesin (`KLK-001..006`, `SPK-019`), urutan padanan PUPI (`TMS-048`), adaptasi serapan (`TMS-001`, `TMS-047`), lokalisasi UI/UX & safeguard.
  - `skills/humanizer-id-pendidikan-ajar/SKILL.md` — bahasa instruksional modul/LKPD, ejaan soal & satuan (`BSXI-001..003`, `UIN-011`), KTI/PTK guru (`KTI-001`), dan penjenjangan BIPA (`RGM-001..002`).
  - `skills/humanizer-id-esai-konten-digital/SKILL.md` — pembersihan klise blog/LinkedIn AI (`RET-001..006`), suara penulis & ritme semi-formal, salindia presentasi, copy web, dan media luar ruang.
- **Penguatan 3 sub-skill domain eksisting:**
  - `skills/humanizer-id-bisnis-korporat/SKILL.md`, `skills/humanizer-id-teknis-it/SKILL.md`, dan `skills/humanizer-id-hukum-regulasi/SKILL.md` diperkuat dengan pemetaan ID aturan terverifikasi (`VRB-*`, `KLK-*`, `RET-*`, `TMP-001`, `BSXI-001`, `HKT-015..016`, `SPK-007..010`, `UIN-003..004`, `DIN-003..004`, `SMD-003`), tabel *mini diff*, serta checklist Audit Mode AFTER.
- Tabel rute di `SKILL.md`, `README.md`, dan `tests/test_installer.py` (`11 -> 14`) diselaraskan.

### Ekspansi Autofix, 200 Istilah Glosarium, 11 Sub-Skill Domain & 3 Studi Kasus Baru

- **Perluasan autofix deterministik (`humanizer_id/engine.py`, `tests/test_fix.py`):**
  - `fix_text()` kini membongkar pasangan leksikal 1-ke-1 berpemisah garis miring (`/`) pada kategori `kata_baku_dan_morfologi` serta mengompilasi pola sekali di luar loop baris — cakupan autofix meningkat dari **336 -> 733 aturan deterministik** (`+397`) dengan **0 perubahan palsu** pada korpus bersih (`corpus_negative.json` + seluruh 740 `contoh_benar`).
  - Ditambahkan 2 pengujian unit baru di `tests/test_fix.py` (`test_fix_slash_paired_lexical_rules` dan `test_fix_zero_false_changes_on_clean_corpus`).
- **200 padanan glosarium lintas bidang (`data/glosarium-lintas-bidang.json`):**
  - `hukum_dan_regulasi` diperluas **10 -> 20** (+10: `addendum`, `affidavit`, `amicus curiae`, `bailout`, `class action`, `disclaimer`, `injunction`, `jurisprudence`, `power of attorney`, `whistleblower`).
  - `jurnalistik_dan_media` diperluas **15 -> 25** (+10: `anchorman`, `byline`, `deadline`, `embargo`, `feature`, `headline`, `infographic`, `live streaming`, `press release`, `prime time`).
  - Total glosarium kini **200 istilah** (Teknologi 68, Bisnis 60, Linguistik 27, Jurnalistik 25, Hukum 20), tersinkronisasi identik dengan `humanizer_id/data/glosarium-lintas-bidang.json`.
- **2 sub-skill domain baru (`9 -> 11` sub-skill: 5 strata + 6 domain):**
  - `skills/humanizer-id-surat-dinas/SKILL.md` (TND 2025, alamat `Yth.`, salam/penutup resmi, pasif diri, `NIP`/`a.n.`, frasa pewara bernalar).
  - `skills/humanizer-id-teknis-it/SKILL.md` (zona terlarang kode & satuan EYD V, 68 istilah PASTI TI, safeguard serapan baku, prosedur & paper teknik).
  - Tabel rute di `SKILL.md`, `README.md`, serta `tests/test_installer.py` (`9 -> 11`) diperbarui.
- **3 studi kasus domain baru di `examples/` (`6 -> 9` contoh, reduksi 100%):**
  - `examples/surat-dinas-korporat.md` (`16 -> 0` temuan)
  - `examples/artikel-jurnalistik-opini.md` (`13 -> 0` temuan)
  - `examples/ringkasan-hukum-regulasi.md` (`9 -> 0` temuan)
- **Sinkronisasi dokumentasi & `PROMPT.md`:**
  - `SKILL.md` dan `README.md` diselaraskan ke angka terkini (740 kaidah, 200 istilah glosarium, 18 preset, 11 sub-skill); `PROMPT.md` diperbarui dengan ringkasan EYD V, TBBBI Ed. 4, TND 2025, urutan padanan Baharman, dan panduan 4 domain.

