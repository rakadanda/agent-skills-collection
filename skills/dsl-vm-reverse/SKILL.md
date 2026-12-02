# Rekayasa Balik VM DSL JavaScript (DSL VM Reverse Engineering) — Analisis Statis Berizin

Metodologi analisis STATIS interpreter VM kustom berbasis JavaScript (bytecode VM di dalam berkas JS terobfuskasi): mengenali ciri VM, mengekstrak peta variabel & tabel opcode, dan mengklasifikasikan semantik instruksi — untuk memahami cara kerja aset yang berhak dianalisis, bukan untuk mengalahkan sistem perlindungan pihak ketiga.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `reverse-engineering/dsl-vm-reverse`, hulu zhaoxuya520/reverse-skill, MIT) — diadaptasi 29 Nov 2026. Vonis audit: POTONG BERAT — dibuang: penangkapan runtime & ekstraksi token sesi (jalur `getToken`), skema injeksi/penangkapan di browser terhadap mesin risk-control/captcha live, tabel kode status untuk menembus penolakan risk-control, dan seluruh langkah yang tujuannya melewati perlindungan layanan pihak ketiga. Dipertahankan: batas lingkup versi asal (fikstur lokal berizin saja) + analisis statisnya.

## ⚠️ GERBANG OTORISASI (WAJIB — selaras bb-methodology)

- Hanya untuk: berkas milik sendiri, fikstur lokal, aset program bug bounty/VDP yang lingkup tertulisnya mencakup analisis klien, atau penilaian berizin tertulis. Berkas yang "dikirim user" TIDAK otomatis membuktikan izin atas layanan live di baliknya.
- Sebelum analisis apa pun terhadap target yang bukan milik sendiri: minta user menyatakan target persis + otorisasi tertulis & lingkupnya, dan tunggu konfirmasi eksplisit (alur gerbang bb-methodology berlaku penuh).
- **Dilarang**: memakai hasil analisis untuk melewati captcha/risk-control/antibot layanan pihak ketiga, mengekstrak atau memutar ulang token sesi nyata, meniru sidik konteks browser untuk menipu server, atau mengotomatiskan akses yang ditolak pemilik layanan. Temuan tentang perlindungan pihak ketiga diperlakukan sebagai temuan keamanan: buktikan lokal, laporkan lewat jalur program — **user yang submit**.
- Kode tak dikenal TIDAK PERNAH dijalankan di lingkungan nyata: analisis statis; bila pembuktian lokal mutlak perlu, hanya di VM sekali pakai terisolasi tanpa akun nyata, tanpa jaringan keluar, dan sesudah gerbang di atas.

## Kapan dipakai

- Berkas JS milik sendiri/berizin yang ternyata menjalankan VM bytecode kustom dan perlu dipahami strukturnya (audit, interoperabilitas, dokumentasi warisan).
- Menilai seberapa kuat obfuskasi VM pada aset sendiri (sudut pandang defensif: apa yang mudah diekstrak penyerang).

Bukan untuk: JS Webpack biasa (itu bundel normal), WASM standar (awalan `\x00asm` — jalur analisis biner biasa), atau berkas yang asal/izinnya tidak jelas.

## Metode analisis statis

1. **Klasifikasi berkas (tanpa eksekusi)**: cek awalan (WASM?), proporsi byte nol (>20% mencurigakan biner, tetap verifikasi format), pola IIFE dengan variabel satu huruf & pemetaan konstanta angka, keberadaan loop dispatch `switch` besar, dan tabel konstanta terindeks. Cocok beberapa ciri → kandidat DSL VM.
2. **Ekstrak peta variabel**: dari bagian awal berkas, kumpulkan pemetaan `var X = <angka>` — konstanta yang disamarkan jadi nama; ini kunci membaca sisa berkas.
3. **Ekstrak & klasifikasikan opcode**: kumpulkan semua label `case N:` pada loop dispatch; untuk tiap opcode, baca potongan cabangnya dan klasifikasikan: BRANCH (menulis ulang penunjuk instruksi), CALL (memanggil fungsi dari tabel), ARITH, STORE, ALLOC, STRING, RETURN, EXCEPTION, TABLE. Format instruksi lazim pada kasus asal: bit 0–4 opcode, bit 5–9 sub-operasi, bit 10+ operan — perlakukan sebagai hipotesis per kasus, bukan protokol universal.
4. **Analisis tabel konstanta**: petakan rentang indeks yang dirujuk dan konteks tiap rujukan (string, indeks fungsi, angka) dari teks sumber saja.
5. **Lacak titik registrasi ekspor secara statis**: cari pola registrasi modul/factory dalam teks untuk memahami struktur — berhenti di pemahaman struktur; jangan mengeksekusi untuk memanen keluaran token/nilai runtime.
6. **Catat bukti & batas**: simpan peta opcode, ciri yang cocok/tidak, dan bagian yang belum terpetakan sebagai "belum ditinjau", bukan dianggap bersih.

## Daftar periksa akhir

- [ ] Otorisasi & lingkup tertulis terkonfirmasi lewat gerbang?
- [ ] Klasifikasi berkas selesai (VM / bukan VM / belum pasti)?
- [ ] Peta variabel awal terekstrak?
- [ ] Daftar opcode unik + klasifikasi per opcode terdokumentasi?
- [ ] Rentang rujukan tabel konstanta terpetakan?
- [ ] Tidak ada kode target yang dieksekusi, tidak ada token/sesi nyata yang disentuh?
- [ ] Bukti & keterbatasan tersimpan di catatan kasus user?

## Batas

- VM kustom sangat bervariasi; yang berpindah adalah metodologinya, bukan rincian opcode kasus asal (tabel opcode 0–25 versi asal adalah satu kasus Alibaba/AWSC — tidak dibawa sebagai fakta umum).
- Skill ini dokumen metodologi analisis statis; tidak membundel skrip penangkap, injektor, atau otomasi browser apa pun.
