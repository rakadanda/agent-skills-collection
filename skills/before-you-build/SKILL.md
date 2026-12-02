# Cek Risiko Produk Sebelum Membangun (Before You Build)

Jeda terstruktur SEBELUM kode ditulis: apakah fitur/produk/alat ini layak dibangun — siapa yang butuh, apa yang mereka pakai hari ini, kenapa mereka mau pindah, bagaimana distribusinya, dan bukti apa yang membuat pembangunan lebih aman. Pasangan pra-bangun untuk `market-validator` (yang menggali keluhan nyata di pasar): skill ini menguji taruhan bangunnya sendiri, termasuk untuk alat internal.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `before-you-build`, hulu: bin1874/before-you-build-skill) — diadaptasi 29 Nov 2026. Penyebutan installer npx dari repo asal dibuang; skill ini lapisan perencanaan murni tanpa kredensial, tanpa jaringan wajib, tanpa mutasi berkas.

## Kapan dipakai

- User meminta aplikasi/fitur/SaaS/alat internal baru dan pembeli, alur kerja, jalur distribusi, atau alasan pindahnya masih kabur.
- Ide terdengar masuk akal tapi bukti permintaannya tipis — sebelum masuk `idea-os` penuh atau `planning-and-task-breakdown`.

Tidak perlu dipakai bila bukti permintaan sudah kuat dan spec jelas — cukup tinjauan singkat lalu jalan.

## Metode

### 1. Nyatakan taruhan bangun dalam satu kalimat
"[Produk] untuk [pengguna spesifik] agar [pekerjaan selesai], menggantikan [cara/kompetitor saat ini]." Bila kalimat ini tidak bisa ditulis konkret, itu temuan pertama.

### 2. Periksa risiko utama (spesifik, bukan brainstorming umum)
- **Permintaan:** siapa yang merasakan sakitnya mingguan, bukan sekadar "menarik"?
- **Kecocokan alur kerja:** keputusan/kehidupan apa yang berubah karena produk ini?
- **Kesediaan pindah:** apa yang dipakai hari ini, dan pemicu apa yang membuat mereka beralih?
- **Distribusi:** dari mana 10 pengguna/pembeli pertama datang — sebutkan kanalnya.
- **Harga:** dibayar untuk apa persisnya (fitur, laporan, integrasi, penghematan waktu)?
- **Akses data & beban operasional:** data apa yang harus masuk/tersinkron, dan siapa yang menanggung perawatannya?

### 3. Putuskan uji terkecil berikutnya
Pilih satu: percakapan pembeli, uji halaman penawaran, alur manual concierge, prototipe sempit, daftar tunggu, pilot berbayar, atau uji internal terbatas. Uji menyasar asumsi PALING berisiko saja.

### 4. Lanjut atau berhenti
Risiko diterima → masuk pembangunan dengan asumsi tertulis. Risiko tinggi/bukti lemah → eksperimen lebih kecil dulu, bukan versi penuh.

## Pagar

- Checklist ini bukan bukti validasi; jangan menyajikannya sebagai "ide tervalidasi".
- Jangan mengarang ukuran pasar, pendapatan, traksi kompetitor, atau kutipan pembeli. Angka hanya dari yang user berikan atau sumber yang benar-benar dibaca dan disebut.
- Skala tinjauan mengikuti ukuran proyek: alat internal kecil tidak diperlakukan seperti startup.
