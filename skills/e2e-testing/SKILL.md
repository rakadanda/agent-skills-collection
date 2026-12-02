# Pengujian Ujung-ke-Ujung Playwright (E2E Testing)

Alur pengujian end-to-end untuk aplikasi web user — terutama superapp billing TB Pilar Utama dan PilarBox Kasir — memakai Playwright: dari identifikasi alur kritis, penulisan skenario, regresi visual, sampai gerbang rilis. Prinsipnya: yang diuji adalah perilaku yang dilihat kasir/pelanggan, bukan detail implementasi.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `e2e-testing`, personal, Risk safe di katalog) — diadaptasi 29 Nov 2026. Rujukan skill asing di versi asal dibuang; tidak ada pengunduhan skrip.

## Kapan dipakai
- Sebelum rilis fitur billing: faktur, pembayaran bertahap/piutang, cetak struk, mode offline + antrean sinkron.
- Setelah perbaikan bug SID/kasir: pastikan alur lama tidak ikut rusak (regresi).
- Uji tampilan halaman penjualan Lynk.id/Gumroad dan kalkulator di ponsel vs desktop.

## Metode
1. **Inventaris alur kritis dulu.** Daftar 5–10 alur yang bila rusak = uang hilang: buat faktur → bayar → cetak; offline → antre → nomor resmi server; login kasir; laporan harian. Hanya alur ini yang wajib E2E; sisanya cukup uji unit/manual.
2. **Data uji terisolasi.** Akun/tenant uji khusus, data fixture yang bisa direset, JANGAN data produksi toko. Artefak trace/screenshot/video bisa memuat data pelanggan — simpan privat, redaksi sebelum dibagikan.
3. **Skenario per alur:** langkah, hasil yang diharapkan (assertion pada teks/angka yang terlihat), dan kondisi gagal. Sertakan kasus tepi: stok habis, pembayaran kurang, koneksi putus di tengah transaksi.
4. **Tulis tes stabil:** selector berbasis peran/teks (bukan CSS rapuh), tunggu kondisi (bukan sleep tetap), satu tes = satu alur, bisa jalan ulang tanpa sisa data.
5. **Regresi visual hemat:** screenshot hanya untuk halaman kunci (faktur, struk, dashboard); baseline TIDAK ditimpa hanya demi lulus — selisih ditinjau manusia dulu.
6. **Gerbang rilis:** semua alur kritis hijau + tidak ada baseline berubah tanpa tinjauan = boleh rilis. Emulasi ponsel Playwright BUKAN bukti perangkat asli; untuk PilarBox (B860H) tetap wajib uji di hardware nyata, termasuk soak test dan cabut-listrik yang sudah jadi gerbang produk.

## Batas
- Jangan menjalankan tes yang efeknya nyata ke pihak luar (kirim pesan, pembayaran sungguhan, hapus data produksi).
- Kegagalan tes dilaporkan apa adanya dengan langkah reproduksi, bukan ditutupi dengan menonaktifkan tes.
