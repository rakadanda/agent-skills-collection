# Pelaporan Evaluasi Agen (Agent Evaluation Reporting)

Mengubah hasil uji agen/otomasi mentah menjadi laporan yang siap diputuskan tanpa menyembunyikan kegagalan: hasil otonom, terbantu manusia, gagal, timeout, dan tidak valid dipisah tegas, dan setiap angka menyebut penyebutnya. Pasangan alami gerbang hari ke-14/30 user — vonis "lanjut/henti" hanya sah bila populasi angkanya jujur.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `agent-evaluation-reporting`, self/Whxuan0701, risk: none di katalog) — diadaptasi 29 Nov 2026. Tanpa pemotongan keamanan; rujukan tool asing dibuang, konteks disesuaikan ke evaluasi program & otomasi Muse.

## Kapan dipakai

- Melaporkan hasil pilot/uji berulang: batch produksi konten, run cron, uji soak PilarBox, sweep bug bounty, atau perbandingan dua versi prompt/alur kerja.
- Hasil campuran: ada yang berhasil sendiri, ada yang baru berhasil setelah dibantu/diulang.
- Membandingkan dua pendekatan dan harus memutuskan mana yang benar-benar lebih baik.

## Metode

### 1. Bekukan kontrak perbandingan
Catat sebelum membaca hasil: himpunan tugas & cara sampling, model/versi prompt/kebijakan, versi tool, rubrik penilai, batas waktu & kebijakan ulang (retry), anggaran, lingkungan, dan kebijakan intervensi manusia. Beri label konfigurasi yang stabil. Bila satu kondisi material berbeda antar-run, tandai perbandingan **tidak setara** — laporkan sebagai observasi arah saja, jangan klaim sebab-akibat.

### 2. Buku besar hasil yang saling lepas
Klasifikasikan SETIAP percobaan tepat satu kali:
- `autonomous_success` — tuntas tanpa intervensi manusia.
- `assisted_success` — tuntas hanya setelah manusia turun tangan.
- `failure` — berakhir gagal dan bisa dievaluasi.
- `timeout` — kehabisan batas waktu/langkah yang dinyatakan.
- `invalid` — tidak pernah dievaluasi secara sah (lingkungan/input/harness rusak).

Simpan ID percobaan, ID tugas, indeks retry, hasil, jumlah intervensi, durasi, biaya, bukti penilai, dan alasan invalid. Run invalid dan retry TIDAK pernah dibuang diam-diam. Buat juga rollup per-tugas unik: hasil percobaan pertama + hasil akhir setelah kebijakan retry yang sudah ditetapkan.

### 3. Kunci setiap metrik ke penyebutnya
Dengan N_all = semua percobaan (termasuk retry), N_eval = N_all − N_invalid, T_all = tugas unik terjadwal, T_eval = tugas dengan hasil sah:
- sukses otonom = N_autonomous / N_eval
- sukses terbantu = N_assisted / N_eval
- non-tuntas = (N_failure + N_timeout) / N_eval
- laju invalid = N_invalid / N_all
- penyelesaian tugas akhir = T_eventual / T_eval; pengiriman operasional = T_eventual / T_all

Selalu tulis hitungan di samping persen. Bedakan tegas metrik level-percobaan vs level-tugas. Penyebut nol → metrik `unavailable` dan gerbang terkait `inconclusive`, bukan dibagi nol.

### 4. Latensi & biaya per populasi
Laporkan latensi sukses-otonom, latensi terbantu ujung-ke-ujung, dan waktu-ke-gagal secara terpisah. P50 khusus-sukses bukan P50 keseluruhan; median subgrup tidak bisa dirata-rata menjadi median gabungan. Persentil gabungan hanya dari observasi per-run, dengan kebijakan timeout dinyatakan.

### 5. Ketidakpastian & gerbang keputusan
Tampilkan ukuran sampel dan sebaran/interval di samping angka utama. Perbandingan: laporkan delta absolut dan pastikan kedua sisi berbagi kontrak beku yang sama; data hilang/kondisi beda/interval terlalu lebar → vonis `inconclusive`, bukan memilih pemenang. Petakan hasil ke gerbang yang ditetapkan SEBELUM hasil dibaca (ambang sukses otonom minimum, laju timeout maksimum, nol pelanggaran kritis, batas biaya/latensi); tiap gerbang divonis `pass` / `fail` / `inconclusive`. Sukses-rate saja tidak pernah cukup untuk menyatakan siap produksi.

## Format keluaran

```text
Kontrak: [label konfigurasi, himpunan tugas, kebijakan retry/timeout]
Percobaan terevaluasi: N_eval / N_all
Sukses otonom: x / N_eval = ..% | Terbantu: .. | Gagal+timeout: ..
Penyelesaian tugas akhir: T_eventual / T_eval = ..% | Invalid: N_invalid / N_all
Latensi: [per populasi, atau unavailable]
Gerbang: [nama = pass/fail/inconclusive]
```

## Batas

- Skill ini menyusun bukti evaluasi yang diberikan; ia tidak memvalidasi penilainya dan tidak mengarang catatan run yang hilang.
- Himpunan tugas kecil/bias menghasilkan angka yang tampak presisi tapi tidak mewakili — nyatakan itu.
