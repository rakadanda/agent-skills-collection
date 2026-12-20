# Changelog — Detail Belum Dirilis (arsip siklus 56–81)

Arsip verbatim rincian per siklus yang diringkas di `CHANGELOG.md`: pasangan EYD V/KBBI per siklus, entri `[telaah]` per sumber, dan berkas `references/` tiap siklus. Buka berkas ini bila perlu menelusuri asal satu kaidah, ID aturan, atau sumber bedah tertentu pada pekerjaan yang belum dirilis sesudah 2.6.0 (840 → 1.100 kaidah). Angka kaidah di tiap judul siklus adalah angka pada saat siklus itu dikerjakan; angka terkini ada di `CHANGELOG.md` bagian Keadaan terkini.

## [Belum dirilis]

### Siklus 79–81: Jurnal OpenAlex (`Tanda Baca`, `Huruf Kapital`, `Penulisan Teks`) & EYD V / KBBI (`1.070 -> 1.100` kaidah)

- **Pengambil Jurnal OpenAlex (`work/cari_jurnal.py --title`):** mengunduh 8 PDF baru ke `books/jurnal/` bertopik *kesalahan sintaksis*, *kesalahan tanda baca*, dan *penggunaan huruf kapital*, serta membedah 2 PDF pengembangan bahan ajar & penulisan deskripsi yang tersisa.
- **EYD V & KBBI (`EYD-297`..`EYD-320`, 24 regex aktif + autofix):** `abadiat`→`abadiah`, `biskop`→`uskup`, `cegas`→`cergas`, `cingcau`→`cincau`, `cowek`→`cobek`, `emrat`→`embrat`, `gemelai`→`gemulai`, `guntai`→`gontai`, `kadaluwarsa`→`kedaluwarsa`, `kokoh`→`kukuh`, `kriterium`→`kriteria`, `mandur`→`mandor`, `mateng`→`matang`, `milioner`→`miliuner`, `musola`→`musala`, `nakoda`→`nakhoda`, `sekering`→`sekring`, `selender`→`silinder`, `spakbor`→`sepatbor`, `sakaratulmaut`→`sakratulmaut`, `syaikh`→`syekh`, `tekebur`→`takabur`, `tembekar`→`tembikar`, `tengkolak`→`tengkulak`.
- **Bedah Jurnal OpenAlex (`[telaah]`, +6 entri):**
  - `TDB-001` (*Diskursus* 2020) — pembalikan tanda titik/koma, tanda hubung, serta kosakata baku (`salat`, `musala`).
  - `KHD-001` (*KOHESI* 2022) — pemenggalan titik sebelum konjungsi/tahun, koma setelah `karena,`, reduplikasi `*xx/*2x`, serta petik/tanda seru nonfungsional.
  - `BSD-001` (*Basicedu* 2022) — koma penghubung antarkalimat, koma anak-induk kalimat, kapitalisasi hari/geografi/orang, dan kata ulang berhubung.
  - `JSP-001` (*JISIP* 2022) — kapitalisasi nama orang/instansi/geografi/bulan, pembersihan kapitalisasi liar, titik akhir, dan koma keterangan.
  - `IJO-001` (*IJOEE* 2019 & *JTLR* 2020) — kapitalisasi tengah kalimat & nama diri/tempat/lembaga serta tanda titik-koma keterangan waktu.
  - `MNT-001` (*JINoP* 2017 & *Basicedu* 2022) — struktur lintas genre teks, pengamatan indrawi pramenulisan, dan verifikasi pascapenulisan.
- Referensi baru: `references/batch-openalex-siklus-79-81.md`.

### Siklus 78: Penuntasan Sisa Koleksi `books/` (UNJA, KD 3.16 Puisi, Diklat PTK) & EYD V / KBBI (`1.060 -> 1.070` kaidah)

