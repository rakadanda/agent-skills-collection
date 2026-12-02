# Perancang Sistem Memori Agen (Agent Memory Systems)

Merancang memori lintas-sesi untuk agen/sistem AI: jenis catatan, ruang lingkup per pengguna/tenant, retensi, dan cara mengambil kembali tanpa bocor antar-pengguna atau basi tanpa disadari. Acuan saat menilai/menambah sistem memori Muse sendiri, bot Telegram user, atau fitur memori pada superapp billing.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `agent-memory-systems`, vibeship-spawner-skills, Apache 2.0, Risk safe di katalog) — diadaptasi 29 Nov 2026. Sketsa integrasi historis versi asal tidak dibawa — ini kerangka desain, bukan kode siap pasang.

## Kapan dipakai
- Merancang fitur "mengingat pelanggan/preferensi" untuk bot/aplikasi user.
- Mendiagnosis memori yang mengambil catatan basi, bertentangan, atau milik pengguna lain.

## Metode
1. **Tiga jenis catatan, jangan dicampur:** semantik (fakta & preferensi), episodik (peristiwa/kejadian bertanggal), prosedural (cara melakukan sesuatu yang terbukti). Tiap jenis punya umur & aturan pembaruan berbeda.
2. **Ruang lingkup terikat identitas terverifikasi:** namespace per pengguna/tenant; akses persisten hanya untuk identitas yang terautentikasi. Uji penolakan lintas-identitas adalah syarat, bukan pelengkap.
3. **Tiap catatan membawa:** ID, sumber/bukti asal, cap waktu, versi/revisi. Catatan bertentangan TIDAK ditimpa diam-diam — dipertahankan sampai pemiliknya memutuskan, atau aturan konflik tertulis yang memutuskan.
4. **Retensi & izin menyimpan dinyatakan di depan:** apa yang disimpan, berapa lama, dan dasar izinnya; penghapusan yang diminta pemilik harus benar-benar menghapus.
5. **Kualitas pengambilan diukur terpisah dari volume simpanan:** uji dengan pertanyaan uji tertahan (held-out) — memori besar yang mengambil catatan salah lebih buruk daripada memori kecil yang tepat. Batasi jumlah hasil ambil per konteks.
6. **Migrasi penyimpanan/embedding:** pertahankan catatan asal, verifikasi isolasi sesudah migrasi, dan laporkan biaya/tujuan data ke penyedia luar sebelum data apa pun berpindah.

## Batas
- Jangan menyimpan kredensial, kunci, atau data sensitif yang tidak perlu ke memori mana pun — memori adalah permukaan kebocoran.
- Menerapkan perubahan persistensi hanya dalam otorisasi yang diberikan user.
