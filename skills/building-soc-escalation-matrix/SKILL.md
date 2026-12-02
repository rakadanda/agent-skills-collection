# Matriks Eskalasi Insiden — Triase & Eskalasi Skala Kecil

Kerangka triase dan eskalasi insiden keamanan untuk operasi tanpa SOC enterprise: tidak ada analis Tier 1–3 dan tidak ada SIEM 24 jam — yang ada hanya user (pemilik) dan Muse. Matriks asal enterprise dipadatkan menjadi empat tingkat keparahan (P1–P4) dengan pemicu eskalasi otomatis, batas waktu respons, dan templat pemberitahuan, lalu dipetakan ke aset nyata user: akun Facebook/Instagram/TikTok/YouTube bisnis, PC kasir TB Pilar Utama, VM Muse, dan akun Lynk.id/Gumroad. Prinsip asal yang dipertahankan: tingkat keparahan ditentukan konteks — gabungan dampak bisnis, kekritisan aset, dan sensitivitas data — bukan dari bunyi alarmnya saja.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `building-soc-escalation-matrix`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF — DE.CM-01, DE.AE-02, DE.AE-06, RS.MA-01; MITRE ATT&CK — T1078 (Valid Accounts), T1071 (Application Layer Protocol), T1041 (Exfiltration Over C2 Channel). Bagian asal yang TIDAK dibawa: integrasi SOAR/XSOAR, struktur analis berjenjang enterprise, dan klaim statistik siklus deteksi industri — tidak relevan untuk operasi dua pihak.

## Pemetaan peran (pengganti Tier 1–3)

| Peran asal | Di operasi user |
|---|---|
| Tier 1 — triase awal | Muse: klasifikasi awal, kumpulkan bukti, tentukan P1–P4 |
| Tier 2 — investigasi | Muse: pendalaman, penentuan lingkup, langkah penahanan yang bisa dibalikkan |
| Tier 3 / manajemen | User: keputusan yang hanya boleh diambil pemilik — ganti kata sandi, putuskan sesi, tarik dana, hubungi platform/pihak berwenang |
| IR eksternal | Dukungan resmi platform (Meta/Google/TikTok), penyedia layanan, atau kepolisian untuk kerugian nyata |

Aturan keras: langkah yang menyentuh login, verifikasi identitas, dan penarikan uang SELALU naik ke user, apa pun tingkat keparahannya.

## Klasifikasi keparahan

### P1 — Kritis (respons segera, kabari user saat itu juga)
- Dampak: pengambilalihan akun bisnis terkonfirmasi, ransomware/malware menyebar di PC toko, eksfiltrasi data nyata, akun admin/utama jebol.
- Respons awal: segera saat terdeteksi. Penahanan awal ditargetkan ≤ 4 jam.
- Komunikasi: pembaruan tiap ±30 menit sampai tertahan.
- Contoh lokal: Halaman Facebook diambil alih dan mulai memposting scam; PC kasir terinfeksi ransomware; sesi akun Google utama dipakai dari lokasi asing dan ada aktivitas keluar.

### P2 — Tinggi (respons ≤ 30 menit pada jam aktif)
- Dampak: kompromi terkonfirmasi tapi terbatas; belum ada eksfiltrasi aktif.
- Respons awal: 30 menit. Target penahanan ≤ 8 jam. Kabari user pada pemberitahuan pertama.
- Contoh lokal: satu akun sosmed jebol tapi sudah bisa diamankan; malware di satu perangkat non-kasir; indikator ancaman orang-dalam (akses data tak wajar oleh pihak yang diberi akses sah).

### P3 — Sedang (respons ≤ 4 jam)
- Dampak: aktivitas mencurigakan yang perlu diselidiki; risiko langsung rendah.
- Respons awal: 4 jam. Target selesai ≤ 24 jam. Laporan ringkas ke user di akhir hari.
- Contoh lokal: percobaan brute force login yang gagal; laporan email phishing dari pelanggan; pelanggaran kebijakan akses tanpa bukti penyalahgunaan.

