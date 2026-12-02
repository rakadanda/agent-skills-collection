# Audit Cloud dengan CIS Benchmarks — CSPM Baca-Saja & Remediasi Bertahap

Audit postur keamanan akun cloud (AWS/Azure/GCP) terhadap CIS Foundations Benchmarks dengan perkakas CSPM sumber terbuka (Prowler, ScoutSuite): pindai dengan kredensial baca-saja, nilai kontrol yang gagal per seksi, prioritaskan remediasi Level 1 dulu, lalu pantau drift secara berkala. Untuk user, skill ini adalah pagar setiap kali aset bisnis naik ke cloud — cadangan superapp billing TB Pilar Utama, artefak rilis PilarBox, atau layanan pendukung repo dan akun bisnis — supaya miskonfigurasi klasik (bucket publik, root tanpa MFA, security group 0.0.0.0/0) tertangkap sebelum jadi insiden.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `auditing-cloud-with-cis-benchmarks`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

**Pemetaan framework asal (frontmatter skill asal):** NIST CSF: PR.IR-01, ID.AM-08, GV.SC-06, DE.CM-01 · NIST AI RMF: GOVERN-1.1, GOVERN-4.2, MAP-2.3 · MITRE ATT&CK (konteks ancaman yang dicegah): T1078.004 (akun cloud valid), T1530 (data dari penyimpanan cloud), T1098.003 (izin tambahan akun cloud), T1685.002, T1580 (penemuan infrastruktur cloud).

**Hasil audit statis atas skill asal (29 Nov 2026): AMAN dengan pemotongan ringan.** SKILL.md asal bersih: tanpa `curl`/`wget`, tanpa `sudo`, tanpa base64/obfuskasi, tanpa akses `.ssh`/`.env`. Skrip pendamping `scripts/agent.py` hanya memakai boto3 untuk pemeriksaan baca-saja dan menulis laporan. Pemotongan adaptasi: (1) skrip asal TIDAK dibawa — dokumen metodologi saja; (2) baris cron penjadwalan pindai mingguan dari versi asal TIDAK dijadikan bawaan — penjadwalan hanya bila user menyetujui eksplisit; (3) perintah remediasi destruktif versi asal (mis. menghapus access key) dipisah ke gerbang perubahan tersendiri di bawah, bukan bagian dari langkah audit.

## Prinsip yang mengikat

- **Audit ≠ remediasi.** Fase audit selalu dengan kredensial BACA-SAJA (AWS `SecurityAudit`, Azure `Reader`, GCP `Viewer`). Kredensial remediasi adalah kredensial terpisah, dipakai hanya setelah daftar perbaikan disetujui.
- **Hanya akun milik user / yang user kelola.** Tidak memindai akun pihak ketiga; temuan akun orang lain bukan deliverable.
- **Skor bukan vonis aman.** Skor kepatuhan CIS adalah alat ukur tren, bukan sertifikasi. Kontrol yang sengaja tidak diterapkan wajib punya justifikasi risiko tertulis.
- **Uji remediasi di lingkungan non-produksi dulu** bila perubahan bisa memutus beban kerja (pelajaran versi asal: remediasi tanpa uji staging bisa merusak produksi).

## Kapan dipakai

- Baseline keamanan akun cloud baru atau akun lama yang belum pernah diaudit.
- Sebelum aset produksi (cadangan database billing, bucket artefak, VM) dipindah/dibuka ke cloud.
- Pemeriksaan berkala (disarankan bulanan untuk akun produksi) untuk menangkap drift konfigurasi.
- Persiapan bukti kontrol untuk kebutuhan kepatuhan (SOC 2 / ISO 27001 yang merujuk CIS).

**Bukan untuk:** deteksi ancaman runtime (itu wilayah GuardDuty/Sentinel), pentest aplikasi, atau audit IaC di level kode (wilayah audit Terraform terpisah).

## Metode

### Langkah 0 — Tetapkan lingkup & versi benchmark

1. Catat akun/subscription/project yang diaudit, pemiliknya, dan siapa menyetujui remediasi.
2. Pilih versi benchmark yang berlaku saat audit dijalankan (versi asal menyebut CIS AWS v5.0, Azure v4.0, GCP v4.0 per 2025 — verifikasi versi terbaru di situs CIS sebelum mulai; jangan mengunci angka lama).
3. Tentukan target profil: **Level 1 wajib lulus** (higiene dasar, dampak fungsi kecil); Level 2 dinilai sebagai pertahanan berlapis dengan rencana terpisah.

