# Roblox Characters

Karakter pemain Roblox: CharacterAdded, Humanoid/HumanoidRootPart, rig R6/R15, respawn, Tools, animasi.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Semua setup per-karakter dipasang ulang di CharacterAdded; jangan simpan referensi karakter lama.
- HumanoidRootPart adalah akar gerak; Humanoid mengatur state, WalkSpeed, JumpPower.
- Animasi lewat Animator + AnimationTrack; marker untuk timing suara/efek.
- Sprint/gerak khusus jangan melawan Humanoid: ubah WalkSpeed secara terkendali, kembalikan saat selesai.
- Tools: handle, grip, dan aktivasi diuji sesudah respawn, bukan hanya spawn pertama.
- Verifikasi: respawn berkali-kali, ganti rig bila relevan, cek animasi tereplikasi ke pemain lain.
