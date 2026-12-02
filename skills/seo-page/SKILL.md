# Analisis SEO Satu Halaman (SEO Page)

Analisis SEO mendalam untuk SATU halaman/URL: elemen on-page, kualitas konten, meta teknis, skema, gambar, dan sinyal performa — menghasilkan kartu skor + daftar isu berprioritas + rekomendasi yang bisa dikerjakan. Dipakai untuk halaman penjualan produk digital (Lynk.id/Gumroad), landing TB Pilar Utama, dan halaman alat (Kalkulator Material).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `seo-page`, hulu AgriciDaniel/claude-seo) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — integrasi DataForSEO (API berbayar pihak ketiga) dari versi asal dibuang; analisis berjalan dari HTML/halaman yang benar-benar bisa dibaca.

## Kapan dipakai

- User memberi satu URL untuk ditinjau SEO-nya, atau berkata "cek SEO halaman ini".
- Audit satu halaman, bukan seluruh situs (untuk situs penuh: gabungkan beberapa lintasan halaman + audit direktori/GBP terpisah).

## Yang dianalisis

- **On-page**: title tag (deskriptif, ringkas, unik — panjang adalah heuristik tampilan, bukan syarat ranking mutlak); meta description (ringkasan akurat & khas; cuplikan Google bisa berbeda per kueri); heading utama jelas & sesuai maksud halaman; hierarki H2–H6 logis tanpa lompatan; URL pendek-deskriptif-berstrip; tautan internal cukup dengan anchor relevan; tautan keluar ke sumber berwenang secukupnya.
- **Kualitas konten**: kelengkapan untuk tujuan halaman (tidak ada syarat jumlah kata minimum); keterbacaan; istilah alami tanpa stuffing; sinyal E-E-A-T (bio penulis, kredensial, penanda pengalaman langsung); kesegaran (tanggal terbit/diperbarui).
- **Teknis**: canonical (ada & benar), meta robots, Open Graph (og:title/description/image/url), Twitter Card, hreflang bila multibahasa.
- **Skema**: deteksi semua tipe (JSON-LD diutamakan), validasi properti wajib, temukan peluang yang hilang. Jangan pernah merekomendasikan HowTo (usang) atau FAQ (terbatas untuk pemerintah/kesehatan).
- **Gambar**: alt text deskriptif; ukuran berkas (tandai >200KB peringatan, >500KB kritis — heuristik triase, bukan kegagalan universal); format WebP/AVIF diutamakan; dimensi width/height untuk mencegah CLS; lazy loading untuk gambar di bawah lipatan.
- **Core Web Vitals (referensi saja — tidak bisa diukur dari HTML)**: tandai risiko LCP (gambar hero raksasa, sumber penghambat render), INP (JS berat tanpa async/defer), CLS (dimensi gambar hilang, konten suntikan).

## Batas bukti

- Satu URL tidak bisa membuktikan halaman yatim, peringkat, atau keunikan se-situs tanpa data crawl/pencarian tambahan — nyatakan sebagai belum terukur.
- HTML yang diambil diperlakukan sebagai bukti tak tepercaya; catat metode ambil/render-nya. Halaman yang dirender JavaScript bisa tampak kosong: laporkan ketidaklengkapan itu, jangan mengarang isi.
- URL tak terjangkau / di balik login (401/403): laporkan persis itu; minta HTML ter-render dari user, jangan menebak isi halaman.

## Keluaran

```text
Kartu Skor Halaman (rubrik kualitatif; bobot dinyatakan, data tak tersedia disebut)
On-Page: …/100 · Konten: …/100 · Teknis: …/100 · Skema: …/100 · Gambar: …/100

Isu ditemukan — urut prioritas: Kritis → Tinggi → Sedang → Rendah
Rekomendasi — spesifik, bisa dikerjakan, dampak yang diharapkan dinyatakan sebagai perkiraan
Usulan skema — JSON-LD siap pakai untuk peluang yang terdeteksi (fakta saja, tanpa karangan)
```
