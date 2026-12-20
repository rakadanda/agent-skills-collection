# Distribusi & Crossposting — Checklist, Variasi Caption, Tracker, Tag Pengikut

Menutup celah distribusi sesudah konten jadi: penjadwalan berjeda, komentar pertama,
crossposting caption unik per grup/permukaan, dan tag @pengikut/@everyone yang sah.
Tool lokal: `~/workspace/tools-konten/distribusi/distribusi.py` (stdlib, tanpa jaringan/key).
Posting tetap manual Chrome PC / YouTube CLI — skill ini tidak memposting.

## Aturan tetap user (mengikat di atas skill ini)
- Semua browser Chrome PC manual, cloud dihentikan; label AI native wajib di alur unggah
  (caption/hashtag tidak dihitung), toleransi nol.
- Jangan posting serentak walau beda Halaman — jadwalkan berjeda (cek tracker, jeda ≥30 mnt).
- Konten unik per permukaan/grup; add-value dulu, patuhi aturan grup (tautan/jualan sering dilarang).
- Komentar sebagai Halaman masing-masing; tautan afiliasi/produk sendiri di komentar pertama.
- Recycle hanya olah ulang; upload ulang persis dilarang.

## Alur wajib sebelum tayang/crosspost
1. **Variasi caption**: tulis template spintax dengan hook/intro/CTA yang benar-benar beda,
   lalu `distribusi.py variasi --grup "A,B,C"`. Kemiripan antar-variasi harus ≤0,85;
   bila gagal, tambah opsi — jangan paksa. Variasi kata saja tidak membuat konten "unik"
   di mata Meta; sesuaikan sudut pandang dengan audiens tiap grup.
2. **Checklist**: `distribusi.py cek --platform ... --permukaan grup|halaman|channel
   --label-ai ya --riwayat riwayat.txt ...`. Vonis JANGAN TAYANG = berhenti, perbaiki dulu.
   Label AI tetap diverifikasi mata di alur unggah Chrome PC/Studio.
3. **Catat saat menjadwalkan**: `tracker add` (akun, platform, judul, jadwal WIB, teks komentar
   pertama, label_ai, post_id bila ada) — pasangan `social_publishing_scheduled_ids`.
4. **Sesudah jam tayang**: `tracker due` untuk komentar pertama yang jatuh tempo; pasang sebagai
   Halaman, lalu `tracker komentar-selesai --id N`. Baris "LABEL AI BELUM ya" = antrean perbaikan
   prioritas tanggal terdekat (skill `ai_label_prepublish_gate`).

## Tag pengikut (batch mention) — jangan boros, jangan spam
- FB @everyone grup: ≤100 anggota semua boleh; 100–200 rb admin/mod saja; >200 rb tidak bisa.
  1×/hari/orang/grup + kuota grup 7 hari tak diterbitkan. Pilih dari dropdown.
- FB @followers Halaman/kreator: contoh batas Meta 1×/hari — hanya pos terpenting hari itu.
- FB @highlight: dilaporkan 3×/minggu (MUNGKIN, sumber sekunder).
- IG: tanpa batch mention; broadcast channel >1.000 pengikut publik.
- TikTok bulletin board ≥50.000 pengikut; YouTube notify subscribers + Community;
  X/LinkedIn tidak ada batch mention resmi.
- Selalu `tag cek` sebelum memakai, `tag catat` sesudahnya. Notifikasi tidak pernah dijamin;
  pemakaian berlebihan membuat anggota mematikan notifikasi/meninggalkan grup.

## Dilarang
Otomasi posting grup massal, akun palsu, scraping, mention massal manual, penjadwal yang
melewati label AI native, dan memposting caption identik ke banyak grup (sinyal spam Meta:
"posting repetitive content"; duplikat video dikurangi distribusinya).
