# Ekstraksi Pengetahuan Domain Terstruktur (Knowledge Extraction)

Mengubah sesi tanya-jawab dengan model menjadi basis pengetahuan domain yang terstruktur dan diberi skor kualitas: ajukan pertanyaan domain yang tertarget, susun jawabannya ke skema tetap, tantang klaimnya secara adversarial, dan akumulasikan menjadi dataset referensi yang bisa dicari. Berguna membangun bank referensi pakar (mis. bank referensi Moms and Babies, glosarium material bangunan, tabel acuan produk digital) — dengan pagar keras: keluaran model adalah KANDIDAT, bukan fakta.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `bdistill-knowledge-extraction`, komunitas/FrancyJGLisboa) — diadaptasi 29 Nov 2026. Pemotongan: seluruh langkah instalasi paket/MCP dan pengunduhan model lokal (Ollama) dibuang — adaptasi ini berjalan murni di dalam sesi Muse yang sudah ada, tanpa memasang apa pun.

## Kapan dipakai

- Membangun tabel lookup, dataset tanya-jawab, atau korpus referensi sebuah domain dari nol.
- Mengumpulkan draf pengetahuan awal sebelum verifikasi sumber untuk topik baru (niche kolam baru, domain produk baru).

## Metode

1. **Tetapkan domain & skema dulu.** Definisikan domain, kategori di dalamnya, dan format catatan tetap sebelum bertanya: `{question, answer, domain, category, tags, quality_score, confidence, validated: false, source_model}`.
2. **Ekstrak dengan pertanyaan tertarget.** Ajukan pertanyaan domain satu topik sekali, minta jawaban yang mekanistik dan menyebut dasar buktinya. Catat model sumber & tanggal pada tiap catatan.
3. **Mode adversarial.** Tantang klaim hasil ekstraksi: minta bukti, koreksi, dan pengakuan keterbatasan. Koreksi-diri adversarial meningkatkan kualitas kandidat, tapi BUKAN validasi eksternal — catatan tetap `validated: false` sampai dicek ke sumber otoritatif.
4. **Skor dengan jujur.** `quality_score`/`confidence` adalah metadata tak terkalibrasi, bukan probabilitas kebenaran. Jangan pernah menyajikannya sebagai akurasi.
5. **Akumulasi & ekspor.** Simpan catatan sebagai JSONL; ekspor ke CSV/Markdown untuk dipakai (spreadsheet acuan, dokumen referensi). Setiap ekspor mempertahankan label belum-tervalidasi sampai verifikasi sumber dilakukan dan dicatat.

## Pagar

- Konten medis, hukum, keuangan, atau keamanan hasil ekstraksi WAJIB diverifikasi ke bukti otoritatif bertanggal dan ditinjau ahli sebelum dipakai untuk keputusan atau diterbitkan.
- Jangan masukkan catatan pribadi/data pelanggan ke korpus hasil generate; label sintetis bukan data hasil nyata.
- Ekstraksi dalam sesi memakai kebijakan data penyedia host — bukan proses luring; nyatakan itu bila relevansi privasi ditanyakan.
