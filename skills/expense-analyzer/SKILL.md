# Penganalisis Pengeluaran (Expense Analyzer)

Menganalisis mutasi rekening/daftar pengeluaran menjadi gambaran yang bisa ditindaklanjuti: kategorisasi, ringkasan per kategori, deteksi anomali, tren, dan rekomendasi penghematan terukur. Cocok untuk keuangan pribadi maupun arus kas usaha kecil.

> Diadaptasi dari vantaflow/claude-skills-collection (skill `expense-analyzer`, MIT; naskah asal Prancis) — diterjemahkan & diadaptasi 29 Nov 2026: contoh label Prancis diganti label Indonesia, pagar privasi dipertahankan. Bukan nasihat keuangan personal; ini analisis data yang diberikan pengguna.

## Kapan dipakai

- "Analisis pengeluaran saya bulan ini", meninjau mutasi e-banking/CSV, mencari kebocoran langganan, memisahkan pengeluaran usaha dan pribadi (relevan: kas TB Pilar Utama dan keuangan pribadi user).

## Alur kerja

0. **Normalisasi** — terima CSV mutasi atau daftar informal; bentuk ulang menjadi tabel terstruktur (tanggal, keterangan, debit, kredit, jumlah) sebelum analisis. Baris ambigu didaftar eksplisit dengan kategori usulan bawaan — jangan ditebak diam-diam.
1. **Kategorisasi** — kelas tiap baris ke kategori (perumahan, transport, pangan, kesehatan, langganan, hiburan, tabungan/investasi, usaha, lain-lain) memakai kata kunci keterangan (mis. sewa, PLN, BPJS, bensin, Indomaret/Alfamart, GoFood, Netflix, transfer antar-rekening). Aturan keputusan: kata kunci dikenal → kategori langsung; tidak → heuristik jumlah + konteks; tak pasti → tandai `?` dan nyatakan aturan yang dipakai.
2. **Ringkasan per kategori** — total, % dari pendapatan bersih (bila diberikan) atau % dari total pengeluaran, jumlah transaksi. Acuan kasar 50/30/20 (kebutuhan ≤ 50%, keinginan ≤ 30%, tabungan ≥ 20% dari pendapatan bersih) sebagai pembanding, bukan vonis.
3. **Deteksi anomali (sistematis)** — (1) duplikat: keterangan + jumlah sama dalam < 3 hari; (2) langganan terlupakan: pengulangan bulanan kecil yang tak disadari (uji coba gratis yang menjadi berbayar); (3) lonjakan tak biasa: jumlah > 2× median kategorinya; (4) tagihan hantu: keterangan tak dikenal + jumlah bulat berulang; (5) biaya bank: admin, denda, biaya transfer. Tiap anomali: keterangan persis, jumlah, tanggal, dampak tahunan terproyeksi.
4. **Tren (hanya bila ≥ 2 periode)** — variasi bulanan per kategori (Rp dan %), kategori yang naik terus, saldo rata-rata bulanan (pendapatan − pengeluaran). Satu bulan data = TANPA klaim tren.
5. **Lima pos terbesar** — transaksi/subkategori terbesar dengan dampak tahunan terproyeksi (× 12 bila berulang) dan ada/tidaknya tuas tindakan.
6. **Rekomendasi penghematan** — 3–6 usulan, TERUKUR dalam rupiah dan bisa dilakukan, diurutkan dari potensi terbesar. Jangan mengusulkan "optimasi" pada pos yang sudah wajar.

## Pagar

- Nada netral faktual: JANGAN menghakimi pilihan konsumsi.
- Jangan mengarang keterangan/kategori yang tak ada di data; jangan membulatkan angka di perhitungan antara (pembulatan hanya di tampilan).
- Mata uang mengikuti data; bila campuran, konversi pada kurs yang dinyatakan dan tandai.
- PRIVASI: jangan pernah mengulang nomor rekening, nomor kartu, IBAN, atau data pribadi yang terdeteksi di keterangan — samarkan dalam keluaran.
- Untuk pekerja lepas/usaha: pisahkan pengeluaran usaha dan pribadi sejak awal, dan tandai pengeluaran usaha yang berpotensi dapat dibukukan/dikurangkan sesuai aturan pajak yang berlaku (tanpa menyatakan kepastian pajak — itu wilayah konsultan pajak).
- Tawarkan ekspor hasil sebagai CSV/Markdown untuk arsip; sarankan tinjauan langganan berkala (triwulanan, bukan tahunan).
