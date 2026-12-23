# Roblox Physics

Fisika Roblox: assembly, constraints, collision groups, raycast/shapecast, network ownership — inti vehicle obby.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Pilih mekanisme paling sederhana: part statis, constraint, atau gaya; jangan BodyMover lama untuk kerja baru.
- Kendaraan: assembly utuh, massa seimbang, titik berat rendah; uji polisi tidur pada kecepatan target user.
- Network ownership: beri ke pemain yang mengendarai agar responsif, server tetap memvalidasi hasil penting.
- Collision groups untuk memisahkan kendaraan, rintangan, dan pemicu; dokumentasikan matriksnya.
- Raycast dari server dengan filter eksplisit; jangan percaya Touched untuk kejadian kritis (tidak andal).
- Banyak part bergerak = lambat di HP: kurangi part aktif, matikan CanTouch/CanQuery yang tidak perlu.
- Verifikasi: jitter, tunnelling kecepatan tinggi, dan FPS di perangkat lemah.
