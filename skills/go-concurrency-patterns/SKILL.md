# Pola Konkurensi Go (Go Concurrency Patterns)

Pola konkurensi Go kelas produksi — goroutine, channel, sinkronisasi, dan context — untuk server Go yang harus tetap benar di bawah beban dan mati dengan bersih.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `go-concurrency-patterns`, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — file asal berupa kerangka rujukan (playbook detailnya tidak ikut terbundel); adaptasi ini menuliskan pola standarnya secara mandiri, tanpa kode unduhan.

## Kapan dipakai

- PilarBox Kasir: server binary tunggal Go + SQLite di STB B860H (RAM 1GB) — target 500 trx/hari, ledakan desain 6 trx/menit; konkurensi yang salah di sini = antrean cetak macet atau database terkunci.
- Superapp billing TB Pilar Utama: multi-kasir PC+HP tersinkron, antrean offline, pekerjaan latar (sinkronisasi, laporan).
- Debugging race condition atau goroutine bocor di kode Go mana pun milik user.

## Pola inti

### 1. Kepemilikan goroutine
Setiap goroutine punya pemilik yang bisa menghentikannya. Goroutine tanpa jalan keluar (channel tutup / context batal) adalah kebocoran. Saat menulis `go f()`, tulis juga kalimat "ini berhenti ketika …".

### 2. Context sebagai saklar mati
- Turunkan `context.Context` sebagai parameter pertama ke seluruh rantai kerja yang bisa dibatalkan (request HTTP, query, worker).
- Hormati `ctx.Done()` di loop dan sebelum commit; jangan simpan context di struct.
- Timeout dipasang di pemanggil (mis. per request cetak/laporan), bukan ditebak di lapisan bawah.

### 3. Worker pool berbatas
- Jumlah worker tetap (disesuaikan CPU/beban I/O), antrean ber-buffer terbatas, produsen yang memblokir saat penuh = backpressure yang jujur.
- Untuk SQLite: **satu penulis pada satu waktu**. Pola yang aman untuk PilarBox: goroutine penulis tunggal menerima pekerjaan tulis lewat channel; pembaca boleh paralel (WAL). Ini menghilangkan `database is locked` secara struktural, bukan dengan retry acak.

### 4. Pipeline & fan-out/fan-in
Tahap-tahap dihubungkan channel; penutup channel dilakukan pengirim, sekali, setelah semua pengirim selesai (`sync.WaitGroup` + satu goroutine penutup). Penerima tidak pernah menutup channel.

### 5. Sinkronisasi yang tepat guna
- `Mutex` untuk state bersama sederhana; `RWMutex` hanya bila baca benar-benar dominan.
- `sync.Once` untuk inisialisasi malas tunggal; `errgroup` untuk sekumpulan goroutine yang gagal-bersama (satu error membatalkan sisanya lewat context).
- Atomik untuk penghitung sederhana — bukan pengganti mutex untuk invariant multi-field.

### 6. Graceful shutdown
SIGTERM/SIGINT → berhenti menerima pekerjaan baru → context dibatalkan → tunggu in-flight selesai dengan batas waktu → tutup antrean cetak & koneksi DB. Untuk kasir: transaksi yang sudah diterima tidak boleh hilang di tengah shutdown.

## Verifikasi wajib

- `go test -race ./...` — tanpa ini, klaim "aman dari race" tidak berlaku.
- Uji beban sesuai target nyata (PilarBox: soak 1.000 trx/hari + ledakan 6/mnt), bukan uji 10 request.
- Hitung goroutine sebelum/sesudah uji (`runtime.NumGoroutine`) untuk membuktikan tidak bocor.

## Anti-pola

- `time.Sleep` sebagai sinkronisasi; channel tanpa pemilik; buffer raksasa untuk "menyelesaikan" backpressure; menulis SQLite dari banyak goroutine tanpa serialisasi; mutex ditahan selama I/O jaringan/cetak.