- **EYD V & KBBI (`EYD-290`..`EYD-296`, 7 regex aktif + autofix):** `rematisme`→`rematik`, `sekema`→`skema`, `selederi`→`seledri`, `sensur`→`sensor`, `sentimentil`→`sentimental`, `teraweh`→`tarawih`, `tragik`→`tragis`.
- **Bedah Sisa 3 Buku/Modul (`[telaah]`, +3 entri):**
  - `UNJ-001` (*Materi Kuliah Bahasa Indonesia untuk Perguruan Tinggi*, UNJA) — keutuhan alinea minimal 2 kalimat, larangan `dll.` dan `yang` sebelum predikat, urutan `aspek+agen+verba`, serta *Prakata* vs *Kata Pengantar*.
  - `KDX-001` (*Mendalami Puisi Kelas X KD 3.16*, Kemendikbud 2020) — pemisahan *suasana*, *tema*, dan *makna/amanat* beserta bukti larik serta penjedaan `/` & `//`.
  - `MKT-001` (*Modul Diklat KTI/PTK*, Pusdiklat Pegawai Kemendikbud) — 6 unsur judul PTK, abstrak 1 paragraf, kalimat tunggal langsung-positif, ejaan (*sistematika*, *teknik*, *praktik*), dan daftar pustaka alfabetis.
- Referensi baru: `references/sisa-buku-modul-siklus-78.md`.

### Siklus 75–77: Jurnal OpenAlex (`Morfologi`, `Surat Dinas`, `Laporan Kegiatan`, `Penyuntingan`) & EYD V / KBBI (`1.030 -> 1.060` kaidah)

