# Presentasi HTML Interaktif (Frontend Slides)

Membuat presentasi HTML satu-berkas yang kaya animasi dan pas layar (viewport) — dari nol atau dari konversi materi PowerPoint — dengan penemuan gaya terbimbing: user memilih dari pratinjau gaya nyata, bukan deskripsi abstrak. Cocok untuk deck yang ditampilkan dari browser (materi kelas/pelatihan, demo produk, halaman presentasi produk digital).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `frontend-slides`, hulu: zarazhangrui/frontend-slides) — diadaptasi 29 Nov 2026. Berkas pendukung repo asal tidak dibundel; aturan kepas-layar dan kepadatan dipertahankan sebagai inti metode.

## Kapan dipakai

- User ingin presentasi yang dibuka di browser/HP dengan animasi, bukan berkas PPTX statis (untuk PPTX yang bisa diedit penuh, pakai `pptx-deck-creation`).
- Mengonversi materi deck yang ada menjadi halaman presentasi web.

## Prinsip inti

- **Pas viewport selalu:** setiap slide dirancang untuk tepat satu layar (100vh), tanpa scroll di dalam slide, di semua ukuran layar yang wajar. Konten yang tidak muat = dipadatkan/dibagi, bukan diperkecil sampai tak terbaca.
- **Kepadatan dibatasi per slide:** satu pesan per slide; batasi jumlah poin dan kata — slide adalah penopang pembicara, bukan dokumen.
- **Karakter visual spesifik konteks:** hindari tampilan generik "template AI"; gaya dipilih dari konteks merek/topik user.

## Alur

### Fase 0 — Deteksi mode
Buat baru, konversi dari PPTX/materi, atau modifikasi presentasi yang sudah ada. Pada modifikasi: ubah hanya yang diminta, pertahankan sistem gaya yang berjalan.

### Fase 1 — Penemuan isi
Kumpulkan pesan, audiens, urutan cerita. Bila ada gambar/logo dari user: evaluasi tiap gambar (apa isinya, layak pakai atau tidak + alasan, konsep yang diwakili, warna dominan) sebelum dipakai.

### Fase 2 — Penemuan gaya
Susun 3 pratinjau gaya nyata (mood berbeda, mis. tegas-editorial / hangat-organik / teknis-minimal) memakai isi & logo user yang sebenarnya, lalu user memilih satu. Jangan mulai produksi penuh sebelum gaya dipilih.

### Fase 3 — Produksi
Bangun satu berkas HTML mandiri: navigasi slide, animasi transisi seperlunya, tipografi & warna konsisten dengan gaya terpilih. Periksa tiap slide terhadap aturan pas-viewport dan batas kepadatan.

### Fase 4 — Konversi PPTX (bila diminta dari PowerPoint)
Ekstrak isi per slide dari berkas sumber, petakan ke struktur HTML tanpa membawa kekacauan format aslinya; laporkan slide yang isinya harus dipecah karena kepadatan.

### Fase 5 — Penyerahan
Serahkan berkas + cara membukanya; sebutkan slide yang menyisakan kompromi (gambar tidak layak, teks dipadatkan) secara terbuka.

## Batas

- Jangan menyematkan media berukuran besar sebagai data tertanam sampai berkas membengkak; tautkan/optimalkan aset secara wajar.
- Aksesibilitas minimum: kontras teks terbaca dan urutan baca logis tetap dijaga meski kaya animasi.
