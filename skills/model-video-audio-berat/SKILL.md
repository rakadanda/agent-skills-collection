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
| Rikorose/DeepFilterNet | Peredam noise audio | Biner CPU tersedia; backend torch opsional | Apache-2.0/MIT | **TERPASANG 19 Des 2026** (biner Rust resmi 46 MB, RAM 56–65 MB, SNR +7,3 dB uji sintetis) di `~/workspace/tools-konten/deepfilternet/`; jalur PyTorch (torch 547 MB) tetap ditolak |
| m-bain/whisperX | ASR + timestamp kata + diarization | faster-whisper; large-v2 <8 GB VRAM; CPU bisa tapi lambat | BSD-2 | **DITUNDA oleh user sebelumnya** — jangan pasang sampai user membuka lagi |
| modelscope/FunClip | Transkrip+klip LLM (Paraformer zh) | torch + model besar, Gradio | MIT | ASR-nya kuat di Mandarin, lemah relevansi Indonesia; lewati |
| Huanshere/VideoLingo | Subtitle terjemahan+dubbing otomatis | yt-dlp + LLM API + TTS eksternal (GPT-SoVITS/OpenAI/Edge) | Apache-2.0 | Bergantung API key/LLM eksternal; metodologi subtitle-nya saja yang relevan, perangkatnya tidak dipasang |
| mutonby/openshorts | Klip panjang→Shorts 9:16 AI | Docker self-host CPU lambat (5–8 mnt/8 mnt video) atau cloud GPU $12/bln | MIT | Cloud berbayar ditolak; self-host terlalu berat untuk VM; clipping tetap pipeline sendiri + scenedetect |

## Tambahan nilai ulang 23 Des 2026 (scan 16–20 Des + skill-masuk)
| Repo | Fungsi | Kebutuhan nyata | Lisensi | Vonis di sini |
|---|---|---|---|---|
| voyager-so/vork | Mesin 3D/VFX headless untuk agen | GPU Vulkan/Metal (ray queries); mode CPU lavapipe diakui vendor lambat, tanpa benchmark | Preview License (bukan open source, versi depan boleh berbayar) | **PARKIR** — uji pertama hanya bila ada mesin GPU layak; konsep adegan-sebagai-kode sudah ditutup Remotion/Blender kita |
| Wan2.2 | Text/image-to-video | TI2V-5B min 24 GB VRAM (unduh 20–34 GB); A14B 80 GB VRAM | Apache-2.0 | Ditolak — tidak ada GPU; jalur sah uji hanya Kaggle GPU gratis bila user membuka |
| k2-fsa/OmniVoice + bytedance/LatentSync | TTS + lip-sync | OmniVoice unduh ±3 GB/RAM CPU ±3,5 GB; LatentSync 8–18 GB VRAM | Bobot OmniVoice **CC-BY-NC**; LatentSync OpenRAIL++ | Ditolak — non-komersial + GPU besar |
| PeterL1n/RobustVideoMatting | Matting manusia | CPU ONNX lambat; bobot .pth = pickle (risiko eksekusi saat load) | GPL-3.0 | Ditolak sekarang — faceless jarang butuh; bila perlu: ONNX saja, subprocess terpisah |
| zhouxiaoka/autoclip | Klip highlight otomatis | API key cloud sendiri atau Ollama/LM Studio lokal + Whisper | MIT | Perangkat ditolak (Ollama tidak muat VM, clone tidak dijalankan); **metodologi skor highlight digabung ke `vertical-shorts`** (transkrip lokal + rubrik) |
| browser-use/video-use | Edit video via agen | Transkripsi hanya ElevenLabs Scribe berbayar | MIT | Perangkat ditolak; **metodologi batas potong digabung ke `ffmpeg-video-editor`** (fade 30 ms, evaluasi tiap sambungan, whisper lokal) |
| harry0703/MoneyPrinterTurbo | Pipeline faceless otomatis | Min 4 core/4 GB, rekom 8 GB; LLM + stok + TTS online per konfigurasi | MIT | **PARKIR menunggu persetujuan eksplisit user** menjalankan kode asing (dibuka lagi user 19 Des, audit selesai, uji render belum jalan); RAM VM bebas ±300–500 MB berisiko OOM — jangan pasang/jalankan diam-diam |
| makevoid/claude-make-an-anime | Plugin anime gerak-penuh | Semua generasi via fal.ai berbayar (GPT Image/MiniMax H3/Seedance/ElevenLabs); VFX Swift macOS-only | MIT | Plugin ditolak (berbayar + video AI gerak penuh); metodologi believability/review **sudah digabung ke `anime-short-film` 7 Des** |
| Piper id_ID / edge-tts / MusicGen | TTS Indonesia / musik | Ringan secara teknis | Rantai lisensi suara/bobot tidak bersih (lihat `humanize-ai-voice`) | Ditolak monetisasi — gerbang lisensinya di skill suara |

## Jalur desktop yang ditolak (13 Des 2026)

DaVinci Resolve MCP (samuelgursky), Premiere Pro MCP (hetpatel-11), FCP MCP (DareDev256), Editroom (macOS Apple Silicon), pyCapCut (tanpa lisensi; hasil draft harus diekspor manual di CapCut): semuanya butuh aplikasi desktop di mesin user, sedangkan Muse hanya menjangkau PC user lewat browser. Tidak dipasang; jangan janjikan kendali editor desktop. Edit tetap di VM: ffmpeg + Remotion/HyperFrames + auto-editor + scenedetect.

## Aturan sebelum mengusulkan model baru

1. Sebut kebutuhan GPU/VRAM/RAM dan ukuran unduhan dari README resmi, bukan tebakan.
2. Periksa lisensi model (bukan hanya kode) — contoh IndexTTS terikat lisensi bilibili.
3. Bila butuh API key/cloud berbayar, itu keputusan user, bukan pemasangan diam-diam.
4. Uji ringan dulu di VM dan laporkan angka nyata sebelum menjanjikan masuk pipeline.
