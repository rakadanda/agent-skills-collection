# Dialogue Systems (Percakapan Bercabang)

Memodelkan percakapan sebagai graf: node memuat baris, pilihan bercabang, kondisi menjaga opsi, variable store mengingat perbuatan pemain. Keputusan pertama: adopsi Ink/Yarn Spinner bila penulis butuh kontrol alur sungguhan, atau runner kecil berbasis data bila baris+pilihan+flag cukup. Jangan pernah membangun bahasa scripting baru. Berguna untuk bounty game naratif/escape-room, NPC Roblox, dan seri cerita bercabang; presentasi visual-novel dan logika quest bukan di sini.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026.

## Prinsip & langkah

- Periksa proyek dulu: berkas `.ink`/`.yarn` yang ada, runtime terpasang, cara save bekerja (`save-systems` untuk persistensi antar-sesi).
- Kontrak node jelas: node menghasilkan baris (pembicara + ID baris), set pilihan, atau perintah; runner melangkah, UI hanya menampilkan.
- Variabel di satu store di luar UI, dibaca/ditulis dialog — cutscene dan gameplay membaca store yang sama. Deklarasikan setiap variabel yang dirujuk agar typo ketahuan, bukan diam-diam jadi 0/false/kosong (jebakan Yarn).
- ID baris sejak hari pertama; teks tampil dari tabel string per bahasa. Menanam teks tampil di skrip membuat lokalisasi jadi penulisan ulang.
- Biaya/efek sekali-bayar ditaruh di transisi (pilihan), bukan di node yang bisa dikunjungi ulang — biaya di node dibayar tiap kunjungan. Tulis idempotent (membuka gerbang) boleh di node.
- Ink: `*` pilihan hilang sesudah dipakai sekali, `+` tetap ada (menu hub melingkar butuh `+`); teks dalam `[kurung]` hanya tampil di pilihan, bukan di badan. Sesudah `ChooseChoiceIndex`, panggil `Continue()` lagi.
- Yarn: baris boleh diawali `Speaker:`, opsi `->`, perintah `<<set>>`/`<<if>>`/`<<jump>>`, interpolasi `{$gold}`.
- Graf data polos (JSON): `if` menjaga pilihan, `set` mengubah store; nilai string literal butuh tanda kutip dalam karena `set` adalah ekspresi. Tanpa parser aman, tulis tokenizer sendiri — jangan `eval` isi dialog.
- Validasi sebelum serah: semua target lompatan ada, tak ada node yatim yang tak terjangkau, setiap variabel terdeklarasi, jalan buntu hanya di akhir yang disengaja; mainkan satu cabang penuh termasuk kembali ke hub.