- **Pengambil Jurnal OpenAlex (`work/cari_jurnal.py --title`):** mengunduh 7 PDF baru ke `books/jurnal/` bertopik *kesalahan morfologi* dan *bahasa surat dinas*, serta membedah 3 PDF laporan kegiatan, pendampingan penyuntingan, dan perlindungan bahasa daerah yang belum digarap.
- **EYD V & KBBI (`EYD-266`..`EYD-289`, 24 regex aktif + autofix):** `aritmatika`→`aritmetika`, `baligh`→`balig`, `batalyon`→`batalion`, `berangkas`→`brankas`, `bernafas`→`bernapas`, `cencurut`→`celurut`, `diktatur`→`diktator`, `ghaib`→`gaib`, `kopor`→`koper`, `korden`→`gorden`, `lantera`→`lentera`, `madarat`→`mudarat`, `mandiang`→`mendiang`, `masgul`→`masygul`, `mentua`→`mertua`, `nesan`→`nisan`, `risih`→`risi`, `ritmik`→`ritmis`, `salawat`→`selawat`, `sarakah`→`serakah`, `sudagar`→`saudagar`, `telenan`→`talenan`, `tengkurup`→`tengkurap`, `tentera`→`tentara`.
- **Bedah Jurnal OpenAlex (`[telaah]`, +6 entri):**
  - `IMJ-001` (*Imajeri* 2020 & *Al-Lahjah* 2023) — pelesapan prefiks `meN-`/`ber-` berita daring, peluluhan `memublikasikan`, salah alomorf *berkerja*→*bekerja*, dan sufiks lisan *-in*.
  - `LGR-001` (*Lingua Rima* 2021 & *Silampari Bisa* 2022) — kata takbaku fonologis baliho (*baso*, *telor*, *coklat*, *duren*, *jl*) dan penyingkatan morf nasal media sosial (*ngetik*, *nyari*).
  - `WDB-001` (*Widyabastra* 2020) — kesalahan ejaan, diksi, keparalelan, kehematan, dan kelogisan pada surat dinas kantor kecamatan.
  - `VSP-001` (*Visipena* 2017 & *JIM* 2021) — tanda baca rincian/tanggal (`Senin/12`→`Senin, 12`), pemisahan *kerja sama*/*terima kasih*, dan frasa surat keterangan.
  - `ENG-001` (*Enggang* 2022) — kalimat efektif & ejaan laporan kegiatan (prefiks *di Laksanakan*, kalke *yang mana*, titik koma `Nomor;`).
  - `SLP-001` (*SELAPARANG* 2022 & *Kertha Patrika* 2018) — prioritas penyuntingan kalimat berjenjang (*aspek+agen+verba*, konjungsi korelatif) dan pelestarian istilah daerah dalam naskah resmi.
- Referensi baru: `references/batch-openalex-siklus-75-77.md`.

### Pemeriksa Tanda Baca, Konjungsi, & Jenjang Berangka (`--cek-tanda-baca`)

- **`humanizer_id/academic.py`, `humanizer_id/engine.py`, & `humanizer_id/__init__.py`:** menambahkan `check_punctuation_conjunctions`, `format_punctuation_report`, dan flag CLI **`--cek-tanda-baca`** (terintegrasi dengan `--json` sebagai `punctuation_conjunctions`) untuk mendeteksi koma keliru sebelum `sehingga`/`bahwa` (`SUN-001`), penghubung antarkalimat tanpa koma (`Oleh karena itu`, `Oleh sebab itu`, `Selain itu`, `Namun` — `JPB-001`), konjungsi korelatif ganda (`Jika/Apabila/Karena ..., maka ...` — `SKP-001`), serta jenjang pendidikan tanpa tanda hubung (`S1`/`S2`/`S3` kontekstual → `S-1`/`S-2`/`S-3` — `BHT-001`).
- **`tests/test_punctuation_conjunctions.py`:** menambahkan 5 pengujian unit dan integrasi CLI (termasuk uji 0 *false positive* pada `tests/corpus_negative.json` dan blok kode).

### Siklus 72–74: Jurnal OpenAlex (`Skripsi`, `Diksi`, `Gaya Media Sosial`, `Bahasa Jurnalistik`) & EYD V / KBBI (`1.000 -> 1.030` kaidah)

- **Pengambil Jurnal OpenAlex (`work/cari_jurnal.py --title`):** mengunduh 10 PDF baru ke `books/jurnal/` bertopik *kesalahan berbahasa pada skripsi*, *kesalahan diksi*, *bahasa jurnalistik*, dan *bahasa hukum*, serta membedah 4 PDF media sosial & berita yang sudah diunduh sebelumnya.
- **EYD V & KBBI (`EYD-242`..`EYD-265`, 24 regex aktif + autofix):** `aqad`→`akad`, `atsiri`→`asiri`, `cecok`→`cekcok`, `cengkerma`→`cengkerama`, `erotis`→`erotik`, `fundasi`→`fundamen`, `gingsi`→`gengsi`, `gurila`→`gorila`, `indera`→`indra`, `kangguru`→`kanguru`, `kapilah`→`kafilah`, `korsi`→`kursi`, `losin`→`lusin`, `milyun`→`miliun`, `muhallaf`→`mualaf`, `nekel`→`nikel`, `rangsum`→`ransum`, `sahadat`→`syahadat`, `sentiasa`→`senantiasa`, `sirup`→`sirop`, `sorgawi`→`surgawi`, `syaitan`→`setan`, `taubat`→`tobat`, `temasya`→`tamasya`.
- **Bedah Jurnal OpenAlex (`[telaah]`, +6 entri):**
  - `SKP-001` (UMS 2013 & *IRJE* 2024) — kata takbaku, serapan mentah (*literature*), bentuk terikat terpisah (*pra survey*, *non formal*), huruf kecil setelah titik, dan *Karena ..., maka ...* pada skripsi.
  - `PND-001` (*PENDISTRA* 2024) — 132 kesalahan sintaksis frasa & kalimat pada skripsi mahasiswa.
  - `DKS-001` (*KREDO* 2018 & *JRPP* 2021) — kolokasi verba-objek, kesejajaran kelas kata, peluluhan *memublikasikan*, hukum DM, dan reduplikasi pleonastis.
  - `NSA-001` (*NUSA* 2020 & *Serunai* 2019) — pembersihan gaya bahasa media sosial (ejaan alay/gaul, afiksasi lisan, serapan salah *eforia*/*jenset*, kapitalisasi acak, campur kode).
  - `MED-001` (*Diksatrasia* 2017 & *Jurnal Ilmu Komunikasi* 2015) — lima ciri bahasa jurnalistik & kepatutan EYD/kalimat efektif berita langsung daring tanpa *dan* di awal kalimat.
  - `PKM-001` (*PIKMA* 2021 & *EDULEC* 2022) — penyimpangan berita hukum kriminal dan diksi semantik serta ejaan tajuk rencana.
