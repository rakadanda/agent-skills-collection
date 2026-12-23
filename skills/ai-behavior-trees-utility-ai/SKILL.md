# Behavior Tree & Utility AI

Behavior tree (BT) memberi agen prioritas berurutan yang bisa diinterupsi; Utility AI memberi skor tiap opsi dan memilih yang paling diinginkan. Bagian yang tak obvious adalah kontrak lifecycle (siapa me-reset apa, kapan) — di situlah hampir semua bug BT hidup. Naik kelas dari `game-ai` (FSM/persepsi/steering/A*) saat perilaku musuh/NPC bounty atau Roblox sudah tak muat FSM.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan; contoh C#/Unity aslinya digeneralisasi ke JS/Luau. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Bentuk default: **BT di luar, utility di dalam.** BT memutuskan engage/flee/patrol; utility memilih serangan/target di dalam cabang itu.
- Desain Blackboard dulu: persepsi menulis fakta (`targetPos`, `health01`, cooldown), node hanya membaca. Node yang membaca dunia langsung tak bisa dites.
- Pilih memory vs reactive per composite dengan sadar: selector prioritas di atas bersifat reactive agar prioritas bisa menginterupsi; sequence memori melanjutkan anak yang sedang Running. Guard tak dicek ulang dan prioritas tak pernah menginterupsi adalah dua bug klasik pilihan ini.
- Kontrak lifecycle: tiap node mengembalikan Success/Failure/Running. Parent me-reset anak begitu anak terminal dan saat meninggalkannya selagi Running; root terminal di-reset pohon. `Reset()` idempotent dan hanya membersihkan state eksekusi lokal (timer, reservasi) — tak pernah state persisten seperti deadline cooldown, atau cooldown bisa dilewati dengan menginterupsi cabang.
- Utility: normalisasi tiap input ke 0..1 lewat kurva sebelum digabung (kalikan, jangan jumlahkan mentah); pilih argmax dengan bonus inersia ±0,05 untuk aksi yang sedang jalan agar tak bergetar ganti pilihan; softmax suhu ±0,2 bila desainer mau variasi tanpa pilihan konyol. Semua skor 0 = kembalikan null dan pemanggil harus menanganinya.
- Tick keputusan di kadens 5–15 Hz per NPC dari akumulator, digeser antar-agen — bukan tiap frame semua agen.
- Bukti headless sebelum tuning mata: skrip Blackboard, tick N kali, hitung reset. Minimal: Wait yang jalan dua kali berurutan memakan waktu penuh dua-duanya; penjaga yang kehilangan target mengabort aksinya; cooldown tetap memblokir sesudah cabangnya di-abort; utility null ditangani.
- Jebakan: timer Wait/Repeat tak di-reset = aksi berwaktu selesai seketika di jalan kedua; cooldown yang dibersihkan Reset = bisa di-bypass.
