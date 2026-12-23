# Puzzle (Mesin Aturan Papan Diskret)

Memiliki puzzle papan diskret: mesin aturan, urutan resolusi, undo, solvabilitas, kesulitan level. Model papan adalah satu-satunya kebenaran; view memutar ulang daftar perubahan yang dihasilkan tiap gerakan. Genre bounty make.fun yang paling ramah deadline: aturan kecil, bisa dites headless, tak butuh aset besar. Bukan puzzle fisika/platformer (`platformer`, `physics-tuning`) dan bukan zona kartu (`card-game`).

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Model papan sebagai data polos (grid nilai sel + counter + state RNG) dengan fungsi gerakan murni: papan masuk, papan+perubahan keluar.
- Tulis resolver aturan keluarganya dan loop sampai stabil bila aturan berjenjang (cascade match-3): resolusi sekali jalan melewatkan match turunan.
- Undo sejak hari pertama: snapshot (termasuk state RNG!) sebelum tiap gerakan. Undo yang mengocok ulang refill mengajarkan pemain undo demi hasil lebih baik.
- Animasi membaca daftar perubahan, bukan papan setengah ter-update — sumber desync visual klasik.
- Tulis solver lebih awal (BFS/A* atas state untuk push/slide, pemeriksa keunikan untuk logic grid) dan urutkan level dari kesulitan terukur (usaha solver), satu mekanik baru per level. Level diurutkan tebakan desainer = lompatan kesulitan.
- Deteksi soft-lock: tak ada gerakan sah = reshuffle menjaga jumlah bidak (match-3) atau tawarkan restart; kotak terdorong ke sudut mati Sokoban harus terdeteksi, bukan ditemukan pemain sesudah 10 menit.
- Angka awal keluarga aturan: match-3 papan 8×8/9×9, 5–6 warna (lebih sedikit = lebih banyak cascade), 4-sebaris = penghancur garis, L/T 5 = bom area, 5-sebaris = bom warna, hint sesudah ±5 detik diam. Slide 15-puzzle: separuh susunan acak tak terpecahkan — cek paritas inversi, atau generate mundur dari keadaan selesai. Merge 2048: gabung tetangga sama sekali per gerakan, spawn 2 (90%)/4 (10%). Logic grid: tepat satu solusi yang terjangkau deduksi murni (no-guess), nilai kesulitan dari aturan deduksi tersulit yang dibutuhkan solver.
- Verifikasi sebagai tes yang dilaporkan angkanya: solver menemukan solusi tiap level, undo mengembalikan papan+RNG persis, cascade berhenti, tak ada level generate yang tak terpecahkan.
