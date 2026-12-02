# Rilis Aplikasi TB Pilar Utama

Pakai skill ini setiap kali mengubah aplikasi billing TB Pilar Utama (slug artefak tb-pilar-utama, repo private GitHub rakadanda/tb-pilar-utama). Prosedur ini dirangkum dari rilis-rilis yang terbukti sampai commit eb50720 (perbaikan cetak PC, 26 Nov 2026).

## Batas yang tidak boleh dilanggar

- Jangan pernah mengubah basis data SID live user atau berkas backup SID asli (~/workspace/user/files/23-11-2026_SP4_0_lx5p.SQL); semua pekerjaan memakai salinan di dalam aplikasi.

- Jaga pemisahan data pemilik dan kasir: harga pokok (HPP) dan laporan margin hanya tampil di fitur terkunci PIN Pemilik; jangan pernah menampilkan HPP di tampilan kasir, struk, atau berkas yang dilihat pelanggan.

- Setiap jalur cetak dan dokumen (thermal, A4, PDF, PNG, teks WhatsApp, Penawaran Proyek) wajib memuat rincian yang sama: bayar per metode, total pembayaran, uang diterima, kembalian, dan sisa.

## Alur perubahan

- Lakukan semua perubahan kode hanya lewat alat artefak pada slug tb-pilar-utama; jangan mengedit salinan repo secara langsung karena kedua salinan akan berbeda.

- Uji perubahan pada build artefak sebelum rilis: alur transaksi simpan → faktur bernomor server, pembayaran terpisah (tunai/transfer/QRIS), retur, dan antrean offline yang meminta nomor resmi saat sinkron.

- Setelah build benar, sinkronkan ke ~/workspace/tb-pilar-utama-repo dengan pola rsync yang sudah terbukti, mengecualikan app.db, node_modules, dan berkas media/sampah; periksa daftar berkas yang akan ikut sebelum commit.

- Commit dengan pesan yang menyebut fitur dan perbaikan secara spesifik, lalu push; sebutkan hash commit ke user sebagai bukti rilis.

## Verifikasi dan tindak lanjut

- Bedakan status dengan tegas: "kode terpasang" bukan "terbukti di perangkat user". Uji perangkat nyata (printer thermal 80mm USB, BLE, kamera barcode, unggah QRIS) adalah milik user di PC toko; catat yang belum teruji sebagai tindak lanjut terbuka, bukan sebagai selesai.

- Bila user melaporkan masalah dari screenshot atau uji langsung, perbaiki dari bukti itu, rilis ulang dengan prosedur yang sama, dan minta uji ulang pada titik yang persis gagal.

- Catat perubahan perilaku penting (aturan harga, modal, nomor faktur, mode offline) ke memori/goal aplikasi toko pada hari yang sama agar sesi berikutnya tidak bekerja dari asumsi lama.
