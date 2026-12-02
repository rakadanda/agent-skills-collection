# Audit Integrasi Oracle & Price Feed (Oracle Price Feed Audit)

Audit integrasi oracle Solidity: cek staleness yang hilang terhadap interval heartbeat, validasi uptime sequencer L2 yang hilang, asumsi presisi oracle, alamat feed salah, revert oracle tak tertangani, peristiwa depeg tak tertangani, harga min/max saat flash crash, harga slot0 yang bisa dimanipulasi, kebingungan arah feed, dan cek circuit breaker yang hilang.

> Diadaptasi dari lydenofficial/skills (skill `oracle-price-feed-audit`, MIT; penulis asal Tomasz Kowalczyk) — diadaptasi 29 Nov 2026. Pasangan: `sc-vuln-class-checklists` (kelas manipulasi oracle) dan `web3-audit-playbook`.

## Kapan dipakai

- Mengaudit integrasi oracle, price feed, penggunaan Chainlink.
- Konteks menyebut: oracle, Chainlink, price feed, TWAP, stale price, heartbeat, sequencer, depeg, circuit breaker.
- Meninjau validasi harga, penanganan kegagalan oracle, konfigurasi feed; Uniswap TWAP, feed kustom.

## Alur audit

1. **Pindai operasi oracle.** Cari: `latestRoundData`, `getPrice`, `oracle`, `chainlink`, `feed`, `slot0`, `TWAP`, `observe`, `heartbeat`, `sequencer`. Fokus: pengambilan harga, cek staleness, penanganan error, alamat feed.
2. **Periksa terhadap pola kerentanan** (checklist di bawah) pada setiap titik konsumsi harga.
3. **Nilai dampak per titik**: harga yang salah/stale menggerakkan apa — likuidasi, mint, nilai tukar saham, swap? Dampak menentukan keparahan; harga stale tanpa jalur nilai = kandidat lemah (lihat `bb-presubmit-kill-gate` Q6).
4. **Buktikan lokal** bila kandidat bertahan: fork lokal dengan feed mock yang stale/terbalik/depeg, tunjukkan kerugian/keuntungan tak sah.

## Checklist kerentanan

- **Staleness hilang**: `latestRoundData` dipakai tanpa memeriksa `updatedAt` terhadap heartbeat feed itu (heartbeat berbeda per feed — jangan samakan).
- **Kelengkapan round hilang**: `answer` dipakai tanpa verifikasi `answeredInRound >= roundId` dan `answer > 0`.
- **Sequencer L2**: di L2 (Arbitrum/Optimism/Base), tidak memeriksa sequencer uptime feed + grace period setelah sequencer pulih.
- **Presisi diasumsikan**: desimal feed diasumsikan 8/18 tanpa membaca `decimals()`; normalisasi salah skala.
- **Arah feed tertukar**: pasangan dibaca terbalik (base/quote) sehingga harga menjadi kebalikannya.
- **Alamat feed salah / tak terverifikasi**: alamat hardcoded tanpa verifikasi terhadap registry resmi.
- **Revert tak tertangani**: panggilan oracle yang revert membekukan fungsi kritis (DoS permanen) tanpa fallback.
- **Depeg & min/max**: tidak ada batas kewajaran (min/max sanity) sehingga flash crash/depeg diteruskan mentah ke likuidasi/mint.
- **slot0 / harga spot**: harga dari `slot0` atau cadangan spot AMM — bisa digerakkan dalam satu blok (lihat juga kelas flash loan).
- **TWAP terlalu pendek / pool tipis**: jendela TWAP kecil atau likuiditas tipis masih bisa digerakkan berkelanjutan.
- **Sumber tunggal tanpa agregasi/deviation check**: satu feed, tanpa median/cadangan/batas deviasi.
- **Circuit breaker hilang**: tidak ada jeda/henti saat harga menyimpang ekstrem antar sumber.
