# Physics Tuning

Penyetelan fisika engine-neutral: fixed timestep, interpolasi, CCD anti-tunnelling, damping, matriks layer collision.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Simulasi pada fixed timestep, tampilan diinterpolasi; gaya jangan bergantung frame rate.
- Objek cepat menembus dinding tipis: CCD atau batasi kecepatan per tick < ketebalan dinding.
- Damping dan solver iteration disetel dari rasa + pengukuran, bukan asal.
- Matriks layer collision ditulis sebagai data bernama, bukan angka ajaib.
- Uji tunnelling dan kemandirian frame-rate sebelum menyalahkan level.
- API fisika spesifik engine: roblox-physics untuk Roblox.
