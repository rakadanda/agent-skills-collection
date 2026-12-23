# Suara AI Natural (Humanize Audio) — adaptasi lingkungan Muse

Sumber: skill yang dibagikan user 1 Des 2026 ("Make AI Voice Sound Natural"), diadaptasi ke kemampuan nyata mesin ini. Aturan kejujuran: selalu sebutkan lapisan mana yang benar-benar diterapkan pada hasil akhir.

## Jalur bawaan Muse (default, terbukti jalan)
1. **Naskah dioptimasi dulu**: kalimat pendek, koma/titik/elipsis "..." untuk jeda napas, angka ditulis seperti bunyinya.
2. **Sintesis** dengan TTS Muse (`/opt/hatch/bin/tts speak --language id`, suara bawaan Helio) — 25 bahasa termasuk Indonesia.
3. **Post-processing ffmpeg (wajib, resep teruji 1 Des 2026)**:
   - `highpass=f=70`
   - EQ presence: `equalizer=f=4500:t=q:w=1.2:g=3` (boost 3–6 kHz)
   - Kompresi ringan: `acompressor=threshold=-18dB:ratio=3:attack=10:release=200`
   - `deesser`
   - Reverb kamar kecil: `aecho=0.8:0.7:18|32:0.10|0.06`
   - Room tone: lapisi `anoisesrc=color=brown` amplitude ±0.012 di bawah suara (menghilangkan keheningan digital)
   - Tutup dengan `loudnorm=I=-14:TP=-1.5:LRA=11` untuk video
4. Rakit video: gambar AI + gerak Ken Burns (zoompan) via ffmpeg. Video AI gerak penuh TETAP terblokir regional (403) — jangan dicoba ulang.

## Jalur lokal open-source (dari skill asal — belum terpasang)
- **RVC (Retrieval-based Voice Conversion)**: butuh model yang dilatih dari ≥10 menit audio bersih suara target; hanya untuk suara yang haknya dimiliki user. Repo: github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI; alternatif rvc-tts-webui (litagin02).
- **TTS lokal**: XTTS v2 / GhostTone AI (vikrant-project/ghosttone-ai), OmniVoice (k2-fsa), Kokoro, Bark; daftar: github.com/wildminder/awesome-ai-voice. Enhancement: CrispVoice (Francium-Tech).
- Catatan mesin: VM ini CPU bersama 1,5 inti / RAM 6 GB — inferensi klip pendek mungkin, pelatihan model RVC berat dan lambat. Perlakukan sebagai proyek terpisah dengan persetujuan user, bukan jalur default.
- Breath sounds di jeda: belum ada sampel napas; jeda saat ini berasal dari tanda baca naskah. Jangan klaim lapisan napas bila tidak diterapkan.

## Gerbang lisensi suara/musik — cek bobot & dataset, bukan cuma kode (23 Des 2026)
Dari audit scan 16–19 Des 2026; jangan usulkan ulang tanpa bukti lisensi berubah:
- **Piper id_ID (`id_ID-news_tts-medium`): DITOLAK monetisasi.** Dataset
  hanya "See URL", finetune dari lessac (lisensi riset, komersial
  dikecualikan), tidak ada di daftar resmi COMMERCIAL_USE Piper. Tag
  `license: mit` di repo model bukan bukti hak suara. Cek ulang hanya bila
  model dilatih ulang dari basis bersih DAN masuk COMMERCIAL_USE.
- **edge-tts: ditolak untuk narasi monetisasi** (suara layanan Microsoft,
  bukan lisensi komersial untuk kita). **MMS-TTS ind: CC-BY-NC, ditolak.**
- **MusicGen/AudioCraft: bobot CC-BY-NC, ditolak** untuk konten monetisasi.
- **OmniVoice: bobot CC-BY-NC, ditolak** walau kodenya Apache-2.0.
- Aturan umum: lisensi kode ≠ lisensi bobot ≠ lisensi dataset/suara asal.
  Ketiganya harus bersih untuk monetisasi sebelum TTS/musik apa pun
  dipasang; satu mata rantai "See URL"/NC/riset = vonis tolak.
