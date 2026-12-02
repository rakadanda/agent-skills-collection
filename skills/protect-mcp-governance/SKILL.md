# Tata Kelola Panggilan Tool MCP (Protect MCP Governance)

Merancang pagar untuk server/tool MCP dan konektor yang dipakai agen: kebijakan siapa-boleh-melakukan-apa, peluncuran bertahap dari mode amati ke mode tegakkan, dan jejak audit yang bisa diverifikasi. Relevan setiap kali Muse menambah konektor kustom atau memberi agen akses tool baru (Telegram bot, YouTube Analytics, direktori, dsb.).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `protect-mcp-governance`, komunitas, MIT untuk paket terkait) — diadaptasi 29 Nov 2026. POTONG TOTAL bagian instalasi paket npm, pemasangan hook Claude Code, dan perintah gateway dari versi asal — yang diadaptasi hanya metodologi tata kelolanya (kebijakan, shadow→enforce, kuitansi audit). Tidak ada kode yang dijalankan dari skill ini.

## Kapan dipakai
- Sebelum mengaktifkan konektor/tool baru yang bisa menulis, mengirim, membeli, atau menghapus.
- Meninjau ulang akses tool yang sudah berjalan: apakah masih sesuai kebutuhan?

## Metode
1. **Inventaris kemampuan:** daftar tiap tool, klasifikasikan: baca-saja / tulis-reversibel / tulis-ireversibel / keluar-sistem (kirim/publikasi/bayar). Kelas terakhir selalu butuh pagar terkuat.
2. **Kebijakan prinsip-terkecil (least privilege):** per peran/tugas, izinkan hanya tool + rentang argumen yang dibutuhkan (mis. baca berkas hanya di folder proyek; kirim hanya ke daftar penerima yang disetujui). Tolak adalah bawaan; izin adalah pengecualian tertulis.
3. **Shadow dulu, tegakkan kemudian:** jalankan kebijakan dalam mode amati untuk mengumpulkan pola panggilan nyata, tinjau yang akan tertolak, perbaiki kebijakan, BARU aktifkan penegakan. Mode amati bukan perlindungan — jangan diklaim sebagai perlindungan.
4. **Jejak audit:** tiap panggilan sensitif tercatat (siapa, tool, argumen teredaksi, hasil, waktu) dalam format yang tidak bisa diubah diam-diam; tinjau log secara berkala, bukan hanya saat insiden.
5. **Uji kebijakan:** kasus boleh, kasus tolak, dan kasus tepi (jalur berkas dengan symlink/.., argumen mirip tapi beda tujuan) — pencocokan string mentah saja tidak cukup sebagai pagar jalur.
6. **Perubahan pagar = keputusan pemilik:** menaikkan izin, mematikan penegakan, atau menambah penerima keluar hanya atas otorisasi eksplisit user, dan dicatat.

## Batas keras
- Skill ini TIDAK memasang, mengubah, atau mematikan mekanisme keamanan apa pun dengan sendirinya; ia kerangka perancangan & tinjauan.
- Jangan pernah melonggarkan pagar demi "kelancaran" tanpa mencatat risiko yang diterima.
