# Penilaian Kesiapan Agen untuk Tool/API (AEO Check — Rubrik Offline)

Menilai apakah sebuah MCP server, API, atau CLI layak dipakai agen secara andal, memakai rubrik Agent Experience Optimization (AEO) empat dimensi — dinilai sendiri dari dokumentasi dan bukti publik tool itu, tanpa bergantung pada layanan penilaian pihak ketiga.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `clarvia-aeo-check`, komunitas) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — konfigurasi MCP `npx clarvia-mcp-server`, pengiriman URL/endpoint ke provider Clarvia, dan gerbang CI Clarvia DIBUANG; yang dipertahankan hanya rubrik empat dimensi dan skala interpretasinya sebagai penilaian mandiri. Skor AEO bukan audit keamanan dan bukan izin memasang tool (untuk itu pakai skill audit-skills).

## Kapan dipakai
- Sebelum menambahkan tool/API/connector baru ke alur kerja Muse (mis. kandidat connector untuk toko, konten, atau billing).
- Membandingkan dua tool untuk pekerjaan yang sama.
- Menemukan alternatif yang lebih "agent-native" untuk tool yang sering gagal dipakai.

## Rubrik (nilai tiap dimensi 0–25, total 0–100)
1. **Aksesibilitas API** — dokumentasi terbuka? autentikasi jelas? ada contoh permintaan/respons yang bisa dicoba tanpa menebak?
2. **Struktur data** — keluaran terstruktur (JSON/skema stabil), pesan error bermakna, penamaan konsisten?
3. **Kompatibilitas agen** — operasi idempoten/aman diulang, batas laju dinyatakan, pagination & filter jelas, tidak butuh langkah UI manual yang rapuh?
4. **Sinyal kepercayaan** — pemelihara teridentifikasi, riwayat rilis/changelog, lisensi jelas, tidak ada pola berbahaya saat diaudit statis.

## Interpretasi skor
| Skor | Arti |
|---|---|
| 90–100 | Agent-native: dibangun untuk dipakai agen |
| 70–89 | Agent-friendly: bagus, celah kecil |
| 50–69 | Agent-compatible: bisa, perlu pembungkus/kehati-hatian |
| 30–49 | Parsial: keterbatasan berarti |
| 0–29 | Buruk: periksa celah nyatanya; ini penilaian kesesuaian, bukan larangan mutlak |

## Alur
1. Kumpulkan bukti dari sumber resmi tool (docs, repo, changelog) — catat tanggal periksa dan cakupan bukti.
2. Nilai per dimensi dengan alasan tertulis yang menunjuk bukti, bukan kesan.
3. Bandingkan head-to-head bila ada kandidat lain; rekomendasikan satu, sebutkan celah yang harus dimitigasi.
4. Nilai ulang berkala — tool berubah.

## Pagar
- Jangan mengirim endpoint privat/internal user ke layanan penilaian eksternal mana pun.
- Skor rendah/tinggi tidak menggantikan audit keamanan statis sebelum pemasangan.
- Jangan menjadikan skor sebagai gerbang wajib CI tanpa keputusan user.
