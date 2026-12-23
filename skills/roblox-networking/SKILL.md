# Roblox Networking & Anti-Exploit

Client-server Roblox: RemoteEvent/RemoteFunction, otoritas server, rate limit, validasi — wajib sebelum koin/upgrade/monetisasi.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Server adalah otoritas: client hanya meminta, server memutuskan koin, upgrade, dan pembelian.
- Setiap remote: validasi tipe argumen, kepemilikan, jarak, cooldown, dan saldo sebelum memberi apa pun.
- Rate-limit per pemain di batas remote (token bucket); spam remote = abaikan, bukan proses.
- Jangan kirim data yang tidak perlu ke client; yang terlihat client bisa dibaca exploiter.
- RemoteFunction hanya bila memang butuh jawaban; waspada client yang tidak pernah menjawab.
- Verifikasi: coba panggil remote dengan argumen mustahil dari client uji; server harus menolak.
