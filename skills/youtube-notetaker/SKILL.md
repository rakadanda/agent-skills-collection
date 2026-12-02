# Catatan Belajar dari Video YouTube (YouTube Notetaker)

Mengubah video YouTube berbentuk ceramah/talk/tutorial menjadi catatan belajar lokal yang bisa dicari dan diedit: transkrip, tangkapan slide/momen penting, dan anotasi — bahan riset untuk channel user (Kok Bisa Nusantara, Kenapa Ya?, Never Finished) dan pembelajaran topik baru.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `youtube-notetaker`, hulu dair-ai/dair-academy-plugins) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — pipeline skrip asal DIBUANG seluruhnya: `pip install yt-dlp pillow pyyaml`, skrip helper VTT/verify.sh, dan server viewer bertoken `VIDEO_LIBRARY_WRITE_TOKEN`. Yang dipertahankan hanya metodologi pencatatannya, memakai transkrip yang diperoleh lewat sarana resmi/akses yang sah. CATATAN KONTEKS: skill ini BUKAN pembuat video — video AI langsung diblokir wilayah (403) untuk akun user; produksi video user tetap gambar AI + TTS + ffmpeg Ken Burns.

## Kapan dipakai
- Meriset talk/tutorial panjang sebelum menjadikannya bahan konten atau keputusan teknis.
- Membangun bank catatan belajar dari daftar video yang user tunjuk.
Bukan untuk: mengunduh video untuk diunggah ulang, atau melewati pembatasan pemilik video.

## Metode
1. **Identifikasi & niat:** catat URL, judul, kanal, durasi, dan pertanyaan yang harus dijawab catatan ini. Satu video = satu berkas catatan.
2. **Transkrip dari sumber sah:** gunakan teks transkrip/caption yang tersedia untuk dibaca (halaman video, fitur transkrip resmi). Bila transkrip tidak tersedia, catat itu sebagai batas — jangan mengarang isi video dari judul/thumbnail.
3. **Struktur catatan:** ringkasan 5 baris → kerangka per segmen dengan penanda waktu → kutipan kunci (singkat, parafrase diutamakan) → istilah baru → hal yang perlu diverifikasi dari sumber lain.
4. **Momen visual:** bila slide/grafik penting, catat penanda waktunya dan deskripsikan isinya; tangkapan gambar hanya dari akses yang sah dan untuk pemakaian pribadi/riset.
5. **Anotasi terpisah dari isi:** pendapat/pertanyaan Muse atau user ditulis di seksi Anotasi, tidak dicampur ke ringkasan isi video.
6. Simpan sebagai Markdown di workspace (folder riset topik terkait), dengan URL sumber di kepala berkas.

## Pagar
- Hormati hak cipta: catatan untuk belajar/riset; kutipan verbatim dijaga singkat, jangan mereproduksi transkrip penuh sebagai produk.
- Video dengan embedding/transkrip dinonaktifkan pemiliknya = batas sah, bukan bug untuk diakali.
- Jangan memasang paket atau menjalankan skrip unduhan untuk mengambil video/transkrip.
