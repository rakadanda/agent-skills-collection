# Pengatur Berkas Abaikan Konteks AI (Context Ignore FinOps)

Menyusun dan merawat berkas abaikan konteks (`.geminiignore`, dan pola yang sama untuk berkas abaikan tool AI lain yang benar-benar mendukungnya) supaya jendela konteks agen tidak habis untuk berkas mesin: dependensi, lock file, hasil build, cache, biner, log, dan database. Konteks yang bersih = jawaban lebih cepat, biaya token lebih rendah, dan lebih sedikit kebisingan saat agen membaca repo.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `geminiignore-finops`, hulu: iradoweck/antigravity-awesome-skills) — diadaptasi 29 Nov 2026. Digeneralisasi dari Gemini ke prinsip pemilihan konteks Muse; aturan abaikan adalah petunjuk pemilihan konteks, BUKAN batas keamanan.

## Kapan dipakai

- Agen terasa lambat/mahal atau "tersesat" saat bekerja di repo besar (superapp billing TB Pilar Utama, repo backup operasional, proyek PilarBox).
- Menyiapkan repo baru untuk dikerjakan agen: pasang berkas abaikan sejak awal.
- Meninjau ulang repo lama: lock file, folder build, dan aset biner ikut terbaca padahal tidak pernah relevan.

## Metode

1. **Analisis tumpukan repo.** Bahasa/framework, manajer paket, folder build, dan jenis aset — pola abaikan mengikuti tumpukan nyata, bukan template buta.
2. **Terapkan 7 kelompok aturan:** (1) OS & IDE, (2) dependensi & lock file besar, (3) hasil build & ekspor, (4) cache framework, (5) aset biner/media berat, (6) database & log, (7) berkas terkompilasi.
3. **Lindungi cetak biru konfigurasi.** Contoh konfigurasi tetap terlihat (mis. `!.env.example` di samping abaikan `.env`) supaya agen paham struktur tanpa menyentuh nilai asli.
4. **Validasi pengecualian.** Uji dengan klien yang benar-benar dipakai: apakah berkas kunci (skema, migrasi, titik masuk) masih terlihat, dan berkas mesin benar-benar terabaikan? Jangan mengasumsikan penghematan terukur tanpa menguji.

## Pagar

- Berkas abaikan TIDAK menyembunyikan rahasia dari tool yang tidak menghormatinya dan BUKAN bukti keamanan — rahasia tetap dikelola lewat jalur kredensial resmi, tidak pernah "dilindungi" hanya dengan aturan abaikan.
- Tinjau baseline sebelum menerapkan: `bin/` bisa berisi skrip sumber, `*.sql` bisa berupa migrasi penting, `*.svg` adalah teks, dan aset proyek bisa dibutuhkan untuk pekerjaan desain. Mengabaikan berkas yang dibutuhkan = agen buta.
- Jangan memakai aturan abaikan untuk menyembunyikan bukti audit atau berkas yang wajib ditinjau.
- Untuk repo user, perubahan berkas abaikan adalah perubahan repo biasa: tampilkan diff-nya dalam laporan, jangan diam-diam.
