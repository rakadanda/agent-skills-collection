# Arsitek Kanvas Model Bisnis Osterwalder (Osterwalder Canvas Architect)

Menyusun dan mengaudit model bisnis dengan Business Model Canvas 9 blok dari Alexander Osterwalder, dengan fokus pada "kunci logis" antarblok: proposisi nilai ↔ segmen pelanggan ↔ struktur biaya. Untuk memvalidasi koherensi model bisnis TB Pilar Utama, superapp billing (SaaS), PilarBox, dan lini produk digital sebelum dieksekusi.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `osterwalder-canvas-architect`, komunitas; kerangka: Osterwalder & Pigneur, Business Model Generation) — diadaptasi 29 Nov 2026. Teks murni, hanya penasihat.

## Kapan dipakai

- Merancang model bisnis baru atau pivot: mis. superapp billing dari alat internal menjadi SaaS berlangganan, atau PilarBox jual seperangkat + langganan.
- Mengaudit model yang jalan: apakah aliran pendapatan menutup aktivitas kunci yang dijanjikan proposisi nilai.

## Metode

### 1. Kunci inti dulu (2 blok)
Definisikan **Proposisi Nilai** dan **Segmen Pelanggan** secara iteratif sampai keduanya saling mengunci: nilai yang dijanjikan persis menjawab pekerjaan/nyeri segmen yang dinamai. Jangan isi blok lain sebelum kunci ini kokoh.

### 2. Bangun struktur (5 blok)
**Saluran**, **Hubungan Pelanggan**, **Aktivitas Kunci**, **Sumber Daya Kunci**, **Mitra Kunci** — masing-masing harus bisa ditelusur balik ke proposisi nilai. Aktivitas yang tidak melayani proposisi nilai = kandidat buang.

### 3. Cek keuangan & konsistensi (2 blok)
**Struktur Biaya** dan **Aliran Pendapatan**: setiap aktivitas/sumber daya kunci punya baris biaya; setiap segmen punya aliran pendapatan yang selaras dengan nilai yang diterimanya. Ketidakcocokan klasik yang dicari: proposisi "premium/sentuhan tinggi" dengan struktur biaya "serba murah", atau segmen yang tidak pernah membayar untuk nilai yang dijanjikan.

## Aturan kerja

- Iteratif, bukan sekali isi 9 blok dalam satu putaran; perdalam per pasangan blok.
- Kanvas memeriksa konsistensi logis, BUKAN permintaan pasar — validasi permintaan tetap lewat `market-validator`/`darpa-audit`, angka keuangan rinci bukan keluaran skill ini.
- Akhiri dengan daftar ketidakkonsistenan yang ditemukan + blok yang paling lemah, bukan sekadar kanvas yang terisi rapi.
