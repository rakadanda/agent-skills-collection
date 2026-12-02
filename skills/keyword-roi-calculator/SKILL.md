# Kalkulator ROI Kata Kunci (Keyword ROI Calculator)

Menghitung nilai ekonomi satu kata kunci/topik SEO untuk satu periode dari asumsi yang dinyatakan eksplisit — supaya keputusan "kejar kata kunci ini atau tidak" untuk halaman produk digital & landing toko dibuat dengan angka skenario, bukan perasaan.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `keyword-roi-calculator`, hulu WHOISABHISHEKADHIKARI/100seotools) — diadaptasi 29 Nov 2026. Vonis audit: AMAN (rumus aritmetika dari masukan user; tanpa layanan eksternal).

## Kapan dipakai

- Menilai apakah mengejar kata kunci (mis. untuk Kalkulator Material, Planner Umrah, halaman layanan toko) sebanding dengan biaya SEO-nya.
- Membandingkan beberapa kata kunci dengan asumsi yang sama.

## Masukan minimum (satu periode yang sama)

Estimasi trafik, tingkat konversi, nilai per konversi, margin, dan biaya SEO. Bila satu pun hilang, minta yang hilang itu — jangan mengisi dengan angka "umum".

## Rumus

```text
Konversi harapan  = trafik × tingkat konversi
Pendapatan        = konversi × nilai per konversi
Kontribusi        = pendapatan × margin
ROI               = (kontribusi − biaya SEO) / biaya SEO × 100%
```

- Semua tingkat dalam desimal (5% = 0,05). Tanpa margin, laporkan "imbal hasil berbasis pendapatan" sebagai label terpisah — jangan dicampur dengan ROI kontribusi.
- Tampilkan rumus, satuan, periode, dan pembulatan di setiap hasil. Penyebut nol → hasil "tidak terdefinisi", bukan 0% atau ∞.
- Sajikan sebagai SKENARIO (pesimistis–dasar–optimistis dengan asumsi berbeda yang dinyatakan), bukan jaminan investasi atau janji peringkat.

## Pagar

- Estimasi trafik/konversi adalah asumsi user/sumber yang disebut namanya; jangan mengarang volume pencarian sebagai fakta terukur.
- Hasil negatif adalah jawaban yang sah dan berguna — laporkan apa adanya beserta asumsi yang paling memengaruhinya.
