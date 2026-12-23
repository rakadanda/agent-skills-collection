# Facebook Page Operator — Linter Pos, Skor Hook Reel, Rubrik Halaman, Audit Outlier, Triase Komentar

Operator Halaman Facebook untuk tiga kolam: **Moms and Babies** (edukasi +
afiliasi), **Radinda/Racun Pilihan Wanita** (afiliasi), **Mobil VS Rintangan/
MVR** (Reel simulasi dwibahasa). Skill ini menulis, mengecek, dan mencatat —
**manusia/agen yang memposting manual di Chrome PC** (Senin–Sabtu
07.00–17.00 WIB). Tidak ada automation, tidak ada Graph API/token, tidak ada
boost/iklan, tidak ada live, tidak ada DM otomatis, tanpa jaringan/API key.
Tool lokal stdlib: `~/workspace/tools-konten/facebook/` (lihat README di sana).
Pasangan skill: `distribusi-crossposting` (jadwal berjeda/crosspost),
`ai_label_prepublish_gate` (label AI), `community-manager` (grup),
`humanizer-id` (caption jangan bau AI).

## Aturan tetap user (mengikat di atas skill ini)
- Semua browser Chrome PC manual, cloud dihentikan; sesi Google/FB hanya yang
  sudah masuk — tidak masuk = berhenti + catat blocker, jangan coba login.
- **Label AI native wajib** di alur unggah untuk semua konten AI (termasuk
  foto/still fotorealistik), toleransi nol; teks caption tidak dihitung.
- **Label Paid partnership** untuk konten afiliasi dipasang **sebelum**
  tayang — di Facebook tidak bisa ditambah sesudahnya.
- Jangan posting serentak walau beda Halaman; jadwalkan berjeda (cek
  `slot_cek.py`, jeda default 60 menit). Aksi PC tidak Minggu/di luar
  07.00–17.00, tugas baru tidak mulai sesudah 16.30.
- Komentar sebagai Halaman masing-masing, berulir ke komentar orangnya,
  jangan profil pribadi. Link afiliasi/produk sendiri di komentar pertama.
- Konten unik per permukaan/grup; recycle hanya olah ulang nyata (still/teks/
  caption baru), upload ulang persis dilarang.
- Tantangan mingguan dibagi rata Senin–Sabtu, diisi postingan ringan;
  stok Reel tidak dibakar, kekurangan tidak dikejar jadi spam.
- Pengelola lama checkpoint: Halaman di bawahnya tidak bisa diapa-apakan
  dari skill ini; jadwal macet dihapus lalu dijadwalkan ulang dari sesi Heru.

## Alur wajib tiap pos/Reel
1. **Rencana slot**: susun rencana minggu, jalankan `slot_cek.py` — FAIL =
   geser slot, bukan dipaksa. Cek lubang janji harian Moms.