### Langkah 1 — Pindai otomatis (baca-saja)

Jalankan Prowler per provider dengan profil audit baca-saja; simpan keluaran JSON/CSV/HTML ke folder bertanggal agar tren bisa dibandingkan antarperiode. ScoutSuite boleh dipakai sebagai pembanding lintas-cloud (laporan HTML). Prinsip perintahnya:

```bash
# Pola (sesuaikan versi benchmark & nama profil dengan keadaan saat audit):
prowler aws --compliance <cis_versi_aws> --profile <profil-audit> \
  --output-formats json-ocsf,html,csv --output-directory ./cis-audit-$(date +%Y%m%d)
```

Aturan main pemindaian:
- Satu akun per lintasan; jangan mencampur kredensial audit dan kredensial kerja harian.
- Keluaran mentah disimpan utuh (bukti), jangan diedit sebelum dianalisis.
- Bila pemindaian gagal sebagian (izin kurang), catat kontrol yang TIDAK terperiksa sebagai permukaan belum ditinjau — bukan dianggap lulus.

### Langkah 2 — Interpretasi & prioritas

Kelompokkan kontrol gagal per seksi CIS dan hitung skor per seksi:

| Seksi | Contoh kontrol kritis |
|---|---|
| Identitas & Akses | Root tanpa MFA, access key root aktif, kebijakan IAM terlalu longgar |
| Penyimpanan | Bucket tanpa enkripsi bawaan, akses publik |
| Logging | CloudTrail tidak multi-region, log tidak divalidasi |
| Monitoring | Tidak ada alarm untuk pemakaian root / panggilan API tak sah |
| Jaringan | Security group membuka 0.0.0.0/0, VPC flow log mati |

Urutan prioritas remediasi (mengikuti format laporan versi asal):
- **Kritis (≤7 hari):** access key root aktif, root tanpa MFA, penyimpanan publik berisi data nyata.
- **Tinggi (≤30 hari):** enkripsi penyimpanan, CloudTrail multi-region, VPC flow logs.
- **Sedang (≤60 hari):** alarm CloudWatch/metric filter, pembatasan security group.
- **Rendah (≤90 hari):** kontrol Level 2 dan item informasional.

### Langkah 3 — Remediasi (gerbang perubahan terpisah)

1. Setiap perbaikan ditulis dulu sebagai runbook kecil: kontrol, sumber daya terdampak, perintah persis, cara verifikasi, cara rollback.
2. User/pemilik akun menyetujui daftar runbook sebelum kredensial remediasi dipakai.
3. Terapkan per kelompok kecil; setelah tiap kelompok, pindai ulang kontrol terkait saja untuk verifikasi.
4. Perbaikan yang dikelola IaC dilakukan lewat IaC (Terraform/Policy), bukan klik konsol, agar tidak drift lagi.

### Langkah 4 — Pemantauan berkelanjutan

- Aktifkan standar CIS di layanan bawaan provider (AWS Security Hub, Azure Policy, GCP Security Command Center) sebagai detektor drift di antara audit berkala.
- Audit berkala ulang dengan perintah yang sama; bandingkan skor per seksi dari waktu ke waktu. Penjadwalan otomatis hanya dipasang atas persetujuan eksplisit user.
- Setiap pengecualian kontrol dicatat: kontrol, alasan, risiko yang diterima, tanggal tinjau ulang.

## Format keluaran

```text
Laporan Audit CIS
Provider / versi benchmark / akun / tanggal / perkakas:
Skor keseluruhan: __%
Skor per seksi: IAM __% · Penyimpanan __% · Logging __% · Monitoring __% · Jaringan __%
Kontrol gagal teratas (ID kontrol + jumlah sumber daya terdampak):
Prioritas remediasi: Kritis / Tinggi / Sedang / Rendah + tenggat
Pengecualian yang diterima risikonya:
Permukaan belum terperiksa (izin kurang / di luar lingkup):
```

## Batas

- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel; perkakas (Prowler/ScoutSuite) dipasang dari sumber resminya oleh operator.
- Tidak ada penjadwalan cron/otomasi yang dipasang oleh skill ini; audit berjalan saat diminta.
- Remediasi tidak pernah satu paket dengan audit: persetujuan dan kredensialnya terpisah.
- Versi benchmark dan perintah perkakas berubah dari waktu ke waktu — verifikasi ke dokumentasi resmi CIS/Prowler saat menjalankan, jangan menyalin angka versi dari dokumen ini secara membabi buta.
