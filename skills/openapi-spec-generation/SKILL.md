# Pembuatan Spesifikasi OpenAPI (OpenAPI Spec Generation)

Membuat dan memelihara spesifikasi OpenAPI 3.1 untuk API REST: dari kode yang ada, atau design-first sebelum implementasi — lalu memvalidasi implementasi terhadap spesifikasinya. Pasangan teknis api-and-interface-design: skill itu menetapkan kontrak & aturan desainnya, skill ini menghasilkan dan menjaga artefak spesifikasinya. Sasaran utama: API superapp billing TB Pilar Utama & PilarBox (multi-kasir, mode offline, sinkronisasi) yang kontraknya harus tetap stabil lintas versi.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `openapi-spec-generation`, komunitas) — diadaptasi 29 Nov 2026. Berkas playbook pendamping versi asal tidak diambil; metode di bawah ditulis dari praktik OpenAPI 3.1 standar dan konteks proyek user.

## Kapan dipakai

- Mendokumentasikan API yang sudah berjalan, atau merancang kontrak API baru sebelum koding.
- Memvalidasi implementasi terhadap spek, membuat portal dokumentasi, atau menurunkan klien/SDK dari spek.

## Metode

1. **Klarifikasi dulu:** tujuan spek (dokumentasi/kontrak/validasi/SDK), audiensnya, dan sumber kebenaran saat ini (kode berjalan vs rancangan). Bila tujuan atau batas wewenang tidak jelas, berhenti dan tanya.
2. **Inventarisasi permukaan.** Daftar resource, operasi, parameter, skema request/response, kode status, dan amplop error yang sebenarnya — dari kode/rute berjalan untuk spek deskriptif, dari kontrak yang disepakati untuk design-first. Jangan mendokumentasikan endpoint yang tidak ada.
3. **Susun spek 3.1.** `info` (judul, versi), `paths`, `components/schemas` untuk tipe yang dipakai ulang, skema keamanan yang dinyatakan apa adanya, dan contoh yang realistis tapi sintetis (tanpa data pelanggan nyata). Penamaan & bentuk error mengikuti kontrak di api-and-interface-design.
4. **Satu sumber kebenaran.** Spek tinggal di repo bersama kode; setiap perubahan API mengubah spek di commit yang sama. Perubahan yang merusak (menghapus field, mengganti tipe, mengencangkan validasi) menaikkan versi dan dicatat sebagai breaking — klien lama (kasir offline yang belum tersinkron) adalah konsumen nyata yang harus dihormati.
5. **Validasi dua arah.** (a) Spek valid secara struktur (linter/parser OpenAPI). (b) Implementasi sesuai spek: uji kontrak membandingkan respons nyata terhadap skema & kode status yang didokumentasikan, termasuk jalur error 4xx/5xx (lihat agent-squad-quinn untuk lapis kontraknya).
6. **Turunan dengan hati-hati.** SDK/klien yang digenerate dari spek diperiksa hasilnya sebelum dipakai; generasi tidak menggantikan tinjauan keamanan endpoint.

## Pagar

- Spek tidak pernah memuat kredensial, token contoh yang asli, atau data pribadi — contoh selalu sintetis.
- Skill ini menghasilkan artefak dokumentasi; ia bukan pengganti validasi lingkungan nyata atau tinjauan ahli.
- Jangan mengklaim kepatuhan API terhadap spek sebelum uji kontrak benar-benar dijalankan.
