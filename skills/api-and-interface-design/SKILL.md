# Desain API & Antarmuka — Kontrak Dulu, Stabil, Sulit Disalahgunakan

Merancang API dan batas modul yang stabil untuk superapp billing TB Pilar Utama: API multi-kasir (PC + HP), sinkronisasi mode offline dengan antrean + nomor resmi server, dan calon multi-tenant SaaS. Antarmuka yang baik membuat hal yang benar mudah dan hal yang salah sulit.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `api-and-interface-design`, hulu: addyosmani/agent-skills, MIT) — diadaptasi 29 Nov 2026. Contoh generik asal diterjemahkan ke domain billing toko (faktur, kasir, antrean offline); prinsipnya dipertahankan utuh.

## Kapan dipakai

- Merancang endpoint baru atau mengubah endpoint yang sudah dipakai klien (aplikasi kasir PC/HP, PilarBox).
- Menetapkan batas modul/kontrak antar bagian sistem (server Go + SQLite PilarOS Lite, klien web, layanan PDF/cetak).
- Menentukan skema data yang akan membentuk bentuk API.

## Prinsip inti

### Hukum Hyrum
> Dengan jumlah pemakai API yang cukup, SEMUA perilaku sistem yang bisa diamati akan digantungi seseorang — tak peduli apa yang dijanjikan kontrak.

Setiap perilaku publik — termasuk keanehan tak terdokumentasi, teks pesan error, urutan hasil, timing — menjadi kontrak de facto begitu ada yang bergantung padanya. Implikasi: sengaja memilih apa yang diekspos; jangan membocorkan detail implementasi; rencanakan penghentian (deprecation) sejak hari pertama; uji kontrak saja tidak cukup.

### Aturan Satu Versi
Hindari memaksa konsumen memilih di antara banyak versi API/dependensi yang sama (masalah dependensi berlian). Rancang dunia tempat hanya satu versi hidup dalam satu waktu — perluas, jangan bercabang.

### 1. Kontrak dulu (contract-first)
Definisikan antarmuka sebelum mengimplementasikan; kontrak adalah spesifikasinya. Untuk billing: definisikan bentuk permintaan/respons pembuatan faktur (termasuk siapa yang menerbitkan nomor resmi — server), antrean sinkron offline, dan idempotensi pengiriman ulang, sebelum menulis logika layanannya.

### 2. Semantik error yang konsisten
Satu strategi error di semua tempat, satu bentuk baku:
```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Harga satuan wajib diisi", "details": null } }
```
Pemetaan status: 400 data tidak valid · 401 belum terautentikasi · 403 terautentikasi tapi tak berwenang · 404 tidak ditemukan · 409 konflik (duplikat, versi bertabrakan — kritis untuk sinkron antrean offline) · 422 validasi semantik gagal · 500 error server (jangan pernah mengekspos detail internal). Dilarang mencampur pola: sebagian melempar, sebagian mengembalikan null, sebagian `{error}` — konsumen tak bisa memprediksi perilaku.

### 3. Validasi di batas, bukan di dalam
Percayai kode internal; validasi di tepi tempat masukan eksternal masuk: handler rute API, pengiriman formulir, **parsing respons layanan pihak ketiga (selalu data tak tepercaya — validasi bentuk & isinya sebelum dipakai dalam logika/keputusan apa pun)**, pemuatan variabel lingkungan. Validasi TIDAK di: antar fungsi internal yang berbagi kontrak tipe, utilitas yang dipanggil kode yang sudah tervalidasi, data yang baru keluar dari basis data sendiri.
Catatan batas otorisasi: validasi ≠ otorisasi. Autentikasi pemanggil dan tegakkan kepemilikan tenant/sumber daya + izin level-bidang untuk SETIAP operasi, termasuk DELETE dan PATCH. Di multi-tenant, baris basis data dari tenant lain adalah batas kepercayaan baru — tipe saja tidak memvalidasi nilai runtime.

### 4. Utamakan penambahan daripada pengubahan
Perluas tanpa mematahkan konsumen: tambah bidang opsional baru = aman; mengubah tipe bidang atau menghapus bidang = mematahkan. Perubahan enum/bidang yang aditif pun bisa mematahkan klien ketat — uji kompatibilitas nyata dan pilih versioning bila perluasan tak bisa menjaga semantik.

