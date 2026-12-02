# Dokumen ke Spesifikasi Matematika (Doc2Math)

Mengubah dokumen/deskripsi naratif menjadi Spesifikasi Masalah Matematika (MPS) terstruktur — variabel, operator, batasan, tujuan, ketidakpastian — dengan protokol nol-inferensi: setiap elemen mengutip frasa sumber persis, yang tidak dinyatakan diberi penanda MISSING, tidak pernah diisi karangan. Berguna saat merumuskan hitungan bisnis user secara eksplisit: model harga & margin Set Dekor Semen, kelayakan kos Subang, soak-test PilarBox, atau aturan faktur superapp billing.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `doc2math`, komunitas; repo asal thebrierfox/doc2math-skill, MIT) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — tautan tool eksternal BYOK (mengirim dokumen/kunci ke layanan pihak ketiga berbayar) dari versi asal DIBUANG; skill ini berjalan lokal sebagai metodologi saja.

## Kapan dipakai

- "Formalkan hitungan ini" — mengubah uraian naratif (rencana harga, syarat promo, aturan piutang) menjadi variabel + batasan + tujuan yang bisa diperiksa.
- Mengaudit rumusan masalah: menemukan apa yang tersirat tapi tidak dinyatakan sebelum angka dihitung.
- Menyiapkan spesifikasi sebelum membangun kalkulator (Kalkulator Material, Toolkit Investor Kos, kalkulator tabungan umrah).

## Protokol Nol-Inferensi (wajib)

1. **Dunia tertutup** — jangan menegaskan fakta/angka yang tidak dinyatakan sumber.
2. **Grounding** — setiap elemen wajib mengutip frasa sumber persis di kolom `evidence`.
3. **Tanpa pengisian senyap** — nilai tak diketahui = `null`; tipe ambigu = `"ambiguous"`.
4. **Penanda inferensi** — inferensi struktural yang memang tersirat frasa sumber ditandai `"inferred": true` + `inference_basis`.
5. **Penanda MISSING** — elemen yang disebut tapi tak cukup terdefinisi berstatus `"MISSING"` + `missing_reason`.
6. **Tanpa matematika karangan** — jangan memperkenalkan persamaan/nilai yang tidak ada di teks sumber.

## Alur

1. **Terima dokumen** (teks/spesifikasi/deskripsi masalah).
2. **Klasifikasikan kelas masalah**: `optimization | classification | simulation | proof | estimation | other`.
3. **Ekstrak komponen MPS**:
   - *Variabel*: id, nama, simbol, tipe, domain, satuan, peran, evidence, inferred, status.
   - *Operator*: id, nama, simbol, aritas, bekerja atas, menghasilkan, evidence, inferred.
   - *Batasan*: id, tipe, ekspresi, variabel terlibat, evidence, kekerasan (hard/soft), inferred, status.
   - *Tujuan*: id, arah (minimize/maximize/satisfy/find/prove), ekspresi, variabel terlibat, evidence, inferred.
   - *Ketidakpastian*: id, tipe (stochastic/epistemic/measurement/model/none_stated), memengaruhi, karakterisasi, evidence, status.
4. **Munculkan informasi hilang**: `missing_information[]` berisi elemen, dibutuhkan untuk apa, alasan hilang.
5. **Validasi & skor**: kelengkapan tujuan, variabel terbatas (bounded), bukti untuk semua elemen, jumlah inferensi, jumlah missing, dan `overall_formalizability`: HIGH/MEDIUM/LOW.

## Keluaran

Objek JSON MPS (versi, judul sumber, kelas masalah, lima komponen di atas, informasi hilang, bendera validasi). Formalisasi yang tidak lengkap adalah keluaran yang SAH — asal yang hilang ditandai, bukan ditambal.

## Batas

- Menghasilkan spesifikasi formal, BUKAN solusi: tidak menyelesaikan optimasi atau membuktikan apa pun.
- Dokumen sumber yang terlalu jarang → kembalikan dengan penanda informasi-hilang yang eksplisit.
- Jangan mengirim dokumen user ke layanan eksternal mana pun untuk pemrosesan ini.
