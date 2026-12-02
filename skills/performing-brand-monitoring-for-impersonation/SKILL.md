# Pemantauan Peniruan Merek — Deteksi Phishing & Akun Palsu

Program pemantauan peniruan merek (brand impersonation) yang diperkecil untuk bisnis user: TB Pilar Utama (toko bangunan, WhatsApp toko sebagai kanal pesan utama) dan Rumah Syariah Jabodetabek (properti syariah), beserta Halaman/akun channel yang dikelola Muse. Ancaman yang dipantau bukan APT — melainkan penipu yang mengkloning nama toko/akun untuk menipu pelanggan: domain mirip, akun sosmed palsu, situs phishing berkedok promo, dan penipuan berkedok "admin" di grup jual-beli. Konteks Indonesia penting: modus paling sering adalah akun palsu yang mengarahkan korban ke WhatsApp penipu dan rekening pribadi — jadi deteksi dini + jalur takedown yang benar adalah inti skill ini.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `performing-brand-monitoring-for-impersonation`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF — ID.RA-01, ID.RA-05, DE.CM-01, DE.AE-02; MITRE ATT&CK — T1591, T1592, T1593, T1589, T1566; MITRE F3 — T1583.001 (Acquire Infrastructure: Domains), F1020.002 (Create Fake Materials: Fake Website), F1032 (Impersonate Official), T1672 (Email Spoofing). Bagian asal yang DIPOTONG: seluruh kode Python (dnstwist massal, scraping Play Store tidak resmi, pemantauan dark web), kunci API yang ditempel di URL, dan ketergantungan API berbayar (VirusTotal/Shodan/X API) — adaptasi ini metodologi pemantauan manual/terjadwal dengan layanan publik gratis saja.

## Langkah 0 — Inventaris aset merek (sekali, lalu diperbarui)

Tanpa daftar aset, pemantauan tidak punya pembanding. Catat:

- Nama merek persis dan variasinya: "TB Pilar Utama", "Pilar Utama", "Rumah Syariah Jabodetabek", nama tiap Halaman/channel.
- Kanal resmi satu-satunya: nomor WhatsApp toko resmi, tautan Lynk.id resmi, daftar akun resmi per platform. Daftar ini juga yang ditampilkan ke pelanggan sebagai rujukan "yang asli hanya ini".
- Aset visual: logo resmi dan foto profil resmi (untuk membandingkan kemiripan akun palsu).
- Domain yang dimiliki (bila ada) dan ejaan yang paling mudah dipelintir penipu (huruf dobel, tanda hubung, akhiran .xyz/.top/.online, salah ketik umum).

## Kanal yang dipantau & cara memeriksanya

### 1. Domain mirip (typosquatting)
- Periksa berkala variasi ejaan nama merek pada registrar/pencarian domain publik dan log Certificate Transparency publik (mis. crt.sh) untuk domain yang memuat nama merek.
- Sinyal bahaya berurutan: domain terdaftar baru + punya sertifikat SSL + menampilkan halaman login/promo + punya MX (bisa menerima email) = prioritas tertinggi.

### 2. Akun media sosial palsu
- Cari nama merek + variasi ejaannya di pencarian dalam aplikasi Facebook, Instagram, TikTok, dan YouTube.
- Ciri akun peniru penipu: umur akun baru, pengikut sedikit, foto/logo curian, satu-satunya isi adalah promo tidak masuk akal, dan kolom kontak mengarah ke nomor WhatsApp/rekening yang BUKAN milik user.
- Periksa juga peniruan nama pribadi pemilik bila dipakai untuk bisnis.

### 3. Situs/halaman phishing
- Tautan mencurigakan yang beredar di grup/komentar: periksa TANPA mengklik dari perangkat utama — gunakan layanan pemeriksa tautan publik (mis. Google Safe Browsing transparency report, urlscan.io) dan lihat tangkapan layarnya di sana.
- Halaman yang meniru Lynk.id/halaman penjualan user dan meminta transfer ke rekening berbeda adalah temuan P1 untuk kanal itu.

### 4. Grup & marketplace (konteks Indonesia)
- Di grup jual-beli properti dan komunitas lokal: pantau postingan yang memakai nama Rumah Syariah Jabodetabek / TB Pilar Utama oleh akun yang bukan milik user.
- Modus khas: "admin" palsu masuk ke calon pembeli lewat pesan pribadi. Bukti = tangkapan layar dari korban/anggota grup; kumpulkan, jangan berdebat dengan akun penipu.

