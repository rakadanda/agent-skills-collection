# Audio Design Game

Audio game engine-neutral: routing bus, slider volume dB, ducking musik, musik adaptif, variasi SFX.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Kelompokkan suara ke bus (Musik, SFX, Suara); slider mengontrol kelompok, bukan klip satu-satu.
- Slider 0–1 dipetakan ke dB secara logaritmik agar perubahan terasa merata.
- Ducking: musik turun saat narasi/dialog penting, lewat bus khusus agar tidak menimpa setting pemain.
- Variasi SFX: beberapa take + pitch/volume acak kecil, hindari pengulangan mesin jahit.
- Loudness konsisten antar klip; cek clipping pada momen paling ramai.
- Musik adaptif mengikuti keadaan permainan, transisi pada ketukan.
