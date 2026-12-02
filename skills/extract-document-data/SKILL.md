# Ekstraksi Data Dokumen Berpijak (Extract Document Data)

Mengekstrak field terstruktur dari dokumen (faktur, struk, kontrak, laporan) dengan disiplin anti-halusinasi: setiap nilai menyebut sumber halamannya, dan nilai yang tidak jelas ada dilaporkan sebagai "tidak ditemukan" — tidak pernah ditebak.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `extract-document-data`, hulu: Sketchjar/stipple-agent-skills, Apache-2.0) — diadaptasi 29 Nov 2026. Audit: POTONG — panggilan API Stipple versi asal (curl POST mengunggah dokumen ke stipple.sh dengan API key berbayar/kredit) DIBUANG seluruhnya; ekstraksi dilakukan lokal oleh Muse dari dokumen yang diberikan user, tanpa unggahan ke pihak ketiga.

## Kapan dipakai

- Mengurai faktur/struk pembelian toko, bukti transaksi, atau dokumen SID menjadi data terstruktur untuk superapp billing / rekonsiliasi TB Pilar Utama.
- Mengambil field dari kontrak, laporan, atau PDF produk sebelum dipakai di dokumen lain.
- Situasi apa pun di mana nilai karangan lebih berbahaya daripada nilai kosong (akuntansi, piutang, kepatuhan).

## Metode

1. **Tentukan field dulu** — daftar field eksplisit dari user/tugas (nama pemasok, tanggal, nomor faktur, total, dst.), atau mode bebas terstruktur bila field belum diketahui. Samakan dengan templat yang relevan: faktur pajak, struk, laporan rekening, kontrak.
2. **Baca dokumen halaman demi halaman**; untuk tiap field catat: nilai persis sebagaimana tertulis, nomor halaman, dan keyakinan baca (jelas / terbaca sebagian / meragukan).
3. **Abstain secara eksplisit** — field yang tidak ditemukan masuk daftar `tidak_ditemukan`. Tidak ditemukan ≠ nol, ≠ kosong yang boleh diisi tebakan.
4. **Pertahankan struktur tabel** — nilai diambil bersama label baris/kolomnya; total dan subtotal tidak dicampur.
5. **Laporkan sebagai ekstraksi, bukan verifikasi** — nilai adalah apa yang DITUNJUKKAN dokumen, bukan bukti dokumen itu asli. Pertanyaan keaslian adalah tugas terpisah.

## Format keluaran

```text
Field (berpijak, bukan tebakan):
  Pemasok     <nilai persis>   (hal. 1, jelas)
  No. faktur  <nilai persis>   (hal. 1, jelas)
  Total       <nilai persis>   (hal. 2, terbaca sebagian — cek asli)

tidak_ditemukan: <field, …>
(absen dilaporkan, tidak pernah dikarang)
```

## Batas keras

- Nilai konsekuensial (yang memicu pembayaran, pembukuan, keputusan hukum) WAJIB direkonsiliasi ke dokumen asli / sistem otoritatif (database SID untuk data toko) sebelum ditindaklanjuti.
- Simpan berkas asli bersama hasil ekstraksi agar reviewer manusia bisa memeriksa ulang field yang disengketakan.
- Dokumen berisi data pribadi/keuangan pihak lain tidak dikirim ke layanan eksternal mana pun; kerjakan lokal dan sebutkan hanya field yang diminta tugas.
