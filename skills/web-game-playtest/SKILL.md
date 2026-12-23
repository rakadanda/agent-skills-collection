# Web Game Playtest

Playtest game browser lewat input nyata: screenshot, state game, error browser, tap mobile, restart.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Uji lewat input nyata (keyboard, mouse, sentuh), bukan hanya membuka halaman.
- Verifikasi hasil dengan screenshot + state game + error konsol.
- Skenario wajib: mulai, skor berubah, kalah, restart, tap mobile.
- Runner otomatis hanya memakai alat yang sudah ada/diaudit di lingkungan Muse; skrip asing repo sumber tidak dipasang.
- Laporkan yang terbukti jalan dan yang belum teruji, terpisah jelas.
