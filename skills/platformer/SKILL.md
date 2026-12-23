# Platformer & Obby

Desain gerak dan level platformer/obby: coyote time, jump buffering, tinggi lompat variabel, checkpoint, ukuran celah.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Coyote time + jump buffer membuat lompat terasa adil walau input sedikit meleset.
- Tinggi lompat mengikuti lama tombol ditahan; jatuh sedikit lebih cepat dari naik terasa enak.
- Ukuran celah dihitung dari lompat nyata, bukan perkiraan visual.
- Checkpoint sering dan adil; gagal mengulang tantangan, bukan perjalanan panjang.
- Level pertama mengajarkan lewat permainan, tanpa dinding teks.
- Prinsip yang sama untuk obby kendaraan: rintangan terbaca, kegagalan jelas sebabnya.
