# Pembersihan Aman Aplikasi Vibe-Coded (Vibe Code Cleanup)

Mengubah aplikasi fullstack hasil bangun-cepat (Next.js/React/Node) menjadi baseline produksi yang terawat — dengan bedah kecil yang terbukti aman, bukan pembongkaran besar: hanya buang yang terbukti mati, validasi sesudah setiap batch.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `vibe-code-cleanup`, komunitas) — diadaptasi 29 Nov 2026. Audit: POTONG ringan — audit variabel lingkungan versi asal menyebut `.env.local`; adaptasi ini hanya membandingkan NAMA variabel dari `.env.example`, tidak pernah membaca/menampilkan nilai berkas env asli.

## Kapan dipakai

- Aplikasi web user (versi web TB Pilar Utama, halaman produk) yang "jalan tapi berantakan": impor rusak, logika duplikat, kode mati, sisa debug.
- Sebelum peluncuran/serah terima, atau sebelum fitur besar ditambahkan ke basis kode yang rapuh.

## Filosofi

**Bedah, bukan demolisi.** Jangan: menulis ulang sistem yang bekerja demi kosmetik; mengganti slug rute/endpoint API yang mungkin terindeks/ter-cache pemanggil; mengubah kontrak API, skema DB, atau alur auth; menghapus berkas yang belum terverifikasi tak terpakai; menumpuk perubahan besar dalam satu commit. Selalu: perubahan kecil, tertarget, bisa dibalik; validasi sesudah tiap batch bermakna; utamakan helper bersama di atas blok salin-tempel; jaga kompatibilitas mundur.

## Alur

1. **Rekonaisans (baca sebelum menyentuh)** — petakan rute/halaman, jalankan pemeriksa tipe untuk menemukan impor rusak, cari sisa `console.log`/`debugger`/TODO-HACK. Dokumentasikan temuan; belum mengubah apa pun.
2. **Perbaiki impor rusak dulu** — penyebab gagal bangun nomor satu. Aturan: perbaiki rujukan impornya; jangan hapus berkas yang dirujuk kecuali terbukti tak terpakai di mana pun.
3. **Identifikasi kode mati (verifikasi sebelum membuang)** — kandidat hanya bila: tidak diimpor berkas lain (terkonfirmasi grep), tidak dirujuk config/sitemap/manifes rute, bukan URL publik. Periksa juga impor dinamis, konvensi framework, string runtime, ekspor paket, dan konsumen eksternal sebelum menghapus.
4. **Konsolidasikan logika berulang jadi helper** — hanya pola yang muncul 3+ kali (metadata SEO, pembungkus fetch + penanganan error, utilitas format). Biarkan: logika bisnis sekali-pakai, handler rute berkontrak berbeda, apa pun yang menyentuh skema DB/auth.
5. **Audit variabel lingkungan** — daftar NAMA variabel yang dipakai kode, bandingkan dengan `.env.example`; tandai yang dipakai tapi tak terdokumentasikan. Jangan pernah membaca nilai env asli ke laporan, jangan pernah memasukkan rahasia ke version control.
6. **Validasi sesudah setiap batch** — cek tipe + lint + build + test yang ada. Bila build/tipe rusak → kembalikan batch terakhir sebelum lanjut.
7. **Strategi commit** — satu unit logis per commit (perbaikan impor / konsolidasi helper / penghapusan terverifikasi / standardisasi env dipisah), agar rollback mudah dan riwayat bisa dijelaskan.

## Wilayah terlarang (kecuali ada bug terverifikasi)

Slug/jalur halaman (bisa terindeks Google), kontrak rute API (pemanggil bergantung bentuk persisnya), skema DB/model data (butuh migrasi), logika alur auth (peka keamanan), konfigurasi integrasi pihak ketiga, halaman perkakas yang sedang dipakai pengguna.

## Daftar periksa selesai

Impor utuh & cek tipe lulus · kode mati terbuang hanya yang terverifikasi · helper bersama untuk pola 3+ · tanpa rahasia/URL lokal tertanam di kode · semua nama env terdokumentasi di `.env.example` · build & test lulus · tiap commit terlingkup dan bisa dijelaskan.

## Batas

Maksud produk tidak bisa disimpulkan dari kode saja — konfirmasi perilaku sebelum menghapus rute/komponen/kontrak/model. Pembersihan berjalan dalam batch kecil tertinjau karena refactor luas menyembunyikan regresi.
