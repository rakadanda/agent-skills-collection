# Roblox Luau

Menulis & debug skrip Luau Roblox: Script/LocalScript/ModuleScript, services, task scheduling, typed Luau.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Tentukan dulu kode jalan di server, client, atau shared; jangan taruh logika otoritatif di LocalScript.
- Pakai task.spawn/task.delay/task.wait, bukan wait()/spawn() lama.
- Tunggu instance dengan WaitForChild bila urutan muat tidak pasti; jangan asumsikan PlayerGui/karakter sudah ada.
- Koneksi event dimiliki objeknya dan diputus saat objek hancur (hindari koneksi bocor tiap respawn).
- ModuleScript untuk logika bersama; satu sumber kebenaran, jangan duplikat konstanta antar skrip.
- Periksa nil sesudah join/respawn; karakter bisa diganti kapan pun.
- Verifikasi: Play di Studio, baca Output, uji join ulang dan respawn.
