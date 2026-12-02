# Audit Kepercayaan Pesan Lintas Rantai (Bridge & Message Trust Audit)

Audit bridge/messaging lintas rantai untuk kepercayaan yang salah tempat pada pesan antar-rantai: kontrak tujuan yang mint/release atas bukti palsu atas peristiwa rantai sumber, set penanda tangan/kuorum validator yang bisa dipalsukan atau terlalu kecil, pesan yang bisa di-replay di tujuan atau lintas rantai, dan akuntansi lock-and-mint / burn-and-release yang bisa didorong tak seimbang oleh pesan rekayasa.

> Diadaptasi dari lydenofficial/skills (skill `auditing-cross-chain-bridge-and-message-trust`, MIT) — diadaptasi 29 Nov 2026. Disiapkan untuk meja kerja user: pengujian hanya pada fork lokal/test deployment milik sendiri; jangan pernah mint/release/menyentuh bridge live atau dana siapa pun. Bila otorisasi atas aset tidak bisa disebutkan namanya, berhenti.

## Kapan dipakai

- Aksi di rantai tujuan (mint, release, call) diizinkan berdasarkan peristiwa yang *diklaim* terjadi di rantai sumber.
- Bukti/atribusi mungkin bisa dipalsukan, atau set penanda tangan/kuorum mungkin bisa dipalsukan/terlalu kecil.
- Pesan lintas rantai mungkin bisa di-replay, atau akuntansi lock/mint mungkin bisa didorong tak seimbang.
- Relevan langsung: Across, Relay, CoW (settlement lintas rantai), Berachain (bridge bawaan).

## Pemeriksaan scope dulu

Uji hanya terhadap protokol/infrastruktur dalam scope tertulis program, pada testnet atau fork lokal. Memalsukan pesan dan memicu mint/release menggerakkan nilai nyata — gunakan deployment uji, jangan pernah menyentuh bridge live. Ikuti gerbang `bb-methodology`.

## Lingkaran audit (6 langkah)

1. **Tetapkan dulu bagaimana tujuan memverifikasi peristiwa sumber.** Sebutkan bukti/atribusi yang dituntut tujuan (light-client proof, set penanda tangan, kuorum validator, tanda tangan relayer), berapa pihak independen yang harus sepakat, dan bagaimana pesan diikat agar dieksekusi sekali. Ini pembunuh positif-palsu: tujuan yang memverifikasi bukti sehat, menuntut kuorum yang tak terjangkau penyerang, mengikat pesan dari replay, dan menjaga akuntansi seimbang = berperilaku benar. Sebutkan verifikasinya, lalu serang.
2. **Uji pemalsuan bukti & atribusi.** Kirim aksi tujuan dengan bukti palsu, atribusi tak valid/ cacat bentuk, atau bukti peristiwa yang tidak terjadi; pastikan tujuan menolak. Tujuan yang mint/release atas bukti tak terverifikasi = bug inti bridge.
3. **Periksa set penanda tangan / kuorum.** Siapa yang mengatribusi, berapa yang harus sepakat. Bisakah kuorum dipenuhi penyerang (kunci terlalu sedikit/terkompromi), set-nya dipalsukan, atau set-nya diubah lewat pesan yang dipengaruhi penyerang?
4. **Uji replay di tujuan dan lintas rantai.** Putar ulang pesan valid kedua kalinya di tujuan, dan di rantai/entry point lain. Pesan harus terikat ke rantai tujuan + kontrak + nonce unik: dieksekusi tepat sekali, di satu tempat.
5. **Periksa akuntansi lock/mint & burn/release.** Setiap mint harus berkoresponden dengan lock nyata; setiap release dengan burn nyata. Bisakah pesan rekayasa mint tanpa lock atau release tanpa burn? Akuntansi yang pecah = jalan menuju insolven.
6. **Konfirmasi & catat (hanya deployment uji / fork lokal).** Konfirmasi = mint/release atas bukti palsu / kuorum terjangkau penyerang / pesan replay, atau akuntansi tak seimbang — tanpa menyentuh bridge live. Bunuh kandidat bila: bukti sehat diverifikasi, kuorum tak terjangkau, pesan terikat dari replay lintas rantai & entry point, akuntansi seimbang. Catat pesan palsu/replay-nya, mint/release tak sahnya, dan verifikasi peristiwa-sumber yang hilang/bisa dipalsukan.

## Di mana kepercayaan bridge bocor

- **Bukti tak terverifikasi / bisa dipalsukan** — nilai diciptakan dari klaim palsu.
- **Kuorum bisa dipalsukan / terlalu kecil** — menghitung tanda tangan tanpa memverifikasi penanda tangannya adalah bug klasik bridge.
- **Pesan bisa di-replay** — nonce saja tidak cukup bila tidak terikat rantai + kontrak tujuan.
- **Akuntansi lock/mint tak seimbang** — invariant rusak terlepas dari cap tokennya sendiri.
- **Relayer tepercaya tanpa verifikasi** — satu titik kompromi; tujuan harus memverifikasi peristiwa, bukan kata relayer.

## Rasionalisasi yang ditolak

- "Relayer itu tepercaya." → titik kompromi tunggal; verifikasi peristiwa sumbernya, bukan kata relayer.
- "Sudah memeriksa tanda tangan." → periksa terhadap set yang sah + kuorum independen nyata.
- "Pesan punya nonce." → nonce harus terikat rantai & kontrak tujuan juga.
- "Supply tetap oleh kontrak." → telusuri lock→mint dan burn→release ujung ke ujung.
- "Bridge-nya sudah diaudit." → eksploitasi bridge berulang kali lolos audit sebelumnya; verifikasi sendiri.
