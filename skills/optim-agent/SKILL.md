# Optimasi Parameter Berbasis Bukti (Optim Agent)

Mengubah permintaan "tuning" yang samar menjadi eksperimen terbatas yang terukur: satu metrik skalar, ruang parameter yang jelas, baseline dulu, anggaran percobaan ditetapkan di muka, setiap percobaan tercatat, dan rekomendasi hanya dari bukti. Cocok untuk tuning yang benar-benar bisa diukur — bukan selera.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `optim-agent`, komunitas, Optim-Agent) — diadaptasi 29 Nov 2026. Tautan repo/dokumentasi asal dibuang; skill ini kerangka eksperimen murni dan tidak menjalankan framework luar apa pun.

## Kapan dipakai

- Menyetel parameter sistem yang bisa dikonfigurasi dengan hasil terukur: ambang notifikasi bot Telegram, parameter soak test PilarBox (ukuran batch commit SQLite, interval checkpoint WAL), pengaturan ekspor/render konten, atau parameter strategi konten yang dinilai dari metrik tayang.
- Ada godaan mengganti banyak setelan sekaligus berdasarkan firasat.

Bukan untuk: tujuan yang murni subjektif dan tidak bisa diskor konsisten, perbaikan bug satu kali, atau eksperimen yang belum diizinkan user bila memakan biaya/compute berbayar.

## Metode

1. **Satu kalimat sasaran.** Maksimalkan/minimalkan SATU metrik skalar (skor, latensi, biaya, akurasi, retensi) — ditulis sebelum percobaan apa pun.
2. **Daftarkan parameter yang bisa disetel:** rentang sah, tipe, nilai bawaan, dan kombinasi terlarang. Parameter harus bermakna operasional, bukan kenop arbitrer.
3. **Baseline dulu.** Ukur konfigurasi saat ini sebelum mengusulkan percobaan apa pun; tanpa baseline tidak ada "peningkatan".
4. **Tetapkan anggaran di muka:** jumlah percobaan, waktu, atau biaya. Jalankan satu per satu; eksekusi paralel atau eksperimen mahal/berbayar hanya dengan persetujuan eksplisit user.
5. **Catat setiap percobaan:** parameter, nilai metrik, catatan, dan status gagal. Percobaan gagal adalah data — catat penyebabnya, jangan dibuang agar rekomendasi tidak bias.
6. **Bandingkan secara jujur:** hasil terbaik vs baseline DAN vs strategi pencarian sederhana (mis. acak/grid kecil) bila memungkinkan.
7. **Berhenti** saat anggaran habis, peningkatan mendatar, atau percobaan berikutnya tidak bisa dibenarkan oleh bukti.
8. **Laporkan:** konfigurasi yang direkomendasikan, keuntungan terukur, trade-off-nya, dan validasi yang masih dibutuhkan sebelum produksi (uji pada data/s skenario terpisah, seed baru, atau periode lain).

## Pagar

- Tidak ada jaminan optimum global; hasil bergantung pada mutu metrik, derau, dan desain ruang pencarian.
- Konfigurasi hasil tuning untuk sistem yang berdampak ke user/keuangan/keamanan wajib ditinjau domainnya sebelum diterapkan — untuk PilarBox, gerbang soak test yang sudah ditetapkan tetap berlaku di atas hasil tuning apa pun.
