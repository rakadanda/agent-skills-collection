# Validasi Skema API — Kontrak Ketat OpenAPI/JSON Schema sebagai Kontrol Keamanan

Menegakkan kontrak data API secara eksplisit: setiap request dan respons wajib sesuai skema OpenAPI/JSON Schema, properti tak dikenal ditolak, tipe dan batas nilai dipaksa di server. Satu kontrol ini sekaligus memangkas kelas bug yang paling sering dibayar di bug bounty API — mass assignment, injeksi lewat field tak tervalidasi, dan kebocoran data berlebih di respons. Kolam pemakai utama: API aplikasi billing TB Pilar Utama / PilarBox (multi-kasir, mode offline, sinkronisasi) dan bekal programmer Muse saat membangun API apa pun untuk user.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `implementing-api-schema-validation-security`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.PS-01, ID.RA-01, PR.DS-10, DE.CM-01; MITRE ATT&CK T1190, T1059.007, T1552.001, T1055, T1059 (konteks teknik yang dicegah validasi, bukan teknik yang dijalankan).

## Sifat & gerbang

Skill ini DEFENSIF-MEMBANGUN: diterapkan pada API milik user sendiri atau yang user kembangkan. Tidak ada gerbang probing di sini karena tidak ada pengujian ke target asing. Bila skema dipakai sebaliknya — membandingkan perilaku API target bug bounty terhadap kontrak publiknya — itu masuk gerbang otorisasi bb-methodology penuh: target hanya program publik/izin tertulis, bukti hanya akun sendiri + data sintetis, submit selalu user.

## Prinsip inti

1. **Deny by default.** Yang tidak tertulis di skema = ditolak. Daftar putih field, bukan daftar hitam.
2. **Validasi dua arah.** Request divalidasi sebelum logika bisnis; respons divalidasi sebelum keluar — respons adalah jalur bocor paling sunyi (field internal ikut terkirim karena serializer mengirim seluruh objek).
3. **Dua lapis penegakan.** Shift-left saat pengembangan (model/validator di kode + uji kontrak di CI) DAN runtime (middleware/gateway). Satu lapis bocor, lapis lain menahan.
4. **Skema adalah dokumen keamanan.** Perubahan skema = perubahan permukaan serangan; wajib review seperti perubahan kode.

## Metode

### Langkah 1 — Tulis skema dengan batas keamanan eksplisit
Untuk setiap endpoint, definisikan di OpenAPI/JSON Schema:
- Setiap field: tipe, `required`, dan batas — `maxLength`, `minimum/maximum`, `pattern` (format), `enum` untuk nilai tertutup, `format` (email, date-time, uuid).
- `additionalProperties: false` pada semua objek request — inilah kunci anti-mass-assignment: field suntikan seperti `role`, `isAdmin`, `harga`, `saldo`, `tenantId` yang tidak ada di skema otomatis tertolak.
- Pisahkan skema request per peran/operasi (Create vs Update vs respons publik): field yang boleh ditulis user ≠ field yang boleh dibaca ≠ field internal. Jangan memakai satu model untuk ketiganya.
- URL server hanya HTTPS; field berformat password/kredensial tidak pernah muncul di skema respons atau log.

### Langkah 2 — Tegakkan di server (bukan hanya di klien)
- Gunakan model ketat di framework (mis. model ter-tipikasi dengan penolakan field ekstra) sebagai validator pertama di handler; validasi manual per field adalah anti-pola.
- Middleware validasi skema untuk seluruh rute: request di luar skema → `400` generik (tanpa membocorkan isi skema/pesan validator mentah ke penyerang), dan catat pelanggaran ke log keamanan (pola pelanggaran berulang = sinyal probing).
- Validasi respons: serialisasi lewat model respons eksplisit, bukan mengembalikan objek ORM/entitas mentah. Uji: tidak ada field di luar skema respons yang bisa keluar, termasuk saat error (stack trace dan pesan error database juga "respons").

### Langkah 3 — Tegakkan di gateway (bila ada)
Pada deployment ber-gateway (atau API Shield sejenis): unggah skema OpenAPI, aktifkan validasi dalam mode blokir setelah masa observasi mode catat-saja. Mode catat-saja dipakai untuk menemukan klien sah yang belum patuh — jangan langsung blokir produksi tanpa masa observasi itu.

### Langkah 4 — Uji kontrak di CI
- Setiap perubahan kode menjalankan uji kepatuhan skema: contoh request sah harus lolos, contoh request menyimpang (field ekstra, tipe salah, nilai di luar batas/enum, field wajib hilang) harus tertolak.
- Uji negatif wajib mencakup kelas bug bounty API: penambahan field hak istimewa, penggantian tipe (string→objek/array), angka di luar rentang harga/jumlah, dan respons yang diam-diam menambah field baru.
- Skema dan implementasi tidak boleh drift: hasilkan/uji skema dari kode atau uji kode terhadap skema di pipeline; drift yang lolos CI = endpoint bayangan di dalam kode sendiri.

### Langkah 5 — Kaitkan ke konteks user
- Billing multi-tenant: `tenantId`, peran kasir, dan harga TIDAK PERNAH diterima dari klien — ketiganya diturunkan dari sesi server; skema request yang memuatnya adalah temuan, bukan fitur.
- Mode offline + antrean sinkronisasi PilarBox: payload antrean divalidasi ulang di server saat sinkron, dengan skema yang sama; jangan percaya validasi yang terjadi di perangkat.
- Idempotensi dan batas jumlah/harga di skema mencegah manipulasi antrean ganda menembus sebagai transaksi sah.

## Anti-pola yang harus ditandai saat review

- `additionalProperties` terbuka/tipe longgar (`type: object` tanpa properties) pada endpoint tulis.
- Satu skema raksasa dipakai untuk semua peran dan operasi.
- Validasi hanya di frontend/aplikasi klien.
- Pesan error validator/skema dikembalikan mentah ke pemanggil.
- Field internal (hash kata sandi, token, flag admin, catatan internal) ada di skema respons mana pun.
- Skema tidak diperbarui saat endpoint berubah (drift) — atau endpoint hidup tanpa skema sama sekali (endpoint bayangan internal).

## Batas

- Validasi skema bukan pengganti otorisasi: request yang sah secara skema tetap harus lolos cek kepemilikan objek (BOLA/IDOR) dan cek peran di logika bisnis. Skema menutup bentuk data; otorisasi menutup hak akses.
- Validasi skema tidak menahan logika bisnis yang sah bentuknya tapi curang nilainya (harga benar tipe, salah konteks) — itu ranah uji logika bisnis bb-methodology.
- Dokumen metodologi saja: tidak ada kode/skrip dari repo asal yang dibundel; implementasi mengikuti stack proyek user yang sedang dikerjakan.
