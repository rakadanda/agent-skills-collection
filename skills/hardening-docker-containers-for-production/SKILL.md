# Hardening Kontainer Docker untuk Produksi — CIS Docker Benchmark

Mengeraskan Dockerfile, image, dan pengaturan runtime kontainer mengikuti CIS Docker Benchmark: pengguna non-root, capability dibuang, root filesystem baca-saja, profil seccomp/AppArmor, build multi-stage minimal, dan batas sumber daya — divalidasi dengan docker-bench-security, Hadolint, dan Dockle. Untuk user, skill ini adalah bekal programmer Muse setiap kali layanan dikontainerkan (mis. layanan pendukung superapp billing, perkakas CI, atau eksperimen server ringan) — dengan catatan jujur: PilarBox sengaja TIDAK memakai Docker di STB B860H v1 (RAM 1GB, jalur binary tunggal Go + SQLite), jadi skill ini untuk host yang memang sanggup menjalankan Docker, bukan dipaksakan ke PilarBox.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `hardening-docker-containers-for-production`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

**Pemetaan framework asal (frontmatter skill asal):** acuan utama CIS Docker Benchmark v1.8.0 · NIST CSF: PR.PS-01, PR.IR-01, ID.AM-08, DE.CM-01 · MITRE ATT&CK (konteks ancaman yang dicegah): T1610 (deploy container), T1611 (escape to host), T1609 (container administration command), T1525 (implant internal image), T1068 (privilege escalation).

**Hasil audit statis atas skill asal (29 Nov 2026): AMAN.** SKILL.md asal tidak memuat piping remote-ke-shell, obfuskasi, atau akses kredensial; satu-satunya `curl` adalah health-check ke `localhost:8080` di dalam kontainer, dan aturan auditd di dalamnya adalah aturan *pemantauan* berkas Docker (bukan persistensi muatan). Skrip pendamping (`scripts/agent.py`, `scripts/process.py`) hanya menjalankan `docker ps/inspect` berbentuk daftar-argumen untuk audit dan menulis laporan. Pemotongan adaptasi: skrip asal TIDAK dibawa (metodologi saja); seksi Docker Content Trust/Notary dipersingkat karena jalur Notary lama sudah tidak jadi arus utama — verifikasi image diarahkan ke penandatanganan modern (mis. cosign) bila dibutuhkan.

## Prinsip yang mengikat

- **Least privilege:** kontainer berjalan sebagai non-root, capability dibuang semua lalu ditambah seperlunya saja.
- **Immutability:** root filesystem baca-saja; yang perlu ditulis hanya tmpfs/volume spesifik.
- **Minimalisme:** base image sekecil mungkin (distroless/slim), build multi-stage, digest image dikunci.
- **Isolasi:** seccomp + AppArmor/SELinux aktif, `no-new-privileges`, batas PID/memori/CPU selalu dipasang.
- **Socket Docker adalah kunci kerajaan:** jangan pernah me-mount `/var/run/docker.sock` ke kontainer aplikasi.

## Kapan dipakai

- Sebelum image/layanan apa pun dinyatakan siap produksi.
- Saat meninjau Dockerfile atau `docker run`/Compose warisan yang belum pernah diaudit.
- Sebagai daftar periksa rilis berkala: lint Dockerfile (Hadolint) + lint image (Dockle) + bench host (docker-bench-security).

**Bukan untuk:** konfigurasi daemon secara mendalam saja (skill asal memisahkannya ke skill daemon tersendiri), orkestrasi Kubernetes (PSS/RBAC wilayahnya sendiri), atau pemindaian kerentanan image (wilayah Trivy/Grype — pelengkap, bukan pengganti hardening).

## Metode

### Langkah 1 — Keraskan Dockerfile

- Kunci base image ke digest (`image:tag@sha256:...`), bukan tag melayang.
- Build multi-stage: tahap build membawa toolchain; tahap produksi hanya membawa artefak jadi.
- Base produksi minimal (distroless/slim); jangan membawa shell, package manager, atau compiler ke image akhir.
- Akhiri dengan `USER <uid-non-root>` (mis. 65534) — kontainer tidak boleh berjalan sebagai root.
- Jangan menaruh rahasia di layer image/`ENV`; rahasia disuntik saat runtime.

