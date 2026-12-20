# Changelog

Semua perubahan penting pada proyek ini dicatat di berkas ini. Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/) dan versi mengikuti [SemVer](https://semver.org/lang/id/).

Berkas ini ringkasan per rilis. Rincian per siklus — pasangan kata tiap kaidah, entri `[telaah]` per sumber, sitasi halaman, dan berkas `references/` tiap siklus — ada di berkas-berkas detail pada bagian **Detail Files** di akhir.

## Keadaan terkini

- **Versi terilis terakhir: 2.6.0 (2026-11-30)**, pada 840 kaidah.
- **Belum dirilis: siklus 56–81, 840 → 1.100 kaidah** (`data/kalke-indonesia.json`, `total_entri: 1100`), glosarium lintas bidang **214 padanan** (Teknologi 71, Bisnis 67, Linguistik 27, Jurnalistik 28, Hukum 21), **14 sub-skill** (5 strata + 9 domain), 18 preset kampus/jurnal, 9 contoh studi kasus.
- Kemampuan yang sudah ada dan masih berlaku: mesin audit deterministik + autofix, installer `humanizer-id install`, Mode AFTER (`--report`), Delivery Gate, keluaran hemat token (`Patch-Only`, `--compact`/`--only`/`--top`/`--diff`/`--extract`), audit akademik (`--cek-sitasi`, `--score`, `--json`, `--cek-miring`, `--cek-tanda-baca`), serta pembacaan `.docx` dan `.tex` tanpa dependensi tambahan.
- Pola pertumbuhan sejak 2.4.6 tetap sama: bedah sumber resmi/empiris per siklus, kaidah leksikal EYD V/KBBI menjadi regex aktif + autofix, kaidah yang butuh analisis fungsi sintaksis dicatat `[telaah]` tanpa dipola, dan tiap siklus menambah berkas rujukan di `references/`.

## [Belum dirilis]

Siklus 56–81 sesudah 2.6.0. Rincian lengkap: `CHANGELOG-DETAIL-BELUM-DIRILIS.md`.

### Ditambahkan

- **260 kaidah baru, di antaranya `EYD-114`..`EYD-320` (EYD V / KBBI, regex aktif + autofix)**, umumnya 8–24 pasangan kata takbaku → baku per siklus (mis. `mentri`→`menteri`, `tekhnik`→`teknik`, `kementrian`→`kementerian`, `kadaluarsa`/`kadaluwarsa`→`kedaluwarsa`, `musola`→`musala`, `syaikh`→`syekh`). Dua pasangan yang pada 2.4.6 sengaja tidak diaktifkan kini aktif: `lembab`→`lembap` dan `hisap`→`isap` (siklus 66–68).
- **Pemeriksa tanda baca, konjungsi, dan jenjang berangka (`--cek-tanda-baca`)** di `humanizer_id/academic.py`/`engine.py`: koma keliru sebelum `sehingga`/`bahwa` (`SUN-001`), penghubung antarkalimat tanpa koma (`JPB-001`), konjungsi korelatif ganda `Jika/Karena ..., maka ...` (`SKP-001`), dan `S1`/`S2`/`S3` kontekstual → `S-1`/`S-2`/`S-3` (`BHT-001`); terintegrasi `--json` sebagai `punctuation_conjunctions`, dengan uji 0 *false positive* pada korpus negatif dan blok kode.
- **Pemeriksa cetak miring istilah Inggris/asing (`--cek-miring`)**: `check_italic_foreign` mendeteksi istilah asing non-KBBI yang masih tegak di naskah jurnal/skripsi, melewati yang sudah `*miring*`, blok kode, `Daftar Pustaka`, dan `Abstract` berbahasa Inggris. `humanizer_id/readers.py` kini mempertahankan penanda `*italic*` dari `.docx` (`<w:i/>`) dan `.tex` (`\textit{}`/`\emph{}`).
- **Pengambil sumber baru**: `work/cari_buku.py` mengunduh PDF resmi dari API EPrints `repositori.kemendikdasmen.go.id`; `work/cari_jurnal.py` (kemudian `--title` dengan filter `title.search:`) mengunduh artikel jurnal *open-access* dari OpenAlex ke `books/jurnal/`.
- **Entri `[telaah]` dari bedah sumber**, antara lain: Seri Penyuluhan Kalimat/Paragraf Badan Bahasa (keserasian, pernalaran, ketepatan, ketuntasan); pedoman pengindonesiaan nama, UKBI, tesaurus, jurnal Dikbud, pengawasan bahasa negara, karangan khas/*feature*; modul kohesi-koherensi dan 4 buku resmi API EPrints; lalu jurnal OpenAlex bertopik morfologi, surat dinas, laporan kegiatan, penyuntingan, skripsi, diksi, gaya media sosial, bahasa jurnalistik/hukum, tanda baca, huruf kapital, dan penulisan teks. ID telaah siklus ini antara lain `SRS-001`, `PNL-001`, `TKS-001`, `KTT-001`, `PNA-001`, `SPU-001`, `TSR-001`, `PJK-001`, `PGW-001`, `FTR-001`, `KHS-001`, `BTK-001`, `MRK-001`/`002`, `IKL-001`, `PBI-001`, `MKI-003`/`004`, `JBS-001`, `JJE-001`, `JRB-001`, `PTK-001`, `KSB-001`, `KEF-001`, `TRJ-001`, `PNY-001`, `JPB-001`, `BHT-001`, `KMB-001`, `PRM-001`, `KJN-001`, `SUN-001`, `SKP-001`, `PND-001`, `DKS-001`, `NSA-001`, `MED-001`, `PKM-001`, `IMJ-001`, `LGR-001`, `WDB-001`, `VSP-001`, `ENG-001`, `SLP-001`, `UNJ-001`, `KDX-001`, `MKT-001`, `TDB-001`, `KHD-001`, `BSD-001`, `JSP-001`, `IJO-001`, dan `MNT-001`.

## [2.6.0] - 2026-11-30

Siklus 51–55, 790 → 840 kaidah. Rincian: `CHANGELOG-DETAIL-RILIS-2.6.md`.

### Ditambahkan

- **Fitur akademik** (`humanizer_id/academic.py`): `--cek-sitasi` mengaudit sitasi *in-text* terhadap `Daftar Pustaka / Referensi` (sitasi hilang, entri tak dikutip, campur `et al.` vs `dkk.`); `--score` menghitung Skor Kesiapan Akademik 0–100 beserta statistik kalimat; `--json` mengeluarkan audit, sitasi, dan skor sebagai JSON terstruktur.
- **Audit berkas Word (`.docx`) dan LaTeX (`.tex`) tanpa dependensi tambahan** (`humanizer_id/readers.py`): `.docx` diekstrak via `zipfile` + `xml.etree.ElementTree`; zona LaTeX (`\cite{}`, `\ref{}`, `$...$`, blok `equation`/`verbatim`, komentar `%`) dilindungi dengan nomor baris tetap identik. `--write` diamankan pada kedua format agar dokumen asli tidak tertimpa; `--fix --diff`, `--compact`, `--report`, dan `--extract` tetap berjalan penuh.
- **50 kaidah baru, di antaranya `EYD-077`..`EYD-113` (EYD V / KBBI)** dan entri `[telaah]` dari modul Kemendikbud 2020 serta Seri Penyuluhan: kritik/esai dan berita (`KRT-001`/`002`, `BRT-001`/`002`, unsur **ADIKSIMBA**), karya ilmiah dan paragraf (`KTI-005`/`006`, `PRG-003`), drama dan novel (`DRM-001`, `NVL-001`), anekdot dan hikayat (`ANK-001`, `HKY-001`), serta puisi dan kalimat (`PSI-001`, `KLM-001`).

## [2.5.0] - 2026-11-20

655 → 790 kaidah (siklus bedah sampai 50) dan glosarium 137 → 214 istilah. Rincian: `CHANGELOG-DETAIL-RILIS-2.5-BAGIAN-1.md` dan `CHANGELOG-DETAIL-RILIS-2.5-BAGIAN-2.md`.

### Ditambahkan

- **Mode hemat token**: format keluaran AI default **Mode Hemat Ekstrem (`Patch-Only`)** — hanya baris/kalimat yang disunting, poin konfirmasi bila ada, dan 1 baris `GATE: PASS [...]`; opsi eksplisit `Clean-Only` dan `Lengkap` bila diminta. Flag CLI `--compact` (1 baris per temuan), `--only <prio>`, `--top <N>`, `--diff` (bersama `--fix`), dan `--extract`.
- **Sub-skill domain 9 → 14** (5 strata + 9 domain): baru `humanizer-id-skripsi-kampus` (18 preset, penyakit khas draf skripsi, Simpulan vs Saran), `humanizer-id-bisnis-korporat`, `humanizer-id-jurnalistik-media`, `humanizer-id-hukum-regulasi`, `humanizer-id-surat-dinas`, `humanizer-id-teknis-it`, `humanizer-id-terjemahan-lokalisasi`, `humanizer-id-pendidikan-ajar`, dan `humanizer-id-esai-konten-digital`; tabel rute `SKILL.md`/`README.md` diselaraskan.
- **Tanda tulisan AI (`AIS-001`..`AIS-010`)** dari *Wikipedia:Signs of AI writing* (*WP:AISIGNS*) + tipografi EYD V: analisis berekor partisipial kosong, atribusi kabur, pengantar menggurui chatbot, sisa percakapan chatbot, inflasi signifikansi, paralelisme negatif formulaik, templat tantangan-prospek, em-dash berspasi ` — `, serta `[telaah]` *synonym cycling*, rentang semu, *rule of three* mekanis, daftar ber-**boldface**, *Title Case* Inggris, dan emoji di naskah formal.
- **Autofix deterministik diperluas 336 → 733 aturan** (`fix_text()` membongkar pasangan leksikal berpemisah `/`, pola dikompilasi sekali di luar loop) dengan **0 perubahan palsu** pada korpus bersih dan seluruh `contoh_benar`.
- **Glosarium lintas bidang mencapai 214 istilah** dan 3 studi kasus domain baru di `examples/` (surat dinas korporat, artikel jurnalistik opini, ringkasan hukum regulasi; total 9 contoh, reduksi temuan 100%).
- **Bedah sumber per siklus** yang menghasilkan kaidah aktif dan `[telaah]`, antara lain: EYD V 2022 lengkap dan Seri Penyuluhan Ejaan v2 (`EYD-065`..`EYD-076`), TBBBI Edisi IV (`TBB-032`..`TBB-036`), Winarti dkk. 2009 terbitan ilmiah Kalimantan Timur (`TMS-037`..`TMS-046`), Mustakim 2019 (`TMS-035`/`036`), Rusbiyantoro dkk. 2009 (`TMS-030`..`TMS-034`), Baharman penyerapan/pemadanan istilah (`TMS-047`/`048`), jurnal empiris skripsi/BIPA (`JSK-007`..`JSK-018`), *Tata Naskah Dinas* 2025 (`DIN-010`), surat dinas Sriyanto 2018 (`DIN-011`..`DIN-014`), *Pedoman Penyuntingan Naskah Cerita Anak* 2023/2024 (`PPN-001`..`PPN-005`), *Juknis Bahasa Hukum* 2022 dan *Menjadi Jurnalis Milenial* 2021, *Pengindonesiaan Kata & Ungkapan Asing* Ed. 2 dan sintaksis Arifin 1996, *Bahan Ajar Pengayaan* 2017 (`UKB-001`..`UKB-006`), serta modul SMA Kemendikbud 2020 (karya ilmiah, proposal, makalah, surat lamaran, editorial, eksposisi, prosedur, eksplanasi, resensi, negosiasi, ceramah, opini, LHO, debat, biografi, sejarah, pidato persuasif, tabel/grafik).

### Keputusan yang masih mengikat dari rentang ini

- Kasus yang menuntut analisis fungsi sintaksis sengaja tidak dipola dan dicatat `[telaah]`, misalnya subjek berkata depan, kesejajaran deret perincian, koma serial sebelum `dan` (pilihan penulis menurut EYD V), dan singkatan gelar tanpa titik (diperbolehkan EYD V).
- `KPT-009` (`kerjasama`) sengaja tanpa matcher `CUSTOM_RULES` karena sudah dilaporkan mesin kata tidak baku di `engine.py`; blok baru hanya menggandakan laporan. Prinsip yang sama: sebelum menambah matcher, periksa matcher lama yang komentarnya tidak menyebut ID kaidah — kesan “tanpa matcher” pernah keliru untuk `BPK-007`/`008`/`009` dan berujung blok duplikat yang harus dihapus.
- Frasa pendek lazim naskah hukum (`sesuai undang-undang`, `sesuai jadwal`) sengaja dibiarkan pada `BPK-005` dan dicatat `[telaah]`.

## [2.4.6] - 2026-11-17

618 → 655 kaidah. Rincian: `CHANGELOG-DETAIL-RILIS-2.4-KE-BAWAH.md`.

### Ditambahkan

- Kaidah dari *Buku Praktis Bahasa Indonesia* Badan Bahasa (`BPBI-001`..`BPBI-007`), *Taktis Menyunting* BRIN 2019 (`TMS-001`..`TMS-014`: ejaan serapan, bentuk terikat, gabungan kata padu, kelewahan, partikel `pun`, angka `-an`, tanda baca, konjungsi korelatif), Winarti dkk. 2009 (`TBI-001`), Zaim 2018 dan Sihombing dkk. 2024 (`TMS-015`/`016`), Rahman BRIN 2022 (`TMS-017`..`TMS-019`), dan Mustakim 2016 (`TMS-020`..`TMS-028`, termasuk lima kaidah surat dinas), ditutup `TMS-029` (pembanding `lebih/kurang ... daripada`) dari Mustakim 2019. Ekstrak referensi verbatim BPBI tersimpan di `references/bpbi-*.md` (id.wikisource.org, domain publik UU No. 28/2014).

### Diperbaiki

- **Kontradiksi `CX11-002`**: saran `namun demikian` sebagai bentuk benar diganti `meskipun demikian` / cukup `namun`, sesuai Buku Praktis 1 dan `PT-001`; `PT-001` diperkaya sitasi sumber kedua.
- `NIP` dikeluarkan dari pola `MBI-004` karena NIP pada blok tanda tangan surat resmi bukan data responden.

### Sengaja tidak diaktifkan

- `baud`→`baut` (sah sebagai satuan laju data) dan `sutra`→`sutera` (sah dalam konteks akademik/keagamaan); `himbau`→`imbau` (kontroversial dalam pemakaian modern; bentuk `himbauan`/`menghimbau` tetap tertangkap kaidah lain). `lembab`→`lembap` dan `hisap`→`isap` semula juga ditahan, tetapi diaktifkan pada siklus 66–68 — lihat bagian Belum dirilis.
- Pasangan BPBI2: `relawan`→`sukarelawan` (KBBI V sudah memuat `relawan`), `para hadirin` (dinilai tidak mubazir), `kurban`/`korban` (beda makna), serta `elit`/`elite`, `bonafid`/`bonafide`, `faksimil`/`faksimile` (pelafalan, *false-positive* tinggi). Pembahasan “majas vs gaya bahasa” hanya telaah terminologis, bukan matcher. Bentuk yang sudah aktif di kaidah lain tidak diduplikasi.

## [2.4.5] — 2026-11-17

### Diperbaiki

- **6 kaidah sufiks asing diturunkan ke `[telaah]`** (`TII-010`..`TII-014`, `TII-016`): pola *-ization, -logy, -ity, -ism, hyper-/poly-* rawan salah tangkap pada kata Indonesia (mis. *Laboratorium*); `CUSTOM_RULES` matinya dihapus.
- **Matcher `TII-015`** (lambang satuan salah kapital) dibuat case-sensitive: menangkap *5 Newton*, *3 Kg*, *10 KM* tanpa salah tangkap lambang SI baku *N, J, W, kg, km, MB, GB*.
- **Konsol Windows UTF-8**: `main()` memaksa `stdout`/`stderr` ber-encoding UTF-8 agar panah/simbol laporan tidak menggagalkan audit di tengah jalan.
- Angka kaidah terhitung ulang: **611 → 618** (582 aktif + 36 telaah).

## [2.4.4] — 2026-11-17

### Ditambahkan

- **12 kaidah penyerapan istilah PUPI** (Kepmendiknas 146/U/2004): `PUPI-002`..`PUPI-009` bentuk serapan leksikal (*frekwensi, subyektif, propinsi, komplek, jaman, kaedah, managemen, ekstrim*) dan `PUPI-010`..`PUPI-013` bentuk terikat (*pra-, ekstra-, anti-, multi-*), dengan ekstrak verbatim `references/pupi-2004-kepmendiknas146.md`.

### Catatan rilis

- Versi 2.4.1–2.4.3 tidak tercatat terpisah; ketiganya berisi integrasi EYD V, EYD 1987, dan PUEBI 2015 (kaidah `EYD-058`..`EYD-064`).

## [2.4.0] — 2026-11-17

### Ditambahkan

- **Installer `humanizer-id install`** — menyalin `SKILL.md`, `skills/`, `scripts/`, `humanizer_id/`, dan `data/` ke folder agen AI (Hermes Agent, Claude Code, Google Antigravity); deteksi target otomatis, `--target` memilih satu, `--with-references` menyertakan `references/`.
- **Test konsistensi versi** — pytest memastikan `pyproject.toml`, `__init__.py`, `SKILL.md` induk, sub-skill, dan `uv.lock` selalu seversi.

## [2.3.1] — 2026-11-17

### Diperbaiki

- Deskripsi paket (README) di PyPI dan rujukan eksternal yang tidak relevan dihapus.
- 75 blok sub-skill dinormalisasi ke format entri **Pola → Perbaikan → Sebab** dengan sitasi halaman.

## [2.3.0] — 2026-11-17

### Ditambahkan

- **Mode AFTER — audit bernomor** (`--report`): temuan bernomor `humanizer/audit-NNN-YYYY-MM-DD.md` tanpa menyunting naskah; eksekusi hanya nomor yang disetujui. Generator laporan markdown `humanizer_id/report.py` dengan prioritas HIGH/MEDIUM/LOW.

## [2.2.0] — 2026-11-16

### Ditambahkan

- **Delivery Gate** PASS/FAIL dan Checklist Editorial pada `SKILL.md`.
- Konvensi entri kaidah Pola → Perbaikan → Sebab.

## [2.1.0] — 2026-11-16

### Diubah

- `SKILL.md` monolitik (~113 KB) dipecah menjadi induk ~195 baris + 5 sub-skill on-demand (ejaan-morfologi, sintaksis, diksi-istilah, wacana-retorika, naskah-resmi).

## [2.0.0] — 2026-11-15

### Ditambahkan

- 592 kaidah preskriptif total (integrasi pedoman jurnal Dikbud, surat-menyurat Pusat Bahasa, modul jurnalistik).

## Sebelum 2.0.0

Riwayat v1.x (mesin audit deterministik, autofix, glosarium lintas bidang) tersedia di [Releases](https://github.com/apissaj/humanizer-id/releases).

## Detail Files

- `CHANGELOG-DETAIL-BELUM-DIRILIS.md` — arsip verbatim rincian siklus 56–81 yang belum dirilis (840 → 1.100 kaidah): pasangan EYD V/KBBI per siklus, entri `[telaah]` per sumber bedah, dan berkas `references/` tiap siklus. Buka dengan `muse.read` bila menelusuri asal satu kaidah/ID atau sumber pada pekerjaan sesudah 2.6.0.
- `CHANGELOG-DETAIL-RILIS-2.6.md` — arsip verbatim rincian rilis 2.6.0 (siklus 51–55): pasangan kata per kaidah, ID aturan, dan sitasi halaman sumber. Buka dengan `muse.read` bila menelusuri asal satu kaidah/ID pada rilis itu.
- `CHANGELOG-DETAIL-RILIS-2.5-BAGIAN-1.md` — arsip verbatim paruh akhir 2.5.0 (740 → 790 kaidah): mode hemat token, tanda tulisan AI, sub-skill, dan autofix. Buka dengan `muse.read` bila menelusuri asal satu kaidah/ID pada rentang itu.
- `CHANGELOG-DETAIL-RILIS-2.5-BAGIAN-2.md` — arsip verbatim paruh awal 2.5.0 (657 → 740 kaidah): bedah sumber per siklus beserta ID aturan dan sitasi halaman. Buka dengan `muse.read` bila menelusuri asal satu kaidah/ID pada rentang itu.
- `CHANGELOG-DETAIL-RILIS-2.4-KE-BAWAH.md` — arsip verbatim rincian 2.4.6 turun ke sebelum 2.0.0: pasangan kata per kaidah, keputusan tidak-mengaktifkan, koreksi kontradiksi, dan sitasi halaman sumber. Buka dengan `muse.read` bila menelusuri asal satu kaidah/ID pada rilis lama.
