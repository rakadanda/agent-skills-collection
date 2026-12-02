---
name: magic_moment
description: Ubah rekaman talking-head/selfie user (atau narasi cerita kerja nyata) menjadi video vertikal "cerita terputar ulang": beat narasi dipasangkan dengan artefak ASLI yang dihasilkan pekerjaan itu (dokumen, halaman, tangkapan layar, pesan nyata), lolos dua gerbang tinjau — kanon fakta sebelum render dan keterbacaan sesudah render. Pakai saat user ingin menceritakan kembali hasil kerja bersama Muse sebagai klip yang bisa dibagikan ("buatkan video cerita ini", "tambahkan chat di atas videoku", "ceritakan lagi apa yang Muse kerjakan").
---

# Momen Magis — Video Cerita dari Kerja Nyata (Magic Moment)

Pipeline terpandu untuk mengubah rekaman bicara user (atau narasi yang ditulis dari pekerjaan nyata) menjadi video vertikal: narasi dipertahankan, dan setiap klaim yang dinarasikan dipasangkan dengan bukti visualnya — artefak asli, tangkapan layar nyata, atau gelembung pesan dengan kata-kata sebenarnya.

> Diadaptasi dari snapshot skill `magic-moment` di repo win4r/MuseAI-Skills (snapshot lingkungan Muse/Hatch; lisensi tidak dinyatakan) — adaptasi ini PENULISAN ULANG metodologi, bukan salinan, disesuaikan 1 Des 2026 ke lingkungan user: renderer `mm` asal TIDAK tersedia dan generate video AI langsung terblokir wilayah, jadi perakitan memakai jalur yang sudah terbukti di sini (kartu/gambar diam + narasi asli atau TTS + ffmpeg). Yang diambil adalah disiplin kanon, komposisi, dan gerbang tinjaunya — bukan berkas, bukan kode, bukan aset desain asalnya.

## Prinsip yang mengikat

- **Kanon sebelum layout.** Footage/narasi user adalah sumber. Pertahankan narasi utuh kecuali user eksplisit meminta potongan lebih pendek. Jangan mengimpor musik, gaya, kemampuan, atau contoh salinan dari pekerjaan lain.
- **Setiap klaim butuh bukti.** Sebelum menyusun visual, daftarkan semua klaim sumber: rentang kata sumbernya, pelaku, aksi, kala (lampau / sedang berjalan / rencana / tawaran), bukti, dan penggambaran yang direncanakan. Bedakan tegas: tawaran ≠ rencana ≠ pekerjaan berjalan ≠ hasil selesai. Contoh jebakan: "sudah menjalankan jadwal selama dua bulan" bukan "akan menjalankan dua bulan ke depan".
- **Jangan mengarang.** Nama, angka, rute, persetujuan, transaksi, dan hasil tidak boleh diciptakan untuk mengisi komponen. Lembar fakta yang ditulis sendiri bukan bukti independen. UI sintetis hanya boleh mengilustrasikan klaim yang DIDUKUNG sumber bila materi asli tidak ada — dan asal-usulnya dicatat di tinjauan, tidak pernah ditampilkan seolah tangkapan layar historis. Klaim tanpa dukungan: biarkan narasi yang membawanya, atau tinggalkan.
- **Jangan memproduksi bukti.** Jangan mengoperasikan aplikasi, mengubah rencana, mengirim pesan, atau membuat ulang data user hanya demi mendapatkan "tangkapan penerimaan".

## Alur (6 tahap)

### 1. Transkrip & kanon
Transkripsikan rekaman (jalur transkripsi yang tersedia); simpan catatan ASR apa adanya, jangan diedit. Koreksi dari user dicatat terpisah sebagai koreksi bertanda sumber (pesan/dokumen pemberi koreksi); kata yang dikoreksi tidak punya penjajaran waktu otomatis — periksa footage untuk menetapkan waktu beat-nya. Susun daftar klaim (format tabel tahap 5) di berkas tinjauan naskah proyek.

### 2. Kumpulkan materi asli
Kumpulkan pesan dan artefak yang benar-benar dirujuk cerita: baca percakapan induknya, periksa berkas hasil di workspace user dan folder artefaknya. Catat detail teramati beserta sumbernya. Setiap visual berbasis berkas diberi asal-usul (provenance) salah satu dari: `media-asli`, `tangkapan-historis`, `tangkapan-saat-ini`, `ui-rekonstruksi`, `ilustrasi-sintetis`. Jalur berkas saja tidak membuktikan keaslian maupun keadaan historisnya.

