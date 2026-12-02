# Metodologi Bug Bounty — Disiplin Sesi Berburu

Kerangka perencanaan sesi perburuan bug bounty untuk pemula: konfirmasi mode engagement dulu, pilih 1–2 kelas kerentanan per sesi, berpikir rantai serangan bukan pola scanner, dan buktikan dampak secara lokal. Alur tetap kolam user: **Muse membuktikan secara lokal, user yang submit** dengan nama/akunnya sendiri.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `bb-methodology`, hulu: elementalsouls/Claude-BugHunter, MIT) — diadaptasi 29 Nov 2026. Versi asal 21 KB dipotong ke alur pemula + bukti lokal; daftar routing tool ofensif dan perintah probing dari versi asal TIDAK dibawa. Gerbang otorisasi tertulis di bawah dipertahankan persis dari versi asal dan diperkeras dengan aturan submit user.

## ⚠️ GERBANG OTORISASI (WAJIB — dipertahankan utuh, tidak bisa ditawar)

> **PENGGUNAAN SAH SAJA.** Skill ini hanya untuk penilaian keamanan yang sah dan berizin. Kamu harus memiliki izin tertulis eksplisit dari pemilik sistem sebelum menguji target apa pun. Penyalahgunaan adalah ilegal dan dilarang keras.

**Gerbang konfirmasi wajib.** Sebelum menjalankan perintah apa pun yang mem-probe, mengeksploitasi, mengubah, bertahan pada, mengekstrak data dari, atau mencoba akses kredensial terhadap sebuah target:
1. Minta user menyatakan target persisnya: URL, IP, akun, atau sumber daya.
2. Minta user mengonfirmasi otorisasi tertulis dan lingkup yang diizinkan.
3. Tunjukkan perintah persis yang akan dijalankan dan jelaskan efek yang diharapkan.
4. Tunggu konfirmasi eksplisit dalam percakapan saat ini.

Tanpa konfirmasi itu: tetap baca-saja dan berikan panduan defensif saja. Utamakan sandbox, VM sekali pakai, atau lab terkendali.

**Aturan tambahan kolam user (lebih ketat dari asal):**
- Target hanya yang tercakup program bug bounty/VDP publik atau izin tertulis yang bisa ditunjukkan; aset yang baru ditemukan, IP origin, dan integrasi pihak ketiga TIDAK otomatis masuk lingkup.
- Pembuktian dilakukan lokal/terkendali sebisa mungkin; dampak dibuktikan dengan akun milik sendiri dan data sintetis/kanari yang bisa dibalikkan — tidak menyentuh data/akun pengguna nyata.
- **Submit selalu oleh user sendiri** di platform program (HackerOne/Bugcrowd/Intigriti/dll.) dengan akunnya. Muse menyiapkan bukti & draf laporan; Muse tidak submit, tidak login ke akun program user.
- Ekonomi jujur selalu dinyatakan: bulan-bulan awal kemungkinan besar $0; jangan pernah menjanjikan temuan atau bayaran.
- Patuhi batas laju/konkurensi & kondisi berhenti program; satu temuan hygiene tanpa dampak terbukti bukan temuan (lihat mode di bawah).

## Bagian 0 — Konfirmasi mode (sebelum apa pun)

Jenis engagement menentukan apa yang dihitung sebagai temuan. Menjawab ini salah adalah pemborosan terbesar dalam alur ini — jawab eksplisit sebelum Fase 0, dan tulis jenis engagement sebagai baris pertama catatan berburu. Tidak bisa dijawab dari instruksi user? TANYA sekali. Jangan mengasumsikan.

| Jenis engagement | Yang dihitung temuan | Yang ditolak |
|---|---|---|
| **Bug bounty** (H1/Bugcrowd/Intigriti/VDP privat) | HANYA bug berdampak yang dibuktikan. Rantai penuh sampai kerugian yang bisa dicapai penyerang. | Temuan hygiene/disclosure tanpa dampak (kecuali kebijakan programnya memang menerima) |
| **Red team** (engagement klien eksternal) | Hygiene + recon + IoC + observasi keadaan defensif SEMUA deliverable | Tergantung rules of engagement; uji negatif adalah observasi berkondisi, bukan sertifikasi aman |
| **Pentest** (SoW bertanda tangan) | Ikuti SoW persis; umumnya hygiene + dampak + recon | Aset di luar lingkup, pengujian tak bertanda tangan |
| **Audit internal** | Temuan terpetakan ke kontrol (PCI/ISO/NIST/GDPR) | Temuan tanpa pemetaan kontrol |

