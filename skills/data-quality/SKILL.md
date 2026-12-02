# Kualitas Data (Data Quality)

Memvalidasi dataset dan membangun pemeriksaan kualitas ke dalam pipeline: profiling, validasi skema dan batasan, pemeriksaan kesegaran dan kelengkapan, deteksi anomali, dan menggagalkan pipeline dengan benar.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `data-quality`, MIT) — diadaptasi 29 Nov 2026. Untuk membersihkan/membentuk ulang data dengan Python gunakan keahlian pandas yang ada; skill ini tentang gerbang validasinya.

## Kapan dipakai

- "Metrik ini terlihat salah" / "Data kemarin hilang" / "Tambahkan pemeriksaan ke pipeline".
- Memvalidasi berkas sebelum dimuat ke sistem (relevan langsung: impor data SID Retail Pro, sinkronisasi katalog, dan pipeline laporan).

## Alur kerja

1. **Profil sebelum percaya** — jumlah baris, tingkat null, kardinalitas, min/maks, dan distribusi tiap kolom. Skema terdokumentasi dan data sebenarnya lebih sering berbeda daripada tidak.
2. **Validasi skema di batas** — keberadaan kolom, tipe, dan nullability, diperiksa saat ingest. Kolom yang diam-diam bertambah atau tipe yang berubah di hulu adalah penyebab putus pipeline paling umum.
3. **Tegaskan aturan bisnis** — keunikan kunci, integritas referensial, rentang sah, format. `total >= 0` adalah aturan; tegaskan.
4. **Periksa kesegaran dan volume** — apakah datanya baru, dan apakah volumenya kira-kira seperti biasanya? Pipeline yang "berhasil" pada berkas kosong adalah kegagalan yang paling sulit disadari.
5. **Karantina, jangan buang** — baris gagal masuk tabel karantina BESERTA alasannya. Membuangnya diam-diam menghancurkan bukti yang dibutuhkan untuk memperbaiki sumbernya.
6. **Gagal dengan keras dan berhenti** — pipeline yang melanjutkan melewati gerbang kualitas yang gagal telah menerbitkan data buruk. Berhenti, beri peringatan, dan biarkan versi baik terakhir tetap live.

## Aturan yang mengikat

- Pipeline yang berhasil dengan nol baris adalah jenis keberhasilan paling berbahaya. Selalu tegaskan volume minimum yang diharapkan.
- Periksa distribusinya, bukan hanya skemanya: kolom yang secara teknis sah tetapi tingkat null-nya melonjak dari 2% ke 60% semalam menandakan hulu yang rusak — tak ada pemeriksaan tipe yang menangkapnya.
- Pemeriksaan kualitas milik pipeline, bukan pekerjaan terpisah yang berjalan sesudahnya; saat itu data sudah dikonsumsi.
- Gagalkan pipeline pada pelanggaran aturan keras (kunci utama ganda); beri peringatan pada yang lunak (distribusi tak biasa). Memperlakukan semua sebagai fatal melatih orang menonaktifkan pemeriksaan.
- Versikan ekspektasi bersama skema data. Aturan yang benar tahun lalu bisa salah sekarang — perbarui dengan sengaja, bukan dihapus karena frustrasi.
- Setiap baris karantina wajib membawa alasannya; "gagal validasi" tanpa alasan tidak bisa ditindaklanjuti.

## Keluaran

- Profil data sebagaimana adanya, pemeriksaan validasi yang berjalan pada setiap muatan, jalur karantina + peringatan, dan keputusan terbit/tahan yang eksplisit.
