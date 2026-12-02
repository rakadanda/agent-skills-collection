# Strategi Backup Anti-Ransomware — Kaidah 3-2-1-1-0 Skala Toko

Metode menyusun cadangan data yang tetap bisa dipulihkan SETELAH ransomware mengenkripsi atau menghapus cadangan yang terhubung — karena serangan modern memang memburu backup lebih dulu. Konteks user: aset yang tidak boleh hilang adalah database penjualan SID Retail Pro + backup SQL-nya di PC toko, data aplikasi kasir PilarBox, dan berkas produk digital/konten yang dijual (Lynk.id, Gumroad, KDP). Skalanya satu PC toko + VM + penyimpanan awan pribadi, bukan pusat data — kaidahnya sama, perkakasnya disederhanakan.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `implementing-ransomware-backup-strategy`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.DS-11, RS.MA-01, RC.RP-01, PR.IR-01; MITRE ATT&CK T1078 (akun valid), T1190, T1059, T1003 (pencurian kredensial), T1110 — vektor yang dipakai penyerang untuk mencapai & menghancurkan backup; MITRE F3: T1531 (penghapusan akses akun), F1018/F1047/F1017.001 (monetisasi); NIST AI RMF MEASURE-2.7, MAP-5.1, MANAGE-2.4/3.1 dan MITRE ATLAS AML.T0070/T0066/T0082 tercatat di frontmatter asal (konteks katalog, bukan inti metode ini).

## Kapan dipakai

- Menata ulang skema backup toko dari nol, atau menilai apakah skema yang berjalan sekarang benar-benar bisa menyelamatkan saat ransomware menyerang.
- Menentukan target RPO/RTO per jenis data sebelum memilih alat/jadwal.
- BUKAN pengganti pencegahan (antivirus, patch, 2FA) dan bukan prosedur respons saat serangan sedang berjalan — itu playbook respons insiden. Backup adalah garis pertahanan terakhir.

## Langkah 1 — Klasifikasikan data & tetapkan RPO/RTO

RPO = kehilangan data maksimum yang ditoleransi (diukur waktu). RTO = waktu maksimum sampai operasional jalan lagi.

| Tingkat | Contoh di lingkungan user | RPO | RTO | Ritme backup |
|---|---|---|---|---|
| 1 — Kritis | Database SID + backup SQL hari berjalan; database aplikasi kasir | ≤1 hari (ideal: tiap tutup toko) | ≤1 hari kerja | Otomatis harian + salinan manual sebelum perubahan besar |
| 2 — Penting | Berkas produk digital, naskah KDP, aset konten, repo kode | ≤1 minggu | ≤3 hari | Mingguan |
| 3 — Arsip | Video jadi lama, tangkapan layar, dokumen lama | ≤1 bulan | seadanya | Bulanan |

Catat ketergantungan urutan pulih: database dulu, baru aplikasinya; kredensial/izin akses dicatat terpisah (penunjuk lokasi, bukan isi rahasianya).

## Langkah 2 — Terapkan 3-2-1-1-0

- **3 salinan** data (asli + 2 cadangan) — satu salinan tunggal bukan backup.
- **2 media/jalur berbeda** — mis. harddisk/SSD lokal + penyimpanan awan; jangan dua folder di disk yang sama.
- **1 di luar lokasi (offsite)** — awan atau media yang fisiknya tidak di toko; kebakaran/pencurian/banjir tidak boleh memusnahkan semua salinan sekaligus.
- **1 immutable atau air-gapped** — salinan yang TIDAK bisa diubah/dihapus selama masa retensi, bahkan oleh admin: versi awan dengan penguncian objek/riwayat versi yang tidak bisa dihapus akun utama, ATAU media lepas-pasang (HDD eksternal) yang hanya disambungkan saat backup lalu DICABUT. Ini salinan penentu saat ransomware menyerang: penyerang tidak bisa mengenkripsi yang tidak terhubung.
- **0 kesalahan verifikasi pulih** — backup yang belum pernah diuji pulih dianggap belum ada (lihat Langkah 4).

Retensi salinan immutable/air-gap minimal 30 hari — lebih lama dari masa diam (dwell time) penyerang yang lazim; retensi 3 hari bisa habis sebelum serangan ketahuan.

## Langkah 3 — Pisahkan kredensial backup dari kredensial harian

