# Save Systems

Save/load engine-neutral: serialisasi, slot & autosave, tulis atomik, migrasi versi, uji korupsi.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Simpan data polos (angka, string, tabel), bukan objek hidup.
- Tulis atomik: file sementara + rename, simpan cadangan sebelumnya; crash di tengah tulis tidak menghancurkan save.
- Setiap save berstempel versi; migrasi adalah fungsi murni versi lama ke baru.
- Autosave dibatasi frekuensinya; slot manual untuk pemain.
- Uji round-trip dan file korup: game harus menolak dengan aman, bukan crash.
- Untuk Roblox pakai roblox-datastores; skill ini untuk engine lain/web.
