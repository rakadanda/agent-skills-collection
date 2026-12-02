# Kerangka Hipotesis Perburuan Ancaman — Berburu di Log Sendiri

Metode perburuan ancaman berbasis hipotesis untuk lingkungan kecil tanpa EDR/SIEM enterprise: ubah satu petunjuk (laporan kampanye phishing yang sedang beredar, perilaku aneh di PC toko, anomali login akun bisnis) menjadi hipotesis yang bisa diuji, tentukan log apa yang bisa membuktikan atau membantahnya, periksa, lalu dokumentasikan hasilnya dalam format laporan perburuan yang tetap. Yang diburu hanya aset sendiri: PC toko, VM Muse, dan akun-akun bisnis yang dikelola. Perburuan yang baik berakhir dengan satu dari tiga vonis jujur — terbukti, terbantah, atau data tidak cukup — bukan dengan "pasti aman".

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `building-threat-hunt-hypothesis-framework`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF — DE.CM-01, DE.AE-02, DE.AE-07, ID.RA-05; MITRE ATT&CK — T1071 (Application Layer Protocol), T1059.001 (PowerShell), T1055 (Process Injection), T1547 (Boot or Logon Autostart Execution). Bagian asal yang TIDAK dibawa: ketergantungan pada platform enterprise (CrowdStrike, Splunk, Elastic, Velociraptor) dan unduhan data ATT&CK otomatis — diganti sumber log yang benar-benar tersedia di lingkungan user.

## Kapan dipakai

- Ada laporan intelijen/kampanye aktif yang tekniknya mungkin menyasar aset user (phishing akun bisnis, malware toko, scam berkedok platform).
- Muncul anomali yang tidak dijelaskan alarm biasa: login dari lokasi asing, proses tak dikenal, lalu lintas keluar yang janggal.
- Selama respons insiden, untuk menentukan lingkup: "apakah hanya ini, atau ada yang lain?"
- Pemeriksaan berkala (mis. bulanan) atas teknik ATT&CK yang paling relevan dengan aset user.

## Sumber data yang realistis di lingkungan user

| Sumber | Yang bisa dibuktikan |
|---|---|
| Windows Event Log (Security/System) di PC toko | Login berhasil/gagal, pembuatan layanan, tugas terjadwal baru |
| Sysmon (bila terpasang) | Pembuatan proses, koneksi jaringan per proses, pembuatan berkas |
| Riwayat login & aktivitas akun (Meta, Google, TikTok, YouTube) | Sesi asing, perubahan setelan, aktivitas admin |
| Log akses server/aplikasi sendiri (VM Muse, aplikasi toko) | Pola permintaan aneh, percobaan akses tak sah |
| Riwayat peramban & unduhan PC toko | Titik masuk phishing/malware |
| Log DNS/router toko | Domain baru/janggal yang dihubungi perangkat |

Bila sumber data untuk sebuah hipotesis tidak ada, itu sendiri temuan: celah visibilitas — catat, dan jangan memaksakan vonis.

## Alur 7 langkah

1. **Rumuskan hipotesis yang bisa diuji.** Format: "Penyerang mungkin melakukan [teknik ATT&CK] pada [aset], yang akan terlihat sebagai [artefak konkret di log]." Hipotesis yang tidak menyebut artefak yang dicari bukan hipotesis — perbaiki dulu.
2. **Tentukan sumber data.** Log mana yang memuat artefak itu, rentang waktu berapa, dan apakah lognya memang ada dan menyala. Cek ketersediaan SEBELUM berburu.
3. **Jalankan pemeriksaan.** Saring log pada artefak hipotesis: nama proses, Event ID, domain/IP, pola waktu. Mulai sempit (artefak persis), lebarkan hanya bila sempitnya kosong tapi konteks mencurigakan.
4. **Analisis hasil.** Pisahkan anomali nyata dari kebisingan rutin; korelasikan lintas sumber (proses aneh + koneksi keluar + login asing pada jam yang sama = rantai, bukan kebetulan).
5. **Validasi temuan.** Untuk setiap kandidat positif: adakah penjelasan sah? (pembaruan perangkat lunak, aktivitas user sendiri, pekerjaan Muse yang terjadwal). Positif palsu yang tidak disaring meracuni semua perburuan berikutnya.
6. **Korelasikan ke gambaran besar.** Petakan temuan ke teknik ATT&CK dan, bila relevan, ke kampanye/aktor yang menjadi petunjuk awal. Satu artefak terisolasi ≠ kompromi penuh; nyatakan tingkat keyakinan secara eksplisit.
7. **Dokumentasikan & tindaklanjuti.** Isi laporan perburuan (format di bawah), ubah temuan terbukti menjadi aturan deteksi atau perbaikan konkret, dan simpan hipotesis terbantah agar tidak diburu ulang dengan cara yang sama.