- Referensi baru: `references/batch-openalex-siklus-72-74.md`.

### Siklus 69–71: Jurnal OpenAlex (`JP-BSI`, `Bahtera Indonesia`, `KEMBARA`, `PARAMASASTRA`, Kunjana Rahardi) & EYD V / KBBI (`970 -> 1.000` kaidah)

- **Pengambil Jurnal OpenAlex (`work/cari_jurnal.py --title`):** mengunduh 10 PDF jurnal kebahasaan, ejaan, interferensi bahasa, dan penyuntingan ke `books/jurnal/`.
- **EYD V & KBBI (`EYD-218`..`EYD-241`, 24 regex aktif + autofix):** `alpokat`→`avokad`, `bonyor`→`bonyok`, `cinteng`→`centeng`, `dhaif`→`daif`, `eksportir`→`pengekspor`, `fardhu`→`fardu`, `ghibah`→`gibah`, `gurinda`→`gerinda`, `hilap`→`khilaf`, `kempes`→`kempis`, `korum`→`kuorum`, `lembik`→`lembek`, `mampet`→`mampat`, `mupakat`→`mufakat`, `musykil`→`muskil`, `nadar`→`nazar`, `rangsel`→`ransel`, `sepion`→`spion`, `sungsum`→`sumsum`, `switer`→`sweter`, `telegrap`→`telegraf`, `terompet`→`trompet`, `upuk`→`ufuk`, `zohor`→`zuhur`.
- **Bedah Jurnal & Monograf OpenAlex (`[telaah]`, +6 entri):**
  - `JPB-001` (*JP-BSI*, 2019) — 247 kesalahan PUEBI pada makalah & laporan praktikum mahasiswa IT (`di-`/`ke`/`antar-`, `Tabel 1.`, `di-hack`, *big data*, *ijin*→*izin*).
  - `BHT-001` (*Bahtera Indonesia*, 2019 & 2020) — kesalahan ejaan media daring (*Detikcom*) & makalah mahasiswa (`S-1`, gelar `dr. ... Sp.P(K)`, `pukul`, `non-`, angka awal kalimat, `di` vs `di-`).
  - `KMB-001` (*KEMBARA*, 2022) — 211 kesalahan tulis peserta LPDP pada tataran sintaksis 67%, ejaan 21%, dan morfologi 12%.
  - `PRM-001` (*PARAMASASTRA*, 2021) — pembedaan interferensi vs integrasi bahasa dengan tolok ukur kamus KBBI & EYD V.
  - `KJN-001` (Kunjana Rahardi, 2009) — penyuntingan terpadu (kata, diksi denotasi-konotasi, kalimat, paragraf, ejaan) tanpa pemangkasan mekanis.
  - `SUN-001` (*Bahtera Indonesia*, 2025) — kesalahan pracetak penerbitan buku, koma sebelum *sehingga/karena/maka/bahwa* vs *tetapi/padahal*, dan pemiringan istilah asing.
- Referensi baru: `references/batch-openalex-siklus-69-71.md`.

### Siklus 66–68: Jurnal Kebahasaan OpenAlex (`--title`), Sisa `books/` (BRIN & Badan Bahasa), & EYD V / KBBI (`940 -> 970` kaidah)

