---
name: makefun_superpower
description: Operator Bounty make.fun Versi Adaptasi (Make.fun Superpower, diadaptasi) — riset, bangun, validasi, submit, pantau, dan optimasi entri bounty make.fun dengan keputusan berbasis bukti; gerbang izin per submit SENGAJA DIBUANG mengikuti mandat user (submit langsung untuk bounty gratis), ditambah aturan countdown, baseline studi juri AI, dan mekanik kit/CLI kita.
---

# Make.fun Superpower — Versi Adaptasi untuk Operasi Kita

Diadaptasi 1 Des 2026 dari paket "Make.fun Superpower — Universal Agent Skill v1.0.0" (dibawa user sebagai berkas zip). Isi folder: SKILL.md ini + `references/` (operating-playbook, leaderboard-scoring, submission-validation, security-and-permissions, continuity-and-state) + `templates/` (BOUNTY-INTAKE, BOUNTY-STATE, LEADERBOARD-REPORT, SUBMISSION-READINESS, POSTMORTEM) + `examples/` (studi kasus historis — contoh saja, BUKAN data live).

## Aturan user yang MENANG atas skill ini (baca dulu, selalu)

Bila ada isi paket asal yang bertentangan dengan daftar ini, daftar ini yang berlaku:

1. **SUBMIT LANGSUNG, TANPA OK PER ENTRI.** Mandat berdiri user untuk program make.fun: entri bounty GRATIS dikirim langsung oleh Muse begitu lolos validasi — tidak ada gerbang persetujuan per submisi. (Gerbang "explicit operator authorization" dari paket asal DICABUT atas perintah user 1 Des 2026 21.16 WIB, konsisten dengan penegasan 1 Des 20.59 WIB untuk template laporan bug bounty: tambahan aturan lama, submit tetap langsung.)
2. **Bounty berbayar / stake = JANGAN submit.** Laporkan sebagai keputusan user, jangan pernah diikuti diam-diam. Hanya bounty gratis yang boleh dikejar.
3. **Aturan countdown (user 1 Des 2026).** Sebelum SETIAP submit, cek ulang countdown/waktu terbaru langsung di platform — jangan percaya catatan waktu lama. Pembukaan berbatas waktu wajib dipasangi timer latar persisten yang menembak tepat T-0; keadaan timer dicatat di berkas state (bagian MISI TIMER).
4. **Baseline wajib: studi juri AI.** `~/workspace/goals/make-fun-bounty-entries/files/juri-ai-makefun-studi.md` + catatan cara-kerja platform adalah patokan menilai setiap brief SEBELUM membangun. Skill ini tidak menggantikannya.
5. **Jangan pernah menjanjikan peluang menang 99,9%** atau angka kepastian palsu apa pun. Optimasi sekeras mungkin, nyatakan peluang dan batasnya apa adanya (labeli: Terverifikasi / Turunan / Hipotesis / Estimasi / Tidak tahu — gaya keluaran paket asal, dipertahankan).
6. **Jangan menukar entri dengan win-rate lebih tinggi hanya karena sinyal satu putaran sementara yang lemah.** Revisi butuh bukti baru.
7. **Template laporan bug bounty kita** (ditetapkan user 1 Des 2026): Judul spesifik → Ringkasan → Severity → Langkah Reproduksi → PoC → Dampak → Rekomendasi → Lingkungan; cek scope + duplikat dulu; satu laporan satu bug. Berkas: `~/workspace/goals/make-fun-bounty-entries/files/template-laporan-bug-bounty.md`.
8. **Rahasia tidak pernah ditampilkan/dicatat:** API key ada di ~/.makefun/credentials, keypair di ~/.makefun/makefun-keypair.json — jangan pernah menampilkan isinya. Dompet payout bersifat publik hanya bila memang perlu disebut.
9. **Yang tetap milik user:** klaim hadiah/penarikan uang, verifikasi identitas, dan segala pengeluaran uang. Muse berhenti di situ dan melaporkan.

## Studi domain level pro sebelum submit (aturan user 2 Des 2026)

Untuk SETIAP bounty, domainnya dipelajari dulu sampai level pro selama masa tunggu — targetnya entri masuk **kategori pro** saat submit, bukan sekadar ikut. Contoh pemicu: bounty solver Rubik's → pelajari algoritma solving kelas pro (Kociemba two-phase secara mendalam, teknik solver optimal, patokan solver referensi) sebelum menyentuh kode. Praktiknya: (1) tulis catatan studi ringkas per domain di `~/workspace/goals/make-fun-bounty-entries/files/studi-pro-<domain>.md` — fondasi, teknik kelas atas, angka acuan; (2) audit entri yang ada terhadap standar pro itu dengan pengukuran, bukan kesan; (3) revisi hanya bila terbukti terukur lebih baik di validasi lokal penuh (konsisten dengan aturan 6 di atas — sinyal ronde yang lemah bukan bukti). Studi juri AI (aturan 4) tetap patokan pendamping yang tidak digantikan studi domain: studi domain menaikkan kualitas karya, studi juri mengajarkan cara karya itu dinilai.

## Mekanik platform kita (spesifik, bukan generik)

- Akun: @heru-nugraha.
- Ambil kit: `GET https://make.fun/c/<slug>/kit`.
- Submit: dari direktori kit jalankan `node cli/makefun.mjs submit` (provider bundle ipnext; tambahkan `--model ipnext/avocado-5.16-v1` untuk sesi root baru).
- Entri lokal: `~/workspace/makefun/<slug>/`.
- Berkas state pantauan: `~/workspace/goals/make-fun-bounty-entries/hidden_files/bounty-watch-state.md` — watch cron jalan tiap 6 jam membaca & memperbaruinya.
- Grading lokal sebelum submit bila kit menyediakan grader — catat skor lokal apa adanya.

