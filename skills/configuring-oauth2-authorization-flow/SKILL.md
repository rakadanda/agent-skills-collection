# Konfigurasi Alur Otorisasi OAuth 2.0 yang Aman — PKCE, Siklus Token & Scope Terkecil

Panduan hardening OAuth 2.0/OIDC untuk aplikasi milik user sendiri: superapp billing TB Pilar Utama (multi-kasir PC + HP, mode offline dengan antrean, tenant toko lain pada fase SaaS), PilarBox Kasir, dan integrasi login ke platform pihak ketiga. Fokusnya defensif: memilih alur yang benar, merancang peran/scope kasir–admin–pemilik, dan mengelola sesi & token supaya akun tidak mudah diambil alih.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `configuring-oauth2-authorization-flow`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026. Pemetaan framework asal: NIST CSF PR.AA-01, PR.AA-02, PR.AA-05, PR.AA-06; MITRE ATT&CK T1528, T1550.001, T1539, T1606.001, T1212 (teknik pencurian token/sesi yang dicegah metode ini); MITRE F3 taktik initial-access & positioning (F1004, F1006, T1550.001, T1539). Acuan standar: OAuth 2.1, RFC 7636 (PKCE), RFC 9700 (Security BCP), RFC 7009 (revocation), RFC 8628 (device grant).

## Kapan dipakai

- Mendesain atau meninjau login & sesi aplikasi sendiri (billing multi-kasir, aplikasi toko, dashboard tenant).
- Menghubungkan aplikasi ke penyedia identitas (Google, Microsoft, IdP sendiri) atau membuka API ke pihak ketiga.
- Meninjau kenapa sesi/token aplikasi terasa "longgar": kasir bisa akses fungsi pemilik, token tidak pernah mati, logout tidak mencabut akses.
- BUKAN untuk phishing kredensial dalam bentuk apa pun (device-code phishing, illicit consent, dsb.) — teknik itu sengaja tidak dibawa dari repo asal dan tidak dipakai di sini.

## Bagian 1 — Pilih alur yang benar (keputusan pertama, jangan dibalik)

| Jenis klien | Alur wajib | Catatan |
|---|---|---|
| Web server-side, aplikasi mobile, SPA | Authorization Code + PKCE (S256) | PKCE wajib untuk SEMUA klien di OAuth 2.1, bukan hanya publik |
| Mesin-ke-mesin (cron, layanan latar, sinkronisasi antar-server) | Client Credentials | Tanpa konteks user; secret di vault/env, bukan di kode; pertimbangkan sertifikat klien (mTLS / private_key_jwt) untuk jaminan lebih tinggi |
| Perangkat tanpa input nyaman (CLI, TV, perangkat kasir khusus) | Device Authorization Grant (RFC 8628) | Hanya bila benar-benar perlu; kode perangkat berumur pendek, persetujuan user selalu ditampilkan jelas — alur ini rawan disalahgunakan untuk phishing, jadi tampilkan nama aplikasi & scope secara eksplisit di layar persetujuan |
| Implicit grant, Resource Owner Password (ROPC) | **DILARANG** | Dihapus di OAuth 2.1; bila ditemukan di aplikasi lama = temuan, migrasikan |

## Bagian 2 — PKCE, langkah demi langkah

