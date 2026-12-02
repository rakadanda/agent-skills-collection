# Arsitektur Multi-Cloud (Multi-Cloud Architecture)

Kerangka keputusan kapan multi-cloud benar-benar layak dan kapan ia hanya menambah biaya & kompleksitas: pola arsitektur lintas AWS/Azure/GCP, portabilitas, dan penguncian vendor (lock-in). Untuk konteks user, ini terutama alat penilai: sebagian besar beban kerja user (VM Muse, server Go + SQLite PilarBox, Tailscale) sengaja sederhana — skill ini membantu menolak kompleksitas yang tidak perlu dengan alasan yang terstruktur.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `multi-cloud-architecture`, komunitas) — diadaptasi 29 Nov 2026. Teks murni; tidak ada kredensial cloud yang diakses dan tidak ada perubahan infrastruktur yang dijalankan skill ini.

## Kapan dipakai

- Menilai apakah sebuah layanan perlu berjalan di lebih dari satu cloud (ketahanan, regulasi, jangkauan wilayah, negosiasi harga).
- Merancang layanan baru yang sejak awal menuntut portabilitas antarpenyedia.
- Mengaudit ketergantungan pada layanan proprietari satu vendor sebelum berkomitmen.

## Kerangka keputusan

1. **Namai alasan nyatanya.** Multi-cloud yang sah punya satu alasan utama yang bisa ditulis: ketersediaan lintas wilayah, kewajiban regulasi/lokasi data, akuisisi, atau daya tawar. "Fleksibilitas" generik bukan alasan — itu biaya tanpa pembeli.
2. **Hitung biaya sebenarnya.** Dua konsol, dua model IAM, dua jaringan, keahlian ganda, dan permukaan keamanan ganda. Bila timnya satu orang/agent, biaya ini biasanya mengalahkan manfaatnya.
3. **Pilih tingkat portabilitas, jangan maksimalkan:**
   - *Terikat vendor* — pakai layanan terkelola terbaik satu cloud; paling murah & cepat. Default yang benar untuk kebanyakan proyek user.
   - *Portabel di lapisan data* — data dalam format terbuka (SQLite/Postgres, berkas standar) agar migrasi mungkin tanpa merancang ulang aplikasi.
   - *Abstraksi penuh* — lapisan anti-lock-in di semua layanan; hanya bila alasan nomor 1 menuntutnya, karena ini yang termahal.
4. **Pola bila memang multi-cloud:** layanan tanpa status (stateless) mudah digandakan; status/data adalah bagian sulit — tetapkan satu sumber kebenaran per data, replikasi searah, dan uji failover, bukan sekadar menggambarnya.
5. **Keamanan konsisten:** identitas & rahasia dikelola terpusat (jangan menyebar kredensial cloud di berkas/skill), audit per cloud tetap dilakukan terpisah.

## Pagar

- Skill ini tidak membaca, meminta, atau menyimpan kredensial AWS/Azure/GCP apa pun.
- Tidak ada perintah perubahan infrastruktur yang dijalankan dari skill ini; rekomendasi arsitektur ≠ izin eksekusi.
- Untuk beban kerja user saat ini, vonis bawaan adalah satu penyedia + data portabel, kecuali ada alasan tertulis yang lolos langkah 1.
