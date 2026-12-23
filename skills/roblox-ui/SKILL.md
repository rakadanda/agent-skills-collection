# Roblox UI

UI Roblox ScreenGui/PlayerGui: ResetOnSpawn, UDim2 scale/offset, layout, safe area, gamepad, kontrol sentuh.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia untuk konteks Muse, bukan salinan; instruksi instalasi/router dan skrip eksekutabel asing dipotong. Dipasang 23 Des 2026 atas perintah user.

## Prinsip & langkah

- HUD yang harus bertahan sesudah respawn: ResetOnSpawn mati; menu sekali pakai boleh reset.
- Pakai scale untuk ukuran relatif layar, offset untuk jarak tetap; uji di HP kecil dan layar lebar.
- UIListLayout/UIGridLayout agar isi berubah tanpa menumpuk; jangan posisi manual tiap elemen.
- Safe area: jauhi notch dan tombol bawaan Roblox; tombol sentuh cukup besar untuk jempol.
- Satu jalur aktivasi untuk mouse, sentuh, dan gamepad; fokus awal jelas saat menu dibuka.
- State UI mengikuti data server untuk koin/upgrade, jangan hitung sendiri di client.
- Verifikasi: respawn, rotasi layar, dan main pakai sentuh.
