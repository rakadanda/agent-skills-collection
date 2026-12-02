# Mengamankan GitHub Actions — Anti Serangan Rantai Pasok CI/CD

Mengeraskan workflow GitHub Actions terhadap serangan rantai pasok, pencurian kredensial, dan eskalasi privilese: pin action ke digest SHA, perkecil izin `GITHUB_TOKEN`, cegah injeksi skrip dari ekspresi workflow, amankan penanganan PR dari fork, dan kunci perubahan workflow di balik CODEOWNERS. Untuk user ini skill prioritas langsung: repo private superapp billing TB Pilar Utama (`rakadanda/tb-pilar-utama`) dan repo operasional lain hidup di GitHub — satu action pihak ketiga yang tag-nya dibajak atau satu ekspresi `${{ }}` yang disuntik judul PR bisa membocorkan secret deploy dan mengkompromikan rilis aplikasi toko.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `securing-github-actions-workflows`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

**Pemetaan framework asal (frontmatter skill asal):** NIST CSF: PR.PS-01, GV.SC-07, ID.IM-04, PR.PS-04 · MITRE ATT&CK (konteks ancaman yang dicegah): T1195 (supply chain compromise), T1554, T1059.004, T1068, T1548.

**Hasil audit statis atas skill asal (29 Nov 2026): AMAN.** SKILL.md asal bersih total: tanpa `curl`/`wget`, tanpa `sudo`, tanpa obfuskasi, tanpa pola eksfiltrasi — justru isinya mengajarkan cara *mencegah* kebocoran secret. Skrip pendamping (`scripts/agent.py`, `scripts/process.py`) adalah parser YAML baca-saja atas berkas workflow yang menulis laporan audit. Pemotongan adaptasi: skrip asal TIDAK dibawa (metodologi saja); tidak ada bagian berbahaya yang perlu dibuang dari isi metodologinya.

## Prinsip yang mengikat

- **Tag itu bisa dipindah; SHA tidak.** Semua `uses:` wajib menunjuk commit SHA penuh, dengan komentar versi di sebelahnya agar terbaca manusia.
- **Token mulai dari nol.** `permissions: {}` di level workflow, lalu tiap job menambah hanya izin yang dibuktikan perlu.
- **Input tak tepercaya tidak pernah masuk `run:` secara langsung.** Judul PR, nama branch, pesan commit, dan isi issue adalah data penyerang bila repo menerima kontribusi luar.
- **Perubahan workflow = perubahan keamanan.** Berkas di `.github/workflows/` wajib ditinjau pemilik kode (CODEOWNERS) seperti perubahan auth.
- **Secret tidak dicetak, tidak diteruskan ke fork, dan aksesnya tercatat.** Deploy produksi lewat environment protection bergerbang persetujuan.

## Kapan dipakai

- Saat membuat/meninjau workflow apa pun yang memegang secret, men-deploy, atau berjalan dengan izin tulis.
- Audit berkala repo aktif (terutama sebelum rilis PilarBox/superapp dan setelah menambah action pihak ketiga baru).
- Setelah insiden rantai pasok publik (action populer dibajak) — inventarisasi paparan repo sendiri.

**Bukan untuk:** platform CI/CD lain (GitLab CI/Jenkins punya skill sendiri), pemindaian kerentanan aplikasi (SAST/DAST), atau deteksi secret di kode (wilayah Gitleaks — pelengkap skill ini).

## Metode

### Langkah 1 — Pin semua action ke SHA + Dependabot

```yaml
# DILARANG: tag bisa ditimpa penyerang
- uses: actions/checkout@v4

# WAJIB: SHA penuh + komentar versi
- uses: actions/checkout@<sha-penuh>  # vX.Y.Z
```

Pasang Dependabot ekosistem `github-actions` (jadwal mingguan) agar pin SHA tetap menerima pembaruan keamanan — pin tanpa Dependabot membusuk menjadi risiko lain.

### Langkah 2 — Perkecil izin GITHUB_TOKEN

```yaml
permissions: {}            # bawaan workflow: tanpa izin
jobs:
  build:
    permissions:
      contents: read       # hanya yang perlu
  deploy:
    permissions:
      contents: read
      deployments: write
      id-token: write      # hanya untuk auth cloud via OIDC
```

