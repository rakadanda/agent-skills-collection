# Segmentasi Jaringan dengan Zona Firewall — Menahan Gerakan Lateral

Merancang dan menerapkan segmentasi jaringan berbasis zona firewall + VLAN + ACL antar-zona dengan prinsip default-deny, agar satu perangkat yang jebol tidak bisa berjalan bebas ke seluruh jaringan. Untuk user, terjemahan praktisnya adalah jaringan TB Pilar Utama: pisahkan zona kasir/PilarBox dari zona staf, zona pelanggan/WiFi tamu, dan zona manajemen — supaya HP pelanggan yang terhubung WiFi toko tidak pernah bisa menjangkau perangkat kasir atau server billing, dan ransomware di satu PC staf tidak otomatis sampai ke data transaksi.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `implementing-network-segmentation-with-firewall-zones`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

**Pemetaan framework asal (frontmatter skill asal):** NIST CSF: PR.IR-01, DE.CM-01, ID.AM-03, PR.DS-02 · MITRE ATT&CK (konteks ancaman yang dicegah): T1046 (network service scanning), T1040 (network sniffing), T1557 (adversary-in-the-middle), T1071 (application layer protocol), T1021 (remote services). Konteks kepatuhan yang dirujuk versi asal: PCI DSS, HIPAA, NIST 800-53, arsitektur zero trust.

**Hasil audit statis atas skill asal (29 Nov 2026): AMAN.** SKILL.md asal bersih: tanpa `curl`/`wget`, tanpa `sudo`, tanpa obfuskasi, tanpa akses kredensial; isinya konfigurasi defensif (VLAN, aturan firewall, ACL) dan skrip validator konektivitas antar-zona milik sendiri. Skrip pendamping `scripts/agent.py` hanya membaca konfigurasi firewall dan menjalankan `iptables -L` (baca-saja, bentuk daftar-argumen). Pemotongan adaptasi: skrip asal TIDAK dibawa (metodologi saja); pengujian validasi aktif (probe port antar-zona) dibatasi tegas hanya untuk jaringan milik user sendiri.

## Prinsip yang mengikat

- **Default deny antar-zona.** Semua lalu lintas antar-zona ditolak; yang dibuka adalah daftar eksplisit aliran sah yang terdokumentasi — bukan sebaliknya.
- **Segmentasi mengikuti sensitivitas data**, bukan kenyamanan kabel: yang memproses uang/data pelanggan dipisah paling ketat.
- **Intra-zona juga dikendalikan.** Berada di zona yang sama bukan izin bebas; gerakan lateral di dalam zona server/kasir tetap dibatasi seperlunya.
- **Zona manajemen hanya lewat jump host.** Antarmuka admin router/switch/server tidak bisa dijangkau langsung dari zona pengguna.
- **Peta dulu, blokir kemudian.** Aturan ditulis dari peta aliran nyata; memblokir tanpa peta = memutus operasional toko dan melatih orang untuk mematikan firewall.

## Kapan dipakai

- Merancang ulang jaringan toko/kantor yang masih datar (semua perangkat satu subnet).
- Menambah zona baru: WiFi tamu, perangkat IoT/CCTV, lokasi pelanggan PilarBox.
- Menyiapkan isolasi setara "CDE" untuk sistem yang memproses pembayaran/data sensitif.
- Audit berkala: memvalidasi bahwa aturan yang berlaku masih sesuai peta aliran yang disetujui.

**Bukan untuk:** akses remote antar-lokasi (itu wilayah tailnet/VPN — skill Tailscale pasangannya; segmentasi mengatur di dalam lokasi, tailnet mengatur antar-lokasi), atau deteksi intrusi (IDS/Suricata adalah lapisan deteksi di atas segmentasi).

## Metode

### Langkah 0 — Inventaris & peta aliran

1. Daftar semua aset: perangkat, pemilik, fungsi, data yang disentuh.
2. Petakan aliran sah yang benar-benar dibutuhkan (siapa bicara ke siapa, port apa) — dari observasi lalu lintas/NetFlow bila tersedia, atau dari wawancara operasional + uji bertahap.
3. Tetapkan zona. Model zona versi asal, diterjemahkan ke skala toko:

| Zona | Isi contoh (konteks user) | Kebijakan bawaan |
|---|---|---|
| Internet | Hilir publik | Tolak semua inbound yang tidak diminta |
| Tamu | WiFi pelanggan toko | Internet saja; NOL akses ke zona internal |
| Pengguna | PC/HP staf, printer umum | Ke zona layanan hanya aplikasi yang perlu |
| Layanan/Kasir | PilarBox, server billing, PC kasir | ACL ketat; admin hanya dari zona manajemen |
| Data/Pembayaran | Sistem berisi data transaksi & pembayaran | Isolasi terketat; hanya aliran aplikasi bernama |
| Manajemen | Router, switch, antarmuka admin | Hanya dari jump host admin |
| IoT | CCTV, perangkat pintar | Keluar seperlunya; tidak menjangkau zona lain |

