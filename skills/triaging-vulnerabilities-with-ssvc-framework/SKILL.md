# Triase Kerentanan dengan SSVC — Prioritas Perbaikan Berbasis Keputusan, Bukan Skor Mentah

Mengurutkan tumpukan temuan kerentanan (hasil scan, dependensi, CVE baru) menjadi keputusan yang bisa dieksekusi — Track, Track*, Attend, Act — dengan pohon keputusan SSVC (Stakeholder-Specific Vulnerability Categorization, SEI/CISA). CVSS menjawab "seberapa parah bug ini di ruang hampa"; SSVC menjawab "apa yang harus KITA lakukan, kapan, mengingat eksploitasi nyata dan misi kita". Kolam pemakai: keamanan aset sendiri user — server/VM aplikasi billing & PilarBox, dependensi repo GitHub, perangkat toko — dan bekal programmer untuk menilai CVE yang menimpa stack yang dipakai.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `triaging-vulnerabilities-with-ssvc-framework`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF ID.RA-01, ID.RA-02, ID.IM-02, ID.RA-06; MITRE ATT&CK T1190, T1203, T1068 (kelas eksploitasi yang ditimbang statusnya, bukan teknik yang dijalankan).

## Sifat

Skill ini murni ANALITIS-DEFENSIF: tidak ada probing, tidak ada eksploitasi, tidak ada target asing. Datanya publik (katalog CISA KEV, skor EPSS FIRST, NVD) dan inventaris aset sendiri. Gerbang bb-methodology tidak terpicu; bila triase dipakai untuk memilih target bug bounty, keputusan berburu tetap mengikuti bb-methodology, bukan skill ini.

## Kapan dipakai

- Tumpukan hasil scan/audit dependensi datang sekaligus dan tidak mungkin semuanya diperbaiki hari ini.
- CVE baru diumumkan pada komponen yang dipakai (framework, library, OS STB/server) — putuskan dalam menit: darurat atau antre normal?
- Menetapkan SLA perbaikan yang bisa dipertahankan ke diri sendiri/klien, bukan angka hafalan.
- Menolak kepanikan skor: CVSS 9.8 tanpa eksploitasi pada aset tak kritis bisa kalah prioritas dari CVSS 7 yang sedang dieksploitasi aktif pada aset inti.

## Lima titik keputusan SSVC

Nilai setiap kerentanan pada kelima titik ini — dari bukti, bukan tebakan:

1. **Status eksploitasi** — `None` (tidak ada bukti), `PoC` (bukti konsep publik ada), `Active` (dieksploitasi di alam liar). Sumber penentu: katalog **CISA KEV** (masuk KEV = Active, titik). Skor **EPSS** (probabilitas eksploitasi 30 hari ke depan, FIRST) sebagai konteks pendukung, bukan pengganti KEV.
2. **Dampak teknis** — `Partial` (sebagian fungsi/data) vs `Total` (kendali penuh sistem terdampak / seluruh datanya). Turunkan dari vektor CVSS (scope berubah / dampak C-I-A tinggi) + pengetahuan arsitektur sendiri.
3. **Otomatisabilitas** — `No` (manual, per-korban) vs `Yes` (bisa di-script/wormable: vektor jaringan, kompleksitas rendah, tanpa interaksi user adalah penanda kuat).
4. **Prevalensi misi** — seberapa inti aset terdampak bagi operasi: `Minimal` (pinggiran/non-kritis), `Support` (menopang fungsi inti secara tak langsung), `Essential` (langsung menjalankan fungsi inti — bagi user: server billing & data transaksi toko = Essential; blog statis = Minimal).
5. **Dampak kesejahteraan publik** — `Minimal` / `Material` / `Irreversible`. Untuk skala user hampir selalu Minimal; naikkan hanya bila sistem menyentuh layanan publik/keselamatan (mis. produk PilarBox yang dijual ke toko lain menaikkan bobot ini satu tingkat: kebocoran data pelanggan toko lain bukan lagi urusan internal).

