# Roblox Studio Workflow

Alur kerja Studio/Rojo: penempatan skrip & aset, tags vs Attributes, sumber kebenaran, mode playtest, verifikasi.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Peta lokasi: ServerScriptService (server), StarterPlayerScripts (client), ReplicatedStorage (shared, tanpa rahasia), StarterGui (UI).
- Satu sumber kebenaran: file di repo/workspace atau place di Studio, jangan dua-duanya diubah bergantian tanpa catatan.
- CollectionService tags untuk kelompok instance, Attributes untuk data per instance.
- Pakai ulang modul/aset yang ada sebelum menambah baru; bersihkan folder debug sebelum Publish.
- Tangga verifikasi: Play solo → respawn → pemain kedua → Publish hanya sesudah terbukti enak (jangan timpa versi bagus).
- Pandu user satu klik konkret pada satu waktu saat ia hands-on di Studio.
