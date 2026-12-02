# LibreOffice Calc untuk Spreadsheet (LibreOffice Calc)

Playbook spreadsheet lokal dengan LibreOffice Calc headless: membuat, mengonversi (ODS/XLSX/CSV/PDF), dan memverifikasi spreadsheet — jalur yang dipakai produk spreadsheet user (kalkulator tabungan Planner Umrah, Kalkulator Fee Marketplace, daftar harga dari backup SID) agar formula terverifikasi hitung-ulang, bukan dipercaya begitu saja.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `libreoffice/calc`, personal) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — dibuang dari versi asal: skrip Python-UNO dengan listener soket jaringan dan baris instalasi paket (`pip install …`); dipertahankan: alur konversi headless + praktik baik + peringatan batas konversinya.

## Kapan dipakai

- Membuat/mengonversi spreadsheet produk digital (.xlsx untuk Lynk.id) dan memeriksa hasilnya.
- Menghitung ulang formula secara independen untuk verifikasi (buka hasil konversi, baca nilai terhitung, bandingkan dengan harapan manual).
- Konversi batch berkas spreadsheet antarformat.

## Alur inti (headless)

```bash
# Konversi satu berkas (jalankan di direktori keluaran khusus tugas)
soffice --headless --convert-to xlsx berkas.ods
soffice --headless --convert-to csv  berkas.xlsx
soffice --headless --convert-to pdf  berkas.ods
soffice --headless --convert-to ods  berkas.xlsx
```

Format masukan yang didukung: ODS, XLSX, XLS, CSV, DBF, HTML. Keluaran: ODS, XLSX, XLS, CSV, PDF, HTML.

## Praktik baik

- Pakai named range untuk kejelasan; dokumentasikan formula kompleks di sel catatan/lembar terpisah.
- Validasi data untuk sel masukan pengguna (daftar pilihan, rentang angka) agar kalkulator tidak mudah rusak.
- Untuk pertukaran data gunakan CSV — dengan delimiter & encoding dinyatakan eksplisit; CSV hanya membawa SATU lembar, nyatakan lembar mana.
- Simpan templat untuk laporan/kalkulator berulang; versi-kan hanya berkas sumber yang tidak sensitif.
- Tangani kegagalan konversi secara eksplisit: keluar 0 saja TIDAK cukup — periksa berkas hasil ada, tidak kosong, tipenya benar, dan baca kembali isinya (termasuk nilai formula terhitung) sebelum menyatakan berhasil.

## Pagar & batas

- **Makro & tautan eksternal**: membuka dokumen tak tepercaya dapat memicu makro/tautan luar — buka masukan tak tepercaya dengan makro & pembaruan tautan dimatikan, di lingkungan terisolasi; jangan menjalankan makro dari berkas asing.
- **Kehilangan konversi itu nyata**: tata letak, formula, tautan, catatan, dan fitur multi-lembar bisa hilang/berubah antarformat. Simpan berkas asli; laporkan perbedaan yang ditemukan, jangan diam-diam menerima hasil konversi sebagai setara.
- **Jangan memasang paket/perangkat lunak dari skill ini**; bila LibreOffice/binding tidak tersedia, laporkan sebagai blocker ke user.
- Jangan menghentikan proses LibreOffice milik tugas lain/user; kerjakan dengan profil/direktori keluaran milik tugas sendiri.
- Data harga/keuangan toko yang sensitif tidak dimasukkan ke repositori publik atau layanan luar mana pun.