Pelajaran inti versi asal, diterjemahkan ke skala kecil:

1. Akun penyimpanan backup memakai kata sandi & email pemulihan yang BERBEDA dari akun kerja harian; jangan masuk (login) ke akun itu dari PC toko untuk keperluan lain.
2. MFA/authenticator (bukan SMS) pada akun awan penyimpan backup.
3. PC toko tidak menyimpan sesi login permanen ke konsol backup — penyerang yang menguasai PC tidak boleh mewarisi akses hapus backup.
4. Media air-gap disimpan di tempat berbeda dari PC (dan bukan di laci kasir yang sama).
5. Konfigurasi & kunci enkripsi backup sendiri ikut dicadangkan terpisah — backup yang kuncinya hilang sama dengan tidak ada backup.

## Langkah 4 — Uji pulih terjadwal (angka 0 pada 3-2-1-1-0)

- Tingkat 1: uji pulih SEBAGIAN tiap bulan (pulihkan backup database ke folder/PC uji, buka aplikasinya, verifikasi transaksi terakhir & satu laporan), uji pulih PENUH tiap 3 bulan.
- Tingkat 2/3: uji acak beberapa berkas tiap 3 bulan.
- Catat hasil tiap uji: tanggal, backup tanggal berapa yang dipulih, berhasil/gagal, temuan. Kegagalan uji = insiden P3 pada playbook: perbaiki sebelum dibutuhkan sungguhan.
- Uji juga skenario jahatnya: "PC toko terenkripsi total pagi ini" — dari salinan mana pulih, berapa lama, data sampai jam berapa yang selamat. Jawabannya harus cocok dengan RPO/RTO Langkah 1.

## Langkah 5 — Format penilaian

```text
PENILAIAN STRATEGI BACKUP — [tanggal]
Data dinilai:        [daftar per tingkat]
Salinan:             [jumlah + lokasi + media]
Salinan offsite:     [ya/tidak — di mana]
Salinan immutable/air-gap: [ya/tidak — mekanisme + retensi]
Kredensial terpisah: [ya/tidak — MFA aktif?]
Uji pulih terakhir:  [tanggal — hasil]

CELAH
| Kontrol | Sekarang | Target | Prioritas |
Rekomendasi: [urut prioritas + perkiraan usaha]
```

## Jebakan (dari versi asal, berlaku persis di skala kecil)

- Backup yang selalu terhubung & bisa dihapus akun yang sama = target pertama ransomware, bukan penyelamat.
- Retensi immutable lebih pendek dari masa diam penyerang → salinan "aman" sudah berganti salinan terenkripsi sebelum serangan ketahuan.
- Menguji pulih satu berkas saja, tidak pernah menguji aplikasi + databasenya jalan bersama.
- Lupa mencadangkan konfigurasi/kunci backup itu sendiri.

## Pemotongan dari versi asal

- Seluruh blok perintah enterprise DIBUANG: pembuatan Veeam Hardened Repository (termasuk `mkfs.xfs`, `chattr +i`, `useradd`, perubahan `sshd_config` via sudo), AWS S3 Object Lock CLI, Azure Immutable Blob CLI, dan skrip PowerShell SureBackup — destruktif bila salah jalur dan tidak relevan di skala satu PC; mekanismenya diganti padanan skala kecil (riwayat versi awan yang terkunci + media cabut-pasang).
- Produk enterprise (Veeam, Rubrik, Commvault, Cohesity) dan skenario bank 500 server dikeluarkan; prinsip tier/RPO/RTO-nya dipertahankan.
- Skrip pendamping repo asal (`scripts/agent.py`, `scripts/process.py`) tidak dibawa.

## Batas

- Skill ini dokumen strategi: perubahan nyata pada jadwal/akun/media backup dilakukan user (pemegang kredensial) mengikuti penilaian yang dihasilkan.
- Tidak ada perintah pemformatan/immutable tingkat sistem yang dijalankan dari skill ini; bila suatu hari memakai repositori Linux khusus backup, pengerjaannya proyek terpisah dengan uji di mesin non-produksi dulu.
- Backup yang baik tidak membuat pembayaran tebusan jadi opsi: bila serangan terjadi, jalur pulihnya dari salinan immutable/air-gap lewat playbook respons insiden.