## Hasil keputusan & SLA

| Keputusan | Makna | SLA perbaikan |
|---|---|---|
| **Track** | Pantau; perbaiki di siklus patch normal | 90 hari |
| **Track*** | Pantau ketat; prioritaskan di jendela patch berikutnya | 60 hari |
| **Attend** | Eskalasi ke pemilik keputusan; percepat perbaikan | 14 hari |
| **Act** | Mitigasi sekarang juga; kesadaran level pemilik | 48 jam |

Logika pohon (bentuk ringkas untuk peran deployer/pemilik aset):
- Eksploitasi **Active** + (dampak Total ATAU otomatis Yes) → **Act**. Active pada aset Essential/Support → **Act**; Active sisanya → minimal **Attend**.
- **PoC** + otomatis Yes + dampak Total → **Attend**; PoC pada aset Essential → **Attend**; PoC sisanya → **Track***.
- **None** + dampak Total + aset Essential → **Track***; None sisanya → **Track**.
Catatan kejujuran: pohon resmi SSVC memiliki tabel keputusan lengkap per peran pemangku kepentingan (supplier/deployer/coordinator); ringkasan di atas adalah jalur deployer yang disederhanakan — untuk keputusan yang dipertaruhkan besar, rujuk tabel resmi CISA/CERT-CC.

## Alur kerja triase

1. **Kumpulkan inventaris temuan**: dari scanner, audit dependensi, atau pengumuman CVE. Normalisasi: CVE ID, aset terdampak, versi, paparan (internet/internal/lokal).
2. **Perkaya otomatis dari sumber publik**: cocokkan tiap CVE ke KEV (Active?), ambil EPSS, ambil vektor CVSS dari NVD. Ini kueri baca ke API publik — aman dan boleh diotomasi.
3. **Nilai titik yang butuh konteks lokal secara manual**: prevalensi misi dan dampak teknis pada arsitektur SENDIRI tidak bisa dijawab API publik. Inilah pekerjaan manusia/Muse yang sebenarnya.
4. **Jalankan pohon → keputusan + SLA** per temuan; catat kelima nilai titiknya di samping keputusan agar bisa diaudit ulang ("kenapa ini Track?" harus terjawab dari catatan).
5. **Tindak lanjut ber-SLA**: Act/Attend mendapat mitigasi dulu bila patch belum ada (matikan fitur, batasi paparan, aturan firewall/WAF) — mitigasi tercatat sebagai utang sampai patch terpasang. Lewat SLA tanpa perbaikan = eskalasi otomatis satu tingkat.
6. **Nilai ulang saat fakta berubah**: CVE masuk KEV atau PoC publik muncul → triase ulang temuan yang sama; keputusan lama tidak suci.

## Contoh terapan (konteks user)

- CVE RCE pada library yang dipakai server billing, masuk KEV, otomatis Yes, aset Essential → **Act**: mitigasi/patch dalam 48 jam, toko tidak menunggu siklus bulanan.
- CVE XSS CVSS tinggi pada plugin blog promosi yang jarang dipakai, tanpa PoC, aset Minimal → **Track**: masuk siklus normal; jangan mengorbankan jam perbaikan billing untuk ini.
- CVE pada dependensi dev-only (tidak ter-deploy) → catat, prevalensi Minimal secara konstruksi; perbaiki saat bump dependensi rutin.

## Batas

- SSVC mengurutkan PERBAIKAN, bukan membuktikan kerentanan: temuan scanner tetap bisa positif palsu — verifikasi keberadaan & keterjangkauan bug di aset sendiri sebelum menghabiskan SLA Act.
- Jangan memakai SSVC untuk menunda tanpa batas: Track tetap punya SLA 90 hari, bukan tong sampah.
- Skor EPSS/KEV adalah data publik yang berubah; selalu sebut tanggal penarikan data pada laporan triase.
- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel; pengayaan data dilakukan dengan kueri baca biasa ke KEV/EPSS/NVD.
