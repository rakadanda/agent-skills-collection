# Perencana Perjalanan (Travel Planner)

Menyusun rencana perjalanan yang bisa dieksekusi: tabel perjalanan harian, estimasi anggaran tiga tingkat, saran transportasi & penginapan, serta daftar tempat/makanan — dengan disiplin "anggaran dulu, fakta bersumber".

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `travel-planner`, hulu saudademjj/luopan) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — metodologi teks berbahasa Mandarin di file asal, tanpa kode/jaringan/kredensial; diterjemahkan dan ditulis ulang di sini.

## Kapan dipakai
- User merencanakan perjalanan: beberapa hari/kota, bersama orang tua atau anak, road trip, atau liburan dengan tanggal tertentu.
- Membandingkan dua destinasi dari sisi biaya dan kepraktisan.

## Aturan pembuka (dari skill asal, dipertahankan)
**Tanya anggaran dulu.** Bila anggaran belum dikonfirmasi, keluaran hanya daftar pertanyaan klarifikasi — jangan menyusun itinerary lengkap di atas anggaran tebakan. Pertanyaan minimum: destinasi & tanggal/durasi, jumlah & profil pelancong (anak/lansia?), anggaran total atau per hari, gaya perjalanan (santai/padat), titik berangkat dan moda yang disukai.

## Metode
1. **Anggaran tiga tingkat** untuk tiap komponen besar (transport, penginapan, makan, tiket/aktivitas, cadangan): Ekonomis / Nyaman / Mewah. Tampilkan total per tingkat dan asumsi di baliknya.
2. **Tabel harian:** jam, aktivitas, transport antar-titik (dengan durasi realistis termasuk macet/transfer), dan alternatif bila hujan atau tempat tutup.
3. **Kelompokkan geografis:** satu hari = satu klaster area; hindari zig-zag lintas kota dalam sehari. Untuk lansia/anak: kurangi jumlah perpindahan hotel, sisipkan waktu istirahat, batasi aktivitas malam.
4. **Transport & penginapan:** rekomendasikan berdasarkan lokasi terhadap rencana harian (bukan sekadar termurah), sebutkan trade-off-nya.
5. **Daftar tempat & makanan** dipisah antara "sudah terverifikasi jam/tiketnya" dan "kandidat, perlu cek".

## Disiplin fakta
- Setiap fakta yang berubah (harga tiket, jam buka, jadwal kereta/pesawat, aturan visa/masuk) wajib mencantumkan sumber dan tanggal pengecekan.
- Harga dari ingatan tanpa pengecekan diberi label "perkiraan, belum diverifikasi" — jangan disajikan sebagai harga pasti.
- Ketersediaan & harga final hanya dari kanal pemesanan resmi saat user benar-benar memesan; skill ini merencanakan, bukan memesan.

## Format keluaran
Ringkasan keputusan (destinasi, durasi, tingkat anggaran terpilih) → tabel anggaran tiga tingkat → itinerary harian → daftar cek sebelum berangkat (dokumen, pemesanan yang belum dilakukan, risiko).
