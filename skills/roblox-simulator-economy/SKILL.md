# Roblox Simulator Economy

Ekonomi simulator/tycoon/idle Roblox: kurva biaya upgrade, income, pacing rebirth, format angka besar, peluang item berbayar.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Biaya upgrade naik geometris (baseCost × multiplier^level); income naik cukup untuk mengejar tanpa menunggu membosankan.
- Target pacing: upgrade pertama cepat terasa, berikutnya memberi tujuan sesi berikutnya; ukur waktu-ke-upgrade, bukan menebak.
- Semua transaksi di server; client hanya menampilkan angka.
- Offline income dibatasi dan dihitung dari timestamp server.
- Format angka besar konsisten (K, M, B) di semua UI.
- Item acak berbayar: peluang ditampilkan jujur sesuai kebijakan platform; monetisasi sesudah gameplay terbukti enak (doktrin akar dulu).
- Verifikasi: simulasi tabel biaya vs income 1 jam main sebelum dipasang.
