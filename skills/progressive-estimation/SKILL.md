# Estimasi Progresif PERT (Progressive Estimation)

Mengestimasi pekerjaan pengembangan campuran manusia+agen (mis. fitur superapp billing TB Pilar Utama, PilarBox, bot Telegram) dengan estimasi tiga titik PERT, asumsi yang dinyatakan eksplisit, dan kalibrasi dari waktu aktual — bukan angka tunggal yang terdengar pasti.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `progressive-estimation`, komunitas, author Enreign) — diadaptasi 29 Nov 2026. Vonis audit: AMAN (teks metodologi murni, tanpa perintah/kredensial). Format keluaran tracker asing (Linear/Jira/dll.) diganti catatan kerja Muse.

## Kapan dipakai

- Menaksir durasi/biaya fitur baru sebelum memutuskan masuk antrean bangun atau tidak.
- Memecah rencana besar (fase SaaS multi-tenant, rilis PilarBox) menjadi batch tugas yang bisa dijadwalkan.
- Menjawab "kira-kira berapa lama" dengan rentang jujur, bukan janji.

## Metode

1. **Tentukan mode kerja**: manusia saja, campuran (user + Muse), atau agen-dulu. Mode menentukan pengali kecepatan yang masuk akal.
2. **Catat lingkup dulu**: ruang lingkup, dependensi, kriteria selesai, dan apakah angka berarti *effort* atau *waktu berlalu* (elapsed). Estimasi tanpa lingkup tertulis tidak berlaku.
3. **Klasifikasikan tiap tugas**: ukuran XS–XL, kompleksitas, risiko (hal baru vs pernah dikerjakan).
4. **Tiga titik per tugas**: Optimistis (O), Paling mungkin (M), Pesimistis (P) — satuan sama, O ≤ M ≤ P. Tulis alasan di balik tiap batas (dependensi, antrean review user, uji perangkat nyata).
5. **Hitung PERT**: nilai harapan E = (O + 4M + P) / 6; simpangan SD ≈ (P − O) / 6. Contoh asal: O=2, M=4, P=12 jam → E=5 jam, SD≈1,67 jam. Ini asumsi pemodelan, bukan kepastian terukur.
6. **Komitmen pakai ujung atas**: untuk janji/tanggal pakai kisaran P75–P90 secara kualitatif; jangan menurunkan persentil langsung dari rata-rata tanpa model distribusi yang dinyatakan.
7. **Jumlahkan dengan dependensi**: total proyek bukan sekadar jumlah E — tambahkan waktu antre, review user, risiko yang berkorelasi, dan kapasitas manusia yang terbatas (user sendiri yang login/verifikasi/pembayaran).
8. **Kalibrasi**: catat aktual vs estimasi per tugas selesai; pakai tugas selesai yang sebanding untuk memperbaiki pengali berikutnya. Tanpa data aktual, sajikan skenario berlabel ("bila lancar / bila ada hambatan X"), jangan mengklaim pengali "berbasis riset".

## Pagar

- Estimasi adalah alat keputusan, bukan janji ke pelanggan; sampaikan sebagai rentang + asumsi.
- Jangan mengarang kecepatan agen; pengali hanya dari catatan aktual proyek user sendiri.
- Kalibrasi basi (tim/tool berubah) → kalibrasi ulang sebelum estimasi batch besar.