1. Klien membuat `code_verifier` acak kriptografis, 43–128 karakter dari himpunan unreserved URI.
2. Hitung `code_challenge = BASE64URL(SHA256(code_verifier))`, metode `S256` (metode `plain` dilarang).
3. Permintaan otorisasi membawa: `response_type=code`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method=S256`.
4. Server otorisasi mengembalikan kode otorisasi lewat redirect; klien menukar kode + `code_verifier` asli di token endpoint.
5. Server memverifikasi hash verifier cocok dengan challenge yang tersimpan; kode sekali pakai dan berumur pendek (±1 menit).
6. Klien memvalidasi `state` persis sama dengan yang dikirim (perlindungan CSRF login).

## Bagian 3 — Desain scope = desain peran

- Scope granular mengikuti fungsi bisnis, bukan halaman: mis. untuk billing toko — `read:products`, `write:sales`, `write:purchases`, `read:reports`, `admin:users`, `admin:settings`.
- Petakan peran ke scope secara eksplisit dan tertulis: kasir = jual + baca produk; pendamping = kasir + stok; pemilik = semua termasuk laporan & pengaturan. Server sumber daya (resource server) yang menegakkan scope — jangan pernah percaya klaim peran dari klien/cookie/frontend.
- Minta scope minimum saat login; penambahan hak (mis. membuka laporan keuangan) lewat step-up / re-autentikasi, bukan token awal yang serba bisa.
- Setiap scope didokumentasikan: siapa boleh memilikinya, persetujuan (consent) apa yang ditampilkan, dan kapan terakhir ditinjau. Scope yang tidak dipakai siapa pun = hapus.
- Uji negatif wajib: token kasir memanggil endpoint admin harus ditolak 403 di server, bukan sekadar tombolnya disembunyikan di UI.

## Bagian 4 — Siklus hidup token & sesi

- **Access token**: umur pendek 5–15 menit (maks 60). Bearer boleh untuk risiko rendah; untuk fungsi sensitif pertimbangkan token terikat pengirim (DPoP).
- **Refresh token**: ROTASI setiap pemakaian (sekali pakai). Bila refresh token lama dipakai ulang → anggap bocor: cabut seluruh rantai token sesi itu dan paksa login ulang. Umur total sesi disesuaikan risiko (kasir: per shift/hari; pemilik: lebih pendek untuk fungsi admin).
- **Penyimpanan**: web = cookie `httpOnly` + `Secure` + `SameSite`; mobile = keychain/keystore OS. Token di `localStorage` = temuan (rentan XSS) — dilarang.
- **Revocation**: sediakan endpoint pencabutan (RFC 7009); logout dan "keluarkan semua perangkat" harus mencabut access + refresh token, bukan hanya menghapus cookie lokal.
- **ID token (OIDC)**: validasi tanda tangan via JWKS, `iss`, `aud`, `exp`, dan `nonce` — jangan pernah mempercayai klaim tanpa verifikasi.
- **Pencatatan**: log setiap penerbitan, refresh, dan pencabutan token (waktu, klien, scope, hasil) — ini bahan audit sesi mencurigakan.

## Bagian 5 — Checklist hardening server otorisasi

- [ ] PKCE S256 ditegakkan untuk semua alur kode; alur implicit & ROPC dimatikan.
- [ ] Redirect URI dicocokkan PERSIS (exact match); wildcard = temuan kritis (open redirect → pencurian token).
- [ ] `state` (dan `nonce` untuk OIDC) divalidasi; login CSRF tidak mungkin.
- [ ] Autentikasi klien rahasia: hindari `client_secret_post` bila bisa; utamakan `private_key_jwt`/mTLS untuk klien bernilai tinggi; metode `none` di token endpoint = temuan.
- [ ] Secret klien tersimpan di vault/manager rahasia, tidak di repo, tidak di berkas konfigurasi yang ikut ter-commit; rotasi terjadwal + saat staf keluar.
- [ ] Endpoint discovery (`.well-known/openid-configuration`) dan JWKS terbit dan konsisten dengan konfigurasi aktual.
- [ ] Batas laju pada token endpoint; peringatan untuk penerbitan token dari lokasi/perangkat tak dikenal (pemilik banyak akun platform: pola ini yang membedakan login sah vs pengambilalihan).

## Bagian 6 — Verifikasi sebelum rilis

1. Alur kode + PKCE selesai end-to-end; challenge salah/dicuri ditolak.
2. Uji CSRF: `state` diubah → permintaan ditolak.
3. Access token kedaluwarsa sesuai umur yang dikonfigurasi; refresh lama yang dipakai ulang memicu pencabutan rantai.
4. Logout mencabut token: token lama dipakai ulang ke API → 401.
5. Matriks peran diuji per endpoint (kasir/pendamping/pemilik × baca/tulis/admin) — hasil dicatat sebagai bukti, bukan asumsi.
6. Untuk superapp multi-tenant: token tenant A tidak pernah diterima di konteks tenant B (uji silang tenant eksplisit).

## Bagian 7 — Catatan penerapan per aset user

- **Superapp billing (multi-kasir, multi-tenant)**: satu sesi = satu kasir + satu perangkat; pergantian shift = sesi baru, bukan berbagi token. Klaim tenant wajib ada di token dan diverifikasi server di SETIAP permintaan; scope kasir tidak pernah mencakup `admin:*`. Mode offline: token antrean lokal berumur pendek dan terikat perangkat, disinkronkan ulang (dan dicabut) saat kembali online.
- **PilarBox Kasir**: klien mesin-ke-mesin (Client Credentials) untuk sinkronisasi ke server; sertifikat/secret per perangkat, bukan satu secret bersama untuk semua unit yang terjual — satu unit bocor tidak boleh membocorkan armada.
- **Akun platform (sosial, marketplace, dsb.)**: OAuth tidak bisa diatur sendiri di sana; terapkan padanannya — sesi aktif ditinjau berkala, perangkat tak dikenal dikeluarkan, persetujuan aplikasi pihak ketiga (consent grants) diaudit & dicabut yang tidak dipakai. Inilah permukaan tempat device-code/illicit-consent phishing menyerang: persetujuan yang tidak dikenali = cabut hari itu juga.

## Batas

- Hanya untuk aplikasi dan tenant milik user sendiri atau yang user kelola dengan izin. Menguji alur OAuth milik pihak ketiga tanpa izin di luar cakupan skill ini.
- Skill ini dokumen metodologi: skrip audit dari repo asal (`scripts/agent.py`, `scripts/process.py`) TIDAK dibundel — hasil audit statis atas skill asal: **AMAN** (base64 di `process.py:66` adalah pengkodean PKCE S256 yang sah; panggilan jaringan hanya ke discovery/token endpoint yang ditentukan pemanggil untuk asetnya sendiri; tidak ada pola eksfiltrasi, persistensi, sudo/chmod, atau piping remote-ke-shell). Bila kelak memakai skrip apa pun dari sumber asing, audit ulang dengan skill `audit-skills` dan jalankan hanya terhadap issuer milik sendiri.
- Keputusan umur token & keketatan sesi adalah keputusan risiko bisnis: catat alasannya di samping konfigurasi, jangan asal menyalin angka dari contoh.
- Skill pendamping: temuan kripto pada token/kunci mengikuti `performing-cryptographic-audit-of-application`; risiko sesi yang diterima secara sadar dicatat di register `conducting-cyber-risk-assessment-with-nist-800-30`.
- Peninjauan berkala: daftar klien OAuth, consent grants, dan sesi aktif ditinjau minimal tiap pergantian staf/peran dan tiap rilis mayor — konfigurasi IAM membusuk diam-diam bila tidak dijadwalkan.