## Empat pemicu perburuan (dari versi asal, dilokalkan)

1. **Berbasis intelijen** — ada laporan kampanye aktif (mis. phishing berkedok Meta/Google menyasar pemilik Halaman) → hipotesis: teknik kampanye itu sudah dicoba ke akun user.
2. **Berbasis celah cakupan** — teknik ATT&CK relevan yang belum pernah diperiksa di aset sendiri (mis. persistensi tugas terjadwal di PC toko) → hipotesis diuji dari nol.
3. **Berbasis anomali** — satu sinyal aneh (login berhasil dari negara yang tak pernah dikunjungi) → hipotesis: itu ujung dari aktivitas yang lebih besar; buru artefak pendampingnya.
4. **Berbasis kesadaran situasional** — ancaman yang sedang ramai di sektor user (scam toko online, pembajakan akun jualan) → hipotesis disesuaikan ke aset yang paling mirip target kampanye.

## Format laporan perburuan

```
ID Perburuan: TH-<YYYYMMDD>-<urut>
Hipotesis: <satu kalimat yang bisa diuji>
Teknik ATT&CK: <ID teknik, bila ada>
Aset: <PC/akun/server yang diperiksa>
Rentang waktu log: <dari–sampai>
Sumber data: <log yang benar-benar diperiksa>
Bukti: <entri log / artefak yang ditemukan, atau "tidak ditemukan">
Vonis: Terbukti / Terbantah / Data tidak cukup
Tingkat risiko: Kritis / Tinggi / Sedang / Rendah
Keyakinan: Tinggi / Sedang / Rendah
Tindak lanjut: <penahanan / aturan deteksi baru / perbaikan visibilitas / tidak ada>
```

## Contoh hipotesis siap pakai (konteks user)

- "Penyerang yang membajak Halaman mungkin membuat aturan/pengelola tersembunyi (persistensi tingkat akun) — terlihat sebagai perubahan peran Halaman atau aktivitas admin dari sesi asing dalam 30 hari terakhir di log aktivitas Meta."
- "PC toko mungkin menjalankan tugas terjadwal buatan malware (T1053) — terlihat sebagai entri tugas baru dengan nama acak/yang menjalankan berkas dari folder temp dalam Security/System log."
- "Kredensial akun bisnis mungkin sedang diuji dari luar (spraying) — terlihat sebagai rentetan login gagal lintas akun dari wilayah yang sama dalam laporan aktivitas login platform."
- "Malware di PC toko mungkin berkomunikasi keluar berkala (T1071) — terlihat sebagai koneksi berulang ke domain/IP yang sama pada interval teratur di log DNS/router."

Setiap contoh tetap wajib melewati langkah 2 (cek sumber data ada) sebelum dinyatakan bisa diburu.

## Disiplin perburuan

- Satu hipotesis per sesi perburuan; jangan melebar ke "sekalian cek semuanya".
- Batas waktu: satu hipotesis tanpa hasil setelah pemeriksaan sumber data yang direncanakan selesai = vonis "terbantah untuk rentang ini" atau "data tidak cukup" — bukan alasan menggali tanpa batas.
- Hasil negatif dicatat dengan rentang dan sumbernya; "tidak ditemukan di log yang tidak ada" tidak pernah ditulis sebagai "bersih".
- Temuan terbukti P1/P2 langsung masuk alur matriks eskalasi insiden, tidak berhenti sebagai catatan perburuan.

## Batas

- Hanya aset milik/dikelola user yang diburu. Tidak ada pemeriksaan ke sistem pihak ketiga, akun orang lain, atau infrastruktur penyerang.
- Perburuan bersifat baca-saja atas log: tidak menjalankan muatan mencurigakan, tidak membuka tautan phishing aktif, tidak mengeksekusi sampel untuk "memastikan".
- Tanpa EDR enterprise, visibilitas terbatas pada log yang benar-benar aktif; keterbatasan itu dinyatakan di setiap laporan, bukan disembunyikan.
- Skill ini dokumen metodologi saja: tidak ada skrip, kueri siap jalan, atau aset dari repo asal yang dibundel di sini.
