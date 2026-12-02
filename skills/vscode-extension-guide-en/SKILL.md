# Panduan Ekstensi VS Code (VS Code Extension Guide)

Panduan ringkas membangun ekstensi VS Code dari perancah sampai publikasi Marketplace: struktur proyek, titik aktivasi, perintah & kontribusi manifest, pengujian, dan pengemasan. Relevan bila user/operator membutuhkan tooling editor sendiri — misalnya ekstensi pendamping PilarBox Kasir atau superapp billing untuk kasir/developer.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `vscode-extension-guide-en`, komunitas) — diadaptasi 29 Nov 2026. PEMOTONGAN: seksi "Install the Full Skill" dari versi asal (mengarahkan instalasi skill penuh dari sumber luar) DIBUANG — tidak ada instalasi atau unduhan yang dijalankan dari skill ini.

## Kapan dipakai

- Merancang ekstensi VS Code baru: perintah kustom, panel, penyedia bahasa, atau integrasi tool lokal.
- Meninjau ekstensi yang sudah ada sebelum dikemas/diterbitkan.
- Bukan untuk: tema murni atau snippet (terlalu kecil untuk alur penuh ini), atau ekstensi editor lain.

## Metode

1. **Perancah & manifest.** Mulai dari struktur standar: `package.json` adalah kontraknya — `activationEvents`, `contributes.commands`, `contributes.menus`, dan konfigurasi dinyatakan di sana, bukan ditemukan saat runtime. ID perintah konsisten dengan yang didaftarkan di kode.
2. **Aktivasi hemat.** Aktifkan selambat mungkin (onCommand/onLanguage) — ekstensi yang aktif di setiap startup memperlambat semua orang dan ditolak reviewer pengguna.
3. **Pisahkan logika dari API editor.** Logika inti sebagai fungsi murni yang bisa diuji tanpa VS Code; lapisan tipis yang memanggil API editor di sekelilingnya.
4. **Uji dua lapis.** Unit test untuk logika; uji integrasi (Extension Host) untuk perintah dan kontribusi manifest yang benar-benar terdaftar.
5. **Kemas & terbitkan.** Paket `.vsix` diuji instal lokal dulu; versi mengikuti semver; catatan rilis menyebut perubahan perilaku, bukan hanya "perbaikan bug". Penerbitan Marketplace = akun penerbit milik user sendiri; kredensial penerbit tidak pernah masuk repo atau skill.

## Jebakan umum

- Perintah terdaftar di kode tapi tidak dinyatakan di manifest (tidak muncul di palet), atau sebaliknya.
- Mengaktifkan ekstensi untuk semua berkas padahal hanya relevan untuk satu bahasa/proyek.
- Menyimpan state di variabel global yang hilang saat jendela dimuat ulang — pakai penyimpanan workspace/global resmi.
- Mengemas `node_modules` pengembangan dan berkas uji ke dalam `.vsix` (paket gemuk, instal lambat).
