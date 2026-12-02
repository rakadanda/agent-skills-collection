# Daftar Periksa Keamanan Arsitektur (Monopoly Security Checklist)

Checklist tinjauan keamanan berbasis bukti untuk arsitektur perangkat lunak: jaringan, identitas, API, data, secrets, rantai pasok, dan respons insiden. Dipakai terutama untuk superapp billing TB Pilar Utama (Go + SQLite, multi-tenant nanti) dan PilarBox — dengan skala yang DISesuaikan: jangan memaksakan produk cloud besar ke sistem kecil.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `monopoly/security-checklist`, komunitas) — diadaptasi 29 Nov 2026. Item cloud-enterprise (VPC/NACL/WAF/SOC 2) diringkas menjadi prinsip yang setara untuk sistem kecil; substansi kontrol dipertahankan.

## Kapan dipakai

- Meninjau desain/implementasi sebelum fitur yang menyentuh data pelanggan, pembayaran, atau akses publik dirilis.
- Audit berkala superapp billing, bot Telegram, atau layanan apa pun yang menyimpan data user.

## Cara meninjau

Setiap kontrol dinilai dari BUKTI yang teramati (konfigurasi, kode, log), bukan klaim. Temuan ditulis: kontrol — status — bukti — risiko yang bisa dijangkau — perbaikan. Checklist ini bukan sertifikasi dan bukan nasihat hukum.

## Daftar periksa

### Jaringan & paparan
- [ ] Hanya permukaan yang perlu yang terbuka publik; sisanya privat/terbatas (untuk PilarBox: akses luar via jalur privat seperti Tailscale, bukan port terbuka).
- [ ] Aturan akses least-privilege: tolak semua, izinkan yang spesifik.

### Autentikasi & otorisasi
- [ ] Masa hidup token, pembaruan, dan pencabutan mengikuti model ancaman (bukan angka contoh yang dianggap universal).
- [ ] MFA untuk akun admin; RBAC/ABAC untuk otorisasi.
- [ ] Tidak ada secrets di dalam payload token; ada strategi pencabutan token.

### Keamanan API
- [ ] Rate limiting per pengguna/IP/endpoint.
- [ ] Validasi & sanitasi input di semua endpoint; query terparameter (anti SQL injection); encoding output + CSP (anti XSS); proteksi CSRF; CORS sesuai model kepercayaan.
- [ ] Header keamanan HTTP (HSTS, X-Frame-Options, X-Content-Type-Options).

### Data
- [ ] Enkripsi saat transit (TLS 1.2+, utamakan 1.3) dan saat diam.
- [ ] Data pribadi diidentifikasi, diminimalkan, dienkripsi per-kolom bila perlu; backup terenkripsi.
- [ ] Tidak ada data sensitif di log (PII, kata sandi, token, nomor kartu).

### Secrets
- [ ] Tidak ada secrets di kode atau teks polos; pakai pengelola secrets/Secure Vault; rotasi berkala; akses antar-layanan tanpa kredensial statis bila bisa.

### Rantai pasok & dependensi
- [ ] Pemindaian dependensi berkala; versi dipin di produksi.

### Respons insiden
- [ ] Log audit untuk aksi admin & akses data; peringatan pola akses anomali.
- [ ] Runbook respons insiden tertulis; proses penilaian & notifikasi pelanggaran mengikuti yurisdiksi yang berlaku.

## Batas

- Kontrol yang "ada produknya" (WAF, ORM, enkripsi) tidak otomatis membuktikan kontrolnya efektif — uji buktinya.
- Kepatuhan formal (PCI-DSS/GDPR/dll.) hanya dinilai bila memang masuk ruang lingkup produk; jangan mengklaim patuh dari checklist ini.
