# Changelog — Detail Rilis 2.6.0 (arsip)

Arsip verbatim rincian per siklus yang diringkas di `CHANGELOG.md` untuk 2.6.0 (2026-11-30, siklus 51–55, 790 → 840 kaidah). Buka berkas ini bila perlu menelusuri pasangan kata per kaidah, ID aturan, atau sitasi halaman sumber pada rilis itu. Angka kaidah/glosarium/sub-skill di tiap entri adalah angka pada saat itu dan sudah dilampaui rilis berikutnya; angka terkini ada di `CHANGELOG.md`.

## [2.6.0] - 2026-11-30

### Siklus 55: Modul Puisi, Seri Penyuluhan Kalimat, & EYD V / KBBI (`830 -> 840` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-106`..`EYD-113` (regex aktif + autofix): `jendral` → `jenderal`, `konsleting` → `korsleting`, `mubadzir` → `mubazir`, `netto` → `neto`, `perioda` → `periode`, `rejeki` → `rezeki`, `anugrah` → `anugerah`, `hapal` → `hafal`.
- **Modul Puisi Kelas X (Kemendikbud, 2020) & Seri Penyuluhan Kalimat (Badan Bahasa):**
  - `PSI-001` (`[telaah]`) — kaidah struktur & kebahasaan puisi serta larangan gaya puitis dalam prosa informatif/ilmiah.
  - `KLM-001` (`[telaah]`) — kemasan informasi kalimat (lama→baru, topikalisasi nomina takrif) dan pengingkaran baku `tidak` vs `bukan`.
- Referensi baru: `references/modul-puisi-kalimat-eydv-2020.md`.

### Fitur Akademik: `--cek-sitasi`, `--score`, dan `--json` (`humanizer_id/academic.py`)

- **`--cek-sitasi`:** Mengaudit konsistensi sitasi *in-text* (`(Nama, 2022)`, `Nama (2022)`) terhadap bagian `Daftar Pustaka / Referensi`, mendeteksi sitasi hilang, entri tak dikutip, serta campur-aduk `et al.` vs `dkk.`.
- **`--score`:** Menghitung **Skor Kesiapan Akademik (0–100)** beserta jumlah kata, jumlah kalimat, rata-rata panjang kalimat, kalimat panjang (>30 kata), dan kerapatan temuan per 100 kata.
- **`--json`:** Mengeluarkan hasil audit, sitasi, dan skor dalam format JSON terstruktur untuk integrasi skrip/pipeline.
- Pengujian baru di `tests/test_academic_cli.py` (total **58 passed**).

### Siklus 54: Modul Teks Anekdot, Hikayat, & EYD V / KBBI Lanjutan (`820 -> 830` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-098`..`EYD-105` (regex aktif + autofix): `materai` → `meterai`, `telpon` → `telepon`, `intruksi` → `instruksi`, `omset` → `omzet`, `cidera` → `cedera`, `handal` → `andal`, `detergen` → `deterjen`, `musium` → `museum`.
- **Modul SMA Kelas X Kemendikbud (2020):**
  - `ANK-001` (`[telaah]`) — kaidah kebahasaan teks anekdot (peristiwa lampau, pertanyaan retoris, konjungsi temporal, verba aksi, dialog langsung).
  - `HKY-001` (`[telaah]`) — batas pemakaian kata arkais hikayat (*hatta, syahdan, arkian, sebermula*) agar tidak masuk ke tulisan modern.
- Referensi baru: `references/modul-anekdot-hikayat-eydv-2020.md`.

### Dukungan Audit Berkas Word (`.docx`) & LaTeX (`.tex`) Tanpa Dependensi Tambahan