### 3. Bentuk percakapan & irama
- Pesan yang dikutip memakai kata-kata sebenarnya; parafrase setia hanya bila sumber memberi makna, bukan pesan persis. Pelaku, maksud, kala, dan hasil dipertahankan dalam kedua bentuk; catat bentuk mana yang dipakai tiap gelembung.
- Tampilkan permintaan dan keputusan user yang benar-benar ada di sumber. Jangan mengarang permintaan atau persetujuan hanya karena hasilnya ada. Cerita retrospektif tidak diubah menjadi transaksi langsung baru. Untuk bantuan berkelanjutan, tampilkan permintaan tetap satu kali bila sumber menyediakannya; artefak berikutnya menopang narasi tanpa memaksakan tanya-jawab baru.
- Gelembung hanya bila ada pertukaran nyata; artefak boleh berdiri sendiri bila percakapan karangan akan memutarbalikkan cerita. Pujian kreator tidak dijadikan pesan Muse. Pesan untuk pihak ketiga tidak ditaruh di sisi user.
- Pilih komponen SETELAH klaim dan buktinya jelas. Artefak yang sama boleh dipakai ulang dengan potongan/keadaan berbeda saat narasi kembali kepadanya. Log lari mingguan ditampilkan sebagai log lari, bukan layar pengaturan tugas terjadwal; rekomendasi progresif ditampilkan sebagai rekomendasi, bukan centang tujuan selesai. Variasi komponen itu pilihan — tidak boleh mengubah makna.
- Teks cukup pendek untuk dibaca di ukuran ponsel: kira-kira 1 detik + 1 detik per 3 kata untuk satu gelembung konten. Kurangi teks atau pecah pikiran yang didukung sumber bila tidak muat waktu tahannya. Jumlah visual mengikuti cerita, bukan kuota. Klaim yang sama tidak diulang di gelembung dan kartu bersebelahan. Satu visual fokus per adegan; beri ruang napas di atas footage antar bab; tanpa gelembung penutup yang mengulang kesimpulan kreator.

### 4. Komposisi visual
Pilih subjek tiap adegan sebelum wadahnya: artefak asli untuk hasil, diagram spasial untuk hubungan, gelembung untuk pertukaran. Elemen fokus mendapat porsi terbesar kartu; judul pendek; label yang mengulang apa yang sudah terlihat dibuang. Komposisi berganti saat subjek berganti; jangan memakai kartu judul-plus-dua-baris yang identik untuk semua topik.

Komposisi baku bila bukti cocok:
- **Kalender**: kisi pekan kecil atau jalur waktu dengan peristiwa yang didukung sumber pada posisinya; tanggal/jam hanya bila bersumber; pola berulang tanpa jadwal pasti → diagram ritme tanpa tanggal.
- **Rute**: garis rute dan titik ujung diberi ruang baca. Peta asli hanya dari koordinat bersumber; tanpa koordinat pakai jalur abstrak yang terlihat abstrak di samping nama rute + jarak/durasi yang didukung — tanpa ubin peta, nama jalan, kompas, atau pin lokasi palsu.
- **Progres**: bagan hanya bila nilainya bersumber. Bedakan aktivitas selesai vs rekomendasi dengan tanda padat vs garis tepi + label keadaan pendek. Progresi yang direncanakan tidak digambarkan sebagai capaian kinerja.
- **Sinkronisasi/otomasi**: tampilkan sumber, jalur penghubung, tujuan. Animasikan satu transfer hanya bila sumber mendukung transfer yang selesai; untuk skill yang dibangun tanpa bukti eksekusi, tampilkan koneksi tanpa centang sukses atau data aktivitas karangan.
- **Artefak**: tampilkan blok besar dan utuh dari artefak sebenarnya, dipotong ke konten relevan — bukan seluruh halaman desktop diperkecil jadi thumbnail tak terbaca. Potongan kedua dipakai saat narasi berpindah dari catatan lampau ke pekerjaan mendatang.
- Artefak yang kebanyakan prosa: buat presentasi terdesain dari konten yang didukung (hasil fokus jelas + detail pendukung terbaca), simpan sebagai artefak dulu sebelum ditangkap. Jangan mengarang data demi bagan terlihat menarik.

