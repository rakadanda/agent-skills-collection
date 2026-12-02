# JavaScript Modern Profesional (JavaScript Pro)

Panduan praktik JavaScript modern (ES6+) untuk kode produksi: pola async yang benar, API Node.js, dan kompatibilitas browser/Node. Relevan untuk aplikasi web TB Pilar Utama, alat-alat bantu konten, dan skrip otomasi di lingkungan Muse.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `javascript-pro`, komunitas) — diadaptasi 29 Nov 2026. Teks murni, panduan praktik; tidak menjalankan kode apa pun.

## Kapan dipakai

- Menulis/meninjau JavaScript atau Node.js: aplikasi toko, skrip pemrosesan data, alat bantu produksi konten.
- Men-debug perilaku async (promise, event loop) atau perbedaan perilaku browser vs Node.

## Praktik inti

### Async tanpa jebakan
- `async/await` sebagai gaya utama; tangani penolakan (rejection) di setiap rantai — promise tanpa penanganan error adalah bug yang menunggu waktu.
- Pahami event loop: jangan blokir dengan kerja sinkron berat di handler; pekerjaan berat dipindah ke proses/ antrean terpisah.
- Paralelkan yang independen dengan `Promise.all`, urutkan yang bergantung; bedakan keduanya secara sadar, jangan asal `await` berurutan.

### Bahasa modern, dipakai dengan sengaja
- Destructuring, spread/rest, optional chaining, dan modul ES sebagai bawaan; hindari pola warisan (`var`, callback bertingkat).
- Imutabilitas ringan untuk data bersama: buat objek/array baru daripada memutasi yang dipakai banyak pihak.
- Kesetaraan ketat (`===`) selalu; coercion implisit adalah sumber bug diam-diam.

### Node & browser
- Periksa API yang dipakai tersedia di targetnya (browser vs Node versi berjalan) — jangan mengandalkan ingatan; uji di lingkungan sebenarnya.
- Di Node: tangani sinyal & penutupan bersih untuk proses layanan, catat log terstruktur, dan jangan menyimpan rahasia di kode (gunakan penyimpanan kredensial resmi).

### Kualitas
- Fungsi kecil dengan kontrak jelas; nama menyatakan maksud.
- Uji perilaku async dan jalur error, bukan hanya jalur senang.
- Saat meninjau kode hasil generate AI, terapkan juga `brooks-review` dan `vibe-code-auditor` (bila terpasang) untuk risiko strukturalnya.
