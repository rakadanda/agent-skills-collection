# Game Feel (Juice)

Membuat mekanik terasa enak: screen shake trauma, hit-stop, tween easing, squash & stretch, knockback — engine-neutral.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Juice sesudah mekanik bekerja, bukan menutupi mekanik rusak.
- Screen shake dari trauma yang meluruh; intensitas sebanding kejadian, jangan sampai mual.
- Hit-stop singkat pada benturan besar; tangani tumpang tindih agar tidak membeku.
- Squash/stretch pada visual anak, collision tidak berubah.
- Tween dengan easing (overshoot untuk pop UI, ease-out untuk berhenti).
- Untuk kendaraan: getaran kecil, bunyi benturan, dan kamera yang bereaksi membuat polisi tidur terasa.
- Verifikasi dengan dan tanpa juice; yang tidak terasa bedanya, buang.
