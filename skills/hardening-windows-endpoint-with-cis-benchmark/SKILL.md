# Hardening Endpoint Windows Berbasis CIS — untuk PC Standalone

Daftar periksa hardening Windows yang dipadatkan dari CIS Benchmark untuk kenyataan user: PC kasir TB Pilar Utama dan PC kerja adalah mesin STANDALONE (bukan domain Active Directory, tidak ada GPO server, tidak ada CIS-CAT berbayar). Yang diambil dari versi asal adalah substansi kontrol Level 1 (L1) — profil praktis berdampak kecil ke operasional — yang bisa diterapkan lewat setelan lokal Windows/LGPO, dikerjakan bertahap dengan uji aplikasi toko (SID Retail Pro, printer, scanner) di setiap tahap. Level 2 hanya untuk mesin yang memegang data paling sensitif, dan hanya kontrol terpilih. Urutan emas: cadangkan dulu, ubah sedikit, uji alur kasir, baru lanjut.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `hardening-windows-endpoint-with-cis-benchmark`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF — PR.PS-01, PR.PS-02, DE.CM-01, PR.IR-01; MITRE ATT&CK (teknik yang dimitigasi) — T1055 (Process Injection), T1547 (Boot or Logon Autostart), T1059 (Command and Scripting Interpreter), T1036 (Masquerading). Bagian asal yang DIPOTONG: impor GPO lewat domain/OU, CIS-CAT Pro (berlisensi), penjadwalan pemindaian otomatis lewat scheduled task/SCCM, dan seluruh asumsi armada enterprise — diganti penerapan lokal per mesin + catatan pengecualian sederhana.

## Sebelum mulai (wajib)

1. **Cadangkan**: buat restore point dan cadangkan data kerja (terutama database & backup SID) ke tempat terpisah. Hardening yang mengunci pemiliknya sendiri lebih buruk daripada tidak hardening.
2. **Pastikan ada jalan masuk cadangan**: akun admin lokal kedua yang kata sandinya disimpan user di tempat aman — untuk berjaga bila satu setelan mengunci akun utama.
3. **Kerjakan di luar jam toko**, satu kategori per sesi, dan catat setiap perubahan (tanggal, setelan, nilai lama → baru) agar bisa dibalikkan satu per satu.

## Kategori kontrol L1 yang diterapkan (inti dari versi asal)

### 1. Kebijakan akun & kata sandi (CIS Bagian 1)
- Panjang kata sandi minimum 14 karakter; kompleksitas aktif.
- Simpan kata sandi dengan enkripsi yang bisa dibalikkan: NONAKTIF.
- Penguncian akun: kunci setelah 5 percobaan gagal, durasi kunci 15 menit, penghitung direset setelah 15 menit. (Pasangan langsung dari deteksi brute force: penguncian inilah yang membuat tebakan kredensial mahal.)

### 2. Kebijakan audit (CIS Bagian 17) — bahan bakar deteksi
Tanpa audit yang menyala, log yang diburu skill deteksi/perburuan tidak akan ada. Aktifkan (Berhasil + Gagal bila relevan):
- Validasi kredensial; Logon/Logoff (keberhasilan dan kegagalan — sumber Event 4624/4625).
- Pembuatan proses (dengan baris perintah bila memungkinkan).
- Manajemen grup keamanan & akun.
- Akses penyimpanan lepasan (USB) — keberhasilan dan kegagalan.
Pastikan ukuran log Security cukup besar agar tidak tertimpa dalam hitungan hari.

### 3. Opsi keamanan (CIS Bagian 2.3)
- UAC: semua admin berjalan dalam Admin Approval Mode; jangan matikan UAC demi kemudahan aplikasi — atasi aplikasi yang minta admin penuh per kasus, bukan global.
- Logon interaktif: jangan tampilkan nama pengguna terakhir; batas tidak aktif mesin 900 detik (kunci otomatis) — untuk PC kasir, sesuaikan dengan ritme toko dan catat sebagai pengecualian bila diubah.
- Akses jaringan: larang enumerasi anonim atas akun SAM.
- Autentikasi LAN Manager: hanya respons NTLMv2, tolak LM & NTLM lama.

