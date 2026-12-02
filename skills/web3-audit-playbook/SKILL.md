# Playbook Audit Protokol Web3 (Web3 Audit Playbook)

Metodologi audit smart contract tingkat protokol untuk bug bounty: sinyal bunuh sebelum menyelam, penilaian target, 10 kelas bug yang benar-benar dibayar di Immunefi, dan aturan membaca kode yang menghasilkan temuan Critical. Pasangan alatnya: `analyzing-ethereum-smart-contract-vulnerabilities` (Slither & Mythril); pasangan gerbangnya: `bb-methodology` (otorisasi) dan `bb-presubmit-kill-gate` (saring sebelum lapor).

> Diadaptasi dari lydenofficial/skills (skill `web3-audit`, MIT) — diadaptasi 29 Nov 2026. Diringkas dan diselaraskan dengan aturan meja kerja bug bounty user: analisis lokal saja, scope tertulis program adalah batas keras.

## Kapan dipakai

- Memilih dan menilai target program smart contract sebelum menghabiskan waktu audit.
- Menjalankan pass audit manual pada repo protokol (staking, lending, bridge, vault, DEX).
- Mengarahkan tinjauan manual setelah Slither/Mythril menghasilkan kandidat.

## Sinyal bunuh sebelum menyelam (cek SEBELUM baca kode)

1. **TVL < $500K** → hadiah maksimum terlalu kecil untuk usaha.
2. **2+ audit top-tier** (Halborn, Trail of Bits, Cyfrin, OpenZeppelin) pada protokol sederhana → bug mudah sudah ditemukan.
3. **Protokol < 500 baris, alur tunggal A→B→C** → permukaan serangan minimal.
4. **Rumus**: `hadiah_realistis_maks = min(10% × TVL, cap program)` — bila < $10K, lewati.

**Bunuh lunak:** audit OZ/ToB/Cyfrin pada versi berjalan + kode > 500K baris → perkirakan 40+ jam untuk mungkin 1 temuan. Lanjut hanya bila lantai program > $50K DAN ada keahlian spesifik protokolnya.

**Skor target (lanjut bila ≥ 6/10):** TVL > $10M +2 · program Immunefi dengan Critical ≥ $50K +2 · belum ada audit top-tier pada versi berjalan +2 · < 30 hari sejak deploy +1 · protokol yang pernah diburu +1 · kode sumber + komentar natspec +1 · proxy dapat di-upgrade +1.

## Satu aturan yang menjelaskan banyak Critical

> **Baca SEMUA fungsi sibling.** Bila `vote()` punya modifier, periksa `poke()`, `reset()`, `harvest()`. Modifier yang hilang pada sibling **itulah** bug-nya. Aturan ini menjelaskan ±19% temuan Critical.

## Kelas bug prioritas (pola + cara memburu)

1. **Desinkronisasi state akuntansi** (#1 — ±28% Critical Immunefi). Dua variabel yang harus sinkron; satu jalur kode memperbarui A tapi lupa B. Varian: *phantom yield* (saldo diturunkan sebelum transfer sehingga selisih tampak sebagai yield), *jalur cepat melewatkan update* (early return sebelum variabel kumulatif diperbarui — jalur lambat benar, jalur cepat tidak), *urutan update salah* (saham dihitung sebelum aset ditambahkan). Buru: grep semua variabel akuntansi (`totalSupply|totalShares|totalAssets|totalDebt|rewardPerShare`), lalu periksa setiap `return` dini di fungsi claim/redeem/withdraw — update apa yang dilewatinya?
2. **Kontrol akses** (#2 — ±19%). Modifier hilang di sibling; cek eksistensi bukan kepemilikan (`_requireOwned` lalu burn/mint ke pemanggil); modifier "diam" (`if` tanpa revert — non-admin lolos tanpa efek tapi juga tanpa penolakan eksplisit); `tx.origin`; peran salah pada fungsi sensitif.
3. **Manipulasi oracle/harga** — lihat `oracle-price-feed-audit` dan checklist di `sc-vuln-class-checklists`.
4. **Reentrancy** (termasuk cross-function, cross-contract, read-only) — checklist di `sc-vuln-class-checklists`.
5. **Kepercayaan pesan lintas rantai** — lihat `bridge-message-trust-audit`.
6. **Kesalahan aritmetika & pembulatan terarah** — pembulatan yang selalu menguntungkan pengguna, teramplifikasi pada skala pinjaman kilat.
7. **Pinjaman kilat (flash loan)** — harga spot/blok-sama, snapshot tata kelola, matematika saham pada input ekstrem.
8. **Proxy & upgrade** — initializer tak terlindungi, `_authorizeUpgrade` kosong/salah peran, tabrakan layout storage.
9. **Logika bisnis** — invariant protokol yang bisa dilanggar tanpa melanggar satu pun cek lokal (lihat `invariant-property-testing-sc` untuk membuktikannya).
10. **Eksternal call tak dicek** — nilai balik diabaikan, transfer token non-standar (fee-on-transfer, rebasing) diperlakukan sebagai standar.

## Alur pass audit (meja kerja lokal)

1. **Intake**: salin scope + exclusion dari registry; terapkan sinyal bunuh & skor target. Di luar scope tertulis = berhenti.
2. **Peta permukaan**: daftar fungsi eksternal/publik yang menggerakkan nilai (mint, burn, stake, claim, borrow, liquidate, bridge, upgrade) + semua variabel akuntansi.
3. **Alat dulu**: Slither + Mythril (playbook `analyzing-ethereum-smart-contract-vulnerabilities`); arsipkan keluaran mentah.
4. **Manual terarah**: kelas 1 & 2 dulu (aturan sibling + desinkronisasi), lalu kelas sesuai bentuk protokol (bridge → skill bridge; oracle → skill oracle).
5. **Triase**: saring kandidat dengan `bb-presubmit-kill-gate` versi kontrak (unprivileged? deployed? jalur eksploitasi nyata? bukan known-issue/exclusion?).
6. **Buktikan lokal**: kandidat bertahan wajib PoC fork lokal / failing test Foundry. Tanpa PoC = bukan temuan.
7. **Lapor**: tulis dengan `bb-report-writing-standard`; pengiriman selalu langkah user.
