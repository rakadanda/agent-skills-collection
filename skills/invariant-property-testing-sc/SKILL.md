# Pengujian Properti & Invariant Smart Contract (Invariant / Property-Based Testing)

Membuktikan invariant protokol dengan pengujian properti (Foundry invariant/fuzz): sebuah contoh uji menegaskan satu titik; sebuah properti menegaskan aturan atas seluruh domain masukan dan membiarkan generator memburu contoh penyangkalnya. Dipakai untuk kelas bug logika bisnis & desinkronisasi akuntansi yang tidak ditangkap Slither/Mythril.

> Diadaptasi dari lydenofficial/skills (skill `property-based-testing`, MIT) — diadaptasi 29 Nov 2026, difokuskan ke smart contract & Foundry. Pasangan: `web3-audit-playbook` kelas 1 & 9, `bb-presubmit-kill-gate` (properti yang jebol ≠ temuan sebelum jalur eksploitasi nyata ditunjukkan).

## Kapan dipakai

- Kode punya bentuk aljabar: pasangan invers, invariant yang harus selalu berlaku, atau implementasi referensi sebagai oracle.
- Matematika saham/akuntansi (vault, staking, lending): total aset vs total saham, solvabilitas, konservasi nilai.
- Kode tanpa bentuk seperti itu mendapat uji contoh biasa — menyatakannya adalah keluaran yang sah.

## Katalog properti

| Properti | Rumus | Berlaku di |
| --- | --- | --- |
| Roundtrip | `decode(encode(x)) == x` | serialisasi, pasangan konversi |
| Invers | `f(g(x)) == x` | deposit/withdraw, wrap/unwrap |
| Oracle | `baru(x) == referensi(x)` | optimisasi, reimplementasi |
| Idempotensi | `f(f(x)) == f(x)` | normalisasi, klaim ganda |
| Invariant | berlaku sebelum & sesudah | setiap transisi state kontrak |
| Komutatif | `f(a, b) == f(b, a)` | operasi biner/set |
| Identitas | `f(x, e) == x` | operasi dengan elemen netral |

Urutan kekuatan, terlemah → terkuat: `tanpa crash → preservasi tipe → invariant → idempotensi → roundtrip/oracle`. Tegaskan properti terkuat yang didukung kode. "Tanpa crash" saja jarang membenarkan usaha — cari penyusunan ulang kecil yang membuka properti lebih kuat sebelum menyimpulkan kode ini kandidat buruk.

## Invariant kontrak yang hampir selalu layak diuji

- **Solvabilitas**: aset yang dipegang kontrak ≥ kewajiban tercatat (total klaim pengguna).
- **Konservasi**: token tidak tercipta/hilang kecuali lewat jalur mint/burn yang dimaksud.
- **Saham adil**: deposit→withdraw roundtrip tidak menciptakan nilai dari udara (selain yield yang dimaksud).
- **Monotonisitas akuntansi**: penghitung kumulatif (reward per share, total debt) tidak pernah bergerak mundur kecuali dirancang begitu.
- **Kontrol akses persisten**: peran/owner tidak berubah lewat urutan panggilan publik apa pun.

## Dua cara uji properti tidak menegaskan apa-apa

- **Tautologi**: menegaskan ulang implementasi (`assert add(a,b) == a+b`); bug yang mereka bagi tidak akan pernah gagal. Pilih properti yang mengekang fungsi tanpa menghitungnya ulang. Pengecualian: `f(x) == f(x)` adalah properti determinisme asli bila `f` tidak jelas murni.
- **Generator lumpuh**: domain masukan terlalu sempit (selalu jumlah kecil, satu aktor, tanpa urutan antar-fungsi). Invariant Foundry harus memakai banyak aktor, handler dengan bobot aksi realistis, dan nilai ekstrem.

## Alur kerja (meja kerja lokal)

1. Turunkan invariant dari dokumentasi/spec program (bukan dari kode — invariant dari kode = tautologi).
2. Tulis handler Foundry invariant di salinan scratch repo target; jalankan dengan perangkat meja kerja sendiri.
3. Properti jebol → minimalkan contoh penyangkal, nilai dengan `bb-presubmit-kill-gate`: aktor unprivileged? kode deployed? nilai nyata bergerak?
4. Yang lolos ketiganya = kandidat PoC; tulis laporan dengan `bb-report-writing-standard`.
