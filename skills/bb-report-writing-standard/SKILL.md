# Standar Penulisan Laporan Bug Bounty (Bounty Report Writing)

Standar penulisan laporan pengiriman ke Immunefi/HackerOne/Bugcrowd/Intigriti/Cantina dan program email langsung: dampak dulu, bahasa manusia, dan pemisahan tegas antara langkah yang TERBUKTI dan yang BELUM DIJALANKAN. Laporan ditulis Muse; **pengiriman selalu langkah user**. Gerbang sebelumnya: `bb-presubmit-kill-gate`.

> Gabungan adaptasi dari lydenofficial/skills (skill `report-writing`, MIT) dan Tawffik/bb-report-template (standar "living template" CONFIRMED vs NOT EXECUTED) — diadaptasi 29 Nov 2026.

## Aturan terpenting

> **Jangan pernah menulis "could potentially", "could be used to", "may allow".** Entah sesuatu itu terjadi atau tidak. Bila belum dibuktikan, jangan diklaim — labeli BELUM DIJALANKAN.

- BURUK: "This vulnerability could potentially allow an attacker to access user data."
- BAIK: "An attacker can read any user's order history by changing the user_id parameter. Confirmed with two test accounts: attacker (ID 123) retrieved victim (ID 456) orders, including shipping address and payment-method last 4."

## Formula judul

`[Kelas bug] in [komponen/endpoint persis] allows [peran penyerang] to [dampak sebagai aksi]`

Judul menyebut komponen persis (fungsi/kontrak/endpoint), bukan hanya domain; dampak ditulis sebagai tindakan, bukan kategori. Tanpa bahasa emosional. Hormati aturan kolom platform (sebagian platform meminta endpoint di luar judul).

## Blok metadata

| Kolom | Isi |
| --- | --- |
| Aset | URL / repo / alamat kontrak persis |
| Keparahan | Critical/High/Medium/Low + skala platform; nyatakan sebagai **terkonfirmasi** |
| CWE | bila ada |
| CVSS 3.1 | skor + vektor, bila platform memakainya |
| Revisi diuji | commit / build / "per tanggal" |
| Tanggal | YYYY-MM-DD |

Keparahan yang diklaim tidak boleh melebihi dampak yang terbukti; apa yang *mungkin* dicapai rantai yang belum dijalankan dicatat terpisah.

## Struktur laporan

1. **Ringkasan (2–4 kalimat):** `[Komponen] seharusnya [properti keamanan yang dimaksud]. Ia gagal [cek yang hilang], sehingga [aksi penyerang] mengakibatkan [konsekuensi konkret] tanpa [prasyarat yang seharusnya dibutuhkan penyerang].`
2. **Rincian kerentanan:** fungsi/endpoint/berkas/baris persis; cek apa yang ada, apa yang hilang, kenapa celahnya bisa dilewati; kutip standar/spec bila berguna; sebut fungsi terkait yang berperilaku benar (menguatkan kredibilitas).
3. **Langkah reproduksi / PoC:** bernomor, bisa ditempel-tempel (copy-pasteable), dengan lingkungan (revisi, versi alat). Utamakan teks terminal daripada tangkapan layar; tangkapan layar hanya untuk keadaan UI yang tak bisa ditunjukkan teks. Untuk Immunefi kontrak: sertakan failing test / PoC fork lokal.
4. **Tabel rantai serangan (wajib bila multi-langkah):**

   | Langkah | Deskripsi | Status |
   | --- | --- | --- |
   | 1 | … | CONFIRMED |
   | 2 | … | CONFIRMED |
   | 3 | … | NOT EXECUTED (alasan) |

   Jangan pernah mengaburkan yang terkonfirmasi dengan yang diasumsikan.
5. **Dampak:** kasus terburuk bila rantai tuntas (konkret) DAN dampak terkonfirmasi-saja (lebih sempit, yang benar-benar terbukti) — keduanya ditulis, dibedakan jelas.
6. **Remediasi:** berurutan dan bisa ditindak: perbaikan akar → pertahanan berlapis → penahanan → perbaikan struktural.
7. **Catatan integritas scope & pengungkapan:** bila scope meragukan atau langkah sengaja tidak dijalankan, nyatakan terus terang — termasuk bahwa tidak ada akses tak sah ke akun/data nyata yang dilakukan.

## Persistensi berkas

Setiap laporan hidup sebagai folder di meja kerja, bukan di scrollback terminal:

```text
findings/<program>-<kelas-bug>/
├── immunefi-report.md   # atau hackerone-/bugcrowd-/intigriti-/email-report.md
├── submission-notes.md  # checklist akhir, referensi, catatan, aksi berikutnya (user kirim)
└── evidence/            # keluaran alat, PoC, log uji
```

## Checklist penolakan (periksa sebelum menyerahkan ke user untuk dikirim)

- [ ] Aset ada di daftar in-scope **terkini**
- [ ] Bukan duplikat lintas kanal
- [ ] Setiap langkah rantai berlabel CONFIRMED atau NOT EXECUTED
- [ ] PoC dijalankan ulang persis sebelum pengiriman
- [ ] Keparahan cocok dengan dampak terbukti
- [ ] Tidak ada satu bukti yang dipakai menyiratkan dua pengujian berbeda
- [ ] Judul faktual, dampak konkret (bukan hanya nama CWE)
- [ ] Remediasi bisa ditindaklanjuti
- [ ] Langkah yang tidak dijalankan dinyatakan apa adanya
