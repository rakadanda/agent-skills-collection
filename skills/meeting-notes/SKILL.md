# Notulen Rapat Terstruktur (Meeting Notes)

Mengubah catatan/transkrip rapat yang berantakan menjadi notulen yang membuat orang yang absen paham dalam 3 menit — dan setiap hadirin tahu persis utangnya. Kesimpulan dulu, lalu keputusan, tindakan, dan pertanyaan terbuka.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `meeting-notes`, hulu: alapha888/agent-skills-en) — diadaptasi 29 Nov 2026. Teks murni; bekerja hanya dari bahan yang user berikan.

## Kapan dipakai

- User menempel catatan kasar/transkrip rapat (dengan supplier, tim toko, mitra, klien properti) dan meminta notulen/ringkasan.
- Keputusan dan butir tindakan perlu pemilik + tenggat yang jelas.

## Alur

1. **Baca bahan mentah; cari "apa yang akhirnya diputuskan" lebih dulu**, lalu telusuri alasannya ke belakang. Notulen mencatat kesimpulan dan titik perbedaan pendapat, bukan seluruh diskusi.
2. **Pilah ke tiga ember:**
   - **Keputusan** — satu per baris, berbunyi "Memutuskan untuk X", tidak pernah "Membahas X".
   - **Butir tindakan** — wajib pemilik + tenggat. Tidak ada pemilik di catatan → tandai `[belum ada pemilik]`; tidak ada tenggat → `[tenggat TBD]`. Jangan pernah mengarang keduanya.
   - **Pertanyaan terbuka** — isu yang belum diputus; nyatakan apa yang menghambat dan siapa pemilik langkah berikutnya.
3. **Kesimpulan di depan:** buka dengan ≤3 baris "apa yang diputuskan rapat ini", baru uraikan tiga ember.
4. **Cek diri sebelum keluar:** setiap butir tindakan punya pemilik? tenggat? keputusan berbunyi afirmatif? pertanyaan terbuka punya langkah lanjut? Yang jawabannya "tidak" ditandai terbuka, jangan ditutupi.

## Aturan

- **Jangan mengarang.** Nama, tanggal, angka yang tidak ada di catatan tidak boleh muncul; yang hilang ditandai `[perlu konfirmasi]`.
- **Jangan mengeditorialisasi.** Bukan "usulan X terasa lemah", melainkan "usulan X ditolak karena…" (hanya bila alasannya memang tercatat).
- **Kendalikan panjang:** isi notulen ≤ 1/3 bahan mentah. Lebih panjang berarti belum menyuling — ulangi.

## Format keluaran

```markdown
## Notulen — [rapat, tanggal bila ada di catatan]
**Intinya**: [≤3 baris keputusan utama]
### Keputusan
- …
### Butir tindakan
- [ ] [pemilik]: [tindakan], tenggat [tanggal / TBD]
### Pertanyaan terbuka
- [isu]: [penghambat]; langkah berikut oleh [pemilik]
```

## Batas & antipola

- Hanya bekerja dari catatan yang diberikan: tidak bisa menghadiri rapat, memulihkan audio, atau menebak nama yang tidak tercatat. Yang hanya "dibahas" dilaporkan sebagai pertanyaan terbuka, bukan keputusan.
- Antipola: notulen kronologis (memutar ulang 2 jam diskusi) • butir tindakan tanpa pemilik ("mohon semua menindaklanjuti") • detail karangan • keputusan ditulis sebagai pembahasan.