### Langkah 2 — Keraskan runtime

Pola bendera wajib saat menjalankan kontainer produksi:

```bash
docker run -d --name <app> \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=100m \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \        # hanya bila benar-benar perlu bind port <1024
  --security-opt no-new-privileges:true \
  --security-opt seccomp=<profil-seccomp> \
  --security-opt apparmor=docker-default \
  --pids-limit 100 --memory 512m --memory-swap 512m --cpus 1.0 \
  --user 65534:65534 \
  --restart on-failure:3 \
  --health-cmd "<perintah cek kesehatan lokal>" --health-interval 30s \
  <image>@<digest>
```

Sesuaikan angka batas dengan profil beban nyata layanan; yang tidak boleh dinegosiasi: `--read-only`, `--cap-drop ALL`, `no-new-privileges`, dan pengguna non-root.

### Langkah 3 — Keraskan daemon & host (rujukan CIS)

- `daemon.json`: matikan inter-container communication bila tidak perlu (`icc: false`), batasi log (`max-size`/`max-file`), aktifkan `live-restore` dan `no-new-privileges`, nonaktifkan userland-proxy bila memungkinkan.
- Akses API daemon hanya lokal atau via TLS terverifikasi; jangan membuka port daemon ke jaringan tanpa TLS.
- Batasi siapa yang boleh mengakses socket Docker (keanggotaan grup `docker` setara root — perlakukan seperti itu).
- Aktifkan aturan audit host (auditd) yang *mengawasi* berkas/daemon Docker untuk kebutuhan forensik.

### Langkah 4 — Validasi

```bash
hadolint Dockerfile          # lint Dockerfile
dockle <image>               # lint image hasil build
docker ps -q | xargs docker inspect --format '{{.Id}}: User={{.Config.User}}'  # pastikan tak ada root
```

Ditambah docker-bench-security pada host untuk skor CIS menyeluruh. Temuan divalidasi ulang setelah perbaikan; catat kontrol yang sengaja dikecualikan beserta alasannya.

### Peta kontrol kunci (dari versi asal)

| Kontrol | Implementasi | Seksi CIS |
|---|---|---|
| Pengguna non-root | Instruksi `USER` di Dockerfile | 4.1 |
| Rootfs baca-saja | `--read-only` | 5.12 |
| Buang capability | `--cap-drop ALL` | 5.3 |
| Batas sumber daya | `--memory`, `--cpus`, `--pids-limit` | 5.10 |
| Tanpa privilese baru | `--security-opt no-new-privileges` | 5.25 |
| Integritas image | Digest terkunci + penandatanganan | 4.5 |
| TLS daemon | Konfigurasi TLS `daemon.json` | 2.6 |
| Audit host | Aturan auditd atas berkas Docker | 1.1 |

## Diterapkan ke konteks user

- **Superapp billing:** bila suatu saat layanan pendukung (bukan jalur PilarBox) dikontainerkan di VPS/host toko, daftar periksa ini adalah gerbang rilisnya — terutama non-root, rootfs baca-saja, dan larangan mount socket Docker.
- **CI:** Hadolint + Dockle murah dijalankan di pipeline; jadikan pemblokir merge untuk temuan fatal (berjalan sebagai root, rahasia di layer).
- **PilarBox:** TIDAK berlaku — keputusan produk yang sudah dikunci adalah binary tunggal tanpa Docker di B860H v1; jangan mengusulkan migrasi ke Docker demi skill ini.

## Batas

- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel di sini.
- Angka versi (CIS Docker v1.8.0, Docker Engine, kernel) berasal dari skill asal — verifikasi versi terkini saat menerapkan.
- Hardening mengurangi permukaan serangan, bukan jaminan bebas lolos: kontainer yang lolos bench tetap perlu pemindaian kerentanan dan pemantauan runtime.
