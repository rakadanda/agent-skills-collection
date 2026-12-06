# Pemeriksa Konsistensi NAP (NAP Consistency Checker)

Memeriksa konsistensi Nama–Alamat–Telepon (NAP) bisnis di semua listing direktori: satu perbedaan kecil ("TB Pilar Utama" vs "Toko Pilar Utama", nomor lama vs nomor toko aktif) menggerus kepercayaan Google dan pelanggan. Pasangan langsung untuk skill operator-direktori-google dan boring-marketing-google-business-profile yang sudah terpasang.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `nap-consistency-checker`, self, Risk safe di katalog) — diadaptasi 29 Nov 2026. Metode teks murni atas data listing yang diberikan/ditemukan; tanpa API berbayar.

## Kapan dipakai
- Audit direktori TB Pilar Utama (dan bisnis lokal user lain) — sebelum/sesudah mengubah nama, alamat, atau nomor WhatsApp toko (081575674673, dari catatan user).
- Menemukan listing duplikat/lama yang masih membawa data usang.

## Metode
1. **Tetapkan NAP kanonis dulu** — satu versi resmi: nama persis, alamat persis (termasuk kode pos & ejaan desa/kecamatan), nomor persis. Semua pemeriksaan merujuk ke versi ini; tanpa kanonis, tidak ada "salah".
2. **Inventaris listing:** Google Business Profile, Maps, direktori lokal, marketplace, media sosial, situs sendiri. Catat URL + tanggal diperiksa.
3. **Bandingkan per elemen, beri status:** Cocok / Beda-format (spasi, singkatan Jl. vs Jalan — risiko rendah) / Beda-isi (nomor/alamat/nama benar-benar lain — risiko tinggi) / Duplikat.
4. **Prioritas perbaikan:** beda nomor telepon > beda alamat > duplikat > beda nama > beda format. Perbaiki dari listing berdampak tertinggi (Google) ke bawah.
5. **Verifikasi ulang** setelah perbaikan tayang (direktori bisa lambat memperbarui — catat tanggal ajuan vs tanggal tayang), dan jadwalkan cek ulang berkala, terutama setelah pindah/renovasi/ganti nomor.

## Batas
- Hanya data bisnis yang memang publik/akan dipublikasikan; jangan memasukkan alamat rumah pribadi ke direktori mana pun.
- Pertahankan ID/urutan saat memproses daftar besar; laporkan listing yang tidak bisa diakses, jangan dianggap cocok.
