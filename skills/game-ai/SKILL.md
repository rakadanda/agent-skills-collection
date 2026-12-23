# Game AI (Arsitektur Agen Musuh/NPC)

Pisahkan tiap agen jadi lapisan yang meneruskan satu nilai kecil: **perceive** (fakta di Blackboard) → **decide** (niat: "ke X", "serang Y") → **path** (waypoint) → **steer** (velocity) → **animate**. Kebanyakan bug "AI bodoh" adalah lapisan mengerjakan tugas lapisan lain: state yang raycast, pathfinder dipanggil tiap frame, steering mengabaikan path. Untuk musuh bounty web, NPC/polis Roblox, dan kendaraan simulasi.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; skill engine Unity/Unreal yang dirujuk aslinya tidak dipasang. Dinilai ulang & dipasang 23 Des 2026.

## Pilih model keputusan

- 2–6 state, transisi jelas (pintu, turret, penjaga sederhana) → FSM.
- Banyak state berbagi jalan keluar (stunned/mati/alert dari mana saja) → FSM hierarkis, state induk pemilik exit bersama.
- Banyak perilaku berprioritas, bisa diinterupsi, dipakai ulang antar-tipe musuh → behavior tree (`ai-behavior-trees-utility-ai`).
- Tukar-tambah bertingkat (target mana, heal atau serang) → utility scoring, biasanya di dalam cabang BT.
- Rencana multi-langkah berprasyarat → GOAP hanya bila BT tak bisa mengungkapkannya; rencana sulit di-debug.
- Campuran lazim: FSM untuk mode atas (Idle/Combat/Dead), BT di dalam Combat. Mulai dari FSM; naikkan state jadi BT saat transisinya tak muat satu layar.

## Prinsip & langkah

- Baca proyek dulu: engine, kode AI yang ada, navigasi yang tersedia. Tulis persepsi sekali: satu sensor per agen menulis `target`, `last_known_pos`, dsb. ke Blackboard.
- Cek persepsi murah ke mahal: jarak kuadrat → kerucut pandang (`dot(forward, dir)`) → raycast terakhir. Satu ray ke origin target gagal di balik cover rendah (origin di kaki) atau lolos lewat celah.
- AI mahatahu terasa curang: kejar posisi terakhir diketahui lalu mencari, bukan posisi asli menembus dinding. Reaksi jangan instan — beri jeda persepsi agar adil.
- Path di graf terkasar yang bekerja (waypoint/grid navigasi mengalahkan grid piksel rapat); hitung ulang saat tujuan berubah, bukan tiap frame. Banyak agen ke tujuan sama = flow field.
- Steering: jumlah berbobot bisa saling meniadakan (seek + avoid berlawanan = diam) — prioritaskan atau potong. Radius waypoint lebih kecil dari jarak satu tick (`speed*dt`) membuat agen overshoot dan berputar; bawa sisa gerak melewati waypoint.
- Separation semua-pasangan itu O(n²): bucket agen di spatial hash seukuran radius separation.
- Threshold flicker: kejar di 10 m dan menyerah di 10 m = toggle tiap frame; beri hysteresis (masuk 10, keluar 12).
- Transisi di dalam state/tabel, bukan berserakan; jangan ganti state dari dalam `enter()`/`exit()` (re-entrancy, exit jalan dua kali); pastikan `enter()` state awal benar-benar dipanggil.
- Verifikasi dengan cek yang bisa dijalankan (agen mencapai target, tak stuck di sudut, kehilangan pemain lalu mencari), bukan hanya menonton. Pasangan: `physics-tuning` untuk rasa gerak.