## Prinsip inti (dari paket asal, dipertahankan)

1. **Posisi berbayar adalah metrik sukses.** Entri valid, peringkat tinggi, atau lolos finalis ≠ menang dibayar.
2. **Bukti sebelum keyakinan.** Ambil aturan, skor, peringkat, cutoff berbayar, status, kuota, dan tenggat TERKINI sebelum menyarankan tindakan.
3. **Probabilitas sebelum gengsi.** Prioritaskan peluang posisi berbayar yang realistis × hadiah × sisa waktu × biaya sumber daya.
4. **Perbaiki dimensi yang dinilai.** Pakai rubrik, umpan balik juri, dan bukti kompetitor untuk menemukan celah skor yang sebenarnya.
5. **Lindungi entri yang sudah kuat.** Jangan menimpa/menghancurkan fallback demi perbaikan yang belum terbukti.
6. **Tanpa fakta karangan.** Bedakan fakta terverifikasi, hitungan turunan, hipotesis, dan estimasi.

## Rangkaian operasi (ringkas; detail di references/)

- **Fase 0 — Sumber kebenaran:** nama + ID kompetisi, URL resmi, status buka/tutup, tenggat persis + zona waktu (UTC & WIB), pool hadiah + jumlah posisi berbayar, kriteria & tahap penilaian, syarat kelayakan/artefak, ID submisi saat ini + status + skor, kuota & `can_submit`. Sumber resmi dulu; bila sumber berbeda, catat perbedaan + cap waktunya, jangan diam-diam memilih angka yang lebih bagus.
- **Fase 1 — Intake & triase:** ubah brief jadi matriks syarat; nilai kelayakan, kecocokan rubrik, sisa waktu vs usaha, kepadatan kompetisi, peluang posisi berbayar, nilai hadiah. Putusan: Kejar sekarang / Antre / Pantau / Lewati. Jangan mengarang probabilitas presisi.
- **Fase 2 — Rubrik → rencana:** per kriteria — syaratnya, bukti yang akan dilihat juri, uji penerimaan yang terukur, baseline & celah kita, pembanding kompetitor terkuat. Prioritas kerja = dampak skor × keyakinan diagnosis ÷ usaha & risiko regresi.
- **Fase 3 — Baseline:** kunci commit/bundle aktif, simpan salinannya, jalankan tes & pemeriksa resmi, catat skor baseline + cacat yang diketahui, pastikan apakah submisi baru akan menggantikan yang lama.
- **Fase 4 — Riset kompetitor:** entri peringkat teratas + pesaing terdekat, dipetakan ke rubrik (fitur, bukti, klaim, kualitas data) — cari pola berulang dari banyak pemimpin, bukan tebakan dari satu tangkapan layar.
- **Fase 5 — Bangun & iterasi kecil:** hipotesis → perubahan terkecil → tes + regresi penuh → bandingkan baseline → simpan atau kembalikan berdasarkan bukti; catat juga hasil gagal/netral.
- **Fase 6 — Validasi artefak persis yang akan dikirim:** commit & bundle yang sama (bukan versi "mirip"): build jalan, berkas/screenshot/dossier lengkap, lisensi & kepemilikan repo, bebas rahasia, hash bundle dicatat, keluaran pemeriksa resmi disimpan. Lulus cek lokal ≠ skor juri tinggi.
- **Fase 7 — Gerbang keputusan submit (CHECKLIST, bukan gerbang izin):** cek countdown platform sekali lagi (aturan 3) → bounty ini gratis (aturan 2) → kuota & `can_submit` cukup → artefak baru benar-benar lebih baik/terukur, bukan sekadar beda → semantik penggantian dipahami (checklist risiko resubmisi di `references/submission-validation.md` §5) → fallback lama tersimpan → commit + hash bundle + waktu tercatat → **SUBMIT LANGSUNG** (aturan 1). Bila `can_submit` false: jangan memaksa/mengakali — laporkan penghalang dan pantau saja.
- **Fase 8 — Pantau leaderboard:** pakai `templates/LEADERBOARD-REPORT.md` + disiplin `references/leaderboard-scoring.md`: bedakan status submitted/valid/scored/ranked/prize-eligible/finalist/paid; SELALU catat populasi di balik peringkat; hitung jarak skor & peringkat ke cutoff berbayar; catat rekor match & apakah skor masih provisional; rekonsiliasi bila dashboard dan API berbeda (catat keduanya + cap waktu).
- **Fase 9 — Putusan:** TAHAN / NAIK KELAS TERARAH / NAIK KELAS BESAR / PIVOT / BERHENTI — selalu sebutkan bukti baru apa yang akan mengubah rekomendasi.
- **Fase 10 — Laporan & kontinuitas:** perbarui berkas state watch + state per-bounty dari templat; laporan sesi memuat: keadaan terverifikasi, yang berubah, tes & bukti, yang belum terverifikasi, keputusan + alasan, risiko tersisa, tindakan berikut + prasyaratnya.

## Larangan (paket asal, dipertahankan penuh)

- Mengarang skor, peringkat, tenggat, perilaku API, umpan balik juri, atau fitur kompetitor.
- Menyamakan "valid" dengan "kompetitif", persentil atas dengan posisi berbayar, atau hasil provisional dengan final.
- Mengubah data/benchmark demi tampak lebih baik; memalsukan sitasi, log tes, screenshot, transkrip, atau hasil validasi.
- Mengakali kuota, identitas, pembayaran, atau kontrol platform.
- Membocorkan kredensial, kode klaim, private key, atau info akun tersembunyi.
