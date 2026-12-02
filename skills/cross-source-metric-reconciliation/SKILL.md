# Rekonsiliasi Metrik Lintas Sumber

Dipakai saat dua sistem melaporkan angka berbeda untuk metrik yang sama dan seseorang harus memutuskan angka mana yang dipercaya, menjelaskan selisihnya, dan menyampaikan SATU angka beserta basisnya. Di kolam user ini hidup di: Laporan Sosmed pagi/malam (API YouTube vs Studio vs Radar), Facebook Insights vs log program, dan evaluasi gerbang 14/30 hari semua kolam.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `cross-source-metric-reconciliation`, komunitas; lisensi tidak dinyatakan di file asal — adaptasi ini penulisan ulang metodologi, bukan salinan) — diadaptasi 29 Nov 2026. Read-only by design: skill ini tidak pernah menulis, mengubah, atau memperbaiki data di sistem mana pun.

## Kapan dipakai

- User mengutip dua angka berbeda untuk metrik yang sama ("Studio bilang X, API bilang Y, yang benar mana?").
- Laporan berkala tersendat karena total antar sistem tidak cocok.
- Angka gerbang (hari ke-14/30) harus ditetapkan dari sumber yang bertentangan sebelum vonis dibuat.
- Bukan untuk: satu sumber dengan bug konsistensi internal (itu tugas debugging kualitas data), atau merancang pelacakan baru.

## Prasyarat

Akses baca-saja ke tiap sistem pemegang metrik (minimal dua sumber), nama metrik, periode laporan, zona waktu pelaporan (WIB untuk user), dan toleransi yang dinyatakan — atau izin menetapkan toleransi bawaan (langkah 2f).

## Cara kerja

### 1. Tetapkan masukan — definisi sebelum angka
Nama metrik bukan definisi; kebanyakan perselisihan angka adalah perselisihan definisi. Nyatakan eksplisit:
1. Entitas: channel/Halaman/akun/program mana.
2. Populasi: rekaman apa saja yang masuk lingkup (hanya video publik? termasuk terjadwal? hanya pesanan terbayar?).
3. Aturan inklusi: penghapusan, pembatalan, konten privat/tidak publik, data uji.
4. Periode: instans mulai & akhir persis, satu zona waktu, aturan untuk rekaman di tepi batas.
5. Mata uang & basis nilai bila uang terlibat.
6. Granularitas: jumlah baris harian vs satu endpoint agregat.
7. Waktu as-of: kapan tiap angka dibaca. Angka tanpa cap waktu bukan bukti.

Masukan hilang dan user tak tersedia → catat sebagai ASUMSI di keluaran, jangan pernah menyajikannya sebagai fakta. Ingat fakta tetap lingkungan ini: API YouTube hanya melihat video PUBLIK — selisih jumlah video API vs Studio hampir selalu komposisi (video terjadwal/belum tayang), bukan kesalahan.

### 2. Kerjakan
**2a. Tarik angka tiap sumber apa adanya.** Pakai definisi bawaan tiap sistem; catat query/filter/cap waktu ekspor di samping nilainya. Jangan memaksa dua sistem sepakat dengan mengedit query sampai cocok, dan jangan diam-diam memihak angka yang datang pertama.

**2b. Tetapkan otoritas per metrik menurut system of record, bukan pemilik laporan.** Sistem yang mengawali peristiwa adalah otoritasnya:
| Keluarga metrik | System of record |
|---|---|
| Subscriber, views, jumlah video publik per channel | YouTube Data API (yt.py) |
| CTR, AVD, watch time, stayed-to-watch | YouTube Studio |
| Views/followers/interaksi Halaman | Facebook Insights (facebook-cli) |
| Status kiriman & kampanye | State file program (mis. campaign-watch-state.md) |
| Penjualan & pendapatan | Platform penjual (Lynk.id/Gumroad/Stripe) |
| Jadwal tayang & identitas postingan | Catatan penerbitan program |

