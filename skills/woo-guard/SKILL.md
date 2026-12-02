# Penjaga Kode WooCommerce (Woo Guard)

Pass peninjauan sesudah-kode-ditulis untuk ekstensi WooCommerce: menangkap kegagalan sistematis kode hasil AI — order dibaca sebagai post, uang dihitung dengan float, validasi checkout hanya di JavaScript — sebelum kode itu tayang di toko yang memproses uang sungguhan.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `woo-guard`, hulu: amElnagdy/guard-skills, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — metodologi review murni, tanpa eksekusi/akses apa pun. Berkas referensi detail versi asal tidak ikut terbundel; aturan intinya ditulis lengkap di sini.

## Kapan dipakai

- Bila suatu saat kanal jualan user memakai WordPress/WooCommerce (toko daring produk fisik Set Dekor Semen, atau situs Rumah Syariah) dan ada ekstensi/kustomisasi checkout/integrasi pembayaran-pengiriman yang ditulis atau diubah.
- Mode review: user meminta audit kode WooCommerce — jalan aturan, hasilkan laporan temuan, JANGAN mengedit kecuali diminta.

## Persiapan (konteks proyek dulu)

1. Baca instruksi proyek + rentang versi WooCommerce yang didukung ekstensi.
2. Tentukan mode penyimpanan order yang harus didukung: HPOS, legacy posts, atau keduanya (asumsi default: keduanya).
3. Tentukan checkout yang berjalan: Blocks/Store API, shortcode legacy, atau keduanya — hook yang satu tidak menyala di yang lain.
4. Pastikan eksekusi `wc_*` dijaga keberadaan WooCommerce (`class_exists('WooCommerce')` / feature check) sebelum callback berjalan.

## Lantai keamanan (semua mode, keparahan maksimum)

- Semua keluaran di-escape dengan fungsi `esc_*` yang sesuai konteks.
- Input divalidasi/dinormalisasi menurut sumbernya (`wp_unslash` untuk superglobal form WordPress, bukan untuk byte JSON/webhook mentah).
- Penulisan sesi/form: cek capability/kepemilikan objek + nonce; webhook: verifikasi tanda tangan penyedia + kendali replay + pengikatan ke order yang benar.
- Setiap query bervariabel lewat `$wpdb->prepare()`.

## Aturan wajib (must fix)

1. **Order bukan post** — akses order hanya via CRUD API (`wc_get_order()`, `$order->get_meta()`, `update_meta_data()` + `save()`). Terlarang pada data order: `get_post_meta()/update_post_meta()`, query `post_type => shop_order`, join `$wpdb` langsung ke postmeta — jalan di toko legacy, diam-diam rusak di HPOS.
2. **Tulis lewat objek CRUD + save()** — produk/pelanggan/kupon lewat objek CRUD-nya; stok lewat semantik `wc_update_product_stock()`; status order lewat `$order->update_status()` (agar email & hook yang diharapkan toko ikut menyala).
3. **Deklarasikan kompatibilitas** — ekstensi yang menyentuh order mendeklarasikan kompatibilitas HPOS (`custom_order_tables`); yang menyentuh checkout mendeklarasikan `cart_checkout_blocks` (atau ketidakcocokan, dengan jujur). Deklarasi = niat, bukan bukti teruji.
4. **Validasi checkout di server** — di `woocommerce_checkout_process` (legacy) atau skema ekstensi Store API (Blocks). Validasi JS hanya UX.
5. **Uang bukan float** — simpan via `wc_format_decimal()`, tampilkan via `wc_price()`, aritmetika mengikuti pengaturan pajak/pembulatan WooCommerce. Tanpa simbol mata uang karangan, tanpa `number_format()` pada harga, tanpa kesetaraan float pada total.

## Aturan sebaiknya (should fix)

6. **Disiplin konteks runtime** — `WC()->cart`/`session` bisa tidak ada di REST/cron/CLI/admin; jangan mengasumsikan pelanggan login di callback webhook/gateway; verifikasi nama hook/fungsi ada di rentang versi yang didukung.
7. **Hook di atas override templat** — urutan preferensi: hook/filter bawaan → filter `woocommerce_locate_template` → override tema. Override templat di dalam plugin membekukan salinan satu versi.
8. **Pekerjaan latar berskala** — batch/sinkron/webhook fan-out lewat Action Scheduler, bukan loop WP-Cron mentah; handler harus idempoten (event order nyata menyala lebih dari sekali).

## Uji webhook pembayaran (contoh penentu)

Verifikasi tanda tangan atas byte mentah yang tak disentuh, petakan ID pembayaran penyedia ke order yang dimaksud, bandingkan mata uang & jumlah, deduplikasi ID event — lalu uji: event yang sama dua kali, dan event untuk order lain. Tanda tangan valid saja tidak cukup.

## Self-check sebelum serah

Grep diff: `get_post_meta|update_post_meta|shop_order` menyentuh order? Ada penulisan yang melewati `save()` CRUD? Deklarasi kompatibilitas ada? Validasi server-side untuk checkout yang benar-benar berjalan? Aritmetika float/simbol uang karangan? Akses cart/session di konteks REST/cron? Berkas templat di dalam plugin? Lantai keamanan lolos semua?

## Format temuan (mode review)

```text
**Pelanggaran Aturan N** di `path/file.php:<baris/fungsi>`
- Apa: <satu kalimat>
- Risiko: <kerusakan HPOS / hook terlewat / uang salah / checkout tertembus>
- Perbaiki: <satu kalimat>
```
Kelompokkan per berkas, temuan Aturan 1–5 dulu; berkas bersih tidak disebut.

## Batas

Tidak menilai konfigurasi toko, tema, atau akun penyedia pembayaran; tidak memutuskan harga/logika bisnis — hanya menjaga cara kode WooCommerce dikirim.