Pelajaran dari engagement sah: lintasan pertama mengirim 5 temuan hygiene dalam format red-team padahal engagement-nya bug bounty — semuanya akan di-N/A-kan sebagai "informational, tanpa dampak". Lintasan terkoreksi pada target yang sama menghasilkan bug berdampak karena hygiene diperlakukan sebagai konteks, bukan temuan.

## Bagian 1 — Pola pikir

**Prinsip inti:** berburu bukan "menemukan bug" — melainkan "membuktikan skenario serangan". Berpikirlah seperti penyerang dengan tujuan spesifik, bukan scanner yang mencari pola.

**Disiplin harian — Define, Select, Execute (sebelum menyentuh tool apa pun):**
1. **Define**: "Hari ini saya menarget [fitur/domain] untuk mencapai [dampak C/I/A]".
2. **Select**: pilih 1–2 kelas kerentanan (IDOR, race condition, SSRF, XSS, logika bisnis…).
3. **Execute**: fokus HANYA pada teknik terpilih. Tidak mengembara.

**Satu tujuan akhir per sesi (pilih satu):** Confidentiality (data yang tak boleh terlihat) · Integrity (data yang tak boleh diubah) · Availability (hanya bila program secara eksplisit mengizinkan; DoS level aplikasi tetap mengganggu) · Account Takeover · RCE.

**Empat domain berpikir:**
1. **Kritis** — pertanyakan batas kepercayaan (kontrol yang hanya hidup di frontend, peran dari cookie, harga dari klien); rekayasa balik psikologi pengembang (fitur A diperiksa ketat → fitur B yang lebih baru mungkin tidak; alur kompleks kupon+poin+refund = sarang kasus tepi; `/api/v2` ada → apakah `/api/v1` masih hidup dengan auth lebih lemah?); eksperimen what-if (lewati langkah alur, ulangi permintaan bersamaan, tukar pengenal antar endpoint sejenis).
2. **Multi-perspektif** — horizontal (token user A + ID user B), vertikal (user biasa → fungsi admin), aliran data (parameter tersembunyi di payload), waktu/keadaan (balapan, sesi sesudah hapus), lingkungan klien (UA seluler → API lawas), dampak bisnis ("kerugian Rp/$-nya berapa bila ini jebol?").
3. **Taktis** — anomali penamaan (satu endpoint beda gaya = beda pengembang, keamanan lebih lemah), beda bentuk error (backend berbeda), beda lingkungan (prod vs dev/staging), beda versi berkas, rantai pasok (versi framework ber-CVE dikenal), integrasi pihak ketiga (webhook tanpa verifikasi tanda tangan?).
4. **Strategis** — asimetri (pembela harus menambal SEMUA lubang; penyerang butuh SATU); rekayasa intuisi (catat kenapa sesuatu "terasa salah", verifikasi nanti); kelola yang-tak-diketahui (daftar "selidiki nanti", belajar just-in-time).

**Anti-pola (berhenti lakukan):** lompat program (bertahan di satu target min. ±2 minggu/30 jam) · berburu hanya dengan tool (otomasi menemukan duplikat; pengujian manual menemukan yang unik) · lubang kelinci (maks 45 menit per parameter — pasang timer; buntu, tidurkan dulu) · tanpa tujuan ("cuma lihat-lihat" = waktu terbuang; selalu Define dulu).

## Bagian 2 — Alur 5 fase (non-linear)

```text
RECON → MAP → FIND → PROVE → REPORT
  ↑_______↓_______↓_______|
```
Tidak linear: buntu di fase mana pun → kembali ke fase sebelumnya. API baru ditemukan di FIND → kembali ke MAP. Terhalang di PROVE → bahan dari RECON.