Bila dua sistem sama-sama bisa mengklaim satu metrik, namai basisnya alih-alih memilih favorit, dan tulis basis itu di keluaran.

**2c. Bangun tabel rekonsiliasi** — satu baris per sumber per metrik:
```text
metrik | sumber | nilai | definisi terpakai | as-of | selisih vs utama | klasifikasi
```

**2d. Klasifikasikan setiap selisih ke tepat satu dari empat ember:**
- **Dalam toleransi** — definisi identik; pembulatan, waktu konversi, agregasi sub-satuan yang bisa dijelaskan.
- **Perbedaan komposisi** — populasinya tidak sama (video terjadwal tak terbaca API, refund, pajak, rekaman terhapus, tangkapan parsial). BUKTIKAN dengan query, jangan dinyatakan begitu saja.
- **Batas periode** — geser zona waktu, jendela berjalan vs periode kalender, rekaman terhitung di dua hari.
- **Tak terjelaskan** — sebab tak terbukti. Bawa kedua nilai ke depan; jangan diselesaikan dengan selera.

**2e. Jangan pernah merata-ratakan dua sumber untuk menyembunyikan selisih.** Laporkan system of record sebagai nilai utama, tampilkan yang lain sebagai pembanding berlabel, dan nyatakan dalam satu baris apa yang akan menyelesaikan selisihnya. Rata-rata adalah angka yang tak bisa dipertahankan siapa pun saat ditanya asalnya.

**2f. Tetapkan toleransi di depan.** Bawaan bila user tak berpendapat: 0,5% untuk total uang, 1 rekaman untuk hitungan, 10% untuk analitik tersampel. Di atas toleransi = tak terjelaskan sampai perbedaan komposisi terbukti dengan query. Nyatakan toleransi di keluaran supaya pembaca tahu arti "cocok" kali ini.

### 3. Verifikasi hasil
- Hitung ulang angka utama dengan cara kedua: jumlah baris harian vs endpoint agregat, atau query hitungan vs panjang daftar respons. Dua bentuk query berbeda yang kembali ke nilai sama = bar minimum untuk melaporkannya.
- Uji tepi periode: tarik satu hari berdampingan dan cek rekaman tepi tidak terhitung ganda atau hilang.
- Cek aritmetika dengan angka polos: komponen uraian harus menjumlah persis ke selisih, dan selisih yang dikurangkan dari nilai utama harus mengembalikan nilai pembanding. Sisa yang tidak mencapai nol tetap di keluaran sebagai tak terjelaskan — jangan dibulatkan hilang atau dilabeli ulang.
- Uji kontrol yang pasti sepakat (satu video/pesanan yang diketahui persis) dan baca arah gagalnya: kontrol ada di kedua sistem tapi berbeda → logika query/filter; kontrol absen di satu sistem atau as-of-nya lebih tua → data basi/sinkronisasi tertinggal. Keduanya beda perbaikannya; menamai yang salah mengirim perbaikan ke sistem yang salah.
- Angka tak bisa direproduksi → laporkan bentuk query dan kedua nilai, bukan satu angka percaya diri. Verifikasi tak tuntas dilaporkan apa adanya ("API cocok dengan kontrol, Studio belum terbaca") — itu temuan yang bisa dipakai; satu angka yakin tanpa dasar bukan.

## Batas

- Merekonsiliasi nilai yang sudah ada; tidak memperbaiki pelacakan rusak atau peristiwa yang tak pernah tercatat.
- Hari-hari terakhir bersifat sementara bila penyelesaian/refund masih berjalan — katakan, jangan laporkan total yang sedang menetap sebagai final.
- Rekaman yang diedit/dihapus retroaktif menggeser nilai historis; menjalankan ulang mungkin tak mereproduksi angka lama.
- Data analitik tersampel & ambang privasi membuat segmen kecil tak bisa diandalkan.
- Ini bukan opini audit keuangan; rekonsiliasi kelas akuntan butuh buku besar & dokumen pendukung.
