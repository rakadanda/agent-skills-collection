# Operasi GitHub via gh CLI (GitHub)

Mengoperasikan repo GitHub user lewat `gh` CLI: issue, pull request, dan terutama diagnosis kegagalan CI/Actions — tanpa menebak-nebak dari tangkapan layar.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `github`, hulu: Dimillian/Skills, MIT) — diadaptasi 29 Nov 2026. Audit: AMAN — hanya perintah `gh` baca/status standar; tidak ada akses kredensial langsung (autentikasi dikelola gh sendiri), tidak ada skrip unduhan.

## Kapan dipakai

- Mengecek status repo user: `rakadanda/tb-pilar-utama` (superapp billing) dan `rakadanda/muse-ops-backup` (backup operasional mingguan).
- CI/Actions gagal di salah satu repo dan perlu tahu langkah mana yang gagal dan kenapa.
- Membuat/meninjau issue atau PR atas perintah user.

## Aturan dasar

- Selalu sebutkan `--repo owner/repo` secara eksplisit bila tidak berada di direktori git repo itu — jangan mengandalkan default yang bisa salah repo.
- Baca dulu, tulis kemudian: operasi tulis (membuat issue/PR, merge, menutup) hanya atas instruksi tugas; jangan merge atau menutup apa pun sebagai "inisiatif".
- Pakai `--json` + `--jq` untuk keluaran terstruktur yang akan diringkas ke laporan, bukan mengurai teks bebas.

## Urutan diagnosis CI gagal

1. `gh pr checks <nomor> --repo owner/repo` — check mana yang gagal.
2. `gh run list --repo owner/repo --limit 10` — temukan run ID yang relevan (samakan dengan commit/PR).
3. `gh run view <run-id> --repo owner/repo` — job dan step mana yang gagal.
4. `gh run view <run-id> --repo owner/repo --log-failed` — log hanya step gagal; kutip baris penentu, bukan seluruh log.

## Kueri lanjutan

- `gh api repos/owner/repo/pulls/<n> --jq '.title, .state, .user.login'` untuk field yang tidak disediakan subcommand biasa.
- `gh issue list --repo owner/repo --json number,title --jq '.[] | "\(.number): \(.title)"'` untuk daftar ringkas.

## Batas

- Hasil `gh` adalah keadaan saat perintah dijalankan; sebutkan waktu pemeriksaannya di laporan.
- Jangan pernah menampilkan token/autentikasi gh; bila gh belum terautentikasi, itu blocker untuk user, bukan sesuatu yang diperbaiki dengan meminta kredensial di chat.
