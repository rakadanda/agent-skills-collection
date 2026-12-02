# Pola Pengujian End-to-End (E2E Testing Patterns)

Membangun suite E2E yang andal, cepat, dan terawat untuk alur kritis aplikasi user — terutama alur kasir superapp billing TB Pilar Utama (tambah transaksi, cetak, sinkron offline) dan halaman web toko — supaya regresi tertangkap sebelum sampai ke kasir sungguhan.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `e2e-testing-patterns`, komunitas) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — metodologi teks, contoh memakai akun fixture khusus; rujukan berkas resources asal yang tidak ikut dibuang.

## Kapan dipakai
- Menyiapkan atau memperbaiki suite E2E untuk alur pengguna kritis (login kasir, penjualan, pembayaran, cetak struk).
- Men-debug test yang flaky (kadang lulus, kadang gagal tanpa perubahan kode).
- Menetapkan standar E2E sebelum rilis aplikasi toko / PilarBox.
Bukan untuk: unit/integration test saja, atau lingkungan yang tidak bisa menyediakan akun/data uji yang aman.

## Metode
1. **Pilih perjalanan kritis dulu.** Daftarkan perjalanan yang bila rusak = uang/data hilang (penjualan tercatat, nomor faktur unik, stok berkurang). E2E hanya untuk ini; sisanya cukup unit/integration.
2. **Selector stabil.** Gunakan peran/teks yang terlihat pengguna (getByRole dan sejenisnya), bukan selector CSS rapuh atau XPath posisi.
3. **Data & akun uji terisolasi.** Akun fixture khusus, data uji yang bisa dibuang, tidak pernah data produksi toko. Setiap test mandiri: buat datanya, pakai, bersihkan.
4. **Aserti yang teramati.** Tunggu keadaan yang benar-benar terlihat (pesan error muncul, halaman tujuan tercapai), bukan sleep tetap. Contoh pola: login invalid kadang "tampak berhasil" karena error dibaca sebelum render selesai — asertikan elemen alert berisi teks error DAN pastikan dashboard tetap tidak bisa diakses.
5. **Retry bukan obat.** Test yang lulus karena retry = sinyal cacat (produk atau test). Simpan bukti kegagalan pertama (trace, screenshot, log); diagnosis dulu, jangan menaikkan timeout membabi buta.
6. **CI:** jalankan paralel bila aman, simpan artefak kegagalan, dan pisahkan test mock dari cek integrasi nyata — backend yang di-mock hanya membuktikan batas mock-nya.

## Pagar
- Jangan pernah menjalankan test destruktif terhadap produksi atau database SID toko yang live.
- Keluaran test dibersihkan dari data sensitif sebelum dibagikan.
- Pembaruan snapshot/baseline yang "memperbaiki" test bisa menyembunyikan regresi — tinjau diff-nya sebagai perubahan perilaku, bukan formalitas.
