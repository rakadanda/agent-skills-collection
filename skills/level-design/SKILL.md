# Level Design

Desain level engine-neutral: metrik pemain nyata, gating kunci/kemampuan, pacing, cek soft-lock.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Ukur kemampuan nyata controller (lompat, kecepatan, radius putar) lalu rancang rintangan dari angka itu.
- Pacing sebagai kurva intensitas: naik, istirahat, naik lebih tinggi; jangan datar, jangan tembok terus.
- Gating: kunci/kemampuan tidak boleh berada di balik pintunya sendiri; modelkan graf ruangan dan cek keterjangkauan.
- Ajarkan lewat permainan: rintangan pertama aman untuk gagal.
- Untuk obby kendaraan: jarak antar polisi tidur mengikuti kecepatan dan pengereman nyata.
- Verifikasi: pemain baru menyelesaikan tanpa penjelasan lisan.