### 4. Windows Firewall (CIS Bagian 9)
- Firewall AKTIF di semua profil (Domain/Private/Public), koneksi masuk bawaan = blokir.
- Buka port masuk hanya untuk yang benar-benar dipakai dan catat alasannya (mis. berbagi printer/aplikasi toko di LAN). RDP tidak dibuka ke internet — akses jarak jauh lewat VPN/Tailscale saja.

### 5. Kebersihan permukaan serangan (turunan L1/L2 terpilih)
- Nonaktifkan layanan & fitur yang tidak dipakai (terutama Remote Desktop bila tidak digunakan, AutoRun/AutoPlay untuk media lepasan).
- Microsoft Defender aktif, definisi terbarui, perlindungan real-time menyala; jangan memasang dua antivirus real-time bersamaan.
- Pembaruan Windows otomatis aktif; peramban dan aplikasi toko diperbarui berkala.
- Enkripsi disk (BitLocker bila edisi Windows mendukung) untuk PC yang menyimpan database toko — dicatat sebagai target, bukan langkah paksa bila edisi tidak mendukung.
- Akun harian kasir = akun standar, BUKAN admin. Admin hanya untuk pemasangan/perawatan.

## Penerapan bertahap (pengganti uji OU percontohan versi asal)

1. **Tahap A (aman)**: audit policy + ukuran log + firewall periksa — dampak operasional nyaris nol.
2. **Tahap B**: kebijakan kata sandi & penguncian — terapkan, lalu uji login semua pengguna mesin itu di tempat.
3. **Tahap C**: opsi keamanan & kunci otomatis — uji alur kasir penuh (buka aplikasi, transaksi uji, cetak struk) sebelum ditinggal.
4. **Tahap D**: permukaan serangan (layanan, AutoRun, akun standar kasir) — satu perubahan, satu uji.
Setiap tahap: bila alur toko rusak, balikkan perubahan terakhir dari catatan, bukan menebak-nebak.

## Pengecualian & kontrol pengganti (dipertahankan dari versi asal)

Kontrol yang tidak bisa diterapkan dicatat, bukan diam-diam dilewati:

```
Kontrol: <nama/nomor CIS>
Tidak diterapkan karena: <alasan bisnis nyata>
Kontrol pengganti: <yang menutup risiko yang sama dengan cara lain>
Tanggal tinjau ulang: <maks. 3 bulan>
Disetujui: user (pemilik)
```

Contoh lokal yang sah: batas kunci otomatis diperpanjang di PC kasir karena kasir bolak-balik melayani — kontrol pengganti: PC di area yang hanya diakses karyawan + kebiasaan kunci manual saat meninggalkan meja.

## Pemeliharaan

- Bulanan: periksa cepat — firewall masih aktif, Defender terbarui, audit masih menyala, tidak ada akun admin baru yang tidak dikenal, log tidak penuh.
- Setiap ada perubahan besar (Windows feature update, ganti aplikasi toko): cek ulang Tahap A–B karena pembaruan besar bisa mengembalikan setelan ke bawaan.
- Skor kepatuhan formal CIS tidak dikejar; yang dikejar: kontrol inti di atas terpasang, terbukti tidak merusak operasional, dan tercatat pengecualiannya.

## Batas

- Hanya untuk mesin milik user. Penerapan setelan dilakukan user atau dengan persetujuan user per tahap — skill ini tidak memberi Muse wewenang mengubah konfigurasi PC toko secara diam-diam.
- Jangan menerapkan profil Level 2 penuh ke PC kasir: pembatasan L2 (RDP, AutoPlay, audit berat) berisiko merusak alur toko; L2 hanya kontrol terpilih dengan uji.
- Hardening mengurangi permukaan serangan, bukan membuatnya kebal: tetap perlu cadangan yang teruji, deteksi log, dan matriks eskalasi bila insiden terjadi.
- Skill ini dokumen metodologi saja: tidak ada berkas GPO, skrip pemeriksa, atau aset dari repo asal yang dibundel di sini.
