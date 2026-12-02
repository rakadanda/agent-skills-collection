# Orkestrasi Android CLI (Android CLI)

Panduan memakai tool `android` yang SUDAH terpasang untuk tugas pengembangan Android: membuat proyek, mengelola SDK, deploy ke emulator/perangkat, dan diagnostik lingkungan. Relevan bila user mengembangkan aplikasi Android pendamping (mis. klien kasir Android untuk superapp billing TB Pilar Utama).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `android-cli`, self/Owais) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — seluruh panduan instalasi asal DIBUANG: file asal menyuruh mengunduh `install.sh` dari dl.google.com lalu menjalankannya dengan bash setelah inspeksi. Adaptasi ini tidak memuat unduhan atau eksekusi skrip instalasi apa pun; bila tool belum ada, berhenti dan laporkan sebagai blocker untuk dipasang user sendiri dari sumber resmi.

## Kapan dipakai
- Tool `android` sudah tersedia di PATH dan user meminta tugas Android: buat proyek, kelola paket SDK yang sudah terinstal, deploy/uji ke perangkat/emulator milik user.
- Diagnostik: versi SDK, daftar perangkat, status lingkungan.
Bukan untuk: memasang tool dari nol, atau mengoperasikan perangkat yang bukan milik/izin user.

## Metode
1. **Verifikasi dulu:** cek `android` ada di PATH dan baca help versi terpasang (`android --help`, help subperintah) — perintah mengikuti versi lokal, bukan ingatan. Bila tidak ada: berhenti, laporkan blocker instalasi (jangan mengunduh apa pun).
2. **Rencanakan perintah sebagai hal sensitif-lingkungan:** periksa jalur, nama paket, dan nomor seri perangkat sebelum menjalankan. Bila beberapa perangkat terhubung, selalu tentukan seri sasarannya secara eksplisit — jangan mengandalkan default.
3. **Kelompok perintah utama** (bentuk persisnya ikuti help lokal): manajemen SDK (`sdk list`, `sdk install <paket>@<versi>` — hanya paket yang diminta user), pembuatan proyek (`init`/`create`), build & deploy ke perangkat terpilih, pengambilan screenshot/layout dump untuk verifikasi UI.
4. **Verifikasi hasil** dengan keluaran perintah dan, bila relevan, tangkapan layar — bukan asumsi.

## Pagar
- Install/uninstall aplikasi dan perubahan SDK mengubah keadaan perangkat — pastikan sasaran (seri perangkat + paket) sudah benar sebelum menjalankan; tindakan destruktif (uninstall, hapus data aplikasi) butuh konfirmasi user.
- Screenshot dan layout dump dapat memuat kata sandi, token, atau notifikasi pihak ketiga — tangani sebagai data sensitif, jangan disebar.
- Tidak ada pengunduhan skrip instalasi, tidak ada piping dari jaringan ke shell, dalam keadaan apa pun.
