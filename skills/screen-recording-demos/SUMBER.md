# Sumber

- Repo: https://github.com/iamaanahmad/agents-video-editing-skills (commit 263d96d, 17 Des 2026), subset 6 dari 26 skill.
- Lisensi: MIT (lihat LICENSE).
- Dipasang: 18 Des 2026 atas konfirmasi user, sesudah audit statis: teks playbook + skrip stdlib (video-qa/platform-export memanggil ffprobe/ffmpeg lokal via argv list tanpa shell), nol jaringan, nol kredensial/API key berbayar, nol auto-download binary.
- Catatan lokal: saran `pip install playwright && playwright install chromium` JANGAN dijalankan (unduh browser ratusan MB, disk sempit) — rekam demo lewat browser yang sudah ada / jalur Chrome PC sesuai aturan routing.
- Tanpa auto-update.
