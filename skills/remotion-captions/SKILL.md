---
name: remotion-captions
description: Transcribing, displaying and animating captions
version: 4.0.549
---

> **CATATAN ADAPTASI LOKAL (11 Des 2026):** Diadaptasi dari remotion-dev/skills (repo skill resmi Remotion), subset 5 dari 14 — remotion-license, remotion-elements, remotion-upgrade, remotion-docs, remotion-saas, remotion-studio, remotion-interactivity, remotion-multimedia, remotion-best-practices TIDAK dipasang. LISENSI: Remotion Free License untuk individu (termasuk komersial) dan organisasi ≤3 orang — skala kita sekarang gratis penuh; bila tim for-profit tumbuh ≥4 orang, Company License berbayar terpicu (jebakan dicatat). JANGAN membeli lisensi, mengundang anggota tim, atau menginstal Element dari URL sembarang tanpa perintah user. Render di VM 6 GB: pakai --concurrency=1. SFX eksternal (remotion.media dsb.) cek lisensinya dulu sebelum dipakai di video monetisasi (MENUNGGU). Peta: pakai MapLibre gratis tanpa key; Mapbox/MapTiler/Cesium berkey tidak dipakai tanpa keputusan user.

All captions must be processed in JSON. The captions must use the [`Caption`](https://www.remotion.dev/docs/captions/caption.md) type which is the following:

```ts
import type { Caption } from "@remotion/captions";
```

This is the definition:

```ts
type Caption = {
  text: string;
  startMs: number;
  endMs: number;
  timestampMs: number | null;
  confidence: number | null;
  pageBreakAfter?: boolean;
};
```

## Generating captions

To transcribe video and audio files to generate captions, load the [transcribe-captions.md](transcribe-captions.md) file for more instructions.

## Displaying captions

To display captions in your video, load the [display-captions.md](display-captions.md) file for more instructions.

## Importing captions

To import captions from a .srt file, load the [import-srt-captions.md](import-srt-captions.md) file for more instructions.

## Post-creation

After you're done, load this skill: Remotion Best Practices (`remotion-best-practices` skill)

If not already done, open the Remotion Studio, unless instructed otherwise.
