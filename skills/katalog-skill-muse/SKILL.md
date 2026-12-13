---
name: katalog_skill_muse
description: "Cara menambang katalog skill komunitas awesome-muse-skills (2.384 skill) dengan aman: cari kategori yang relevan, audit AMAN/POTONG/TOLAK per skill, adaptasi bersih dengan atribusi. Bukan pemasangan massal. Pakai bila user mengirim tautan katalog/repo skill atau mencari kemampuan baru."
---

# Menambang Katalog Skill Komunitas

> **CATATAN ADAPTASI LOKAL (13 Des 2026):** Sumber katalog: aicodedecode/awesome-muse-skills (MIT untuk skill orisinalnya; 2.560 skill impor pihak ketiga mempertahankan lisensi masing-masing — periksa baris atribusi per skill). Proyek komunitas tidak resmi, bukan dari Meta. Katalog TIDAK dipasang massal; skill ini adalah prosedur menambangnya.

## Prosedur tetap (doktrin user untuk tautan skill GitHub)

1. **Periksa dan ringkas** repo/kategori: ini skill instruksi atau perangkat lunak/model? Lisensi? Masih dirawat?
2. **Tambang kategori terbaik** yang relevan dengan pipeline user (video 4 channel, Reels, afiliasi, TTS, subtitle, edit, toko) — bukan semua kategori.
3. **Audit AMAN/POTONG/TOLAK** per skill: telemetri, upsell, permintaan kredensial/API key, skrip installer, kode eksekusi, unduhan model besar, pengarahan ke layanan berbayar.
4. **Adaptasi bersih:** tulis ulang ke ~/workspace/custom-skills/<nama>/SKILL.md, frontmatter name+description Bahasa Indonesia, atribusi sumber+lisensi, buang telemetri/upsell/kredensial, sesuaikan realitas VM (headless, RAM bebas ±300–500 MB, tanpa GPU) dan PC user (hanya browser).
5. **JANGAN jalankan skrip/installer repo apa pun.** Perangkat lunak ringan yang layak hanya via paket resmi (pip/uv/npm) sesudah audit, diuji `--help`.
6. **Laporkan penolakan** dengan alasan satu baris; sebut total skill sesudahnya. Skill yang sudah ada tidak ditimpa/diduplikat — cek dulu isi ~/workspace/custom-skills/.
