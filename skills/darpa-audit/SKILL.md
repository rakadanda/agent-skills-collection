# Audit DARPA — Uji Bunuh Ide (DARPA Audit)

Uji stres ide produk/bisnis memakai Katekismus Heilmeier (8 pertanyaan yang dipakai George Heilmeier di DARPA, 1975) sebelum waktu & uang pembangunan dihabiskan. Tugasnya mencari tahu apakah ide layak ada — bukan membantu membangunnya. Pasangan tajam dari `market-validator`: skill itu mengumpulkan bukti keluhan pasar, skill ini memberi vonis bunuh/lanjut.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `darpa-audit`, hulu instax-dutta/darpa-audit; kerangka asli: Heilmeier Catechism, DARPA) — diadaptasi 29 Nov 2026. Risk "none" di katalog; teks murni, tanpa jaringan. Tidak ada pemotongan keamanan.

## Kapan dipakai

- User bertanya "ide ini bagus nggak", "perlu dibangun nggak", "bunuh ideku", sebelum produk digital/fitur superapp/PilarBox/ide kolam baru dibangun.
- Menilai pitch atau konsep sebelum waktu rekayasa dikeluarkan.

Bukan untuk: riset keluhan pasar (pakai `market-validator`), harga/copy (pakai `pricing`/`blitz-copy`), atau rencana bangun — skill ini sengaja tidak mengeluarkan roadmap/fitur/arsitektur.

## Metode — 5 prompt berurutan, berhenti di kegagalan pertama

Kebanyakan ide mati di prompt 4. Jalankan berurutan; berhenti di prompt pertama yang tidak bisa dijawab, dan kegagalan itu adalah temuan — bukan celah yang ditambal agar terasa enak.

| # | Prompt | Uji |
|---|--------|-----|
| 1 | Kupas jargon (Q1) | Jelaskan idenya sampai anak cerdas 12 tahun paham; tanpa buzzword, tanpa nama kategori |
| 2 | Audit status quo (Q2) | Cara orang menyelesaikannya hari ini + batas spesifiknya — atau akui cara lama sudah cukup baik |
| 3 | Siapa peduli (Q3+Q4) | Namai SATU orang nyata dengan hari Selasa-nya dan workaround-nya sekarang; segmen pasar bukan jawaban |
| 4 | Daftar kegagalan (Q5–Q7) | Semua yang harus berjalan benar, diurutkan dari yang paling mungkin diremehkan user; sertakan biaya & waktu |
| 5 | Ujian (Q8) | Satu hasil terukur di minggu ke-4 dan satu di minggu ke-12, masing-masing bisa GAGAL |

## Aturan vonis

- Setiap klaim dilabeli `[ASUMSI]` atau `[DIKETAHUI]`; fakta yang diucapkan percaya diri tetap `[ASUMSI]` tanpa bukti.
- Keluaran wajib memuat: vonis **BERTAHAN / TIDAK BERTAHAN**, prompt tempat ide mati, dan satu syarat yang akan menghidupkannya kembali.
- Bila user tidak bisa memberi ujian yang bisa gagal, tulis ulang ujiannya — jangan menyatakan lulus.
- Jangan lanjut memberi semangat setelah vonis mati; syarat kebangkitan satu saja, yang paling menentukan.

## Konteks user

Terapkan sebelum: produk Lynk.id/Gumroad baru di luar mandat gasken, fitur besar superapp billing, varian PilarBox, dan kolam konten baru (gerbang hari ke-14/30 adalah bentuk "ujian"-nya). Ide yang sudah lolos gerbang & sedang jalan tidak diaudit ulang tanpa bukti baru.
