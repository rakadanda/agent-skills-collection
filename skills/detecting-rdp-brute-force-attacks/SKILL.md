# Deteksi Brute Force RDP & Tebakan Kredensial — dari Log Login Windows

Metode deteksi murni (blue team) untuk serangan tebakan kredensial terhadap aset sendiri: membaca Windows Security Event Log untuk pola login gagal (Event ID 4625) dan mengkorelasikannya dengan login berhasil (Event ID 4624), sehingga terlihat apakah sebuah serangan brute force/password spraying sedang terjadi — dan yang lebih penting, apakah ada yang BERHASIL masuk. Dibingkai sepenuhnya sebagai deteksi: skill ini tidak memuat cara melakukan brute force, dan konteksnya adalah PC toko serta VM/perangkat Windows milik user sendiri — termasuk menilai apakah membuka akses jarak jauh (RDP) ke PC kasir sebanding dengan risikonya.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `detecting-rdp-brute-force-attacks`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF — DE.CM-01, DE.AE-02, DE.AE-06, ID.RA-05; MITRE ATT&CK — T1021.001 (Remote Desktop Protocol), T1110.001 (Password Guessing), T1110.003 (Password Spraying), T1078 (Valid Accounts). Catatan pemilihan: domain threat-detection di repo asal juga memuat skill deteksi golden ticket, pass-the-ticket, dan credential dumping; skill ini dipilih karena paling detektif/defensif dan paling relevan untuk aset user — ketiga teknik AD-enterprise itu tidak diadaptasi.

## Sinyal yang dicari (inti deteksi)

| Event ID | Arti | Yang diperhatikan |
|---|---|---|
| 4625 | Login gagal | Logon Type 10 (RemoteInteractive/RDP) dan Type 3 (jaringan/NLA); nama akun yang disasar; IP sumber; kode sub-status kegagalan |
| 4624 | Login berhasil | Login berhasil dari IP yang sama SETELAH rentetan 4625 = indikator kompromi terkuat |
| 4776 | Validasi kredensial (NTLM) | Pola kegagalan beruntun untuk akun yang sama dari satu workstation sumber |

Kode sub-status 4625 yang berguna: `0xC000006A` = kata sandi salah (akun ada, sandi ditebak), `0xC0000064` = nama akun tidak ada (penyerang menebak nama akun juga), `0xC0000071` = kata sandi kedaluwarsa, `0xC0000234` = akun terkunci.

## Pola serangan yang dibedakan

1. **Brute force satu akun**: banyak 4625 untuk SATU nama akun dari satu IP dalam jendela waktu pendek.
2. **Password spraying**: sedikit kegagalan untuk BANYAK nama akun dari satu IP — menghindari penguncian akun, jadi ambang per-akun tidak akan menangkapnya; yang dihitung adalah total per IP.
3. **Credential stuffing**: kegagalan tersebar menengah pada banyak akun dari banyak IP, sering menargetkan pasangan kredensial bocoran — terlihat sebagai kenaikan garis dasar 4625 yang tidak wajar.
4. **Kompromi terkonfirmasi**: pola 1–3 diikuti 4624 berhasil dari IP/akun yang sama. Ini bukan lagi "percobaan" — eskalasi P1/P2 lewat matriks eskalasi insiden.

Ambang awal yang wajar untuk aset kecil (sesuaikan dengan garis dasar nyata): ≥ 20 kegagalan dari satu IP dalam 10 menit = selidiki; ≥ 5 nama akun berbeda disasar satu IP dalam 1 jam = pola spraying; 4624 berhasil apa pun setelah ≥ 10 kegagalan dari IP yang sama = anggap kompromi sampai terbukti sebaliknya.

## Alur pemeriksaan

1. **Amankan log dulu.** Ekspor Security Event Log (Event Viewer → Save, atau ekspor EVTX) ke tempat aman sebelum log tertimpa rotasi. Pemeriksaan dilakukan pada SALINAN log, bukan dengan mengubah log asli.
2. **Saring 4625** dengan Logon Type 10 dan 3 untuk rentang waktu yang diperiksa. Catat: total kegagalan, IP sumber teratas, akun yang disasar, sebaran jam.
3. **Hitung pola**: kegagalan per IP per jendela waktu; jumlah akun unik per IP (uji spraying); kode sub-status dominan (membedakan tebakan sandi vs tebakan nama akun).
4. **Korelasikan 4624**: untuk setiap IP/akun mencurigakan, cari login berhasil sesudahnya — dari IP yang sama, akun yang sama, atau jam yang janggal (mis. tengah malam di PC toko yang tutup).
5. **Konteks sah**: singkirkan penjelasan wajar — user sendiri salah ketik dari perangkat dikenal, layanan terjadwal dengan kredensial kedaluwarsa, pemindaian jaringan internal yang sah. IP dan perangkat yang dikenal dicatat sebagai garis dasar.
6. **Vonis & laporan** dalam format di bawah; kompromi terkonfirmasi langsung dieskalasi, bukan berhenti sebagai laporan deteksi.

