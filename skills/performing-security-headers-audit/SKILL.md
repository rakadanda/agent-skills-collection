# Audit Header Keamanan HTTP — Pemeriksaan Konfigurasi Defensif

Pemeriksaan baca-saja atas header respons HTTP (CSP, HSTS, proteksi frame, atribut cookie, dan kebocoran informasi) untuk menemukan miskonfigurasi proteksi level browser sebelum orang lain menemukannya. Kolam pemakai utama: aset sendiri user — aplikasi billing TB Pilar Utama, PilarBox, halaman penjualan, dan situs bisnis — plus, dalam lingkup program publik, sebagai konteks hygiene pada target bug bounty (bukan temuan berdiri sendiri tanpa dampak).

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-security-headers-audit`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.PS-01, ID.RA-01, PR.DS-10, DE.CM-01; MITRE ATT&CK T1190, T1059.007, T1505.003, T1083 (konteks teknik yang dilawan header, bukan teknik yang dijalankan).

## ⚠️ GERBANG OTORISASI (WAJIB — mengikuti bb-methodology)

> **PENGGUNAAN SAH SAJA.** Hanya untuk penilaian keamanan yang sah dan berizin; izin tertulis eksplisit dari pemilik sistem sebelum menguji target apa pun.

Audit header bersifat pasif (membaca header respons publik), tetapi gerbang tetap berlaku penuh:

1. Target dinyatakan persis oleh user: domain/URL aset sendiri, atau domain yang tercakup program bug bounty/VDP publik atau izin tertulis.
2. Tanpa konfirmasi itu: hanya panduan defensif dan audit atas aset sendiri yang sudah diketahui.
3. Hanya permintaan baca (HEAD/GET halaman publik, laju wajar). Tanpa probing jalur admin, tanpa bypass CSP, tanpa eksploitasi temuan — pembuktian dampak mengikuti alur bb-methodology dan selalu dengan akun sendiri + data sintetis.
4. Temuan header pada target bug bounty = konteks hygiene, BUKAN temuan yang di-submit, kecuali kebijakan program menyatakan sebaliknya dan ada dampak terbukti. Submit selalu oleh user sendiri.

## Kapan dipakai

- Gate pra-rilis / pasca-deploy aplikasi sendiri: cek cepat sebelum versi baru tayang.
- Audit berkala aset sendiri (billing, PilarBox, halaman Lynk.id/landing, blog bisnis).
- Tahap mapping pada sesi bug bounty: header buruk menandakan permukaan yang kurang dirawat — petunjuk arah, bukan hasil akhir.
- Bukti kepatuhan ringan (PCI DSS / SOC 2 meminta kontrol header dasar).

## Metode — 6 langkah audit

### Langkah 1 — Kumpulkan header lintas halaman
Ambil header respons dari sampel representatif, bukan hanya beranda: halaman login, halaman akun/pengaturan, endpoint API, dan halaman pembayaran/checkout bila ada. Bandingkan HTTP vs HTTPS (HTTP wajib redirect 301/302 ke HTTPS) dan catat perbedaan antar-halaman — header yang hanya ada di beranda adalah temuan klasik.

### Langkah 2 — Keamanan transport (HSTS & cookie transport)
- `Strict-Transport-Security`: `max-age` ≥ 31536000 (1 tahun), ada `includeSubDomains`; `preload` hanya bila seluruh subdomain siap HTTPS permanen.
- Semua cookie sesi wajib berflag `Secure`; tidak ada konten campuran (sumber HTTP di halaman HTTPS).

### Langkah 3 — Content Security Policy (CSP)
Periksa direktif satu per satu; yang berbahaya dan wajib ditandai:
- `unsafe-inline` / `unsafe-eval` pada `script-src` — melemahkan perlindungan XSS.
- Wildcard `*` pada direktif sumber; `data:` pada `script-src`; tidak ada `default-src` sebagai jaring pengaman.
- Hanya `Content-Security-Policy-Report-Only` tanpa versi penegak — report-only hanya mencatat, tidak memblokir.
- Daftar putih domain CDN yang longgar (pintu bypass lewat endpoint JSONP/library lama di domain terpercaya).
Validasi kebijakan akhir dengan evaluator CSP publik sebelum diterapkan; terapkan bertahap: report-only dulu untuk memanen laporan pelanggaran, baru enforcing.

### Langkah 4 — Proteksi frame, tipe konten, dan referrer
- Proteksi klik: CSP `frame-ancestors 'none'` atau `'self'` (pengganti modern), atau `X-Frame-Options: DENY/SAMEORIGIN` (`ALLOW-FROM` usang).
- `X-Content-Type-Options: nosniff` wajib ada.
- `X-XSS-Protection`: set `0` bila CSP sudah komprehensif (rekomendasi modern); jangan mengandalkan filter legacy.
- `Referrer-Policy: strict-origin-when-cross-origin` atau lebih ketat, agar URL sensitif (token reset, parameter sesi) tidak bocor lewat header Referer.

### Langkah 5 — Atribut cookie
Untuk SETIAP cookie dari halaman login/akun, nilai: `Secure` (HTTPS saja), `HttpOnly` (tidak terbaca JavaScript), `SameSite` (Strict/Lax; `None` hanya dengan `Secure` dan alasan jelas), `Path`/`Domain` sesempit kebutuhan, umur (`Max-Age`) wajar untuk cookie sesi. Prefiks `__Host-` (wajib Secure, Path=/, tanpa Domain) dan `__Secure-` adalah penguat murah — rekomendasikan bila framework mendukung.

### Langkah 6 — Permissions-Policy, cross-origin, dan kebocoran informasi
- `Permissions-Policy`: matikan fitur yang tidak dipakai (kamera, mikrofon, geolokasi, pembayaran) per halaman.
- Header cross-origin bila relevan: COOP `same-origin`, CORP `same-origin`/`same-site`, COEP hanya bila isolasi lintas-origin memang dirancang (bisa mematahkan embed pihak ketiga — uji dulu).
- Kebocoran informasi: header `Server`, `X-Powered-By`, `X-AspNet-Version`, `X-Generator` yang menyebut versi persis = peta jalan penyerang; hapus atau buat generik.
- `Cache-Control: no-store` pada halaman akun, checkout, dan respons berisi data pribadi.

## Penilaian & laporan

Nilai per header: **Ada & benar** / **Ada tapi lemah** (sebut direktif/atribut pelakunya) / **Tidak ada**. Urutkan perbaikan dari dampak: (1) cookie sesi tanpa Secure/HttpOnly, (2) CSP absen/`unsafe-inline` di aplikasi ber-login, (3) HSTS absen/pendek, (4) frame-ancestors absen pada halaman yang bisa di-embed untuk clickjacking terbukti, (5) sisanya hygiene. Setiap temuan ditulis: header, nilai teramati, risiko konkret, nilai perbaikan yang diusulkan, dan cara verifikasi ulang. Untuk aset sendiri, perbaikan diterapkan lalu audit diulang sampai bersih; untuk target program, temuan masuk catatan mapping bb-methodology.

## Batas

- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel; perintah pengambilan header dijalankan hanya dalam gerbang di atas.
- Audit header tidak membuktikan keamanan aplikasi: header sempurna tetap bisa hidup di atas IDOR/XSS. Jangan pernah melaporkan "aman" hanya dari header.
- Jangan mengusulkan HSTS preload atau COEP tanpa uji dampak ke subdomain/embed yang sah.
