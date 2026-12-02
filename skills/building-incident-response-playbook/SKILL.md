# Playbook Respons Insiden — Bisnis Kecil Satu Orang

Kerangka menyusun playbook respons insiden (IR) yang ringkas dan bisa dijalankan oleh tim sangat kecil: satu pemilik merangkap Incident Commander, dibantu Muse sebagai analis. Konteks user: PC toko TB Pilar Utama (kasir SID Retail Pro + database penjualan), akun Facebook/Google/Gumroad/Lynk.id yang menjadi kanal jualan, dan VM Muse. Insiden yang realistis bukan serangan APT, melainkan akun diambil alih, PC toko terinfeksi, atau data penjualan hilang — playbook ditulis untuk itu, bukan untuk SOC enterprise.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `building-incident-response-playbook`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST SP 800-61r3 & SANS PICERL sebagai kerangka fase; MITRE ATT&CK T1486 (enkripsi berdampak), T1566 (phishing), T1190 (eksploitasi aplikasi publik), T1041 (eksfiltrasi via C2), T1078 (akun valid); NIST CSF RS.MA-01, RS.MA-02, RS.AN-03, RC.RP-01.

## Kapan dipakai

- Menyusun atau memperbarui prosedur tertulis SEBELUM insiden terjadi (playbook ditulis saat tenang, dipakai saat panik).
- Setelah insiden nyata: mengubah pelajaran insiden itu menjadi playbook baru atau revisi.
- Bukan untuk investigasi ad hoc satu kali — itu laporan kasus, bukan playbook.

## Prinsip skala kecil

- Satu playbook per jenis insiden. Jangan gabungkan skenario tak berhubungan dalam satu dokumen.
- Peran disederhanakan: user = Incident Commander + pengambil keputusan uang & akun (login, reset, penarikan tetap di tangan user); Muse = analis, pencatat kronologi, penyusun draf komunikasi. Tidak ada RACI enterprise — yang ada daftar "siapa melakukan apa" dua kolom.
- Setiap langkah harus menyebut alat/layar persisnya (mis. "Meta Business Suite > Pengaturan > Orang"), bukan anjuran umum seperti "amankan akun".
- Playbook hidup sebagai berkas teks berversi (tanggal + nomor versi di kepala dokumen), ditinjau tiap selesai dipakai dan minimal tiap 3 bulan (daftar kontak & jalur menu platform cepat berubah).

## Jenis insiden prioritas (susun berurutan ini)

1. Pengambilalihan akun (Facebook, Google, Gumroad, Lynk.id) — paling sering & paling berdampak ke jualan.
2. Phishing / kredensial terlanjur dimasukkan ke halaman palsu.
3. Malware/ransomware di PC toko (SID tidak bisa dibuka, berkas berubah ekstensi, catatan tebusan).
4. Penipuan pembayaran / BEC (faktur palsu, rekening supplier diganti) — playbook pasangannya skill deteksi BEC.
5. Kehilangan/kegagalan data penjualan (database SID rusak, backup tidak bisa dipulihkan).
6. Penipuan yang menimpa pelanggan atas nama toko (akun palsu memakai nama TB Pilar Utama).

## Struktur wajib tiap playbook

1. **Metadata** — nama, versi, pemilik, tanggal tinjau terakhir, kondisi pemicu (trigger) yang mengaktifkan playbook.
2. **Kriteria keparahan** — definisi P1–P4 dalam bahasa dampak bisnis (lihat pohon keputusan di bawah).
3. **Deteksi & triase** — dari mana sinyal datang (laporan pelanggan, notifikasi login asing, antivirus, kasir gagal jalan), cek awal 5–10 butir, klasifikasi keparahan.
4. **Penahanan (containment)** — tindakan jangka pendek (cabut sesi, putus jaringan, bekukan pembayaran) lalu jangka panjang; syarat pelestarian bukti ditulis SEBELUM langkah penghapusan apa pun.
5. **Eradikasi** — cari akar penyebab, hapus akses/persistensi penyerang, verifikasi bersih.
6. **Pemulihan** — pulihkan dari sumber yang terbukti bersih, kriteria validasi "sudah normal" (transaksi uji SID, login uji akun), pemantauan diperketat beberapa hari sesudahnya.
7. **Komunikasi** — siapa diberi tahu, urutannya, dan draf pesannya: internal (kasir/keluarga), pelanggan terdampak, platform (laporan resmi), dan bila perlu kepolisian/bank. Satu penanggung jawab bicara; jangan mengumumkan sebelum fakta inti terverifikasi.
8. **Pasca-insiden** — sesi pelajaran (maks. 1 jam, dalam 7 hari): akar penyebab, apa yang memperlambat, perubahan playbook & deteksi yang dihasilkan.
9. **Lampiran** — daftar kontak darurat (bank, admin grup, nomor resmi platform), daftar periksa bukti, lokasi backup & kata sandi cadangan (penunjuk lokasi, BUKAN kata sandinya).