## Format laporan deteksi

```
Aset: <nama PC/perangkat>
Rentang log: <dari–sampai, WIB>
Total 4625: <n>  | IP sumber unik: <n>
IP penyerang teratas: <IP — jumlah kegagalan — akun disasar>
Pola: Brute force / Spraying / Stuffing / Belum jelas
Login berhasil sesudah serangan: Ya (<akun, waktu, IP>) / Tidak ditemukan
Kode sub-status dominan: <kode + arti>
Vonis: Percobaan saja / Kompromi terkonfirmasi / Positif palsu
Tindak lanjut: <lihat daftar respons>
```

## Respons bila terdeteksi (defensif, aset sendiri)

- Percobaan saja: pastikan RDP tidak terekspos langsung ke internet (matikan port forwarding; akses jarak jauh hanya lewat VPN/Tailscale), aktifkan penguncian akun, aktifkan NLA, dan pantau pengulangan.
- Kompromi terkonfirmasi: putuskan sesi asing, ganti kata sandi akun terdampak DARI perangkat bersih (langkah user), periksa akun baru/persistensi yang mungkin ditanam, dan jalankan alur eskalasi insiden dari awal.
- Jangka panjang: matikan RDP bila tidak benar-benar dipakai; kata sandi unik + MFA untuk akses jarak jauh apa pun; audit log login dijadikan pemeriksaan berkala, bukan hanya saat insiden.

## Membedakan dari kebisingan yang sah

Tidak semua rentetan 4625 adalah serangan. Penyebab jinak yang paling sering di lingkungan kecil:

- User/kasir sendiri salah kata sandi berulang dari perangkat yang dikenal — cocokkan IP/perangkat dengan garis dasar.
- Layanan atau tugas terjadwal yang kredensialnya kedaluwarsa dan terus mencoba — polanya teratur, akunnya akun layanan yang dikenal, sumbernya internal.
- Pemindaian internal yang sah (pemindai kerentanan milik sendiri) — hanya bila memang pernah dipasang dan dijadwalkan.

Aturan praktis: sumber EKSTERNAL + akun yang disasar banyak/berganti + jam di luar operasional = perlakukan sebagai serangan sampai konteks membuktikan sebaliknya. Sumber internal yang dikenal + satu akun + pola teratur = selidiki sebagai kesalahan konfigurasi dulu.

## Pemeriksaan berkala (bukan hanya saat insiden)

- Mingguan (5 menit): hitung total 4625 minggu ini vs minggu lalu; lonjakan tanpa penjelasan = pemeriksaan penuh.
- Bulanan: tinjau daftar IP sumber eksternal yang pernah muncul dan daftar akun yang paling sering disasar; perbarui garis dasar.
- Setiap ada perubahan akses jarak jauh (mengaktifkan RDP, mengganti router, menambah port forwarding): pemeriksaan penuh dalam 7 hari pertama sesudahnya — masa paparan baru adalah masa paling berisiko.

## Batas

- Hanya log dari perangkat milik/dikelola user. Tidak ada pengujian kredensial, pemindaian, atau "balas memeriksa" IP penyerang — IP sumber hanya dicatat sebagai indikator.
- Skill ini deteksi dan respons defensif saja; tidak memuat teknik melakukan brute force, spraying, atau bypass NLA.
- Event Log bisa dimatikan/dibersihkan penyerang yang sudah masuk; tidak adanya 4625 bukan bukti tidak ada serangan — nyatakan keterbatasan itu di laporan.
- Skill ini dokumen metodologi saja: tidak ada skrip parser atau aset dari repo asal yang dibundel di sini; pemeriksaan log dilakukan dengan perkakas standar (Event Viewer/ekspor EVTX) atas persetujuan user.
- Pasangan tetap skill ini: matriks eskalasi insiden (untuk vonis kompromi) dan hardening endpoint (untuk menutup paparan RDP sesudahnya). Deteksi tanpa dua tindak lanjut itu hanya menghasilkan laporan, bukan keamanan.
