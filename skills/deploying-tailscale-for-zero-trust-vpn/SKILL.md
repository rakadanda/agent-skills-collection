# Tailscale untuk Akses Zero Trust — Mesh WireGuard Berbasis Identitas

Membangun dan mengeraskan tailnet Tailscale (atau Headscale self-hosted) sebagai jalur akses zero trust: ACL berbasis identitas dan tag yang default-deny, Tailscale SSH menggantikan kunci SSH statis, subnet router/exit node yang dibatasi, Tailnet Lock, dan kedaluwarsa kunci. Untuk user skill ini langsung operasional: akses luar ke PilarBox (perangkat kasir STB Armbian headless di toko dan kelak di lokasi pelanggan) sudah diputuskan berjalan lewat Tailscale — skill ini adalah daftar periksa agar tailnet itu tidak berubah menjadi jaringan datar yang sekali jebol langsung membuka semua perangkat kasir.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `deploying-tailscale-for-zero-trust-vpn`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

**Pemetaan framework asal (frontmatter skill asal):** NIST CSF: PR.AA-01, PR.AA-05, PR.IR-01, GV.PO-01 · MITRE ATT&CK (konteks ancaman yang dicegah): T1133 (external remote services), T1078 (valid accounts), T1021 (remote services), T1572 (protocol tunneling). Selaras NIST SP 800-207 (zero trust) sebagai kerangka konseptual.

**Hasil audit statis atas skill asal (29 Nov 2026): POTONG — pola berbahaya ditemukan dan WAJIB dibuang.** Bukti baris di SKILL.md asal:
- Baris 82: `curl -fsSL https://tailscale.com/install.sh | sh` — piping skrip remote langsung ke shell; menurut metode audit-skills pola ini sendiri cukup untuk vonis TOLAK bila dibawa apa adanya.
- Baris 311–313: `wget` biner Headscale dari URL `releases/latest` lalu `chmod +x` dan dipindah ke `/usr/local/bin` — tanpa pin versi dan tanpa verifikasi checksum/tanda tangan.
- Contoh Docker Compose & Kubernetes di versi asal menaruh `TS_AUTHKEY=tskey-auth-xxxxx` sebagai teks polos di berkas manifes.
- Baris 260: `curl ifconfig.me` untuk verifikasi exit node — panggilan ke layanan pihak ketiga yang tidak perlu.

Seluruh pola di atas TIDAK dibawa ke adaptasi ini (lihat Pemotongan). Sisa metodologi asal — ACL, tag, SSH, Tailnet Lock — bersih dan defensif; skrip pendamping asal (klien API Tailscale baca-saja + pemeriksa status via subprocess daftar-argumen) tidak dibawa, sesuai kaidah adaptasi metodologi-saja.

## Pemotongan yang dilakukan

1. **Instalasi `curl | sh` dibuang.** Instalasi hanya lewat manajer paket resmi OS dengan repositori bertanda tangan (mis. repo APT Tailscale resmi + kunci GPG-nya), atau paket resmi yang diunduh manual lalu diverifikasi sebelum dipasang. Tidak ada piping remote-ke-shell dalam bentuk apa pun.
2. **Unduhan Headscale tanpa verifikasi dibuang.** Bila Headscale dipakai: pin ke versi rilis tertentu dan verifikasi checksum yang diterbitkan proyek sebelum biner dijalankan; jalur `latest` dilarang.
3. **Auth key teks polos di manifes dibuang.** Auth key adalah kredensial: disimpan di pengelola secret, bersifat ephemeral/sekali-pakai untuk otomasi, dan tidak pernah ditulis ke Compose/Kubernetes manifest atau repo.
4. **`curl ifconfig.me` dibuang** — verifikasi exit node cukup dari `tailscale status`/`tailscale netcheck` lokal.

## Prinsip yang mengikat

- **Default-deny adalah titik awal, bukan hasil akhir.** Tailnet baru dimulai dari ACL paling sempit: perangkat kasir hanya bisa dijangkau identitas admin, bukan sebaliknya.
- **Identitas menggantikan lokasi.** Akses ditentukan siapa (akun IdP) + perangkat apa (tag), bukan dari IP mana.
- **Tag dimiliki admin.** `tagOwners` hanya dipegang grup admin; perangkat tidak boleh menandai dirinya sendiri ke tag berprivilese.
- **Kunci kedaluwarsa.** Key expiry aktif untuk perangkat pengguna; pengecualian (server/PilarBox) memakai auth key terkelola dengan rotasi tercatat, bukan mematikan expiry diam-diam.
- **Tidak ada jalur bypass.** PilarBox tidak membuka port SSH/HTTP ke LAN/internet di luar tailnet; Tailscale adalah satu-satunya pintu remote.

## Kapan dipakai

- Menyiapkan tailnet baru untuk toko / armada PilarBox, atau meninjau tailnet yang sudah berjalan.
- Menambah perangkat, pengguna, subnet router, atau exit node baru.
- Audit berkala ACL (disarankan tiap ada perubahan personel atau penambahan lokasi pelanggan).

**Bukan untuk:** menggantikan segmentasi LAN di dalam toko (keduanya saling melengkapi — lihat skill segmentasi jaringan), atau mengekspos layanan publik ke internet (Funnel dinonaktifkan secara bawaan; layanan publik bukan jalur tailnet).

