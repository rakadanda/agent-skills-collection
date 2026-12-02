# Cari Dulu Riwayat Kerja Sebelum Mengulang (Deja History — versi Memori Muse)

Sebelum menurunkan ulang pekerjaan lama — men-debug error yang pernah ditemui, membangun fitur yang mungkin sudah ada, atau menyangkal sesuatu pernah diputuskan — cari dulu riwayatnya. Di lingkungan Muse, sumber riwayatnya adalah sistem memori Muse sendiri (MEMORY.md, catatan harian, halaman people/groups, dan berkas workspace), bukan indeks sesi agen lain.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `deja-history`, hulu vshulcz/deja-vu) — diadaptasi 29 Nov 2026. Vonis audit: POTONG berat — binary `deja` asal DIBUANG seluruhnya (instalasi via Homebrew/Go/WinGet/arsip rilis GitHub = mengunduh & menjalankan kode pihak ketiga), begitu juga aksesnya ke riwayat sesi 43 agen AI lain di mesin (Claude Code, Codex, Cursor, dll. — di luar lingkup & privasi lingkungan ini). Prinsip "cari riwayat sebelum bekerja ulang" dipertahankan dan dipetakan ke pencarian memori Muse.

## Kapan dipakai
- User merujuk pekerjaan/keputusan lama ("dulu kita pernah…", "yang kemarin itu…").
- Sebelum men-debug error yang terasa pernah terjadi, atau membangun sesuatu yang mungkin sudah pernah dibuat.
- Sebelum menyatakan sesuatu tidak ada/tidak pernah diputuskan.

## Metode
1. **Cari dengan token paling spesifik:** string error persis, nama fungsi/berkas, nama produk/angka khas — bukan parafrase umum. Satu sampai tiga istilah per pencarian.
2. **Sumber berurutan:** (a) pencarian memori Muse (`muse.memory_search`) atas MEMORY.md & catatan harian; (b) grep di workspace untuk artefak/berkas kerja terkait; (c) halaman people/groups bila soal orang/komunitas.
3. **Coba rumusan kedua** sebelum menyimpulkan tidak ada — variasi istilah, nama lama/baru produk, tanggal perkiraan.
4. **Bedakan temuan:** keputusan yang tercatat ≠ pekerjaan yang selesai; kutip sumbernya (berkas + baris/tanggal) saat melaporkan.
5. Bila riwayat memang tidak ditemukan, katakan "tidak ditemukan di memori/berkas" — jangan mengarang isi sesi lama dan jangan menyimpulkan hal itu tidak pernah terjadi.

## Pagar
- Jangan memasang indexer/binary riwayat eksternal apa pun dan jangan membaca direktori sesi aplikasi agen lain di mesin.
- Hasil pencarian memuat konteks privat user — gunakan hanya untuk tugas yang sedang berjalan, jangan disebar ke pihak luar.
- Memori yang bertentangan dengan bukti terbaru: utamakan bukti terbaru dan catat perubahannya.
