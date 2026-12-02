# Pedoman Kode Go Idiomatik (Super-Code Go)

Standar menulis dan meninjau kode Go yang idiomatik untuk proyek user yang berbasis Go — terutama PilarBox Kasir / PilarOS Lite (binary tunggal Go + SQLite di STB B860H) dan komponen superapp billing TB Pilar Utama bila ditulis Go. Tujuannya kode yang sederhana, aman error-nya, dan hemat sumber daya di perangkat kecil.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `super-code/go`, komunitas) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — teks pedoman murni, tanpa jaringan/kredensial; contoh Redis generik diganti konteks SQLite lokal.

## Kapan dipakai
- Menulis/meninjau kode Go untuk PilarBox, server kasir lokal, atau utilitas Go lain.
- Code review sebelum rilis: cek error handling, konkurensi, dan alokasi.
- Bukan untuk bahasa lain (ada pedoman terpisah per bahasa di sumbernya; yang dipasang hanya Go karena itu stack user).

## Metode

### 1. Error handling
- Jangan pernah mengabaikan error (`result, _ := ...`) kecuali error terbukti tidak relevan — dan itu pun beri komentar alasan.
- Bungkus error dengan konteks dan `%w` (`fmt.Errorf("buka %s: %w", path, err)`) supaya pemanggil bisa memakai `errors.Is`/`errors.As`.
- Pakai `errors.New`/`fmt.Errorf` untuk sentinel (`ErrNotFound`); buat tipe error kustom hanya bila pemanggil benar-benar perlu memeriksa tipenya.
- Bentuk `if err := doA(); err != nil { return err }` itu idiomatik — jangan "diperbaiki" menjadi variabel error yang dipakai ulang secara janggal.

### 2. Slice & map
- Bila ukuran diketahui, pra-alokasi: `make([]T, 0, len(items))` — penting di RAM 1 GB PilarBox.
- `append` ke slice nil itu sah; tidak perlu cek keberadaan map dulu sebelum `m[key] = append(m[key], v)`.
- Waspadai berbagi backing array saat memotong slice; salin bila kepemilikan tidak jelas.

### 3. Konkurensi
- Goroutine harus punya jalan berhenti yang jelas (context, channel tertutup, atau WaitGroup); goroutine bocor = kebocoran RAM di perangkat yang menyala 24 jam.
- Jangan berbagi map antar-goroutine tanpa sinkronisasi; lebih suka kirim data lewat channel atau kunci sempit.
- Untuk SQLite: satu penulis pada satu waktu (WAL + busy_timeout); jangan membuka banyak koneksi tulis paralel.

### 4. Struct & interface
- Interface kecil di sisi konsumen (`type Store interface { ... }` hanya berisi metode yang dipakai pemanggil), bukan interface raksasa di sisi penyedia.
- Pilih value vs pointer receiver secara konsisten: pointer bila struct berubah atau besar, value bila kecil dan immutable.
- Hindari embedding untuk "mewarisi" perilaku yang membingungkan pembaca; komposisi eksplisit lebih jelas.

### 5. Fungsi
- Hindari named return values kecuali benar-benar memperjelas (mis. pada fungsi pendek dengan defer yang mengubah error); named return yang disalahgunakan menyembunyikan alur.
- Fungsi panjang yang melakukan buka-transaksi + logika + cetak sekaligus: pecah per tanggung jawab, terutama jalur penjualan (1 penjualan = 1 commit).

## Pagar
- Ikuti konvensi proyek yang ada; pedoman ini tidak mengalahkan pola lokal yang konsisten.
- Jangan memasang dependensi baru atau menghapus berkas hanya demi mengikuti contoh pedoman.
- Setelah perubahan: jalankan test relevan dan `go vet`; klaim selesai hanya bila keduanya lolos.
