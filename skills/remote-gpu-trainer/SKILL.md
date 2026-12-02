# Pelatih GPU Sewa Jarak Jauh (Remote GPU Trainer) — Checklist Aman-Biaya

Daftar periksa menjalankan job GPU panjang di instance SEWAAN (RunPod, vast.ai, Lambda, AutoDL, Slurm/K8s) tanpa kehilangan uang atau hasil: meteran berjalan terus, disk bisa hilang saat terminate, dan checkpoint yang bisa dilanjutkan adalah tulang punggungnya. Relevan bila user suatu saat menyewa GPU untuk eksperimen model/transkripsi skala besar — saat ini belum ada proyek GPU aktif, jadi skill ini pagar preventif, bukan rutinitas.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `remote-gpu-trainer`, komunitas) — diadaptasi 29 Nov 2026. PEMOTONGAN: seluruh instruksi transport SSH (registrasi kunci, alias), pengiriman secrets lewat stdin, dan pola scp/rsync DIBUANG — koneksi dan kredensial mesin sewaan selalu urusan user lewat jalur aman yang sudah ada; skill ini hanya metodologi checklist.

## Kapan dipakai

- Sebelum menyewa GPU untuk training/inferensi batch panjang, dan selama job berjalan sampai teardown.
- Saat job GPU mati di tengah (OOM, NaN, spot preemption, koneksi putus) dan perlu triase.

## Sepuluh invarian (inti metode)

1. **Minimalkan wall-clock berbayar.** Smoke test murah di CPU lokal dulu (1–2 batch, logger mati) membunuh bug impor/konfigurasi/bentuk data hampir gratis — sebelum menyewa.
2. **Percaya artefak, bukan baris log.** Tulisan "saved/done" bisa bohong bila penulisan diam-diam gagal; verifikasi dengan memuat ulang artefaknya.
3. **Tahu apa yang selamat dari stop vs destroy.** Tiap platform beda: ada stop yang tetap menagih disk, ada terminate yang menghapus volume. Verifikasi fakta teardown/penagihan TERKINI dari dokumentasi resmi platform sebelum bertaruh uang/data — profil platform berubah.
4. **Disk mati di dimensi yang tidak diawasi.** Pantau inode (`df -i`), bukan hanya byte; cache tersembunyi lewat symlink sering jadi biang penuh.
5. **Jangan ubah input di bawah run yang hidup.** Skrip yang sedang berjalan dibaca per offset; menimpanya mengeksekusi ulang blok. Pakai nama berkas berversi.
6. **Rancang untuk retry.** Wrapper idempoten + bisa dilanjutkan; ulangi konfigurasi yang IDENTIK saat retry, jangan mengubah variabel sambil jalan.
7. **Checkpoint ke lokasi awet + resume otomatis adalah tulang punggung universal.** Simpan checkpoint berkala ke penyimpanan yang selamat dari penghentian, dan muat checkpoint terakhir tanpa syarat saat start — mekanisme ini yang selamat dari preemption, walltime kill, dan disconnect.
8. **Keputusan biaya & destruktif = keputusan user.** Jangan pernah auto-terminate/release atau menghapus berkas awet tanpa persetujuan eksplisit user.
9. **Peringatkan jam bahaya platform.** Timer auto-release instance mati, stop yang tetap menagih, purge saldo rendah — sampaikan ke user saat pertama kontak, bukan setelah kejadian.
10. **Kode seminimal mungkin, tapi jangan korbankan daya selamat.** Reuse stack bawaan image sebelum memasang apa pun; memangkas kode tidak boleh membuang checkpoint/resume, penulisan atomik, dan pencatatan seed.

## Alur 6 fase (checklist)

1. **Audit lingkungan** — GPU terlihat, anggaran disk checkpoint = ukuran ckpt × jumlah simpan + scratch, batas memori.
2. **Siapkan wrapper + gerbang smoke CPU** — smoke lolos 2 batch di lokal sebelum sewa.
3. **Luncurkan lepas (detached)** — job tetap hidup saat sesi putus; verifikasi ≤60 detik: sesi hidup, log pertama menunjukkan step/epoch yang diharapkan.
4. **Monitor awet** — untuk job >1–2 jam, pemantauan tidak boleh mati bersama sesi; klasifikasikan tiap kegagalan, jangan retry membabi buta.
5. **Triase kerusakan model** — OOM (turunkan batch/aktifkan checkpointing gradien), NaN (cek laju belajar & data), util GPU 0% (biasanya leher botol data/IO, bukan GPU).
6. **Agregasi + verifikasi + teardown** — GERBANG KERAS: hasil ditarik ke penyimpanan awet DAN diverifikasi dengan memuat ulang 100% SEBELUM teardown apa pun; teardown hanya setelah user menyetujui tindakan yang berdampak biaya itu.

## Batas

- Skill ini tidak menyewa, tidak menghubungkan, dan tidak memegang kredensial instance apa pun.
- Angka/fakta platform dari ingatan selalu diverifikasi ulang ke dokumentasi resmi saat dipakai.
