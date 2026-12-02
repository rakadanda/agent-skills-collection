# Orkestrasi Agen Paralel (Parallel Agent Orchestration)

Mengkoordinasikan banyak agen AI yang bekerja bersamaan pada satu basis kode/proyek tanpa saling menimpa: lingkup terpisah tegas per agen, integrasi berurutan yang ditinjau, dan checkpoint git sebelum pekerjaan besar.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `antigravity-agent-manager`, komunitas) — diadaptasi 29 Nov 2026. Audit: POTONG berat — seluruh bagian pemasangan & konfigurasi Google Antigravity (unduh aplikasi kedua, dual-window IDE eksternal) DIBUANG karena tool itu tidak dipakai di lingkungan Muse; yang dipertahankan hanya prinsip orkestrasinya, dipetakan ke subagent/workflow Muse.

## Kapan dipakai

- Tugas besar yang dipecah ke beberapa subagent/workflow Muse sekaligus (riset multi-kategori, produksi batch, audit multi-bagian).
- Beberapa agen menyentuh repo yang sama (mis. superapp billing: backend Go, frontend, pengujian) dalam waktu bersamaan.

## Prinsip

1. **Lingkup per agen ditulis eksplisit** — peran + direktori/berkas target + larangan keluar lingkup, di dalam prompt tugasnya. Contoh pola: "Peran: agen backend. Target: /server saja. Jangan edit berkas di luar /server." Prompt folder bukan kendali akses — ia disiplin koordinasi, jadi verifikasi hasil tetap wajib.
2. **Tidak ada dua agen mengedit berkas yang sama bersamaan.** Bila harus berbagi berkas: urutkan (agen A selesai → checkpoint → agen B mulai dari hasil A).
3. **Isolasi bila memungkinkan** — worktree/salinan kerja terpisah per agen untuk pekerjaan tulis yang besar; integrasikan perubahan yang sudah ditinjau satu per satu, bukan sekaligus.
4. **Checkpoint sebelum rewrite besar** — commit git bersih yang bisa dikembalikan, dengan daftar berkas yang sengaja dipentaskan (jangan `git add` membabi buta yang menyeret pekerjaan tak terkait).
5. **Satu integrator** — agen induk memeriksa diff tiap agen sebelum digabung, menolak perubahan di luar lingkup, dan menjadi satu-satunya yang menyatakan hasil akhir.

## Alur kerja

1. Pecah tugas jadi sub-tugas dengan lingkup tak tumpang tindih; tuliskan batasnya di tiap penugasan.
2. Jalankan paralel hanya sub-tugas yang benar-benar independen; yang berbagi berkas/state dijalankan berurutan.
3. Kumpulkan hasil per agen → tinjau diff terhadap lingkup → integrasikan berurutan dengan checkpoint di antaranya.
4. Verifikasi hasil gabungan secara menyeluruh (test/build), bukan hanya menjumlahkan klaim tiap agen.

## Jebakan umum

- Agen saling menimpa / konflik gabung → penyebabnya hampir selalu lingkup yang tumpang tindih, bukan "agennya buruk". Perketat batas, urutkan sisanya.
- Perubahan agen tidak terlihat → pastikan semua bekerja pada jalur absolut yang sama; waspadai symlink/drive terpetakan.
- Watcher berkas hanya melaporkan perubahan — ia bukan kunci (lock) koordinasi.

## Batas

- Subagent tidak mewarisi konteks percakapan induk: penugasan harus memuat semua yang dibutuhkan, dan hasil agen adalah laporan yang tetap perlu diverifikasi induk.
- Orkestrasi paralel tidak memperluas izin: tindakan keluar (kirim/publikasi/beli) tetap mengikuti persetujuan tugas asalnya, siapa pun agen yang menjalankan.