## Metode

### Langkah 1 — Fondasi tailnet

1. Masuk dengan IdP utama (akun Google/GitHub organisasi); aktifkan MFA di IdP — keamanan tailnet sekuat IdP-nya.
2. Aktifkan persetujuan perangkat (device authorization) agar node baru butuh persetujuan admin.
3. Aktifkan MagicDNS; nonaktifkan Funnel untuk semua anggota (`funnel:deny` via `nodeAttrs`).
4. Aktifkan Tailnet Lock bila jumlah perangkat sudah stabil, agar node baru wajib ditandatangani kunci tepercaya.

### Langkah 2 — Rancang tag & grup sebelum ACL

| Tag/Grup | Isi | Boleh menjangkau |
|---|---|---|
| `group:admin` | Akun pemilik/teknisi inti | Semua tag (SSH check) |
| `tag:kasir` | PilarBox di toko/pelanggan | Hanya layanan yang ia butuhkan (mis. update), tidak ke sesama kasir |
| `tag:server-toko` | Server lokal toko bila ada | `tag:kasir` pada port layanan saja |
| `group:kasir-pendamping` | Perangkat pendamping kasir | Aplikasi billing saja, bukan SSH |

Prinsip anti-datar: `tag:kasir` TIDAK boleh menjangkau `tag:kasir` lain — satu perangkat pelanggan jebol tidak boleh menjadi jembatan ke pelanggan lain.

### Langkah 3 — Tulis ACL default-deny

```jsonc
// Kerangka — isi grup/tag/port mengikuti rancangan Langkah 2
{
  "groups": { "group:admin": ["<akun-admin>"] },
  "tagOwners": {
    "tag:kasir": ["group:admin"],
    "tag:server-toko": ["group:admin"]
  },
  "acls": [
    { "action": "accept", "src": ["group:admin"], "dst": ["tag:kasir:*", "tag:server-toko:*"] },
    { "action": "accept", "src": ["tag:server-toko"], "dst": ["tag:kasir:443"] }
    // tidak ada aturan lain = semua sisanya ditolak
  ],
  "ssh": [
    { "action": "check", "src": ["group:admin"], "dst": ["tag:kasir", "tag:server-toko"], "users": ["autogroup:nonroot"] }
  ],
  "nodeAttrs": [
    { "target": ["autogroup:members"], "attr": ["funnel:deny"] }
  ]
}
```

Uji ACL dengan fitur uji kebijakan bawaan konsol sebelum menerapkan; simpan berkas policy di repo private sebagai riwayat perubahan.

### Langkah 4 — Daftarkan perangkat dengan aman

- Instal klien dari paket resmi OS (lihat Pemotongan #1); daftar interaktif lewat IdP untuk perangkat pengguna.
- Untuk PilarBox/headless: auth key **sekali pakai, berumur pendek, terikat tag `tag:kasir`**, dibuat sesaat sebelum provisioning dan dicabut sesudahnya; key tidak disimpan di image/perangkat.
- Beri nama perangkat yang bisa diaudit (mis. `pilarbox-<kode-lokasi>`); tolak/hapus node tak dikenal dari konsol.

### Langkah 5 — SSH, subnet router, exit node (seperlunya saja)

- **Tailscale SSH** (`--ssh`) menggantikan kunci SSH statis; aturan `check` mewajibkan autentikasi ulang berkala dan memberi jejak sesi.
- **Subnet router** hanya bila ada perangkat LAN yang tidak bisa memasang Tailscale; iklan rute (`--advertise-routes`) sempit per subnet, wajib persetujuan admin (`autoApprovers` hanya untuk grup admin), dan IP forwarding diaktifkan secara sadar sebagai perubahan sistem yang tercatat.
- **Exit node** hanya untuk kebutuhan eksplisit; bawaan = tidak ada exit node.

### Langkah 6 — Pantau & tinjau

- Berkala: `tailscale status` dan daftar perangkat di konsol — perangkat offline lama/asing dicabut.
- Log admin console ditinjau setelah setiap perubahan ACL; perubahan ACL tanpa catatan = temuan.
- Rotasi: auth key otomasi ephemeral; key expiry perangkat pengguna tetap aktif; Tailnet Lock signing key disimpan offline oleh pemilik.

## Diterapkan ke konteks user

- **PilarBox:** satu tailnet untuk armada; tiap lokasi pelanggan = tag sama, tanpa rute antar-PilarBox; akses teknisi hanya dari `group:admin` via Tailscale SSH mode `check`.
- **Superapp billing:** akses pemeliharaan server toko dari luar hanya via tailnet; tidak ada port-forward router toko untuk SSH/HTTP.
- **Headscale:** hanya dipertimbangkan bila ada kebutuhan self-host yang nyata; bila dipakai, ikuti Pemotongan #2 (pin versi + verifikasi checksum).

## Batas

- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel; tidak ada perintah instalasi piping-ke-shell dalam bentuk apa pun.
- Auth key/API key Tailscale adalah kredensial — tidak ditulis di dokumen ini, tidak diminta lewat chat; pengelolaannya lewat konsol/pengelola secret resmi.
- ACL di atas adalah kerangka; port dan grup nyata ditentukan dari inventaris perangkat user saat penerapan, bukan ditebak.
