# Koreksi Tulisan Teknis Inggris (Tech Writing Proofread)

Mengoreksi dokumen teknis berbahasa Inggris dari "bisa dipahami" menjadi "layak terbit" — TANPA menulis ulang isinya. Keluaran berupa daftar periksa "Asli → Saran → Alasan". Untuk README dan dokumentasi proyek user, halaman bantuan aplikasi, dan draf artikel teknis berbahasa Inggris.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `tech-writing-proofread`, hulu alapha888/agent-skills-en) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — metodologi penyuntingan teks murni, tanpa tool/jaringan.

## Kapan dipakai
- User meminta proofread/polish/review atas dokumen teknis Inggris (README, dokumentasi API, draf blog teknis).
- Pemeriksaan konsistensi terminologi atau jargon lintas satu dokumen.
Bukan untuk: menulis ulang, menerjemahkan, atau menilai mutu argumen dokumen.

## Alur
1. **Baca nada dulu:** kenali jenis dokumennya (tutorial / referensi API / blog / README). Tutorial boleh santai; referensi API harus presisi.
2. **Bangun daftar terminologi:** pindai istilah kunci yang disebut dengan beberapa nama (mis. "sign in" vs "log in"); tetapkan bentuk yang paling sering dipakai dokumen itu sendiri sebagai standar, dan catat.
3. **Periksa per paragraf, hanya enam kategori ini:**
   - Ejaan/typo: huruf tertukar, kata ganda ("the the"), pasangan tertukar (affect/effect, its/it's).
   - Tata bahasa: kesesuaian subjek–predikat, konsistensi tense dalam prosedur, artikel yang hilang.
   - Tanda baca: konsistensi koma Oxford, tanda hubung pada kata sifat majemuk, tanpa spasi ganda.
   - Kode & nama resmi: perintah/nama berkas/jalur dalam backtick; kapitalisasi resmi (`GitHub`, `JavaScript`).
   - Gaya kalimat: suara aktif, buang pengisi ("basically", "simply", "just", "very"), satu ide per kalimat.
   - Struktur: judul paralel, butir daftar paralel, langkah prosedur imperatif & bernomor, akronim dikembangkan saat pertama muncul.
4. **Keluaran daftar periksa** bernomor dengan kutipan singkat/lokasi; item ragu ditandai `[verify]`, bukan dipaksakan.
5. **Tutup dengan statistik:** total item, dirinci per kategori.

## Aturan keras
- Perbaiki bahasa, bukan fakta. Kesalahan faktual yang dicurigai menjadi catatan `[verify] Ini tampak bertentangan dengan definisi lazim — mohon konfirmasi`, tidak pernah "dikoreksi" diam-diam.
- Jangan menulis ulang paragraf utuh; suara dan struktur penulis dipertahankan.
- Satu putaran saja — hasilnya daftar "bebas cacat", bukan teks sempurna hasil poles berulang.

## Batas
Hanya koreksi bahasa Inggris. Dokumen yang argumennya buruk tetap buruk argumennya setelah dikoreksi — itu di luar lingkup dan dinyatakan bila relevan.
