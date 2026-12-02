# Audit UX (UX Audit)

Mengudit layar/alur terhadap 10 heuristik kegunaan Nielsen ditambah pemeriksaan khusus seluler, dengan keluaran berupa temuan berperingkat dan bisa direproduksi — bukan kesan umum. Dipakai untuk aplikasi kasir/billing TB Pilar Utama (dipakai kasir nyata di PC & HP), halaman penjualan Lynk.id/Gumroad, dan Kalkulator Material.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `ux-audit`, hulu: bitjaru/styleseed) — diadaptasi 29 Nov 2026. Rujukan perintah sistem desain asal (`/ss-*`) dibuang; skill ini berdiri sendiri dan tidak bergantung token desain pihak ketiga.

## Kapan dipakai

- Sebelum rilis layar baru superapp billing/PilarBox, atau saat pengguna nyata tersandung di alur yang sama berulang kali.
- Halaman penjualan berkonversi buruk dan penyebabnya belum jelas (pasangkan dengan audit CRO: skill ini menilai kegunaan, CRO menilai penawaran).
- Meninjau alur seluler yang selama ini hanya diuji di desktop.

## Kerangka: 10 heuristik Nielsen (daftar periksa)

1. **Visibilitas status sistem** — apakah pengguna tahu apa yang sedang terjadi (simpan, antrean offline, sinkronisasi)?
2. **Kecocokan dengan dunia nyata** — istilah pengguna (nota, piutang, partai/ecer), bukan istilah sistem.
3. **Kendali & kebebasan pengguna** — batal/urung yang jelas, keluar dari alur tanpa kehilangan data.
4. **Konsistensi & standar** — pola yang sama untuk tindakan yang sama di semua layar.
5. **Pencegahan galat** — cegah sebelum terjadi (konfirmasi untuk tindakan destruktif, format harga terstruktur).
6. **Kenali, jangan mengingat** — pilihan terlihat, bukan dihafal; nilai terakhir dan bawaan yang masuk akal.
7. **Fleksibilitas & efisiensi** — jalan pintas untuk pengguna mahir (kasir cepat) tanpa menghukum pemula.
8. **Desain estetis & minimalis** — tidak ada elemen yang berebut perhatian dengan tugas utama.
9. **Pulih dari galat** — pesan galat bahasa manusia yang menyebut cara memperbaikinya.
10. **Bantuan & dokumentasi** — bantuan singkat di tempat yang dibutuhkan, bukan manual terpisah.

## Pemeriksaan seluler tambahan

- Target sentuh cukup besar; tindakan utama dalam jangkauan ibu jari; tidak ada tindakan penting yang hanya bisa ditemukan lewat hover/klik kanan.
- Alur tetap utuh pada koneksi buruk dan saat offline (untuk billing: antrean transaksi harus terlihat statusnya).
- Teks terbaca di cahaya toko; kontras cukup untuk pengguna berusia lanjut.

## Pencegahan pola gelap

Tandai dan tolak: hitung mundur palsu, preseleksi biaya tambahan, tombol batal yang disembunyikan/dikaburkan, dan konfirmasi berbelit untuk berhenti berlangganan. Temuan pola gelap = tingkat keparahan tertinggi.

## Format keluaran

Per temuan: layar/alur, heuristik yang dilanggar, langkah reproduksi, keparahan (kritis/sedang/kecil), dan perbaikan yang diusulkan. Akhiri dengan 3 perbaikan berdampak terbesar bila waktu hanya cukup untuk tiga.