- **`humanizer_id/readers.py` & `humanizer_id/engine.py`:**
  - Mendukung pembacaan langsung `.docx` (ekstraksi paragraf `word/document.xml` via `zipfile` + `xml.etree.ElementTree`, 100% pustaka standar Python).
  - Mendukung pembacaan `.tex` dengan pelindungan otomatis zona LaTeX (`\cite{}`, `\ref{}`, `\label{}`, `$...$`, `$$...$$`, blok `equation`/`align`/`verbatim`/`lstlisting`, dan komentar `%`) sambil menjaga nomor baris tetap identik.
  - Menyertakan pengaman `--write` pada `.docx` dan `.tex` agar format/perintah dokumen asli tidak tertimpa (`--fix --diff`, `--compact`, `--report`, `--extract` tetap berjalan penuh).
  - Pengujian baru di `tests/test_readers.py`.

### Siklus 53: Modul Drama, Novel, & EYD V / KBBI Lanjutan (`810 -> 820` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-090`..`EYD-097` (regex aktif + autofix): `kadaluarsa` → `kedaluwarsa`, `komersil` → `komersial`, `konsekwensi` → `konsekuensi`, `milyar` → `miliar`, `moderen` → `modern`, `penasehat` → `penasihat`, `seksama` → `saksama`, `sintesa` → `sintesis`.
- **Modul SMA Kemendikbud (2020):**
  - `DRM-001` (`[telaah]`) — kaidah kebahasaan teks drama (prolog/epilog orang ketiga vs dialog langsung, kramagung dalam tanda kurung, konjungsi temporal, verba tindakan/mental).
  - `NVL-001` (`[telaah]`) — kaidah kebahasaan novel (kosakata emotif/ekspresif, keseimbangan konotatif-denotatif, kata khusus/hiponim).
- Referensi baru: `references/modul-drama-novel-eydv-2020.md`.

### Siklus 52: Modul Karya Ilmiah, Seri Penyuluhan Paragraf, & EYD V / KTSP (`800 -> 810` kaidah)

- **EYD V, KBBI & Peluluhan KTSP (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-083`..`EYD-089` (regex aktif + autofix): `objektifitas` → `objektivitas`, `subjektifitas` → `subjektivitas`, `sportifitas` → `sportivitas`, `mengkonsumsi` → `mengonsumsi`, `mempesona` → `memesona`, `berfikir` → `berpikir`, `selebriti` → `selebritas`.
- **Modul Karya Ilmiah Kelas XI (Kemendikbud, 2020) & Seri Penyuluhan Paragraf (Badan Bahasa):**
  - `KTI-005`, `KTI-006` (`[telaah]`) — ragam bahasa ilmiah denotatif-reproduktif (bebas kiasan/ambiguitas) serta ragam impersonal & konstruksi pasif objektif.
  - `PRG-003` (`[telaah]`) — kesatuan (kohesi) satu ide pokok dan kepaduan (koherensi) transisi antarkalimat per paragraf.
- Referensi baru: `references/modul-karya-ilmiah-paragraf-eydv-lanjutan.md`.

### Siklus 51: Modul Kritik & Esai, Teks Berita, dan EYD V / KBBI (`790 -> 800` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-077`..`EYD-082` (regex aktif + autofix): `otentik` → `autentik`, `nomer` → `nomor`, `suri tauladan` → `suri teladan`, `tekhnologi` → `teknologi`, `ma'af` → `maaf`, `barbekyu` → `barbeku`.
- **Modul Kemendikbud (2020):**
  - `KRT-001`, `KRT-002` (`[telaah]`) — kaidah kritik objektif berbasis bukti tekstual serta kebahasaan esai (pernyataan persuasif, verba mental, kausalitas, kata rujukan).
  - `BRT-001`, `BRT-002` (`[telaah]`) — kelengkapan unsur berita **ADIKSIMBA** (dengan keterangan waktu/tempat spesifik) serta pemisahan kalimat langsung bertanda petik, konjungsi penerang `bahwa`, dan konjungsi temporal.
- Referensi baru: `references/modul-kritik-esai-berita-eydv-2020.md`.