- **Pengambil Jurnal Presisi (`work/cari_jurnal.py --title`):** menambahkan filter `title.search:` dan mengunduh 8 artikel jurnal linguistik, analisis kesalahan berbahasa, kalimat efektif, serta kohesi-koherensi ke `books/jurnal/`.
- **EYD V & KBBI (`EYD-194`..`EYD-217`, 24 regex aktif + autofix):** `adzab`→`azab`, `anduk`→`handuk`, `catet`→`catat`, `congkel`→`cungkil`, `enjim`→`enzim`, `gangsing`→`gasing`, `geranat`→`granat`, `gonceng`→`bonceng`, `hisap`→`isap`, `inkar`→`ingkar`, `kapling`→`kaveling`, `kastil`→`kastel`, `lembab`→`lembap`, `lazat`→`lezat`, `marmut`→`marmot`, `nenas`→`nanas`, `rekaat`→`rakaat`, `rituil`→`ritual`, `sepora`→`spora`, `seteker`→`steker`, `setoples`→`stoples`, `tauge`→`taoge`, `trenggiling`→`tenggiling`, `ustad`→`ustaz`.
- **Bedah Jurnal OpenAlex & Sisa `books/` (`[telaah]`, +6 entri):**
  - `JRB-001` (`Jurnal Jurribah`, 2022) — interferensi kata daerah/gaul/singkatan lisan dalam prosa, pemenggalan konjungsi *karena*, serta koma sapaan dan petik dialog.
  - `PTK-001` (*Penelitian Tindakan Kelas*, Mu'alimin 2014) — laras akademik PTK tanpa pronomina orang pertama (*kita/kami/saya*) dan konjungsi awal kalimat, serta keselarasan judul, rumusan masalah, dan simpulan.
  - `KSB-001` (*Jurnal Edukasi* 2017 & *PENDAGOGIA* 2021) — ketertiban kapital/tanda baca, kata ulang berhubung, keserasian diksi, verba bersinonim mubazir, dan rujukan antarkalimat.
  - `KEF-001` (*Jurnal Gramatika* 2015, *Education Journal* 2023, & *Jurnal Kredo* 2019) — pemadatan redundansi, perbaikan fragmen tanpa predikat, penghubung baku, dan larangan paragraf satu kalimat.
  - `TRJ-001` (*Hukum dalam Teroka Linguistik*, BRIN 2023) — keterbacaan teks hukum, penghindaran konjungsi ganda *jika ... maka*, kepatuhan ejaan, dan klaim produk realistis.
  - `PNY-001` (*Pedoman Penyuntingan Naskah Cerita Anak* 2023/2024 & *Juknis KKLP Pembinaan dan Bahasa Hukum* 2022) — onomatope Indonesia dan batas 3 kali pengulangan, monolog batin bertanda petik, pemiringan kata sulit catatan kaki, pronomina *ia*/*mereka* noninsan, serta kelengkapan klausa partisipial.
- Referensi baru: `references/batch-jurnal-books-siklus-66-68.md`.

### Siklus 65: Jurnal Kebahasaan OpenAlex (`Jurnal Bindo Sastra`, `Jotika Journal in Education`) & EYD V / KBBI (`930 -> 940` kaidah)

- **Pengambil Jurnal via OpenAlex API (`work/cari_jurnal.py`):** mengunduh 7 artikel jurnal kebahasaan Indonesia *open-access* ke `books/jurnal/`.
- **EYD V & KBBI (`EYD-186`..`EYD-193`, 8 regex aktif + autofix):** `anoda`→`anode`, `aqidah`→`akidah`, `kasiat`→`khasiat`, `magnit`→`magnet`, `milyuner`→`miliuner`, `saklar`→`sakelar`, `sepanduk`→`spanduk`, `tarip`→`tarif`.
- **Jurnal Kebahasaan OpenAlex:**
  - `JBS-001` (`[telaah]`) — ejaan berita, pembersihan metafora klise (*si jago merah*→*api*), serta kontaminasi atribusi (*Menurut X mengatakan...*) (`Jurnal Bindo Sastra`, 2018, hlm. 222–223).
  - `JJE-001` (`[telaah]`) — keselarasan bahasa yang baik & benar pada karya ilmiah perguruan tinggi tanpa bahasa gaul (`Jotika Journal in Education`, 2023, hlm. 60, 62–64).
- Referensi baru: `references/jurnal-openalex-bindo-jotika-eydv.md`.

### Pemeriksa Cetak Miring Istilah Inggris/Asing (`--cek-miring`) & Pelestarian *Italic* `.docx`/`.tex`

- **`humanizer_id/readers.py`:** mempertahankan penanda `*italic*` saat mengekstrak `.docx` (`<w:i/>`) dan `.tex` (`\textit{...}` / `\emph{...}`).
- **`humanizer_id/academic.py` & `humanizer_id/engine.py`:** menambahkan `check_italic_foreign` dan flag CLI **`--cek-miring`** (terintegrasi dengan `--json`) untuk mendeteksi istilah bahasa Inggris/asing non-KBBI di naskah jurnal/skripsi yang masih ditulis tegak, sambil melewati istilah yang sudah `*miring*`, blok kode, `Daftar Pustaka`, dan bagian `Abstract` berbahasa Inggris.
- **`skills/humanizer-id-skripsi-kampus/SKILL.md`:** menambahkan kewajiban cetak miring (*italic*) istilah Inggris/asing di artikel jurnal & skripsi.
- Pengujian baru di `tests/test_italic_check.py`.

### Batch Besar Siklus 62–64: 4 Buku Resmi API EPrints & 24 Kaidah EYD V / KBBI (`900 -> 930` kaidah)

- **EYD V & KBBI (`EYD-162`..`EYD-185`, 24 regex aktif + autofix):**
  - Siklus 62 (A–G): `absorbsi`→`absorpsi`, `afdol`→`afdal`, `aktuil`→`aktual`, `ampibi`→`amfibi`, `amuba`→`ameba`, `cicak`→`cecak`, `donatir`→`donator`, `enersi`→`energi`.
  - Siklus 63 (H–N): `hipnose`→`hipnosis`, `ihtiar`→`ikhtiar`, `influensa`→`influenza`, `kawatir`→`khawatir`, `kongkret`→`konkret`, `ligitimasi`→`legitimasi`, `mujizat`→`mukjizat`, `napsu`→`nafsu`.
  - Siklus 64 (O–Z): `rokhani`→`rohani`, `samudera`→`samudra`, `sariawan`→`seriawan`, `sunnah`→`sunah`, `terlentang`→`telentang`, `tipes`→`tifus`, `tribulan`→`triwulan`, `vulkanisir`→`vulkanisasi`.
- **6 Kaidah Telaah Editorial dari 4 Buku Resmi API EPrints (`repo_15968`, `repo_3316`, `repo_10463`, `repo_21898`):**
  - `MRK-001`, `MRK-002`: deiksis `itu` vs `ini`, larangan koma S-P & `karena` ganda, preposisi frekuensi, `mendengarkan` & sufiks `-i`, `rumah indekos`, ejaan nama virus nonbinomial (*Bahan Ajar Pengayaan Bahasa Indonesia*, Badan Bahasa 2017).
  - `IKL-001`, `PBI-001`: 4 syarat diksi iklan media cetak (*Pusat Bahasa* 2006) serta cetak miring istilah asing/daerah & keutuhan S-P publikasi insidental ruang publik (*KBI XI* 2018).
  - `MKI-003`, `MKI-004`: landasan data/teori pada pembahasan & simpulan pemaknaan, serta format alfabetis 5 unsur daftar pustaka (*Modul Karya Ilmiah Kelas XI*, Kemendikbud 2020).
- Seluruh 30 kaidah tersinkron penuh ke `skills/*/SKILL.md`; rujukan baru di `references/batch-api-siklus-62-64.md`.

### Siklus 61: Modul Kohesi & Koherensi (via API EPrints Kemendikdasmen) & EYD V / KBBI (`890 -> 900` kaidah)

- **Pengambil Buku via API (`work/cari_buku.py`):** menambahkan utilitas pencari dan pengunduh PDF resmi dari API EPrints `repositori.kemendikdasmen.go.id` (mengunduh `repo_20200` dan `repo_15968` ke `books/`).
- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-154`..`EYD-161` (regex aktif + autofix): `alenia` → `alinea`, `antene` → `antena`, `artifak` → `artefak`, `blanko` → `blangko`, `filosof` → `filsuf`, `jenasah` → `jenazah`, `sentausa` → `sentosa`, `sorga` → `surga`.
- **Modul SMA Kelas XII Kemendikbud (2020, `repo_20200`):**
  - `KHS-001` (`[telaah]`) — kohesi-koherensi paragraf artikel ilmiah dan pelengkapan kalimat fragmen tanpa subjek (hlm. 13–25).
  - `BTK-001` (`[telaah]`) — tanda hubung pada afiksasi singkatan kapital (`mem-PHK-an`), jamak ganda (`*para ibu-ibu`), dan ragam lisan (`temen-temen` → `teman-teman`) (hlm. 19–21).
- Referensi baru: `references/modul-kohesi-koherensi-api-2020.md`.

### Siklus 60: Pengawasan Bahasa Negara, Karangan Khas (*Feature*), & EYD V / KBBI (`880 -> 890` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-146`..`EYD-153` (regex aktif + autofix): `bolpen` → `bolpoin`, `ekspress` → `ekspres`, `kemaren` → `kemarin`, `kuwalahan` → `kewalahan`, `mangkok` → `mangkuk`, `rapih` → `rapi`, `seprei` → `seprai`, `trilyun` → `triliun`.
- **Badan Bahasa (2023) & Kemendikdasmen (2025):**
  - `PGW-001` (`[telaah]`) — pengutamaan bahasa negara di atas/depan bahasa daerah (pelengkap) dan bahasa asing (penyerta) serta 11 aspek pengawasan dokumen resmi (`Tata Cara Pengawasan Bahasa Indonesia`, 2023, hlm. 15, 23, 32).
  - `FTR-001` (`[telaah]`) — kaidah struktur & etika karangan khas/*feature* (`judul -> lead -> bridge -> body -> punch`, bebas stereotipe/SARA, perlindungan data pribadi; `Panduan Guru Bahasa Indonesia Tingkat Lanjut Kelas XII`, 2025, hlm. 228–237).
- Referensi baru: `references/pengawasan-bahasa-feature-eydv.md`.

### Siklus 59: Tesaurus Pusat Bahasa, Pedoman Jurnal Dikbud, & EYD V / KBBI (`870 -> 880` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-138`..`EYD-145` (regex aktif + autofix): `akherat` → `akhirat`, `biskwit` → `biskuit`, `ceritera` → `cerita`, `giji` → `gizi`, `isteri` → `istri`, `kedele` → `kedelai`, `kendor` → `kendur`, `mantera` → `mantra`.
- **Pedoman Pusat/Balitbang Kemendikbud:**
  - `TSR-001` (`[telaah]`) — penyaringan label ragam (`cak`/`ki`) dan relasi hipernim-hiponim dalam variasi sinonim (`Tesaurus Bahasa Indonesia Pusat Bahasa`, 2008, hlm. vii, xi–xii).
  - `PJK-001` (`[telaah]`) — anatomi artikel jurnal (judul ≤14 kata, penulis tanpa gelar, abstrak 150–200 kata steril sitasi/rumus, simpulan menjawab rumusan masalah; `Pedoman Penulisan Artikel Jurnal Pendidikan dan Kebudayaan`, hlm. 1–4).
- Referensi baru: `references/tesaurus-jurnal-dikbud-eydv.md`.

### Siklus 58: Pedoman Pengindonesiaan Nama, Seri Pelatihan UKBI Ed. 2, & EYD V / KBBI (`860 -> 870` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-130`..`EYD-137` (regex aktif + autofix): `adpokat` → `advokat`, `ambulan` → `ambulans`, `disain` → `desain`, `higenis` → `higienis`, `rejim` → `rezim`, `tahayul` → `takhayul`, `tropi` → `trofi`, `varitas` → `varietas`.
- **Pedoman Pusat/Badan Bahasa:**
  - `PNA-001` (`[telaah]`) — tata letak dwibahasa (Indonesia di atas asing), jenjang sumber penamaan, dan hukum DM badan usaha/kawasan (`Pedoman Pengindonesiaan Nama dan Kata Asing`, 1995, hlm. 4–10).
  - `SPU-001` (`[telaah]`) — pencegahan *dangling modifier* pada anak kalimat pembuka dan kesejajaran kelas kata perincian koordinatif (`Seri Pelatihan UKBI` Ed. 2, 2018, hlm. 18–22).
- Referensi baru: `references/pedoman-penamaan-ukbi-eydv.md`.

### Siklus 57: Ketepatan Kalimat, Ketuntasan Paragraf, & EYD V / KBBI (`850 -> 860` kaidah)

- **EYD V, KBBI & Seri Penyuluhan Bentuk dan Pilihan Kata v2 (2025):**
  - `EYD-122`..`EYD-129` (regex aktif + autofix): `amandemen` → `amendemen`, `kementrian` → `kementerian`, `konfrensi` → `konferensi`, `kwalifikasi` → `kualifikasi`, `realita` → `realitas`, `rohaniawan` → `rohaniwan`, `tahta` → `takhta`, `tekhnik` → `teknik`.
- **Seri Penyuluhan Bahasa Indonesia (Badan Bahasa):**
  - `TKS-001` (`[telaah]`) — ketaksaan modifikator frasa berantai (amfiboli), pewatas adverbial, dan valensi pasif `-i` vs `-kan` (`Seri Penyuluhan Kalimat` v2, 2025, Bab 8.1.2 hlm. 63–68).
  - `KTT-001` (`[telaah]`) — ketuntasan pengembangan gagasan, keruntutan urutan paragraf, dan konsistensi sudut pandang (`Seri Penyuluhan Paragraf`, Suladi 2019, Bab 1.4.3–1.4.5 hlm. 55–62).
- Referensi baru: `references/seri-penyuluhan-ketepatan-ketuntasan-eydv.md`.

### Siklus 56: Seri Penyuluhan Kalimat/Paragraf (Keserasian & Pernalaran) & EYD V / KBBI (`840 -> 850` kaidah)

- **EYD V & KBBI (Badan Pengembangan dan Pembinaan Bahasa):**
  - `EYD-114`..`EYD-121` (regex aktif + autofix): `gubug` → `gubuk`, `iklas` → `ikhlas`, `lajim` → `lazim`, `lapal` → `lafal`, `madzhab` → `mazhab`, `mashur` → `masyhur`, `mentri` → `menteri`, `daptar` → `daftar`.
- **Seri Penyuluhan Bahasa Indonesia (Badan Bahasa):**
  - `SRS-001` (`[telaah]`) — keserasian makna semantis-pragmatis dan keserasian bentuk S-P serta pronomina jamak (`Seri Penyuluhan Kalimat` v2, 2025, Bab III hlm. 10–12).
  - `PNL-001` (`[telaah]`) — keabsahan pernalaran paragraf induktif-deduktif (`Seri Penyuluhan Paragraf`, Suladi 2019, Bab 4 hlm. 107–118).
- Referensi baru: `references/seri-penyuluhan-keserasian-pernalaran-eydv.md`.

