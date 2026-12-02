# Kru Film AI — Dari Ide ke Daftar Shot (Film Crew)

Mengubah ide video satu baris menjadi daftar shot + prompt siap-model, dengan memakai peran kru film secara berurutan: sutradara, penata kamera (DP), penata cahaya, desainer produksi, editor, dan pengawas naskah (script supervisor) yang punya hak veto atas shot yang tidak konsisten/tidak layak. Untuk paket prompt Veo user (Cerita Kiki, contoh si Oyen) dan produksi visual channel-channelnya.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `film-crew`, HEOJUNFO/ai-film-crew, Risk safe di katalog) — diadaptasi 29 Nov 2026. Rujukan berkas peran eksternal versi asal ditulis ulang ringkas di sini; tidak ada generate video yang dijalankan skill ini — keluaran murni teks prompt. Ingat batas wilayah: generate video AI langsung oleh Muse terblokir; prompt ini untuk dieksekusi user/jalur yang sah.

## Kapan dipakai
- Menyiapkan paket adegan Cerita Kiki / dongeng narator / konten Veo: konsistensi karakter antar-adegan adalah masalah utamanya.
- Mendiagnosis klip gagal: klasifikasikan kegagalannya sebelum mengulang generate (kredit Flow terbatas — jangan reroll buta).

## Metode — jalankan kru berurutan
1. **Sutradara:** kunci maksud adegan, emosi, dan satu aksi utama per shot. Shot dengan dua aksi utama = pecah dua.
2. **Desainer produksi — bible kontinuitas:** deskriptor terkunci verbatim untuk tiap karakter/prop/lokasi yang berulang (versi PENUH untuk shot lebar, versi RAPAT untuk close-up). Deskriptor ditempel persis sama di semua prompt; jangan diparafrase.
3. **DP:** sudut & gerak kamera satu per shot, ukuran shot, lensa/rasa kedalaman — ditulis sebagai instruksi yang bisa dieksekusi model, bukan puisi.
4. **Penata cahaya:** sumber, arah, suhu/rasa cahaya, dan konsistensinya dengan adegan tetangga.
5. **Editor:** urutan, durasi target, titik potong, dan jembatan antar-shot (termasuk akhir melingkar untuk Shorts bila relevan).
6. **Pengawas naskah (veto):** cek kontinuitas deskriptor, kelayakan fisik aksi, dan "slop" (detail generik tak bermakna). Shot yang ditandai WAJIB ditulis ulang sebelum keluar.
7. **Diagnosis klip gagal:** klasifikasikan (karakter berubah / aksi salah / kamera liar / cahaya lompat / artefak), lalu ubah SATU hal saja per iterasi supaya penyebabnya terbukti.

## Batas
- Tanpa bible kontinuitas, jangan produksi seri multi-adegan — hasilnya pasti bergeser antar-klip.
- Patuhi kunci gaya & karakter yang sudah ditetapkan user per channel (mis. kunci Kiki/Bibi Mimi/Dodo).
