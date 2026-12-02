# Muat Konteks Penuh Sebelum Bertindak (The Honoured One)

Disiplin kerja untuk tugas kompleks multi-berkas: BACA dulu semua berkas yang relevan secara penuh, nyatakan orientasi tertulis, lewati gerbang kepercayaan — baru boleh mengusulkan solusi atau mengubah apa pun. Mencegah kegagalan klasik agen: mengedit berdasarkan tebakan pola yang "terasa familiar" padahal implementasi lokalnya berbeda.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `the-honoured-one`, komunitas, Risk safe di katalog) — diadaptasi 29 Nov 2026. Diterapkan ke lingkungan Muse: 'berkas relevan' = kode/dokumen proyek user + skill & memori yang mengatur tugasnya.

## Kapan dipakai
- Perubahan arsitektur, debugging lintas-berkas, atau mengambil alih proyek yang belum pernah disentuh sesi ini (repo billing, PilarBox, skrip produksi channel).
- Tugas apa pun di mana tebakan yang salah mahal: menyentuh data toko, jadwal tayang, atau uang.

## Metode
1. **Fase inventaris:** sebutkan berkas yang AKAN dibaca dan kenapa relevan — sebelum membacanya. Sertakan skill/aturan proyek yang mengatur area itu.
2. **Fase baca (observasi murni):** baca penuh, bukan skim; jangan membentuk solusi selama membaca. Aturan jalan pintas yang dilarang: "saya sudah kenal pola ini" — mengenal pola bukan mengenal implementasi lokalnya.
3. **Pernyataan orientasi tertulis:** berkas yang dibaca; arsitektur aktual dalam 2–3 kalimat berdasar bacaan; bagian yang disentuh tugas ini; pola/konvensi lokal yang wajib diikuti; dan daftar "belum diketahui".
4. **Gerbang kepercayaan:** daftar belum-diketahui kosong → lanjut. Tidak kosong → selesaikan dulu yang memengaruhi kebenaran/keamanan/otorisasi (baca berkas lain, atau tanyakan satu pertanyaan spesifik ke user); pekerjaan reversibel yang tidak bergantung padanya boleh jalan dengan asumsi yang dicatat.
5. **Bertindak sesuai pola lokal yang terbaca**, bukan pola generik dari pelatihan — bila keduanya bertabrakan, pola lokal menang dan penyimpangannya dicatat.

## Batas
- Untuk tugas kecil satu-berkas, versi ringannya cukup: baca berkasnya penuh + satu kalimat orientasi. Disiplin ini menargetkan kompleksitas, bukan birokrasi.
- Membaca berkas rahasia (env/kunci) TIDAK termasuk "konteks penuh" — itu tetap terlarang kecuali tugasnya sendiri yang mengharuskan lewat jalur kredensial resmi.