Di pengaturan repo/organisasi: izin bawaan workflow = baca saja, dan JANGAN izinkan Actions membuat/menyetujui PR. Utamakan OIDC federation ke cloud agar tidak menyimpan kredensial cloud berumur panjang sebagai secret.

### Langkah 3 — Cegah injeksi skrip

```yaml
# DILARANG: interpolasi langsung input tak tepercaya ke shell
- run: echo "Judul PR: ${{ github.event.pull_request.title }}"

# WAJIB: lewat variabel lingkungan (shell mengutipnya dengan aman)
- env:
    PR_TITLE: ${{ github.event.pull_request.title }}
  run: echo "Judul PR: ${PR_TITLE}"
```

Aturan ini berlaku untuk semua konteks `github.event.*` yang berasal dari pengguna: judul/isi PR & issue, nama branch, pesan commit, nama file.

### Langkah 4 — Amankan PR dari fork

- Gunakan `pull_request` (konteks fork, izin terbatas), bukan `pull_request_target`.
- Bila `pull_request_target` benar-benar tak terhindarkan: JANGAN PERNAH checkout kode dari head PR; workflow hanya boleh berjalan di atas kode basis.
- Pengaturan organisasi: wajibkan persetujuan untuk kontributor pertama kali dan kolaborator luar sebelum workflow mereka berjalan.

### Langkah 5 — Lindungi secret & gerbang deploy

- Job deploy produksi memakai `environment: production` dengan required reviewers.
- Secret tidak pernah di-`echo`; catat *pemakaian* secret (notice log) tanpa nilainya.
- Minimalkan jumlah action pihak ketiga; ganti yang sepele dengan skrip inline yang bisa ditinjau. Pertimbangkan harden-runner (StepSecurity) untuk memantau panggilan jaringan keluar runner pada repo kritis.

### Langkah 6 — Kunci perubahan workflow

```text
# .github/CODEOWNERS
.github/workflows/  @<pemilik-repo>
.github/actions/    @<pemilik-repo>
```

### Langkah 7 — Audit berkala

Inventarisasi semua workflow dan nilai dengan format keluaran di bawah. Perkakas bantu yang disebut versi asal: `actionlint` (lint), OpenSSF Scorecard (postur rantai pasok), Allstar (penegakan kebijakan).

## Format keluaran

```text
Audit Keamanan GitHub Actions
Repo / tanggal:
Jumlah workflow: __ · Jumlah referensi action: __
PIN SHA:        [FAIL] x/y masih memakai tag bergerak — daftar berkas:baris
IZIN TOKEN:     [FAIL] workflow tanpa permissions eksplisit / ada write-all
INJEKSI SKRIP:  [FAIL] interpolasi langsung konteks event di run: — daftar lokasi
SECRET:         [PASS/FAIL] paparan di log, akses fork, gerbang environment
SKOR & daftar remediasi terurut keparahan
```

## Diterapkan ke konteks user

- **Repo `rakadanda/tb-pilar-utama`:** lintasan pertama = pin SHA semua action + `permissions: {}` + CODEOWNERS untuk `.github/workflows/`; ini menutup jalur termudah mengkompromikan rilis superapp billing.
- **Rilis PilarBox:** artefak yang dikirim ke perangkat kasir pelanggan tidak boleh dibangun oleh workflow yang bisa disuntik kontributor luar — gerbang environment + OIDC menggantikan kredensial statis.
- **Kebiasaan tetap:** setiap action pihak ketiga baru = tinjauan 10 menit (pemilik, popularitas, perlu tidaknya) sebelum masuk workflow.

## Batas

- Dokumen metodologi saja: tidak ada skrip dari repo asal yang dibundel di sini.
- SHA contoh di versi asal tidak disalin ke adaptasi ini — selalu ambil SHA dari rilis resmi action pada saat penerapan.
- Skill ini mengeraskan CI/CD GitHub Actions saja; keamanan kode aplikasi dan secret di dalam repo ditangani skill pasangannya (SAST, secret scanning).
