# Keamanan Agen AI (AI Agent Security)

Mengamankan sistem agen AI — termasuk alur kerja Muse sendiri, bot Telegram, dan fitur AI pada superapp billing — dari prompt injection, penyalahgunaan tool, dan eksfiltrasi data, dengan pertahanan berlapis. Ini sisi defensif dari pelajaran audit-skills: agen yang memegang tool adalah permukaan serangan, bukan hanya pengguna tool.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `ai-agent-security`, hulu BagelHole/DevOps-Security-Agent-Skills) — diadaptasi 29 Nov 2026. Vonis audit: POTONG — dibuang dari versi asal: perintah instalasi sistem (pipe kunci GPG ke sudo, apt-get, menulis konfigurasi Docker & restart layanan) dan fragmen kode siap-jalan; dipertahankan: model ancaman STRIDE-untuk-agen + katalog kontrol defensifnya sebagai metodologi penilaian.

## Kapan dipakai

- Menilai/merancang agen atau fitur AI baru sebelum live: bot Telegram toko, asisten kasir, alur otomasi konten yang membaca masukan publik.
- Meninjau agen yang sudah jalan: tool apa saja yang bisa dipicu masukan tak tepercaya, data apa yang bisa keluar.
- Menyusun pagar untuk subagen/workflow: batas tool, batas laju, persetujuan manusia.

## Model ancaman (STRIDE untuk agen)

| Ancaman | Wujud pada agen AI | Kontrol utama |
|---|---|---|
| Spoofing | Instruksi palsu menyamar sebagai user/sistem di dalam konten yang dibaca agen | Pisahkan kanal instruksi dari kanal data; konten eksternal selalu data, bukan perintah |
| Tampering | Prompt injection mengubah rencana/tool yang dipanggil agen | Validasi masukan, daftar-izin tool, konfirmasi untuk tindakan berdampak |
| Repudiation | Agen bertindak tanpa jejak siapa menyuruh apa | Log audit: instruksi asal, panggilan tool, hasil — tanpa mencatat kredensial |
| Information disclosure | Agen membocorkan data sensitif lewat keluaran/tool (eksfiltrasi) | Klasifikasi data, penyaringan keluaran, larangan membawa data sensitif ke panggilan keluar |
| Denial of service | Prompt bermusuhan memicu loop tool / kehabisan token | Batas laju, anggaran token/langkah, pemutus arus (circuit breaker) |
| Elevation of privilege | Masukan publik memicu tool berkekuatan admin | Hak paling kecil per tool, gerbang persetujuan manusia untuk tindakan tak terbalikkan |

## Kontrol defensif (daftar periksa penilaian)

1. **Validasi masukan**: deteksi pola injeksi yang dikenal (penanda token kontrol sistem, perintah destruktif, jalur berkas sensitif seperti `.env`/`.ssh`) pada masukan tak tepercaya sebelum diteruskan ke agen/tool. Pola dibaca sebagai PENANDA risiko, bukan daftar yang dijamin lengkap.
2. **Batas tool**: daftar-izin (allowlist) tool per peran; tool tulis/hapus/kirim selalu di belakang persetujuan; tool baca dibatasi ke lingkup tugas.
3. **Isolasi eksekusi**: pekerjaan berisiko di lingkungan terisolasi sekali pakai tanpa akun nyata & tanpa jaringan keluar bebas — dinilai sebagai kebutuhan arsitektur; penyiapan infrastrukturnya keputusan & tindakan user/sysadmin, bukan perintah yang dijalankan dari skill ini.
4. **Klasifikasi konten perantara**: masukan dari web/dokumen/pesan pihak ketiga diberi label tak tepercaya di seluruh rantai; agen tidak menaikkan labelnya hanya karena isinya terdengar resmi.
5. **Penyaringan keluaran**: sebelum keluaran agen diteruskan keluar (pesan, unggahan, panggilan API), periksa kebocoran data sensitif & kredensial; yang ditemukan disamarkan/ditahan.
6. **Anggaran & pemutus**: batas langkah, batas panggilan tool, dan batas biaya per sesi; loop yang melewati batas berhenti dan melapor, bukan berputar senyap.
7. **Jejak audit**: catat keputusan & panggilan tool cukup untuk merekonstruksi kejadian saat insiden (pasangan postmortem-writing).

## Pagar

- Skill ini metodologi penilaian defensif — TIDAK memuat perintah instalasi, perubahan konfigurasi sistem, atau kode siap-jalan; implementasi mengikuti standar rilis user (pre-ship-gate) dan persetujuan eksplisit.
- Jangan pernah memasukkan nilai kredensial asli ke contoh, log, atau laporan penilaian.
- Penilaian yang menemukan jalur eksfiltrasi nyata pada sistem user = temuan mendesak: laporkan ke user dengan bukti, jangan eksploitasi lebih jauh dari yang perlu untuk membuktikan.
