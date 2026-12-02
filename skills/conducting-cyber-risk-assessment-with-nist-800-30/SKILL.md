# Penilaian Risiko Siber NIST SP 800-30 — Register Risiko untuk UMKM Digital

Metode penilaian risiko yang bisa dipertahankan, diskalakan turun ke ukuran usaha user: toko bangunan TB Pilar Utama + lini digitalnya (superapp billing multi-tenant, PilarBox Kasir, banyak akun platform & kanal konten). SP 800-30 dipilih justru karena ia metode *penilaian* (ancaman spesifik → kemungkinan → dampak → peringkat), bukan skor kematangan enterprise: hasilnya register risiko berperingkat yang menjawab "apa yang paling bisa menyakiti usaha ini, dan apa yang diperbaiki duluan" — masukan yang juga diakui kerangka lain (NIST CSF ID.RA, ISO 27001 klausul 6.1.2, SOC 2 CC3).

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `conducting-cyber-risk-assessment-with-nist-800-30`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026. Pemetaan framework asal: NIST CSF GV.RM-01, ID.RA-01, ID.RA-03, ID.RA-04, ID.RA-05; MITRE ATT&CK T1566, T1078, T1190, T1486, T1021 (dipakai memetakan peristiwa ancaman adversarial agar bisa dilacak). Kerangka induk: NIST SP 800-30 Rev. 1 (metode + taksonomi Lampiran D–I) dan SP 800-39 (konteks tiga lapis risiko).

## Kapan dipakai

- Membangun register risiko pertama untuk usaha/aplikasi, atau menyegarkannya.
- Sebelum sistem baru atau perubahan besar go-live (fitur pembayaran billing, penjualan PilarBox ke toko lain, tenant SaaS pertama).
- Setelah insiden: penilaian ulang wilayah terdampak dengan bukti kemungkinan yang baru.
- Saat pemilik bertanya "risiko terbesar kita apa saja, urutkan" — jawaban harus bisa ditunjukkan alasannya, bukan perasaan.

Bedakan dari penilaian kematangan (CSF/ISO): kematangan menilai seberapa rapi praktik; penilaian risiko menilai apa yang bisa celaka dan seberapa parah. Keduanya berguna; skill ini yang kedua.

## Prasyarat ringan (versi UMKM dari prasyarat asal)

- Inventaris aset dalam lingkup: aplikasi, server/STB, akun platform, data (penjualan, piutang, pelanggan), dan batas sistemnya — tidak perlu sempurna, perlu tertulis.
- Bukti kerentanan yang ada: hasil pindai, temuan audit (kripto/IAM/SBOM), riwayat insiden sendiri.
- Konteks bisnis dalam bahasa uang & operasional: satu hari kasir mati = berapa; data piutang bocor = apa akibatnya.
- **Model risiko & skala dikunci SEBELUM menilai** (Bagian 1) — menilai dulu baru memilih skala membuat hasil tidak bisa dibandingkan antarwaktu.

## Bagian 1 — Persiapan (Langkah 1 dari 800-30)

Tuliskan satu halaman: (1) tujuan penilaian (mis. keputusan go-live, pemilihan kontrol, pembaruan tahunan); (2) lingkup — sistem, lapis (organisasi/proses bisnis/sistem informasi), horizon waktu; (3) asumsi & batasan (mis. "penyerang eksternal berkemampuan sedang; orang dalam dipercaya sampai bukti sebaliknya" — nyatakan, jangan diam-diam); (4) sumber informasi; (5) model risiko: kualitatif Sangat Rendah–Sangat Tinggi, atau semi-kuantitatif 0–10. Matriks kemungkinan × dampak dan artinya dikunci di sini.

## Bagian 2 — Pelaksanaan (Langkah 2: inti analitis)

Kerjakan berurutan; taksonomi lampiran 800-30 menjadi daftar periksa:

1. **Sumber ancaman (Lamp. D)** — empat jenis, jangan hanya peretas: *Adversarial* (penipu kredensial, pembajak akun, ransomware — cirikan kemampuan, niat, targetnya), *Kecelakaan* (kasir salah hapus, pemilik salah kirim berkas), *Struktural* (STB/disk gagal, listrik padam, pustaka rusak), *Lingkungan* (banjir, pemadaman panjang di lokasi toko).
2. **Peristiwa ancaman (Lamp. E)** — aksi konkret per sumber: "penyerang mem-phishing kredensial pemilik lalu masuk ke dashboard billing". Untuk peristiwa adversarial, petakan ke teknik MITRE ATT&CK agar bisa dilacak ke kontrol & deteksi.
3. **Kerentanan & kondisi predisposisi (Lamp. F)** — kelemahan (tanpa MFA, token berumur panjang, tanpa cadangan teruji) dan kondisi yang menaik/menurunkan peluang (terekspos internet, jaringan datar tanpa segmentasi, satu orang memegang semua akun).
4. **Kemungkinan (Lamp. G)** — dua pertanyaan digabung: seberapa mungkin peristiwa *dimulai/terjadi*, dan seberapa mungkin ia *berhasil berdampak* mengingat kerentanan yang ada. Gunakan bukti: riwayat insiden sendiri, pola serangan yang sedang berjalan di sektor/ platform yang sama — bukan tebakan kosong.
5. **Dampak (Lamp. H)** — besar kerugian bila berhasil, dinyatakan dalam bahasa bisnis: rupiah, hari operasional hilang, data siapa yang kena, kepercayaan pelanggan/tenant, kewajiban hukum (UU PDP untuk data pribadi).
6. **Risiko (Lamp. I)** — fungsi kemungkinan × dampak pada matriks yang dikunci. Catat tingkat, faktor penyumbang, dan ketidakpastian/asumsi per risiko. Risiko inheren (sebelum kontrol) dan risiko sisa (sesudah kontrol terencana) dicatat terpisah.

