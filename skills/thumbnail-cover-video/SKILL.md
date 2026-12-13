---
name: thumbnail_cover_video
description: "Buat thumbnail/cover video dari frame asli video: pilih frame terbaik secara semantik, desain judul besar terbaca di ukuran kecil, komposisi bersih tanpa mengarang isi. Untuk thumbnail YouTube 16:9, cover Reel/Shorts 9:16, dan sampul produk. Mode agent-native saja, tanpa API key eksternal."
---

# Thumbnail & Cover dari Frame Asli

> **CATATAN ADAPTASI LOKAL (13 Des 2026):** Diadaptasi dari oil-oil/oil-cover (MIT, © oil 欧呦). DIPOTONG TOTAL: mode skrip `generate_oil_cover.py`, layanan ZenMux, dan semua jalur API key/kredensial — tidak dipasang, tidak dipakai. Yang diambil: mode agent-native (pilih frame + desain dengan alat gambar bawaan Muse) dan aturan visualnya, disesuaikan ke YouTube/Reels (repo asal untuk Xiaohongshu/Bilibili 3:4 & 4:3).

## Prinsip

- **Bukti layar asli + judul jelas + komposisi bersih.** Thumbnail harus jujur terhadap isi video; jangan mengarang adegan/produk yang tidak ada (aturan yang sama dengan larangan mengarang detail produk Velmuna).
- **Judul thumbnail ≠ judul video.** Thumbnail membawa emosi/angka/pertanyaan pendek (≤4 kata besar), judul membawa kata kunci pencarian. Keduanya saling melengkapi, tidak mengulang.
- **Terbaca di 120px.** Uji kecilkan hasil ke lebar ±120px; bila kata utama tidak terbaca, perbesar/pertebal/kurangi kata.
- Ikuti patokan thumbnail kolam yang berlaku (~/workspace/patokan-thumbnail.md bila ada) di atas gaya umum skill ini.

## Alur agent-native

1. **Pilih frame:** ekstrak kandidat frame dengan ffmpeg (tiap 2–5 detik atau di titik payoff), nilai ketajaman/ekspresi/komposisi, pilih 1–3 terbaik secara semantik — bukan asal frame tengah.
2. **Kunci judul cover** sebelum desain; judul yang sudah disetujui tidak berubah di tengah jalan.
3. **Desain satu gambar utuh** (bukan tempel teks belakangan yang terlihat amatir): subjek besar satu sisi, ruang kosong untuk teks, kontras latar–teks tinggi, satu aksen warna.
4. **Rasio sesuai permukaan:** YouTube 16:9 (1280×720), Reel/Shorts 9:16 dengan subjek dan teks di zona aman tengah (hindari atas/bawah yang tertutup UI), sampul produk 1:1/3:4 bila diminta.
5. **QC:** cek ejaan teks hasil generate huruf per huruf (generator gambar sering salah eja), cek wajah/produk tidak berubah bentuk, cek keterbacaan 120px, cek tidak ada logo merek pihak lain yang tidak relevan.
6. **Pakai ulang:** bila video, judul, dan rasio tidak berubah dan cover lama sudah lolos QC, pakai yang lama — jangan generate ulang tanpa alasan.
