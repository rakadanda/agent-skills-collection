# Performance Optimization Game

Mencari & memperbaiki FPS game dengan pengukuran: CPU vs GPU bound, draw calls, pooling, GC spikes.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Ukur dulu: tentukan CPU-bound atau GPU-bound sebelum mengubah apa pun.
- Perbaiki yang terbesar: draw calls, alokasi per frame, dan part aktif biasanya biang utama.
- Object pooling untuk objek yang sering lahir-mati; reset state saat dipakai ulang.
- Kurangi alokasi di loop panas agar GC tidak menimbulkan hitch berkala.
- Uji di perangkat lemah target (HP user), bukan hanya PC pengembangan.
- Catat angka sebelum/sesudah; optimasi tanpa angka adalah tebakan.