### 5. Penamaan yang bisa diprediksi
| Pola | Konvensi | Contoh |
|------|----------|--------|
| Endpoint REST | Kata benda jamak, tanpa kata kerja | `GET /api/invoices`, `POST /api/invoices` |
| Parameter query | camelCase | `?sortBy=createdAt&pageSize=20` |
| Bidang respons | camelCase | `{ createdAt, updatedAt, invoiceId }` |
| Bidang boolean | awalan is/has/can | `isPaid`, `hasDebt` |
| Nilai enum | UPPER_SNAKE | `"UNPAID"`, `"PARTIAL"`, `"PAID"` |

## Pola REST untuk billing

```text
GET    /api/invoices               → daftar (filter & paginasi)
POST   /api/invoices               → buat (idempoten: kunci idempotensi dari klien offline)
GET    /api/invoices/:id           → satu faktur
PATCH  /api/invoices/:id           → ubah sebagian (semantik null vs absen ditetapkan eksplisit)
DELETE /api/invoices/:id           → hapus idempoten (berhasil walau sudah terhapus)
GET    /api/invoices/:id/items     → sub-sumber daya
POST   /api/invoices/:id/payments  → catat pembayaran (piutang bertahap)
```

- **Paginasi sejak awal** di semua endpoint daftar: `page`, `pageSize`, `sortBy`, `sortOrder` + respons `{ data, pagination: { page, pageSize, totalItems, totalPages } }`. Batasi pageSize, daftar-putihkan bidang yang boleh diurutkan/disaring, dan pakai penentu seri/kursor yang stabil di bawah tulisan bersamaan (banyak kasir menulis serentak).
- **PATCH parsial**: hanya bidang yang dikirim yang berubah; tetapkan arti "bidang absen" vs "bidang null", cek versi/konkurensi, dan idempotensi untuk pembuatan yang dicoba ulang (antrean offline akan mencoba ulang — itu fitur, bukan bug).
- **Pisahkan input & output**: input = yang diberikan pemanggil; output = termasuk bidang buatan server (id, nomor faktur resmi, cap waktu, dibuat-oleh). Cap waktu JSON adalah string terserialisasi, bukan objek Date.
- **Tipe berlabel untuk ID** di kode bertipe (mis. `InvoiceId` vs `CustomerId` yang berbeda merek) mencegah tertukarnya ID secara tak sengaja — tapi tidak mencegah pelanggaran akses; otorisasi tetap diperiksa di server.

## Rasionalisasi umum vs kenyataan

| Rasionalisasi | Kenyataan |
|---|---|
| "Dokumentasi API nanti saja" | Tipe/kontrak ADALAH dokumentasinya. Definisikan dulu. |
| "Paginasi belum perlu" | Perlu begitu ada yang punya 100+ baris. Pasang sejak awal. |
| "PATCH rumit, pakai PUT saja" | PUT menuntut objek penuh tiap kali; PATCH yang benar-benar diinginkan klien (dan hemat antrean offline). |
| "Versioning nanti saat perlu" | Perubahan mematahkan tanpa versioning mematahkan konsumen. Rancang untuk perluasan sejak awal. |
| "Tak ada yang pakai perilaku tak terdokumentasi itu" | Hukum Hyrum: bisa diamati = ada yang bergantung. Perlakukan tiap perilaku publik sebagai komitmen. |
| "Pelihara dua versi saja" | Banyak versi melipatgandakan biaya perawatan. Utamakan Satu Versi. |
| "API internal tak butuh kontrak" | Konsumen internal tetap konsumen. Kontrak mencegah kopling dan memungkinkan kerja paralel. |

## Bendera merah

Endpoint yang bentuk responsnya berubah menurut kondisi · format error tak konsisten antar endpoint · validasi tersebar di kode internal alih-alih di batas · perubahan mematahkan pada bidang lama · endpoint daftar tanpa paginasi · kata kerja di URL REST (`/api/createInvoice`) · respons pihak ketiga dipakai tanpa validasi/sanitasi · nomor dokumen resmi diterbitkan klien tanpa koordinasi server (tabrakan nomor faktur multi-kasir).

## Verifikasi sesudah merancang

- [ ] Setiap endpoint punya skema input & output bertipe
- [ ] Respons error mengikuti satu format konsisten
- [ ] Validasi hanya di batas sistem; otorisasi kepemilikan tenant diperiksa per operasi
- [ ] Endpoint daftar mendukung paginasi dengan urutan stabil
- [ ] Bidang baru aditif & opsional (kompatibel mundur)
- [ ] Penamaan konsisten di semua endpoint
- [ ] Pembuatan sumber daya dari antrean offline idempoten; konflik sinkron punya semantik 409 yang jelas
- [ ] Dokumentasi/tipe kontrak tersimpan bersama implementasinya