## Prioritisasi risiko (dari versi asal, dilokalkan)

| Faktor | Bobot |
|---|---|
| Ada konten aktif, terutama formulir login / instruksi transfer | Tertinggi |
| Mengarah ke WhatsApp/rekening bukan milik user | Tertinggi |
| Kemiripan visual/nama sangat dekat dengan yang resmi | Tinggi |
| Terdaftar/dibuat baru-baru ini | Tinggi |
| Punya sertifikat SSL & MX aktif | Sedang |
| Hanya mirip nama, tanpa konten, tanpa kontak | Rendah — catat, pantau |

Prioritas tertinggi → jalur takedown hari yang sama + peringatan ke pelanggan lewat kanal resmi.

## Jalur respons & takedown

1. **Dokumentasikan dulu**: URL/ nama akun persis, tangkapan layar, waktu ditemukan (WIB), bukti kemiripan dan bukti arahan ke kontak penipu. Bukti yang hilang tidak bisa dipakai untuk laporan.
2. **Laporkan lewat jalur resmi platform**: fitur "laporkan peniruan merek/akun palsu" di Facebook/Instagram/TikTok/YouTube; untuk domain: abuse contact registrar dan penyedia hosting (dari data WHOIS publik), plus laporkan URL ke Google Safe Browsing.
3. **Peringatkan pelanggan** dari kanal resmi: satu pengumuman singkat berisi ciri penipu dan pengingat kanal resmi satu-satunya. Jangan menyebut detail yang membantu penipu memperbaiki tiruannya.
4. **Kerugian nyata** (ada korban transfer): naikkan lewat matriks eskalasi insiden; laporan kepolisian dan bank tujuan transfer adalah langkah user sebagai pemilik.
5. **Catat hasil takedown**: tanggal lapor, nomor laporan bila ada, tanggal turun/belum turun; yang belum turun dilaporkan ulang berkala.

## Ritme pemantauan

- Mingguan: pencarian nama merek di empat platform + pemeriksaan domain baru (Langkah kanal 1–2).
- Berbasis kejadian: setiap ada laporan pelanggan "kok nomornya beda?" atau promo aneh mengatasnamakan toko → pemeriksaan hari yang sama.
- Bulanan: tinjau ulang inventaris aset (akun baru, kanal baru) agar daftar pembanding tidak basi.

## Bedakan peniruan jahat dari penyebutan sah

Tidak semua kemunculan nama merek adalah penipuan, dan melaporkan yang sah membuang kredibilitas laporan user di mata platform:

- Pelanggan yang menyebut/menandai toko secara positif atau netral — BUKAN temuan.
- Penjual lain yang kebetulan bernama mirip tanpa mengkloning logo/klaim sebagai cabang resmi — catat sebagai risiko rendah, jangan dilaporkan sebagai penipuan tanpa bukti penyesatan.
- Akun parodi/komunitas yang jelas-jelas menyatakan bukan resmi — pantau saja.
- Yang dilaporkan: akun/domain yang MENGKLAIM menjadi user (nama + logo + klaim resmi) DAN mengarahkan transaksi ke kontak/rekening lain. Dua unsur ini bersama-sama adalah garis lapornya.

Bila ragu, klasifikasikan "pantau" dan periksa ulang pada ritme mingguan; eskalasi hanya saat unsur arahan transaksi muncul.

## Batas

- Pemantauan bersifat observasi publik: tidak menyusup ke grup tertutup dengan akun samaran, tidak membeli data bocoran, tidak memantau dark web, dan tidak menghubungi/mengancam akun terduga penipu.
- Jangan pernah mengklik tautan phishing dari perangkat/PC toko atau membuka lampirannya; pemeriksaan lewat layanan publik yang menampilkan pratinjau.
- Keputusan hukum (somasi, laporan polisi, sengketa merek) adalah wewenang user; skill ini berhenti di deteksi, bukti, dan laporan platform.
- Skill ini dokumen metodologi saja: tidak ada skrip pemindai, kunci API, atau aset dari repo asal yang dibundel di sini.
