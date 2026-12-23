# Input Systems

Arsitektur input engine-neutral: aksi bernama, deadzone stik, buffer tekanan, rebinding + cek konflik.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Kode gameplay membaca aksi bernama (Lompat, Gas, Rem), bukan tombol mentah.
- Bedakan ditekan sesaat vs ditahan; lompat/aksi diskret jangan menembak tiap frame.
- Deadzone radial untuk stik analog agar diagonal tidak terpotong.
- Buffer tekanan singkat: input yang sedikit kepagian tetap terdaftar.
- Rebinding dengan deteksi konflik dan disimpan persisten.
- Uji keyboard, gamepad, dan sentuh untuk aksi yang sama.
