---
name: shopee_affiliate_reels
description: Buat Reel afiliasi Shopee gaya kreator outfit — foto model virtual memakai produk dengan latar studio tetap, dianimasikan jadi video loop pendek, caption judul produk atau pancingan komentar "Mau", komentar link afiliasi siap pasang. Dipakai saat pengguna mengirim link/foto produk Shopee atau meminta Reel jualan/afiliasi.
---

# Skill Afiliasi Shopee (Reel Jualan) — adaptasi lokal

> Diadaptasi dari tutorialunfaed3/Shopee-Affiliate-Reels-skill (MIT, dibuat
> bersama tuan murad/abdmurad dan Muse, 9 Des 2026) — diaudit 11 Des 2026:
> AMAN (hanya markdown, tanpa skrip). Adaptasi lokal: rute Gemini/Veo
> DIBUANG (jalur itu ditutup user; video AI gerak penuh terblokir wilayah) —
> animasi memakai animatic/Ken Burns ffmpeg dari foto model; label AI native
> WAJIB dicentang di setiap unggahan (bukan "bila ditawarkan"); caption
> dilewatkan humanize --social; disclosure afiliasi tertulis wajib; produk
> diutamakan Shopee Mall/Star+/XTRA yang memenuhi syarat komisi.

Pola akun afiliasi outfit yang dianalisa: satu model virtual + satu latar
studio tetap, foto produk dianimasikan jadi loop ±10 detik, musik tren dari
pustaka resmi, stiker/link afiliasi Shopee, caption judul produk atau
pancingan komentar "Mau", posting borongan terjadwal.

## Kapan dipakai
- Pengguna mengirim link produk Shopee atau foto produk dan meminta Reel jualan.
- Pengguna menyebut "skill afiliasi", "reel jualan", atau konten promosi produk Shopee.

## Input yang dibutuhkan
1. Produk: link Shopee ATAU foto produk (foto model memakai produk lebih baik).
2. Link afiliasi Shopee milik pengguna untuk produk itu. Muse tidak
   membuatkan akun afiliasi; data identitas (NIK, rekening) hanya diisi di
   aplikasi resmi Shopee, tidak pernah di chat.
3. Kategori target (default: outfit wanita kekinian).

## Alur kerja
1. **Pilih produk tren.** Catat judul produk persis dari listing Shopee —
   judul itu jadi caption. Utamakan Shopee Mall / Star+ / Star Seller /
   produk XTRA agar memenuhi syarat promosi afiliasi. Periksa harga dan
   komisi dari listing saat itu juga; jangan mengarang angka.
2. **Siapkan foto model.** Bila foto hanya produk polos tanpa model, buat
   gambar model virtual memakai produk itu (media image tool) dengan latar
   studio tetap: dinding gelap, dekor geometris, cahaya hangat dari kanan —
   latar dan wajah/gaya rambut model yang sama untuk semua produk agar akun
   terlihat satu brand. Foto referensi produk adalah acuan pakaian, bukan
   identitas wajah. Produk harus digambar sesuai foto aslinya — jangan
   mengarang detail pakaian.
3. **Animasikan jadi video loop ±10 detik.** Rute lokal: animatic dari foto
   model dengan zoom-pan halus + gerakan kain semu (ffmpeg Ken Burns),
   vertikal 9:16, loop mulus kembali ke pose awal. Sampaikan jujur formatnya
   slideshow gambar bergerak, bukan video AI gerak penuh.
4. **Cek frame hasil.** Ekstrak frame detik 1/5/9: 9:16, wajah/tangan tidak
   cacat, pakaian tidak berubah bentuk/warna, latar tidak melengkung parah,
   pose akhir mendekati pose awal. Gagal → buat ulang sekali; masih gagal →
   ganti foto sumber dan laporkan.
5. **Musik.** Pakai musik tren dari pustaka Facebook/Instagram/TikTok saat
   posting. Video dikirim tanpa musik bakar agar tidak kena hak cipta.
6. **Caption + pancingan komentar.** Dua pola bergantian, lalu lewatkan
   humanize --social:
   - Judul produk persis dari Shopee.
   - Pancingan: "Komen 'Mau' kalau kamu mau link produknya".
   Caption wajib memuat disclosure afiliasi tertulis.
7. **Komentar link afiliasi.** Siapkan teks komentar berisi link afiliasi
   pengguna; dipasang sebagai Halaman/akun sendiri setelah Reel tayang, lalu
   disematkan. Bila ada stiker produk Shopee "Memenuhi syarat komisi",
   pakai stiker itu. Jangan pernah memakai link afiliasi orang lain —
   periksa parameter link yang diterima.
8. **Posting borongan.** 2–4 Reel produk per hari di jam ramai audiens,
   terjadwal native bila platform mendukung. Label AI native WAJIB
   dicentang pada alur unggah setiap platform — tanpa kecuali.

## Aturan aman
- Komisi berasal dari Shopee Affiliate, bukan monetisasi Facebook. Jangan
  menjanjikan penghasilan; komisi bergantung pembelian lewat link/stiker.
- Konten cukup orisinal: model virtual + latar buatan sendiri, bukan foto
  seller mentah apa adanya. Jangan memakai wajah orang asli tanpa izin.
- Label AI native wajib; teks disclosure di caption tidak menggantikannya.
- Musik hanya dari pustaka resmi platform.
- Link afiliasi hanya milik pengguna sendiri.

## Output tiap produk
- Video MP4 9:16 ±10 detik (tercek frame).
- Caption siap salin + disclosure.
- Teks komentar link afiliasi siap pasang.
- Catatan musik tren yang disarankan.

Prompt foto model, cek frame, dan templat caption: references/prompt-dan-caption.md.

## Kredit
skill github by: abdmurad (MIT) — adaptasi lokal Muse, 11 Des 2026.
