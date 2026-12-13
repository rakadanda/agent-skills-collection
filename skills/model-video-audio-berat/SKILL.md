---
name: model_video_audio_berat
description: "Peta jujur model/perangkat video-audio berat (MuseTalk, IndexTTS, ACE-Step, Stable Audio, SAM2, Video2X, DeepFilterNet, WhisperX, FunClip, VideoLingo, OpenShorts): kebutuhan GPU/RAM/lisensi, kenapa tidak jalan di VM ini, dan alternatif yang hidup di pipeline user. Baca sebelum mengusulkan memasang model apa pun."
---

# Model Video/Audio Berat — Peta Kebutuhan & Alternatif

> **CATATAN (13 Des 2026):** Hasil audit 11 repo model/perangkat dari kiriman user. TIDAK ADA bobot model yang diunduh dan tidak ada kode repo yang dijalankan. VM: Linux headless, tanpa GPU, RAM bebas nyata ±300–500 MB. PC user RAM 8 GB/VGA 1 GB dan hanya bisa diakses Muse lewat browser.

## Tabel kebutuhan

| Repo | Fungsi | Kebutuhan nyata | Lisensi | Vonis di sini |
|---|---|---|---|---|
| TMElyralab/MuseTalk | Lip-sync wajah real-time | GPU CUDA (30fps di V100), torch cu118, checkpoint | MIT | Tidak jalan di VM; alternatif: talent Flow 8 detik / karakter 2D |
| index-tts/index-tts | TTS zero-shot kloning suara | GPU CUDA, unduh model HF/ModelScope | **bilibili Model Use License** (bukan open-source bebas) | Tidak dipasang; TTS bawaan + RVC parkir tetap jalur suara |
| ACE-Music/ACE-Step-1.5 | Generate musik/lagu | GPU ≥4 GB VRAM (XL ≥12–20 GB), Python 3.11–3.12 | MIT | Tidak jalan di VM; musik dari pustaka berlisensi |
| Stability-AI/stable-audio-3 | Musik/SFX | Small 433M diklaim CPU; Medium GPU | MIT (cek syarat model HF) | Small mungkin CPU tapi RAM VM terlalu sempit untuk janji; jangan unduh tanpa uji terpisah + izin user |
| facebookresearch/sam2 | Segmentasi objek video | torch≥2.5, kernel CUDA dikompilasi nvcc | Apache-2.0 | Tidak jalan; masking manual/ffmpeg chromakey bila perlu |
| k4yt3x/video2x | Upscale + interpolasi frame ML | GPU wajib | AGPL-3.0 | Tidak jalan; upscale ffmpeg lanczos secukupnya |
| Rikorose/DeepFilterNet | Peredam noise audio | Biner CPU tersedia; backend torch opsional | Apache-2.0/MIT | **Kandidat ringan** bila noise narasi jadi masalah nyata; pasang biner resmi saja sesudah izin, uji dulu |
| m-bain/whisperX | ASR + timestamp kata + diarization | faster-whisper; large-v2 <8 GB VRAM; CPU bisa tapi lambat | BSD-2 | **DITUNDA oleh user sebelumnya** — jangan pasang sampai user membuka lagi |
| modelscope/FunClip | Transkrip+klip LLM (Paraformer zh) | torch + model besar, Gradio | MIT | ASR-nya kuat di Mandarin, lemah relevansi Indonesia; lewati |
| Huanshere/VideoLingo | Subtitle terjemahan+dubbing otomatis | yt-dlp + LLM API + TTS eksternal (GPT-SoVITS/OpenAI/Edge) | Apache-2.0 | Bergantung API key/LLM eksternal; metodologi subtitle-nya saja yang relevan, perangkatnya tidak dipasang |
| mutonby/openshorts | Klip panjang→Shorts 9:16 AI | Docker self-host CPU lambat (5–8 mnt/8 mnt video) atau cloud GPU $12/bln | MIT | Cloud berbayar ditolak; self-host terlalu berat untuk VM; clipping tetap pipeline sendiri + scenedetect |

## Jalur desktop yang ditolak (13 Des 2026)

DaVinci Resolve MCP (samuelgursky), Premiere Pro MCP (hetpatel-11), FCP MCP (DareDev256), Editroom (macOS Apple Silicon), pyCapCut (tanpa lisensi; hasil draft harus diekspor manual di CapCut): semuanya butuh aplikasi desktop di mesin user, sedangkan Muse hanya menjangkau PC user lewat browser. Tidak dipasang; jangan janjikan kendali editor desktop. Edit tetap di VM: ffmpeg + Remotion/HyperFrames + auto-editor + scenedetect.

## Aturan sebelum mengusulkan model baru

1. Sebut kebutuhan GPU/VRAM/RAM dan ukuran unduhan dari README resmi, bukan tebakan.
2. Periksa lisensi model (bukan hanya kode) — contoh IndexTTS terikat lisensi bilibili.
3. Bila butuh API key/cloud berbayar, itu keputusan user, bukan pemasangan diam-diam.
4. Uji ringan dulu di VM dan laporkan angka nyata sebelum menjanjikan masuk pipeline.
