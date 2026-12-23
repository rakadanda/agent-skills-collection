# Camera Systems

Rig kamera game: follow smoothing, deadzone + look-ahead, orbit orang ketiga, batas, shake offset.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Pakai follow bawaan engine dulu sebelum membuat sendiri.
- Smoothing bebas frame-rate (eksponensial), bukan lerp faktor tetap.
- Deadzone agar jitter kecil diabaikan; look-ahead mengikuti arah gerak.
- Orbit orang ketiga dengan tabrakan kamera (spring arm) agar tidak menembus dinding.
- Batas dunia dan ketinggian minimum; shake adalah offset tambahan dari game-feel.
- Untuk kendaraan: kamera cukup jauh membaca rintangan berikutnya, tidak mabuk saat belok.