### P4 — Rendah (respons ≤ 8 jam, boleh ditumpuk)
- Dampak: informasional, kejadian rutin.
- Target selesai ≤ 72 jam; masuk ringkasan mingguan. Eskalasi hanya bila pola berulang muncul.
- Contoh lokal: sertifikat kedaluwarsa, temuan kerentanan tanpa bukti eksploitasi, pengecualian kebijakan yang sudah diketahui.

## Matriks keputusan (keparahan temuan × kekritisan aset)

```
                    Kekritisan Aset
                    Rendah     Sedang      Tinggi      Kritis
Temuan    Rendah    P4         P4          P3          P3
          Sedang    P4         P3          P2          P2
          Tinggi    P3         P2          P2          P1
          Kritis    P2         P1          P1          P1
```

Kekritisan aset lokal — Kritis: akun Google/Facebook utama, PC kasir + database SID, dompet/platform pembayaran. Tinggi: Halaman/akun channel aktif, VM Muse. Sedang: akun pendukung, perangkat pribadi. Rendah: aset uji/cadangan.

## Pemicu eskalasi otomatis (tanpa menunggu penilaian)

| Pemicu | Tindakan |
|---|---|
| Ransomware terdeteksi di perangkat mana pun | P1 — langsung ke user |
| Akun utama/admin terkonfirmasi jebol | P1 — langsung ke user |
| Eksfiltrasi aktif ke tujuan luar | P1 — langsung ke user |
| Anomali pada akun pemilik (lokasi/perangkat asing) | P2 — langsung ke user |
| Malware yang sama di >1 perangkat | Naik ke P1 |
| P2 tak tertahan > 4 jam | Naik tingkat keparahan + kabari user ulang |
| P3 tak selesai > 12 jam | Naikkan prioritas penanganan |
| Insiden apa pun melewati target waktunya | Eskalasi ke user dengan status jujur |

## Templat pemberitahuan P1/P2

```
SUBJEK: [P1 KRITIS] Insiden Keamanan - <ID singkat>

Ringkasan: jenis insiden, aset terdampak, akun terdampak
Status saat ini: <terdeteksi / sedang ditahan / tertahan>
Dampak bisnis: <dampak nyata atau "belum diketahui">
Data yang berisiko: <jenis data>
Penahanan: <langkah yang sudah diambil>
Butuh keputusan user: <satu hal yang jelas, bila ada>
Pembaruan berikutnya: <waktu>
```

## Alur kerja triase (setiap ada sinyal insiden)

1. **Klasifikasi**: cocokkan sinyal dengan contoh P1–P4; ragu antara dua tingkat → ambil yang lebih tinggi.
2. **Kumpulkan bukti sebelum bertindak**: tangkapan layar, waktu kejadian (WIB), akun/perangkat terdampak, indikator (IP, tautan, nama berkas) — jangan hapus apa pun dulu.
3. **Terapkan matriks keputusan** bila kekritisan aset menggeser tingkat awal.
4. **Periksa pemicu otomatis** — bila terpicu, lewati antrean dan langsung kabari user.
5. **Penahanan yang bisa dibalikkan dulu**: putuskan sesi mencurigakan, bekukan aktivitas, isolasi perangkat dari jaringan — langkah destruktif (hapus data, format) menunggu user.
6. **Catat garis waktu** sejak menit pertama; catatan ini bahan laporan ke platform/bank/kepolisian bila perlu.
7. **Tutup dengan pasca-insiden singkat**: penyebab, celah yang dipakai, satu perbaikan konkret agar tidak berulang.

## Batas

- Matriks ini alat keputusan, bukan alat deteksi: ia mengatur apa yang terjadi SETELAH sinyal muncul; deteksi ditangani skill deteksi/perburuan lain.
- Tidak ada langkah login, verifikasi identitas, atau penarikan uang yang boleh dieksekusi Muse atas nama user dalam kerangka ini — semuanya keputusan dan tindakan user.
- Angka SLA di atas adalah target internal operasi kecil, bukan janji; keterlambatan dilaporkan apa adanya, bukan ditutupi.
- Skill ini dokumen metodologi saja: tidak ada skrip, aturan SOAR, atau aset dari repo asal yang dibundel di sini.