## Bagian 3 — Register risiko (keluaran wajib)

Satu baris per risiko, terurut tingkat tertinggi dulu:

| Kolom | Isi |
|---|---|
| ID & peristiwa ancaman | Kode + kalimat peristiwa (sumber → aksi → aset) |
| Aset terdampak | Sistem/data/akun spesifik |
| Kemungkinan / Dampak / Tingkat risiko | Sesuai skala Bagian 1 |
| Kerentanan penyumbang | Yang membuat peristiwa ini mungkin |
| Perlakuan yang dipilih | Lihat Bagian 4 |
| Pemilik risiko | Nama orang, bukan "tim" |
| Risiko sisa | Tingkat setelah perlakuan terencana |
| Tanggal tinjau | Kapan dinilai ulang |

Ditambah ringkasan eksekutif satu halaman: 5 risiko teratas dalam bahasa bisnis + keputusan yang diminta dari pemilik.

## Bagian 4 — Keputusan perlakuan (Langkah 3–4: komunikasikan & pelihara)

Untuk tiap risiko, pemilik memilih satu, tertulis:

- **Mitigasi** — tambah/perkuat kontrol (MFA, rotasi token, cadangan teruji, segmentasi). Skor ulang risiko sisa.
- **Transfer** — asuransi/kontraktual (mis. syarat keamanan ke penyedia layanan); transfer tidak menghapus akuntabilitas ke pelanggan.
- **Hindari** — hentikan aktivitasnya (fitur tidak jadi diluncurkan, integrasi dibatalkan).
- **Terima** — dokumentasikan risiko sisa + tanda tangan pemilik + tanggal tinjau. Penerimaan tanpa tanggal tinjau = bukan penerimaan, itu kelalaian.

Pemeliharaan: tetapkan irama segar (mis. tiap rilis mayor / triwulanan untuk lini digital) dan PEMICU penilaian ulang: sistem baru, perubahan arsitektur besar, insiden berarti, intel ancaman baru. Register adalah dokumen hidup; penilaian yang tidak pernah diperbarui lebih buruk daripada tidak ada, karena memberi rasa aman palsu.

## Contoh pemetaan cepat (konteks user, untuk kalibrasi — bukan hasil penilaian)

- Akun pemilik platform dibajak via phishing → dampak Tinggi (semua kanal & aplikasi satu pintu), kemungkinan Sedang-Tinggi → kandidat risiko teratas; perlakuan: MFA kunci keamanan/passkey + audit sesi (skill IAM).
- Database penjualan PilarBox rusak/ransomware tanpa cadangan teruji → dampak Tinggi, kemungkinan Sedang; perlakuan: cadangan terenkripsi teruji-pulih (skill kripto & proteksi data).
- Dependensi berbahaya masuk ke aplikasi toko → dampak Sedang-Tinggi; perlakuan: SBOM + gerbang kerentanan (skill rantai pasok).

## Skala acuan (contoh yang dikunci untuk konteks user)

Kemungkinan — Sangat Rendah: belum pernah terdengar di sektor ini · Rendah: terjadi di sektor lain/terdengar sesekali · Sedang: pola aktif menyasar usaha sejenis · Tinggi: sudah pernah menimpa aset sendiri/mitra dekat · Sangat Tinggi: sedang berlangsung atau hampir pasti dalam horizon penilaian.
Dampak — Sangat Rendah: gangguan < 1 jam, tanpa kerugian uang/data · Rendah: kerugian < Rp1 jt atau data internal bocor · Sedang: kerugian Rp1–25 jt, operasional toko terganggu ≤ 1 hari, atau data pelanggan terbatas bocor · Tinggi: kerugian > Rp25 jt, kasir berhenti > 1 hari, data pelanggan/piutang bocor luas, atau kewajiban lapor UU PDP terpicu · Sangat Tinggi: usaha berhenti, seluruh akun platform hilang, atau sanksi hukum berarti.
Matriks 5×5 standar 800-30 memetakan pasangan (kemungkinan, dampak) ke tingkat risiko; ambang rupiah ditinjau tahunan mengikuti skala usaha — mengubah ambang SETELAH melihat hasil demi melunakkan skor dilarang.

## Batas

- Penilaian ini alat keputusan internal; ia bukan sertifikasi kepatuhan dan tidak menggantikan kewajiban hukum spesifik (UU PDP, aturan pembayaran, dsb.).
- Skor kualitatif hanya sekuat bukti di belakangnya: setiap skor wajib bisa menunjuk bukti (insiden, hasil pindai, konfigurasi). Skor tanpa bukti diturunkan menjadi "belum dinilai".
- Skill ini dokumen metodologi: skrip penilaian dari repo asal TIDAK dibundel. Hasil audit statis atas skill asal: **AMAN** — `scripts/process.py` murni penghitung skor register lokal; tidak ditemukan panggilan jaringan, akses kredensial, persistensi, sudo/chmod, obfuskasi, atau piping remote-ke-shell di seluruh pohon berkasnya.