2. **Tulis + linter caption**: `caption_cek.py caption.txt --page ... --jenis
   ... --riwayat data/riwayat-<page>.jsonl`. FAIL = jangan tayang.
   Linter mengecek: hook terpotong pratinjau "See more" ±150 karakter,
   engagement-bait ID ("like kalau…", "tag temanmu", "share sebelum
   dihapus", "komen AMIN" — ajakan polling MVR yang sah tidak di-FAIL),
   link di badan, dinding/duplikat hashtag, disclosure afiliasi + pengingat
   Paid partnership, dwibahasa MVR (Inggris dulu + disclaimer simulasi dua
   bahasa), Moms global tanpa link Shopee, kemiripan vs riwayat
   (≥0,85 FAIL, 0,65–0,85 WARN). Variasi ditulis manusia/agen, bukan spintax.
3. **Skor hook Reel** (keluaran linter untuk `--jenis reel`, heuristik
   0–100): hook 20–90 karakter, ada angka konkret, pertanyaan/kontras
   ("vs", "ternyata", "kenapa"), tanpa bait, bukan SEMUA KAPITAL.
   Di bawah 60 = tulis ulang baris pertama sebelum produksi/jadwal.
   Beat sheet Reel 8–15 detik: 0–2 dtk hook visual+teks yang sama dengan
   baris pertama caption; 2–6 dtk konflik/isi inti satu ide; 6–10 dtk
   payoff/bukti; 10–15 dtk pertanyaan penutup/polling. Satu ide per Reel.
4. **Catat saat menjadwalkan**: `tayang_log.py add ... --terjadwal "..."`
   (konten AI/afiliasi ditandai). Sesudah jam tayang verifikasi mata di
   Chrome PC lalu `transisi --ke tayang_terverifikasi --tayang-at --url
   --label-ai ya [--paid-partnership ya]`; gagal = `gagal_tayang`.
   Harian: `laporan overdue` + `laporan komentar-tertinggal` +
   `laporan harian --page moms --slot-wajib N`. Alarm label AI/Paid
   partnership tidak ditutup diam-diam — perbaiki atau hapus+ulang.
5. **Komentar link** dipasang sebagai Halaman sesudah tayang, lalu tandai
   `--komentar-link sudah`; pos afiliasi tidak ditutup (`selesai`) selama
   komentar belum, kecuali waiver tercatat alasannya.
6. **Crossposting grup**: cek dulu `grup_tracker.py cek` (aturan link grup,
   cooldown, caption antar-grup wajib beda, konten sama tidak ke grup sama/
   grup yang pernah menolak), catat `menunggu_admin`, pantau `pending`
   (basi >48 jam = catat saja, jangan kirim ulang/follow-up spam).
   Moms manual maks 9 grup; add-value dulu, patuhi aturan grup.
7. **Tantangan mingguan**: angka dashboard dimasukkan ke JSON lalu
   `tantangan.py input.json` — kuota harian rata Senin–Sabtu, cap per jenis
   dihormati (MVR Reel maks 1/hari ritme 19.00). Vonis "tidak terkejar
   tanpa spam/bakar stok" diterima, bukan dikejar Sabtu.
8. **Analitik**: bacaan dashboard/ekspor CSV Business Suite (unduh manual)
   diimpor `analitik_manual.py impor`, ringkasan `ringkas` untuk laporan
   07.00/23.00. Kosong = "tidak terbaca", tidak diestimasi; data >2 hari
   ditandai basi. Audit outlier dari tabel per-postingan (di bawah).

## Audit outlier Insight manual (tanpa konektor/scraping)
Dari ekspor CSV Business Suite atau angka tempel-manual Chrome PC:
- Urutkan pos per **multiple terhadap median views akun sendiri**
  (bukan views mentah antar-Halaman), dan **shares-per-reach** sebagai
  sinyal layak-bagi. `analitik_manual.py ringkas` menghitung keduanya +
  median per format/jam/pilar 7/28 hari.
- Outlier ≥2× median: bedah hook 2 detik pertama, topik/pilar, jam, format,
  caption — abstraksi polanya jadi formula uji berikutnya (ATM), bukan
  upload ulang persis. Bottom outlier berulang di pilar/jam sama = ubah
  satu variabel, catat di log program.
- Jangan kutip angka reach/engagement dari pack luar sebagai fakta;
  yang berlaku angka Halaman sendiri.

## Rubrik Halaman 100 poin (audit berkala Moms/Radinda/MVR)
Nilai dari bacaan mata Chrome PC, tiap bagian 0–penuh, total 100.
Di bawah 60 = perbaiki akar dulu sebelum tambah volume (doktrin bambu).

| # | Bagian | Poin | Lolos bila |
|---|---|---|---|
| 1 | Foto profil + sampul jelas, terbaca kecil | 8 | logo/wajah/tema dikenali 1 detik |
| 2 | Nama + username + kategori Kreator digital | 6 | konsisten semua permukaan |
| 3 | Bio: siapa, untuk siapa, janji konten | 8 | 1–2 kalimat, ada CTA/link bio sah |
| 4 | Ritme posting konsisten 14 hari | 10 | tanpa lubang janji, berjeda |
| 5 | Hook Reel 2 detik pertama | 10 | median skor hook ≥60 |
| 6 | Caption: linter lolos, unik per permukaan | 8 | 0 FAIL, kemiripan <0,65 |
| 7 | Label AI native semua konten AI | 10 | 100%, terverifikasi mata |
| 8 | Paid partnership + disclosure afiliasi | 6 | dipasang sebelum tayang |
| 9 | Komentar pertama link terpasang | 6 | 0 tertinggal >1 hari |
| 10 | Balas komentar sebagai Halaman | 6 | pertanyaan/keluhan terjawab |
| 11 | Tantangan mingguan realistis | 4 | kuota rata, stok tidak dibakar |
| 12 | Crossposting grup sehat | 4 | aturan grup patuh, pending terpantau |
| 13 | Outlier dibedah, formula diperbarui | 6 | ada catatan uji per minggu |
| 14 | Tidak ada pos bait/spam/duplikat | 8 | 0 engagement-bait, 0 upload ulang persis |

## Triase komentar (ronde balas)
Klasifikasi dulu, balas sebagai Halaman, berulir ke komentar orangnya:
- **Pertanyaan** (produk/cara/harga): jawab konkret + arahkan link komentar
  pertama bila afiliasi; jangan janji di luar listing.
- **Keluhan/negatif**: akui, jawab tenang, jangan bantah tuduhan AI —
  caption sudah "simulasi realistis, bukan kejadian asli" (MVR).
- **Lead/minat beli**: jawab + link; catat sebagai sinyal pilar/produk.
- **Polling/pilihan** (MVR): balas singkat, hitung pilihan untuk Part
  berikutnya.
- **Noise/spam/link asing**: sembunyikan/hapus sesuai kebijakan Halaman,
  jangan dibalas template massal.
- **Sensitif** (kesehatan anak, klaim medis): jawaban edukasi umum +
  anjurkan tenaga kesehatan; iklan susu formula dilarang di Moms.
Balasan template massal = pola spam; variasikan, jeda manusiawi.

## Kerangka permukaan: REACH + TRIBE (adaptasi 23 Des 2026)
Ditulis ulang dari kerangka social-media-skills/skills (MIT; pack 106 skill
+ corong WoopSocial-nya ditolak, kerangkanya saja yang diambil — lihat
SUMBER.md). Angka reach pack luar tidak dikutip; yang berlaku data Halaman
sendiri + aturan Facebook user 22 Des 2026.
- **REACH — urutan permukaan:** Reel untuk penemuan (orang yang belum
  mengikuti), pos Feed untuk kedalaman (edukasi/cerita yang disimpan &
  dibagikan), Grup untuk komunitas (add-value, bukan papan iklan). Satu
  slot satu konten utama; jangan memaksa satu pos mengerjakan ketiganya.
- **Jangkar dua tema:** tiap Halaman punya dua tema jangkar yang dikenali
  penonton (mis. Moms: MPASI + tumbuh-kembang; MVR: simulasi rintangan +
  Seri Kenapa); pilar lain hanya selingan terukur, bukan pelebaran acak.
  Ini penyeimbang anti-template: tema stabil, sudut/hook tetap dirotasi.
- **Jam pertama:** komentar dibalas terutama 1–2 jam pertama sesudah
  tayang (aturan user); link afiliasi/produk di komentar pertama, bukan
  badan caption, kecuali aturan surface berkata lain.
- **TRIBE — grup sebagai aset:** grup privat-terlihat yang terawat
  (aturan jelas, anggota merasa ini dirinya) lebih bernilai daripada
  crossposting membabi buta ke banyak grup; crossposting ke grup luar
  tetap manual, caption unik per grup, patuhi aturan link/self-promo
  tiap grup (tracker: `grup_tracker.py`).

## Penilai terpisah + rubrik dari suntingan user (adaptasi 23 Des 2026)
Konsep dari sergebulaev/facebook-skills (MIT; corong Publora/Apify/
Pixfaro-nya ditolak): penulis caption/naskah dan penilainya jangan orang
(agen) yang sama dalam satu tarikan.
- Draf selesai → nilai ulang dengan rubrik tetap: hook baris/frame
  pertama, kontras + penasaran belum dibayar, satu CTA, hashtag ≤3,
  disclosure + label siap sebelum tayang, kemiripan riwayat <0,65.
- Setiap koreksi user atas draf (kata yang diganti, hook yang ditolak,
  nada yang diluruskan) dicatat sebagai butir rubrik baru di log program
  Halaman itu — rubrik tumbuh dari suntingan nyata, bukan selera agen.
- Klaim algoritma pack luar (mis. "di bawah 80 karakter +66%") tidak
  dijadikan aturan tanpa bukti data Halaman sendiri.

## Jalur Graph API — DIPARKIR, menunggu keputusan user (catatan 23 Des 2026)
Fakta dari scan 20 Des 2026 bagian-b: Reel via Graph API menerima
`is_ai_generated=true` saat `upload_phase=finish` (termasuk terjadwal);
pos feed hanya bisa dilabeli lewat edit v27 sesudah pos ada (uji pos
terjadwal belum terbukti). Halaman sendiri cukup Standard Access tanpa
App Review; izin minimal `pages_show_list` + `pages_read_engagement` +
`pages_manage_posts` (komentar/Insights izin terpisah, minta seperlunya).
API grup sudah dihapus 2024 — crossposting grup tetap manual Chrome PC.
**Jangan bangun/jalankan jalur ini** sebelum user memutuskan membuat app
Meta + memberi token Halaman sesi sehat, lalu uji 1 Reel terjadwal
membuktikan label terlihat. Sampai itu terjadi Chrome PC manual satu-
satunya jalur; penjadwal pihak ketiga (Postiz/Mixpost/BrightBean/TryPost/
Shoutrrr/OpenPost/Buffer/Publora/WoopSocial/Composio) tetap ditolak:
RAM VM, kredensial keluar, label AI FB tidak terbukti.
Analitik: CSV manual + sqlite cukup; DuckDB CLI kandidat pertama hanya
bila CSV membesar di luar kemampuan sqlite (wajib `memory_limit` eksplisit),
Datasette/Node-RED/n8n/Chatwoot/Metabase tidak dipasang (daemon/RAM).

## Batas keras
- Tidak posting/komentar/like/join grup/scrape otomatis; tidak login
  otomatis, cookie, multilogin, proxy; tidak auto-download video orang.
- Graph API/token/app Meta: **menunggu keputusan user** (label AI Reel via
  API terdokumentasi, tapi belum uji live + checkpoint) — skill ini tidak
  membangun/menjalankannya.
- Boost/iklan ditahan (akar dulu); live & DM automation bukan kebutuhan
  kolam sekarang.
