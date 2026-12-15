# Produksi 3D Blender Headless (Blender 3D Produksi)

Metode produksi aset/scene 3D low-poly untuk kolam user (MVR, CarsVsBumps, ShipVsStorm, pilot bioflok) memakai Blender mode headless script — TANPA BlenderMCP/socket.

> Diadaptasi bersih dari arjun988/blender-skills (MIT, diaudit 15 Des 2026): prinsip vehicle-artist, lowpoly-style, physics-sim, procedural-modeling, scene-assembly, rendering. Bagian MCP (execute_blender_code via socket localhost:9876), Meshy API berbayar, dan 89 skill gaya/genre lain DIBUANG — tidak relevan dan socket eksekusi kode tanpa autentikasi pernah ditolak user.

## Jalur eksekusi yang sah

- Blender TIDAK terpasang di VM (RAM bebas 300–500 MB; render berat tidak layak). Jalur: (1) script `bpy` ditulis Muse, dijalankan user di PC (RAM 8 GB, VGA 1 GB — Eevee/low-poly saja, Cycles ditolak) dengan `blender --background --python script.py`; atau (2) Three.js di VM untuk pilot ringan (sudah terbukti bioflok).
- JANGAN memasang addon BlenderMCP atau membuka socket eksekusi kode apa pun.
- Render video: frame PNG → ffmpeg, resolusi target 720×1280 (Reel) / 1920×1080 (panjang), sample rendah, denoise.

## Prinsip kendaraan (vehicle-artist)

1. Blockout proporsi dulu: wheelbase, kabin, distribusi massa, ground clearance disengaja.
2. Simetri centerline sejak awal; pecah hanya untuk kerusakan/variasi.
3. Sistem terpisah sebagai objek: Body, Wheel_*, Glass, Light_*, Interior — roda bisa berputar/belok sendiri (wajib untuk simulasi polisi tidur).
4. Siluet terbaca dari jauh: lampu, roda, kaca kontras; detail panel belakangan.
5. Kendaraan Indonesia generik tanpa merek asli (aturan MVR/Roblox): angkot, damkar, bus telolet, truk, odong-odong.

## Prinsip low-poly (lowpoly-style)

- Anggaran tris ditetapkan sebelum modeling (hero ≤15k, properti ≤3k, latar ≤1k).
- Flat shading, palet warna terbatas, material tanpa tekstur foto.
- Siluet dan warna yang membedakan, bukan detail permukaan.

## Fisika & rintangan (physics-sim)

- Polisi tidur/rintangan: rigid body pasif; kendaraan aktif dengan massa dan suspensi sederhana (constraint pegas roda) atau animasi keyframe terkendali bila fisika tidak stabil — hasil visual yang dinilai, bukan akurasi simulasi.
- Uji satu kendaraan dulu sebelum trio; bake simulasi sebelum render.
- Kamera terkunci sudut yang sama antar-Part agar seri konsisten.

## Scene & rendering

- Koleksi terpisah: COL_Vehicles, COL_Obstacles, COL_Environment, COL_Lights, COL_Cameras.
- Pencahayaan siang tropis: sun + sky sederhana; bayangan kontak wajib agar kendaraan tidak melayang.
- Checklist sebelum render: transform applied, normal benar, kamera framing 9:16 aman teks, frame uji 1 detik di-QC visual dulu.
- Label AI native wajib saat posting hasil render AI-assisted sesuai aturan kolam.

## Kapan TIDAK dipakai

- Konten harian yang sudah jalan dengan stok Part/Flow/Three.js — Blender hanya untuk pilot/format baru yang disetujui user (CarsVsBumps, ShipVsStorm, seri bioflok) karena render di PC makan jam kerja PC.