### Langkah 1 — Terapkan VLAN & cegah lompatan VLAN

- Satu VLAN per zona di switch terkelola (802.1Q); trunk ke firewall hanya membawa VLAN yang disetujui.
- VLAN native trunk diganti ke VLAN tak terpakai; port tak terpakai dimatikan dan dimasukkan VLAN mati.
- Port akses dikunci ke VLAN-nya (`switchport mode access`, nonegotiate) untuk mencegah VLAN hopping.

### Langkah 2 — Tulis kebijakan antar-zona di firewall

Urutan penulisan aturan (deny eksplisit di akhir, semua penolakan dicatat log-nya):
1. Manajemen → zona lain: hanya dari jump host, hanya protokol admin (SSH/dll.), hanya akun admin.
2. Pengguna → Layanan/Kasir: hanya aplikasi bisnis yang dipetakan (mis. HTTPS ke aplikasi billing), dari host yang berhak.
3. Layanan → Data/Pembayaran: hanya pasangan host + port persis yang dibutuhkan aplikasi.
4. Tamu → semua zona internal: TOLAK eksplisit + log.
5. Antar-zona lain yang tidak dipetakan: TOLAK.
6. Aturan terakhir: deny-all + log.

Terapkan bertahap per zona dengan jendela perubahan tercatat: aktifkan log dulu (mode pantau) untuk menangkap aliran sah yang terlewat, baru tegakkan penolakan.

### Langkah 3 — Tambahkan ACL lapis-3 seperlunya

Di router/L3 switch, ACL antar-VLAN menjadi lapis kedua untuk aliran paling sensitif (contoh pola: zona pengguna hanya boleh TCP 443 ke subnet layanan; zona pembayaran hanya menerima dari host aplikasi bernama + SSH dari jump host; sisanya `deny ... log`).

### Langkah 4 — Validasi dari kedua arah

Uji matriks konektivitas terhadap peta: aliran yang HARUS tertolak benar-benar tertolak (Tamu→Kasir, Pengguna→Pembayaran, Tamu→Manajemen), dan aliran yang HARUS terbuka benar-benar terbuka (Pengguna→aplikasi billing, Manajemen→perangkat via jump host). Setiap FAIL adalah temuan: perbaiki aturan atau perbaiki peta — jangan keduanya dibiarkan.

**Batas uji:** probing hanya pada jaringan milik/dikelola user, pada jendela yang disepakati, dengan perkakas uji konektivitas biasa (bukan eksploitasi).

### Langkah 5 — Pantau & tinjau berkala

- Tinjau log penolakan antar-zona secara berkala: lonjakan penolakan bisa berarti salah konfigurasi ATAU aktivitas pemindaian dari dalam.
- Setiap perangkat/zona baru wajib memperbarui peta aliran dan matriks uji sebelum dinyatakan selesai.
- Validasi ulang menyeluruh disarankan tiap kuartal atau setelah perubahan topologi besar.

## Diterapkan ke konteks user

- **TB Pilar Utama:** urutan nilai tertinggi = (1) pisahkan WiFi tamu dari semua internal, (2) taruh PilarBox + PC kasir di zona layanan sendiri, (3) kunci antarmuka admin router ke zona manajemen. Tiga langkah ini menutup sebagian besar risiko jaringan toko tanpa mengganti seluruh perangkat.
- **PilarBox di lokasi pelanggan:** perangkat kasir diperlakukan sebagai penghuni zona layanan di jaringan pelanggan — ia tidak butuh menjangkau jaringan pelanggan, dan akses masuknya hanya via tailnet (lihat skill Tailscale), bukan via LAN pelanggan.
- **Superapp billing multi-kasir:** sinkronisasi PC+HP kasir berjalan di dalam zona layanan; HP pribadi staf di zona pengguna tidak otomatis ikut masuk.

## Batas

- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel di sini; contoh konfigurasi vendor (Palo Alto/Cisco di versi asal) diterjemahkan menjadi pola aturan, bukan salinan perintah siap tempel — sintaks persis mengikuti perangkat nyata user saat penerapan.
- Pengujian konektivitas hanya pada jaringan milik user; jangan memakai matriks uji ini pada jaringan pihak ketiga.
- Segmentasi menahan penyebaran, bukan mencegah jebolnya perangkat pertama — tetap perlu hardening perangkat dan pemantauan.
