# Audit Kriptografi Aplikasi — Temukan Kripto Lemah Sebelum Jadi Insiden

Tinjauan sistematis atas cara aplikasi user sendiri memakai kriptografi: penyimpanan kata sandi & token, enkripsi data penjualan toko, TLS, dan penandatanganan rilis. Ditulis untuk programmer-pemilik usaha: bukan untuk memecahkan sandi orang lain, melainkan memastikan pilihan algoritma, mode, KDF, dan pengelolaan kunci di kode sendiri tidak meninggalkan lubang klasik (MD5, ECB, kunci tertanam, RNG lemah).

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-cryptographic-audit-of-application`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026. Pemetaan framework asal: NIST CSF PR.DS-01, PR.DS-02, PR.DS-10; MITRE ATT&CK T1600, T1573, T1553 (dan dari F3: T1557 AiTM, T1555 kredensial dari penyimpanan kata sandi, F1006.001 kunci API terekspos, F1004 cookie sesi curian) — teknik lawan yang dimitigasi audit ini. Rujukan temuan memakai CWE (mis. CWE-327 kripto rusak, CWE-798 kredensial tertanam, CWE-338 RNG lemah).

## Kapan dipakai

- Sebelum rilis aplikasi yang menyimpan kredensial/token/data pelanggan (superapp billing, PilarBox Kasir, aplikasi toko).
- Meninjau kode lama/warisan atau kode hasil generate AI sebelum dipercaya menangani data nyata.
- Setelah insiden atau temuan bocornya kunci/token di repo.
- Berkala (mis. tiap rilis mayor) sebagai gerbang: tidak ada temuan Kritis/Tinggi yang terbuka saat rilis.

## Bagian 1 — Inventaris dulu, menilai kemudian

Susun daftar pemakaian kripto per aplikasi sebelum menghakimi apa pun:

1. **Apa yang dilindungi**: kata sandi user/kasir, token sesi & API, data pribadi pelanggan, data transaksi/piutang, kunci penandatanganan rilis, cadangan database.
2. **Di mana kripto terjadi**: kode aplikasi, pustaka pihak ketiga, konfigurasi server (TLS), skrip cadangan, CI/CD.
3. **Kunci**: dihasilkan dari apa, disimpan di mana, siapa bisa membaca, kapan dirotasi, bagaimana dicabut.
Inventaris ini juga fondasi migrasi masa depan (termasuk kesiapan pasca-kuantum): yang tidak terinventaris tidak bisa diganti.

## Bagian 2 — Tabel kelemahan yang dicari (dengan vonis)

| Kategori | Contoh temuan | Tingkat | Perbaikan baku |
|---|---|---|---|
| Hash lemah untuk keamanan | MD5 / SHA-1 untuk integritas, tanda tangan, atau kata sandi | Tinggi | SHA-256/SHA-3 untuk integritas; Argon2id/bcrypt untuk kata sandi (lihat Bagian 3) |
| Enkripsi usang | DES, 3DES, RC4, Blowfish | Tinggi | AES-256-GCM atau ChaCha20-Poly1305 (AEAD) |
| Mode buruk | ECB pada cipher blok apa pun; CBC tanpa MAC | Tinggi | Mode AEAD; ECB tidak pernah dapat dibenarkan untuk data terstruktur |
| Ukuran kunci kurang | RSA < 2048 bit; kunci simetris buatan sendiri < 128 bit | Sedang | RSA ≥ 2048 (utamakan Ed25519/ECDSA P-256 untuk tanda tangan); AES-256 untuk data berumur panjang |
| Rahasia tertanam (hardcoded) | Kunci/password/token ditulis di kode atau ikut ter-commit | **Kritis** | Pindah ke variabel lingkungan/vault; anggap yang pernah ter-commit = bocor → rotasi |
| KDF lemah | PBKDF2 iterasi rendah; hash polos (MD5/SHA) untuk kata sandi | Tinggi | Argon2id (pilihan utama) atau bcrypt; parameter dikalibrasi ±250–500 ms per verifikasi di perangkat sasaran |
| Entropi buruk | Seed dari waktu; `random` biasa untuk token/nonce; IV/nonce dipakai ulang atau terprediksi | Tinggi | CSPRNG OS (`secrets`/`os.urandom`/`crypto.getRandomValues`); nonce unik per pesan untuk GCM |
| Protokol usang | SSLv3, TLS 1.0/1.1 aktif; cipher suite lemah | Tinggi | TLS 1.2 minimum, utamakan 1.3; nonaktifkan suite lemah |

Catatan pembeda penting: MD5/SHA-1 untuk keperluan NON-keamanan (checksum unduhan yang diverifikasi dari sumber tepercaya, kunci cache) bukan temuan — tandai sebagai positif palsu terdokumentasi, jangan membuang waktu memperbaikinya, dan jangan pula membiarkan label itu menutupi pemakaian keamanan yang sungguhan.

## Bagian 3 — Titik berat konteks user

- **Kata sandi kasir/pengguna aplikasi toko**: Argon2id, salt unik per pengguna (otomatis dari pustaka), tidak pernah menyimpan kata sandi reversibel, tidak pernah "mengenkripsi" kata sandi dengan kunci yang tersimpan di sebelahnya.
- **Token sesi & API**: dibuat dari CSPRNG ≥ 128 bit entropi; disimpan ter-hash di server bila memungkinkan; umur & pencabutan mengikuti skill OAuth/sesi.
- **Data penjualan & database lokal (PilarBox/STB)**: enkripsi saat diam dengan kunci TIDAK tertanam di binary yang sama; cadangan terenkripsi sebelum meninggalkan perangkat; kunci cadangan disimpan terpisah dari cadangannya.
- **Penandatanganan rilis aplikasi toko**: Ed25519 atau RSA ≥ 3072; kunci privat penandatanganan di penyimpanan terpisah dengan frasa sandi, bukan di repo; verifikasi tanda tangan adalah langkah wajib alur pembaruan, bukan opsional.
- **TLS**: periksa konfigurasi yang benar-benar terpasang (bukan hanya niat di kode): versi protokol, suite, masa berlaku & rantai sertifikat, HSTS untuk layanan web.

## Bagian 4 — Alur audit (manual + pindai pola)

1. **Pindai pola** di kode & konfigurasi: nama algoritma lemah (`md5`, `sha1`, `DES`, `ECB`, `RC4`), pola rahasia tertanam (`password = "..."`, `api_key = "..."`), pemakaian RNG non-kripto, parameter KDF. Pemindaian pola adalah alat bantu penemuan, bukan vonis — setiap hentian dibaca konteksnya oleh manusia.
2. **Baca jalur kritis dengan mata**: fungsi login/verifikasi kata sandi, pembuatan token, enkripsi/dekripsi data pelanggan, verifikasi tanda tangan pembaruan. Empat jalur ini selalu ditinjau manual walau pemindai bersih.
3. **Periksa dependensi**: pustaka kripto usang atau tak terpelihara adalah temuan tersendiri (silang dengan SBOM — lihat skill `generating-and-analyzing-sboms`).
4. **Periksa konfigurasi terpasang**: TLS & header di server nyata, izin berkas kunci privat, apakah `.env`/kunci ikut dalam paket rilis atau repo.
5. **Susun laporan**: per temuan — kategori, lokasi (berkas/fungsi), tingkat, bukti, perbaikan, dan pemilik perbaikan. Target positif palsu < 10%; bila pemindai lebih bising dari itu, perbaiki polanya, bukan menurunkan standar.
6. **Verifikasi perbaikan**: temuan Kritis/Tinggi dipindai ulang + jalur kritis diuji (login tetap jalan, token lama tertolak, cadangan bisa dipulihkan dengan kunci yang benar dan GAGAL tanpa kunci).

## Bagian 5 — Jebakan umum

- "Mengenkripsi" kata sandi dengan AES berkunci tertanam — itu obfuskasi, bukan perlindungan; yang benar hash satu-arah Argon2id/bcrypt.
- Kriptografi rancangan sendiri (XOR buatan, "hash" karangan) untuk data nyata — selalu pustaka baku yang terpelihara.
- Nonce/IV tetap atau berurutan pada AES-GCM; satu pemakaian ulang nonce dapat meruntuhkan kerahasiaan & keaslian.
- Memperbaiki algoritma tapi lupa rotasi: data lama yang terenkripsi kunci bocor tetap bocor sampai dienkripsi ulang dengan kunci baru.
- Sertifikat TLS valid tapi kunci privat berizin baca publik di server.

## Bagian 6 — Parameter acuan cepat (titik awal, kalibrasi per perangkat)

| Kebutuhan | Pilihan baku | Parameter |
|---|---|---|
| Hash kata sandi | Argon2id | memori ≥ 64 MB, iterasi ≥ 3, paralelisme 4 — turunkan hanya bila perangkat sasaran (STB 1 GB) terukur tidak sanggup, dan catat alasannya |
| Hash kata sandi (alternatif) | bcrypt | cost ≥ 12 |
| Enkripsi data | AES-256-GCM / ChaCha20-Poly1305 | nonce 96-bit unik per pesan (GCM); kunci dari KDF, bukan kata sandi mentah |
| Turunan kunci dari frasa sandi | Argon2id / HKDF (konteks berbeda) | salt ≥ 128-bit acak per konteks |
| Tanda tangan | Ed25519 (utama) / RSA-PSS ≥ 3072 | verifikasi wajib di alur pembaruan |
| Token/sesi | CSPRNG | ≥ 128-bit entropi |
| TLS | 1.3 diutamakan, 1.2 minimum | suite AEAD saja; HSTS untuk web |

Angka di atas adalah lantai, bukan langit-langit: bila ragu antara dua pilihan baku, pilih yang pustaka tepercaya jadikan bawaan (default) — mengganti default pustaka kripto tanpa alasan tertulis adalah temuan audit tersendiri.

## Batas

- Audit hanya atas kode, konfigurasi, dan server milik user sendiri atau yang user kelola dengan izin. Skill ini tidak memuat teknik pemecahan hash/kata sandi milik pihak lain (kandidat hash-cracking dari repo asal sengaja TIDAK dipilih).
- Skill ini dokumen metodologi: skrip pemindai dari repo asal TIDAK dibundel. Hasil audit statis atas skill asal: **AMAN** — pola "password/secret" di `scripts/process.py:67-69,281` adalah regex pendeteksi + contoh uji, bukan kredensial sungguhan; `scripts/agent.py:153` membuka koneksi TLS ke host yang ditentukan pemanggil untuk memeriksa konfigurasi sertifikat asetnya sendiri; pemindai membaca berkas target audit (termasuk `.env`, `process.py:220`) sebagai lingkup pekerjaannya — karena itu jalankan pemindai apa pun hanya di repo sendiri, dan audit ulang dengan `audit-skills` sebelum memakai skrip asing.
- Vonis tingkat pada tabel adalah titik awal; konteks data (publik vs kredensial vs kunci penandatanganan) boleh menaikkan tingkat, tidak menurunkannya tanpa alasan tertulis.