- **Fase 0 — Mulai sesi**: jawab Define/Select/Execute. Pilih rute: Lebar (sweep recon) bila program baru/hari pertama/lingkup wildcard/ada domain baru; Dalam (uji fokus) bila target utama sudah >3 hari digarap atau ada subdomain menarik.
- **Fase 1 — Recon**: maksimalkan permukaan serangan; yang sering terlewat orang lain. Aturan 5 menit: host tanpa apa pun setelah 5 menit → lewati, host berikutnya. Perangkat lunak dikenal (WordPress, Jira) → cek CVE + bawaan pabrik segera.
- **Fase 2 — Mapping**: pahami aplikasi seperti pengembangnya — semua endpoint, model auth (cookie/JWT/OAuth/SAML), alur kritis bisnis (pembayaran, registrasi, reset kata sandi, ekspor data), berkas JS untuk rute rahasia & logika, peran & izin, perilaku "aneh" (penamaan, error, timing).
- **Fase 3 — Find**: putuskan dari jenis masukan: parameter ID → IDOR; kolom cari/filter/urut → injeksi; masukan URL/webhook/PDF → SSRF; teks terpantul → XSS; unggah berkas → traversal/shell/XSS SVG; harga/jumlah/kupon → logika bisnis & balapan; login/2FA/reset → bypass auth; API pembaruan profil → mass assignment; editor template → SSTI. Urutan pembuktian: berbasis error dulu → buta berbasis waktu → out-of-band → boolean. Aturan rotasi 20 menit: endpoint tanpa hasil setelah 20 menit → putar.
- **Fase 4 — Prove & escalate**: buktikan dampak minimum yang cukup dalam otorisasi, dengan akun sendiri & data sintetis. JANGAN mengikis PII, mengekstrak kunci cloud hidup, menanam web shell, mengganggu layanan, atau mengubah akun nyata demi menaikkan keparahan. Berhenti saat bukti cukup; dampak tambahan butuh lingkup terpisah. Callback DNS hanya membuktikan resolusi, bukan akses respons HTTP atau RCE.
- **Fase 5 — Validate & report**: gerbang pertanyaan validasi program — semua tertopang? Tulis laporan: judul "[Kelas Bug] di [Endpoint] memungkinkan [peran] untuk [dampak]"; kalimat pertama = apa yang BISA dilakukan penyerang; langkah reproduksi dengan permintaan HTTP persis yang bisa ditempel; <600 kata; skor CVSS 3.1 yang COCOK dengan dampak nyata. Untuk label Critical/High: reproduksi lewat minimal DUA tool independen (stack berbeda) — konsistensi lintas tool menyaring artefak tool tunggal. Draf laporan diserahkan ke user; user yang submit.

## Bagian 3 — Navigasi & waktu

- Jam rotasi 20 menit: "Apakah saya maju?" Ya → lanjut. Tidak → putar: endpoint → subdomain → kelas kerentanan → target. Target yang sama 2+ minggu tanpa temuan → pertimbangkan ganti program.
- Protokol desakan: bila user menekan "harusnya ada lebih banyak temuan", nilai ulang permukaan yang teruji & bukti yang terlewat terhadap lingkup, sisa anggaran, dan kondisi berhenti. Jumlah temuan yang diminta bukan bukti bug itu ada. Laporkan uji yang dicoba, kegagalan, ketidakpastian, dan cakupan belum teruji dengan jujur; usulkan lintasan lanjutan terbatas hanya bila sah. Jangan pernah melabeli probe negatif sebagai cakupan tuntas atau mengarang jumlah temuan.
- Daftar periksa akhir sesi: simpan berkas proyek & bukti; catat perilaku "aneh tapi belum bisa dieksploitasi" (gadget masa depan); perbarui catatan dengan percobaan gagal (jangan menguji ulang dengan teknik sama); catat temuan di memori perburuan (`~/workspace/bug-bounty/`).

## Batas

- Gerbang otorisasi di atas WAJIB sebelum perintah probing/eksploitasi/akses kredensial apa pun; tanpa konfirmasi, baca-saja + panduan defensif.
- Skill ini dokumen metodologi saja: tidak ada skrip pembantu, perintah siap jalan, atau aset riset dari repo asal yang dibundel di sini. Perkakas dipasang & dijalankan hanya dalam lingkup yang dikonfirmasi lewat gerbang.
- Setiap temuan divalidasi sebelum dilaporkan; laporan mengikuti format platform program masing-masing.
