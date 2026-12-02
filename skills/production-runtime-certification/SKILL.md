# Sertifikasi Runtime Produksi (Production Runtime Certification)

Memberi vonis rilis berbasis bukti segar — PASS / FAIL / BLOCKED per gerbang — yang membedakan "kode bagus", "CI hijau", "deploy berhasil", dan "layanan benar-benar hidup sehat" sebagai empat hal berbeda.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `production-runtime-certification`, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — metodologi read-only; adaptasi ini menambahkan penekanan staging & backup sesuai aturan kelompok devops: tidak ada perintah destruktif ke produksi.

## Kapan dipakai

- Sebelum menyatakan rilis superapp billing TB Pilar Utama / PilarBox Kasir siap dipakai kasir sungguhan.
- Setelah deploy ketika CI hijau tetapi kesehatan runtime belum diketahui.
- Serah terima layanan ke operasi/klien dengan vonis yang bisa direproduksi.

Bukan pengganti: uji penerimaan fitur, review keamanan, uji beban, atau latihan disaster-recovery.

## Kontrak sebelum mulai

Sepakati dulu: revisi sumber persis, repo, lingkungan target (staging vs produksi), identitas deploy/artefak, endpoint health & readiness, versi skema/migrasi yang diharapkan, rute kritis, dan batas probe yang diizinkan. Bila target/otorisasi/kriteria sukses ambigu → berhenti dan minta klarifikasi. **Uji di staging dulu; produksi hanya diprobe read-only.**

## Model bukti

Setiap gerbang bernilai satu dari: **PASS** (bukti segar memenuhi kriteria), **FAIL** (bukti segar membantah), **BLOCKED** (tidak bisa diuji — akses/alat/dependensi tidak ada), **NOT APPLICABLE** (dikecualikan dengan alasan tertulis). BLOCKED bukan PASS. Vonis akhir: **GREEN** hanya bila semua gerbang wajib PASS; ada FAIL → **RED**; ada BLOCKED tanpa FAIL → **BLOCKED**.

## Alur 8 langkah

1. **Kunci subjek** — revisi immutable + artefak yang terdeploy harus cocok; nama branch/"deploy terbaru" bukan bukti.
2. **Sumber & CI** — jalankan validasi/test pada revisi terkunci; periksa job CI wajib untuk revisi yang sama (kesimpulan + waktu), bukan satu job atau run lama.
3. **Identitas deploy** — lingkungan melaporkan revisi/digest yang diharapkan; catat identifier tanpa menyalin rahasia/konfigurasi sensitif.
4. **Keadaan database** — cek status migrasi/versi skema secara read-only. DILARANG menerapkan/rollback/memperbaiki migrasi dalam sertifikasi — itu mutasi terpisah yang butuh izin + rencana pemulihan + **backup terverifikasi sebelum menyentuh apa pun**.
5. **Liveness vs readiness** — uji terpisah: liveness = proses merespons; readiness = sanggup melayani (dependensi siap). Catat waktu, target, kode status, ringkasan respons terbatas, latensi. Redaksi token/cookie/hostname internal/alamat DB.
6. **Rute kritis** — smoke suite terkecil yang membuktikan perjalanan utama (untuk kasir: login kasir → buat transaksi → cetak/riwayat). Pakai data sintetis/test, identitas uji berhak paling kecil; jangan mengubah data pelanggan asli.
7. **Sinyal operasional** — periksa jendela deploy: crash loop, exception tak tertangani, error rate naik, sumber daya habis. Tidak ada akses log = BLOCKED, bukan "sehat".
8. **Vonis** — terbitkan matriks bukti, risiko tersisa, dan vonis persis; pisahkan observasi dari inferensi.

## Format laporan

```text
SERTIFIKASI RUNTIME PRODUKSI
Lingkungan: <target> | Revisi: <immutable> | Artefak: <id> | Diamati: <waktu>
SUMBER: PASS|FAIL|BLOCKED|NA   CI: …   IDENTITAS DEPLOY: …
MIGRASI DB: …   LIVENESS: …   READINESS: …   RUTE KRITIS: …   SINYAL OPS: …
VONIS: GREEN|RED|BLOCKED
Bukti: <perintah/cek, run ID, waktu, hasil terbatas>
Risiko tersisa: <tidak ada / daftar eksplisit>
```

## Jebakan umum

- CI hijau dianggap layanan sehat → uji identitas deploy, migrasi, readiness, rute, sinyal secara mandiri.
- Liveness dianggap readiness → readiness yang sadar dependensi atau catat BLOCKED.
- Smoke test mengubah data pelanggan → probe non-destruktif / data sintetis dengan kebijakan bersih-bersih.
- Akses hilang dilaporkan sukses → BLOCKED.
- Kredensial masuk bukti → catat identifier & hasil terbatas saja.

## Batas

- Vonis berlaku sesaat, untuk satu revisi + satu lingkungan; kedaluwarsa begitu artefak/konfigurasi/skema/dependensi berubah.
- Smoke lulus tidak membuktikan kapasitas, keamanan, atau kebenaran bisnis di luar cakupan yang disepakati.
