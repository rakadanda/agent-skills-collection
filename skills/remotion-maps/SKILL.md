---
name: remotion-maps
description: Remotion Map animation knowledge
version: 4.0.549
---

> **CATATAN ADAPTASI LOKAL (11 Des 2026):** Diadaptasi dari remotion-dev/skills (repo skill resmi Remotion), subset 5 dari 14 — remotion-license, remotion-elements, remotion-upgrade, remotion-docs, remotion-saas, remotion-studio, remotion-interactivity, remotion-multimedia, remotion-best-practices TIDAK dipasang. LISENSI: Remotion Free License untuk individu (termasuk komersial) dan organisasi ≤3 orang — skala kita sekarang gratis penuh; bila tim for-profit tumbuh ≥4 orang, Company License berbayar terpicu (jebakan dicatat). JANGAN membeli lisensi, mengundang anggota tim, atau menginstal Element dari URL sembarang tanpa perintah user. Render di VM 6 GB: pakai --concurrency=1. SFX eksternal (remotion.media dsb.) cek lisensinya dulu sebelum dipakai di video monetisasi (MENUNGGU). Peta: pakai MapLibre gratis tanpa key; Mapbox/MapTiler/Cesium berkey tidak dipakai tanpa keputusan user.

# Remotion Maps

Choose exactly one technique from the intended shot, then load only that technique's `TECHNIQUE.md`.
Every technique directory is self-contained and may be removed without breaking the others.

## [Static map](techniques/static-map/TECHNIQUE.md)

- Requires you grab a satellite image and mount it in a `<Img>` tag, and animate on top

## [Mapbox](techniques/mapbox/TECHNIQUE.md)

- Requires a Mapbox key
- Nicer styles by default
- Map can display a round globe when zoomed out
- Includes nice 3D buildings such as the Eiffel tower

## [MapLibre](techniques/maplibre/TECHNIQUE.md)

- Requires no API key, fully free
- Does not include 3D building

## [MapTiler](techniques/maptiler/TECHNIQUE.md)

- Uses MapTiler
- Annotations can be drawn on top of geographic features: borders, rivers, labels

## [CesiumJS](techniques/cesium/TECHNIQUE.md)

- Flythroughs through terrain and mountains
- "Flight simulator" perspective
