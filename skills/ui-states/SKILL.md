# Keadaan UI yang Sering Dilupakan (UI States)

Merancang & membangun keadaan layar di luar happy path — pakai pertama, kosong, memuat, parsial, error, offline, validasi, tanpa izin, sukses, konten ekstrem, aksi sibuk — karena pengguna nyata pertama kali bertemu justru keadaan-keadaan itu.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `ui-states`, hulu: UXKIN, MIT) — diadaptasi 29 Nov 2026. Audit: POTONG — bagian koneksi MCP UXKIN berbayar (server contoh layar produk lain) dibuang; skill ini bekerja mandiri tanpa akun/token/server apa pun.

## Kapan dipakai

- Membangun/meninjau layar superapp billing TB Pilar Utama & PilarBox: daftar transaksi, stok, piutang, pencarian pelanggan — terutama mode **offline WAJIB** kasir: layar harus jujur soal koneksi tanpa mengunci pekerjaan.
- "Selesaikan layar ini" / membuat UI siap produksi pada halaman produk digital dan direktori Google.

## Langkah 1 — Daftarkan keadaan per layar

Untuk tiap layar/komponen yang menampilkan, memuat, atau mengubah data, saring daftar ini dan simpan yang bisa terjadi:

| Keadaan | Pertanyaan |
|---|---|
| Pakai pertama | Apa yang dilihat sebelum ada data apa pun? |
| Kosong | Daftar/pencarian/filter tanpa hasil? |
| Memuat | Apa yang tampil selama memuat, dan berapa lama? |
| Parsial | Sebagian data tiba, sebagian gagal? |
| Error | Permintaan gagal/timeout? |
| Offline | Tidak ada koneksi? |
| Validasi | Input salah/kurang/terlalu panjang? |
| Izin | Akses/fitur/izin perangkat tidak ada? |
| Sukses | Bagaimana pengguna tahu aksinya berhasil? |
| Konten ekstrem | Nama sangat panjang, gambar hilang, angka nol/raksasa, item sangat banyak |
| Aksi sibuk | Selama tombol bekerja, apa yang terjadi? |

Tulis daftarnya sebelum membangun; konfirmasi perilaku penting ke user bila tidak jelas.

## Langkah 2 — Bangun tiap keadaan dengan benar

- **Pakai pertama & kosong**: jelaskan guna tempat ini + langkah berikutnya sebagai tombol ("Tambah transaksi pertama"), bukan sekadar "Tidak ada data". Kosong karena filter/pencarian berbeda: nyatakan itu dan tawarkan menghapus filter.
- **Memuat**: jaga layout stabil — placeholder berbentuk konten untuk daftar/kartu, spinner sebaris untuk area kecil, progres untuk tugas panjang; jangan memblokir seluruh layar demi sebagian. Bila > beberapa detik, katakan apa yang sedang terjadi.
- **Error**: bahasa awam tentang apa yang salah + apa yang bisa dilakukan + aksi (Coba lagi / Ubah / Hubungi dukungan). Pertahankan yang sudah diketik pengguna. Jangan pernah menampilkan kode error mentah/stack trace.
- **Offline**: tunjukkan koneksi hilang, data yang sudah termuat tetap terlihat, pekerjaan masuk antrean lokal (untuk kasir: transaksi tersimpan lokal dengan status "menunggu sinkron"), coba lagi otomatis saat koneksi pulih bila aman.
- **Validasi**: periksa pada saat yang tepat (saat meninggalkan field / saat submit, bukan tiap ketukan), pesan di samping field, sebutkan cara memperbaikinya.
- **Izin/fitur tidak ada**: jelaskan yang kurang dan cara mendapatkannya; sisa layar tetap bisa dipakai.
- **Sukses**: konfirmasi singkat di tempat (pesan pendek / item muncul di daftar); tawarkan Urungkan untuk aksi yang menghapus.
- **Konten ekstrem**: potong teks panjang dengan nilai penuh tetap dapat diakses, gambar punya fallback, angka besar terformat, daftar panjang dipaginasi/divirtualkan.
- **Aksi sibuk**: tombol nonaktif + indikator selama berjalan, agar tidak terkirim dua kali (kritis untuk tombol "Simpan Transaksi"/"Bayar").

Pakai komponen & gaya bahasa proyek yang sudah ada untuk semua keadaan; jangan mengarang tampilan baru khusus keadaan ini.

## Langkah 3 — Periksa tiap keadaan secara nyata

Munculkan sungguhan: data kosong, permintaan lambat/gagal (mock/flag uji/throttling), mode offline, teks sangat panjang — pada lebar ponsel dan desktop. Perbaiki dan periksa ulang. Laporkan keadaan yang dibangun, yang diperiksa & caranya, dan yang masih butuh keputusan user (mis. redaksi pesan error dari backend).

## Batas

Perilaku yang bergantung backend (redaksi error persis, kebijakan retry) mungkin butuh masukan user; bila keadaan tidak bisa dipicu untuk diperiksa, katakan apa yang belum terverifikasi.
