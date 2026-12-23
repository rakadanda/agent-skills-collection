# Roblox DataStores

Persistensi Roblox: DataStoreService, load saat join, save saat leave/BindToClose, UpdateAsync, session locking, leaderboard.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- Semua panggilan DataStore di dalam pcall; kegagalan tidak boleh menghapus data pemain.
- Load saat join dengan retry terbatas; bila gagal, jangan timpa data lama dengan data kosong.
- Save dengan UpdateAsync dan session ownership agar dua server tidak saling menimpa.
- Save saat PlayerRemoving dan BindToClose; autosave berkala untuk sesi panjang.
- Hormati kuota request; gabungkan save, jangan save tiap koin berubah.
- OrderedDataStore untuk leaderboard; data utama tetap di DataStore biasa.
- Verifikasi: keluar-masuk, server shutdown, dan data versi lama tetap terbaca.
