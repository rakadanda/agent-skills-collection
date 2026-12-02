# Validasi Skema Zod (Zod Validation Expert)

Satu skema Zod sebagai sumber kebenaran ganda: validasi runtime sekaligus tipe TypeScript hasil inferensi — untuk input API, form, dan variabel lingkungan pada aplikasi TypeScript user.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `zod-validation-expert`, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — pola validasi defensif; contoh skema kata sandi/env versi asal hanya memvalidasi bentuk, tidak membaca/menampilkan nilai rahasia apa pun.

## Kapan dipakai

- Memvalidasi input form/API pada permukaan TypeScript (halaman web TB Pilar Utama, landing page produk digital, dashboard) — mis. form transaksi, form pelanggan, payload penawaran proyek.
- Validasi variabel lingkungan saat aplikasi start agar konfigurasi hilang gagal cepat dengan pesan jelas (validasi NAMA & bentuknya; nilai rahasia tidak pernah dicatat ke log).

## Konsep inti

- Zod adalah **parsing, bukan sekadar validasi**: `safeParse`/`parse` mengembalikan data bersih bertipe dan membuang kunci tak dikenal secara default. Satu definisi skema → tipe via `z.infer<typeof Schema>`; jangan menulis interface terpisah yang bisa menyimpang.
- **Versi menentukan API**: contoh error-map/formatting berbeda antara Zod 3 dan Zod 4 — periksa versi mayor yang terpasang + panduan migrasinya sebelum menyalin pola.
- **Parsing ≠ autentikasi/otorisasi**: skema yang lolos tidak memberi hak atas field seperti `role`/`published`; tegakkan otorisasi terpisah di server, dan batasi ukuran input.

## Pola yang dipakai

- **Primitif & batas**: `z.string().min().max()`, `z.number().int().positive()`, enum untuk nilai tertutup, `.optional()` (boleh absen) vs `.nullable()` (boleh null) — jangan tertukar.
- **Koersi dengan sadar jebakan**: `z.coerce.number()` berguna untuk query string/FormData ("18" → 18), tetapi `z.coerce.boolean()` memakai truthiness JavaScript — string tak kosong `"false"` menjadi `true`. Untuk flag dari teks, tulis transformasi eksplisit.
- **Objek & komposisi**: susun skema kecil jadi skema besar; `z.record` untuk kunci dinamis bervalue seragam; union untuk input multi-bentuk.
- **Validasi lintas-field**: `.refine`/`.superRefine` untuk aturan seperti konfirmasi kata sandi cocok, tanggal selesai ≥ tanggal mulai, total = jumlah rincian — letakkan pesan error pada field yang benar (`path`).
- **Transformasi**: `.transform` untuk normalisasi sesudah valid (string tanggal → Date, string angka → number) — urutannya: parse dulu, transform kemudian.
- **Integrasi form**: resolver Zod untuk React Hook Form; pesan error distandardisasi dari skema yang sama agar UI dan server tidak berbeda suara.
- **Env schema**: skema objek atas `process.env` yang di-parse sekali saat start; kegagalan menghentikan aplikasi dengan daftar variabel yang kurang — tanpa mencetak nilainya.

## Untuk konteks billing (contoh penerapan)

Skema transaksi: jumlah > 0 bilangan bulat (rupiah tanpa float), daftar item tak kosong, metode bayar enum, diskon dalam rentang 0–100. Skema pelanggan: nama wajib, telepon pola longgar + normalisasi. Semua payload dari klien HP/PC kasir dianggap tak tepercaya sampai lolos skema yang sama di server.

## Batas

- Zod tidak menggantikan validasi bisnis di lapisan layanan (stok cukup? harga berlaku?) — skema memeriksa bentuk & rentang, aturan bisnis memeriksa makna.
- Jangan mencatat nilai input sensitif (kata sandi, token) dari jalur validasi, termasuk saat validasi gagal.
