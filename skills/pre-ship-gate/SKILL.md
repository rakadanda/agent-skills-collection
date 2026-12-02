# Gerbang Pra-Rilis (Pre-Ship Gate)

Gerbang sebelum menyatakan sesuatu "sudah rilis/live/selesai": memeriksa mode gagal senyap yang membuat proses terlihat sukses padahal versi lama/rusak yang sebenarnya live, lalu memverifikasi keadaan nyata — bukan memercayai keluaran perintah.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `pre-ship-gate`, hulu Sharrmavishal/operating-kit, MIT) — diadaptasi 29 Nov 2026. Vonis audit: AMAN (defensif & baca-saja; contoh verifikasinya hanya mengambil penanda versi dari endpoint milik sendiri, tanpa kredensial tertanam).

## Kapan dipakai

- Sebelum & sesudah rilis: aplikasi TB Pilar Utama (web billing), PilarBox Kasir, halaman penjualan Lynk.id/Gumroad, unggahan KDP, dan publikasi terjadwal yang diklaim "sudah tayang".
- Setiap kali hendak melaporkan "sudah live / shipped / selesai" kepada user.
- Saat proses melaporkan sukses tapi user masih melihat perilaku lama.

## Fase 1 — Pra-terbang (sebelum rilis berjalan)

Periksa katalog gagal senyap satu per satu; konfirmasi atau tandai, jangan mengasumsikan:

- **Migrasi data**: apakah migrasi skema (SQLite superapp) bagian dari rilis ini dan berjalan SEBELUM kode baru melayani? Kode baru yang mengharapkan kolom belum ada = gagal di pengguna, bukan di pipeline.
- **Sakelar fitur**: apakah flag/pengaturan yang mengaktifkan perubahan ini benar-benar ON di lingkungan target, bukan hanya di dev?
- **Cache & aset basi**: bisakah cache/CDN/browser menyajikan bundel lama sesudah rilis? Pastikan hash/fingerprint aset berubah.
- **Penunjuk rilis**: apakah rilis ini benar-benar mengalihkan penunjuk aktif (symlink/revisi/traffic), atau hanya mengunggah build baru? Mengunggah ≠ merilis.
- **Rollout bertahap**: bila bertahap, apakah macet di 0% atau menunggu promosi manual?
- **Env & konfigurasi**: apakah variabel/konfigurasi yang dibutuhkan kode baru ada di target? (Keberadaan saja yang dicek — nilainya tidak pernah ditulis ke laporan/log.)

## Fase 2 — Rilis

Rilis aktual dijalankan oleh tooling/user seperti biasa. Skill ini menggerbangi, bukan mengeksekusi rilis produksi atas nama siapa pun.

## Fase 3 — Verifikasi live (sebelum berkata "sudah rilis")

- Ambil penanda revisi/versi dari sistem yang BERJALAN dan bandingkan dengan revisi yang dimaksud. Bandingkan identitas revisi utuh dalam format yang sama, dari lingkungan live yang benar.
- Uji jalur kritis nyata (bukan hanya status 200): untuk billing = buat faktur uji; untuk halaman jualan = harga & tombol beli tampil benar; untuk postingan = pos benar-benar terlihat publik.
- Baca log/error pertama sesudah pergantian.
- Hanya bila revisi live = revisi dimaksud DAN jalur kritis jalan, laporkan "sudah rilis". Bila tidak cocok, laporkan KETIDAKCOKAN itu, bukan sukses.

## Format vonis

```text
PRE-SHIP GATE — vonis: SHIP / HOLD
- Migrasi: … (OK / BLOCK: sebutkan)
- Sakelar fitur: …
- Aset/cache: …
- Penunjuk rilis: …
- Konfigurasi target: …
Alasan HOLD: <satu mode gagal spesifik yang harus dibereskan>
```

## Pagar

- "Perintah keluar 0" dan "versi baru live" adalah dua fakta berbeda; verifikasi yang kedua.
- Jangan pernah menempelkan kredensial/token ke URL pemeriksaan kesehatan atau ke laporan.
- Vonis selalu eksplisit (SHIP/HOLD + item yang gagal disebut namanya), bukan "kelihatannya aman".
