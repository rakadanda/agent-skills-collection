# Strategi Opsi (Options Strategy)

Memilih struktur opsi yang cocok dengan pandangan — arah, besar, DAN kerangka waktu — dengan kerugian maksimum, keuntungan maksimum, dan titik impas yang DIHITUNG, bukan diasumsikan.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `options-strategy`, MIT) — diadaptasi 29 Nov 2026. Materi edukasi metodologi, BUKAN nasihat keuangan. Konteks Indonesia: opsi saham BEI sangat terbatas likuiditasnya — skill ini terutama untuk pasar opsi likuid (AS) dan kontrak berjangka/indeks yang tersedia.

## Kapan dipakai

- Menyatakan pandangan pasar lewat opsi: struktur apa yang cocok.
- Menilai posisi opsi yang sudah ada (risiko sebenarnya, rencana keluar).
- Menimbang membeli/menjual premium menjelang peristiwa (rilis laba, data makro).

## Alur kerja

1. **Nyatakan pandangan secara presisi** — arah, besar, dan kerangka waktu. Opsi menuntut ketiganya. "Saya rasa naik" tidak cukup untuk memilih struktur; benar arah tapi salah waktu tetap kehilangan uang.
2. **Periksa posisi implied volatility (IV)** — membeli opsi saat IV di persentil 90 riwayatnya berarti butuh gerakan besar hanya untuk menutup volatility crush. Menjual saat IV persentil 10 berarti dibayar sangat sedikit untuk risiko nyata.
3. **Pilih struktur yang cocok** — opsi long untuk gerakan besar-cepat dengan risiko terdefinisi; spread untuk memangkas biaya dan membatasi untung; jual premium HANYA saat IV tinggi dan risiko benar-benar terdefinisi.
4. **Hitung kerugian maksimum yang sebenarnya** — bukan yang dibayangkan. Untuk short call telanjang: tak terbatas — dan itu bukan kiasan.
5. **Rencanakan keluar sebelum masuk** — termasuk apa yang terjadi saat kedaluwarsa (risiko assignment dan pin risk yang tak ada sehari sebelumnya).
6. **Periksa likuiditas kontrak spesifiknya** — underlying likuid bisa punya opsi tak likuid; spread bid-ask lebar adalah biaya yang dibayar dua kali.

## Aturan yang mengikat

- Theta bukan uang gratis. Jual premium mengumpulkan receh secara konsisten dan kehilangan besar sesekali; tingkat menang 90% pun bisa tetap merugi — bentuk distribusi laba-rugi tidak sama dengan win rate.
- Gamma adalah pembunuh posisi short: opsi short yang nyaman jauh dari strike aman sampai underlying mendekati strike, lalu delta berubah cepat dan kerugian berakselerasi.
- Membeli opsi menjelang rilis laba = membeli IV yang runtuh begitu pengumuman keluar; bisa benar arah, saham bergerak 6%, dan tetap rugi karena IV crush. Struktur yang menyatakan "gerakan besar" tanpa membayar IV tinggi: calendar/diagonal, atau posisi saham biasa.
- JANGAN PERNAH menjual call telanjang. Kerugiannya tak terbatas, premiumnya terbatas; tak ada ukuran posisi yang membuatnya bagus.
- Posisi opsi tanpa rencana keluar akan dipegang sampai kedaluwarsa — itu keputusan, dan biasanya yang salah.

## Keluaran

- Struktur yang cocok dengan pandangan, profil risiko terhitung (maks rugi/untung/impas pada kisaran harga underlying), dan syarat keluar yang dinyatakan sebelum masuk.
