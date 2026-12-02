# Pengiriman Loop Tertutup Berbasis DoD (Closed-Loop Delivery)

Menyelesaikan tugas pembangunan/perbaikan sampai tuntas terhadap Definition of Done (DoD) yang eksplisit — implementasi, verifikasi lokal, putaran review, dan verifikasi runtime — tanpa user harus berulang kali menyuruh "sekarang tes", "sekarang cek lagi". Pasangan kerja mandat operator end-to-end user untuk superapp billing dan PilarBox.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `closed-loop-delivery`, komunitas) — diadaptasi 29 Nov 2026. Vonis audit: AMAN — metodologi proses murni; gerbang manusia untuk produksi & tindakan destruktif dari file asal dipertahankan dan diselaraskan dengan aturan persetujuan Muse.

## Kapan dipakai
- User memberi tugas kode/fix dan mengharapkan selesai ujung-ke-ujung.
- Tugas membentang: kode + test + review + verifikasi runtime di lingkungan dev.
Bukan untuk: tanya-jawab murni, deploy produksi tanpa persetujuan eksplisit, atau tugas yang terblokir akses/rahasia yang memang hanya user bisa beri (laporkan sebagai satu blocker yang jelas).

## Masukan wajib (tetapkan sekali di awal)
Tujuan tugas, kriteria penerimaan (DoD) yang bisa dites, lingkungan sasaran (default: dev/lokal), dan anggaran putaran review bila user menetapkannya. Bila DoD hilang: usulkan DoD konkret sendiri dan lanjut — jangan berhenti hanya untuk bertanya hal yang bisa diusulkan.

## Alur
1. **Definisikan DoD.** Ubah permintaan menjadi kriteria teruji. Contoh: "alur penjualan offline: transaksi tersimpan lokal dengan nomor sementara, lalu tersinkron menjadi nomor resmi server saat online, tanpa duplikasi faktur."
2. **Implementasi minimal** yang memenuhi DoD — lingkup ketat pada tujuan, tanpa perbaikan sampingan tak diminta.
3. **Verifikasi lokal:** test terfokus dulu, lalu pemeriksaan lebih luas bila perlu. Bukti, bukan kesan.
4. **Putaran review:** kumpulkan komentar review dalam batch berjendela (jangan polling pendek berisik: ±3 mnt, ±6 mnt, ±10 mnt), klasifikasikan valid vs tidak bisa ditindaklanjuti, perbaiki yang valid, verifikasi ulang.
5. **Verifikasi runtime di dev** (hanya target dev yang sudah diizinkan): buktikan perilaku terhadap DoD lewat respons API/log/tangkapan nyata.
6. **Keputusan selesai:** laporkan "selesai" HANYA bila semua butir DoD lulus. Bila belum: lanjutkan loop atau berhenti pada kondisi berhenti yang jelas dan laporkan butir yang gagal + alasannya.

## Gerbang manusia (wajib izin, jangan diulang bila sudah diberikan untuk lingkup persis itu)
- Deploy produksi/staging di luar lingkup yang disepakati.
- Operasi destruktif: penulisan ulang riwayat git, force push, penghapusan data.
- Perubahan yang menyentuh uang, kredensial, atau data pelanggan nyata.

## Anti-pola
- Mengklaim selesai berdasarkan besar diff atau "kode sudah ditulis" — ukuran keberhasilan adalah DoD.
- Menghitung test yang lulus karena retry sebagai lulus biasa.
- Memperluas lingkup diam-diam saat loop berjalan; temuan sampingan dicatat, bukan dikerjakan tanpa izin.