## Pohon keputusan & eskalasi

```text
Sinyal insiden diterima
├── Terbukti benar?
│   ├── YA → Klasifikasikan:
│   │   ├── P1 Kritis (jualan berhenti / akun utama diambil alih /
│   │   │   uang keluar) → bertindak SEKARANG, penahanan dulu,
│   │   │   dokumentasi menyusul
│   │   ├── P2 Tinggi (satu akun/satu PC terdampak, jualan jalan
│   │   │   sebagian) → mulai penanganan ≤30 menit
│   │   ├── P3 Sedang (percobaan phishing gagal, tidak ada akses
│   │   │   masuk) → tangani ≤4 jam, catat indikatornya
│   │   └── P4 Rendah (spam/scam biasa tanpa interaksi) → catat,
│   │       tangani ≤24 jam / jadikan bahan edukasi pelanggan
│   └── TIDAK → catat sebagai positif palsu + pola sinyalnya,
│       agar triase berikutnya lebih cepat
└── Belum bisa ditentukan → perlakukan sebagai P2 sampai terbukti
    sebaliknya; jangan menunggu kepastian untuk penahanan yang
    bisa dibalikkan (cabut sesi, ganti kata sandi, bekukan transfer)
```

Pemicu eskalasi keluar (di luar user + Muse):
- Uang sudah keluar ke rekening penipu → bank penerima & kepolisian hari yang sama (jendela penarikan dana sempit).
- Data pelanggan bocor → susun pemberitahuan ke pelanggan terdampak; jangan menyangkal sebelum fakta jelas.
- Akun platform tidak bisa dipulihkan lewat jalur mandiri → jalur banding resmi platform; siapkan bukti kepemilikan (KTP, riwayat transaksi) — pengurusan identitas dilakukan user sendiri.
- Ransomware aktif → jangan negosiasi & jangan bayar sendiri; playbook ransomware + strategi backup yang memutuskan dari cadangan mana pulih.

## Menguji & memelihara

- Tabletop singkat tiap playbook baru: jalankan skenario lisan 15 menit ("akun FB terkunci jam 7 malam, langkah pertama apa?") dan perbaiki langkah yang macet.
- Setiap insiden nyata yang memakai playbook = revisi wajib sesudahnya; catat waktu deteksi, waktu tahan, waktu pulih sebagai metrik sederhana.
- Target waktu skala kecil: deteksi→tahan ≤1 jam untuk P1, pulih ≤1 hari kerja untuk insiden akun, ≤2 hari untuk PC toko (dengan PC cadangan/manual dulu).

## Pemotongan dari versi asal

- Integrasi SOAR (Cortex XSOAR, Splunk SOAR, TheHive, Tines) dibuang seluruhnya — tidak ada platform orkestrasi di skala ini; otomatisasi diganti daftar periksa manual + bantuan Muse.
- Prosedur tool enterprise spesifik (CrowdStrike Falcon Console, sinkhole DNS BIND korporat) dibuang; diganti tindakan setara skala kecil (cabut sesi login, ganti kata sandi + 2FA, putus Wi-Fi/LAN PC terdampak, blokir domain di level akun/router bila bisa).
- Matriks RACI multi-tim & target MTTA/MTTC enterprise disederhanakan seperti di atas.
- Skrip pendamping repo asal (`scripts/agent.py`) tidak dibawa: adaptasi ini dokumen metodologi saja.

## Batas

- Playbook tidak menggantikan bukti: langkah destruktif (hapus, format, reset pabrik) hanya setelah bukti inti diamankan (foto layar, ekspor log, salinan berkas terenkripsi + catatan tebusan untuk identifikasi varian).
- Login, verifikasi identitas, banding akun, dan segala keputusan uang tetap dilakukan user sendiri; Muse menyiapkan langkah, draf, dan kronologi.
- Playbook adalah dokumen internal: berisi daftar kontak & lokasi cadangan — jangan unggah ke repo publik.
