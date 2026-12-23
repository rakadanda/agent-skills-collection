# Game UI/UX

HUD dan alur menu game: scaling antar layar, keterbacaan, navigasi controller, HUD event-driven, safe area.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- HUD bereaksi pada perubahan data (event/signal), bukan polling tiap frame.
- Anchor ke sudut, container untuk susunan; uji rasio layar ekstrem.
- Teks terbaca sekilas: ukuran, kontras, dan jumlah informasi dibatasi.
- Fokus awal saat menu dibuka; navigasi gamepad/sentuh tidak boleh buntu.
- Safe area di semua perangkat; elemen penting jangan di tepi.
- Satu layar satu tujuan utama.