Gerak: animasikan perubahan yang dinarasikan SATU kali, lalu tahan hasilnya cukup lama untuk dibaca; gerak dekoratif diam saat penonton membaca. Rencanakan urutan sebagai: adegan, sumber, elemen fokus, gerak, tahan.

Aturan keterbacaan: pada lebar video 360px konten fokus harus terbaca tanpa jeda. Jangan mencetak label verifikasi ("artefak asli", "salinan historis", status mesin uji) di video; tampilkan nama dan isi artefak itu sendiri, tulis teks tampak sebagaimana produknya menulis. Bila waktu penting bagi klaim, pakai tanggal relevannya atau label keadaan ringkas seperti "Direncanakan". Tanpa lencana "Live", sukses sinkron, atau animasi selesai kecuali sumber mendukung keadaan itu. Wajah kreator tidak boleh tertutup visual — verifikasi tumpang-tindih wajah secara visual pada hasil akhir.

### 5. Gerbang tinjau naskah (SEBELUM render)
Susun tinjauan dengan satu baris per beat konten (indeks nol; beat mengetik/reaksi dikecualikan):

```json
{
  "verdict": "pass",
  "claims": [{
    "beat": 0,
    "source_span": "kata sumber pendukung persis + waktunya",
    "actor": "siapa yang bertindak",
    "action": "apa yang terjadi",
    "tense": "past | ongoing | planned | offered",
    "evidence": "pesan sumber atau jalur artefak + keadaannya",
    "depiction": "yang tampil; quote | paraphrase | capture | illustration"
  }],
  "source_coverage": "di mana tiap klaim penting sumber muncul, termasuk yang sengaja dibiarkan di narasi"
}
```

Periksa atribusi pembicara, dukungan sumber, makna kala, pilihan komponen, dan waktu untuk setiap gelembung dan visual, dalam urutan sumber yang utuh. Tolak instruksi karangan, persetujuan karangan, sinkron sukses karangan, statistik karangan, dan salinan contoh galeri. Validasi mekanis hanya memeriksa struktur dan waktu — penilaian semantik adalah pekerjaan peninjau. Perbaiki naskah dan tinjau ulang setelah perubahan apa pun.

### 6. Render & gerbang tinjau layout (SESUDAH render)
Perakitan lokal: kartu disusun sebagai gambar diam (HTML statis tanpa skrip/iframe/ketergantungan jaringan, atau gambar hasil generate), narasi memakai audio sumber (atau TTS bila user meminta versi narasi baru), digabung dengan ffmpeg menjadi vertikal 720×1280 atau 1080×1920. Penjangkaran waktu beat mengikuti cap waktu kata transkrip; hasil tidak ditampilkan sebelum narasi mencapainya; jeda antar beat ≥0,8 detik; maksimal 3 beat aktif bersamaan; jangan memotong kesimpulan pembicara demi ruang penutup.

Lalu periksa video persis yang dihasilkan pada skala ponsel: lembar kontak tiap keadaan visual (awal, tengah, akhir), setiap transisi, kata penutup kreator, dan bagian penutup. Periksa: teks terlalu kecil, terpotong, pesan ganda, label tumpang tindih, aksi terputar ulang, wajah kreator tertutup, audio sumber dapat dipahami. Tanpa musik latar kecuali permintaan aktif user secara eksplisit memintanya.

Nilai kualitas visual TERPISAH dari kebenaran faktual: tolak kartu judul-baris berulang bila cerita punya kalender/rute/bagan/artefak untuk ditampilkan; tolak artefak yang menyusut jadi thumbnail tak terbaca; untuk setiap pengungkapan artefak, sebutkan hasil yang bisa dibaca penonton pada skala ponsel — bila hanya judulnya yang terbaca, tolak. Catat keadaan yang diperiksa (waktu + observasi) di berkas tinjau layout; kegagalan diperbaiki dan render diulang — jangan mengolah-ulang MP4 yang sudah diperiksa. Serahkan hanya berkas yang lolos kedua gerbang, dengan manifes jalannya sebagai catatan asal-usul.

## Kapan TIDAK dipakai
- Video produk/konten kolam biasa tanpa rekaman cerita user (pakai alur produksi kolam masing-masing).
- Klaim yang tidak bisa dibuktikan dari sumber mana pun — skill ini justru melarangnya tampil.
- Materi pihak ketiga atau tangkapan layar yang bukan milik user.
