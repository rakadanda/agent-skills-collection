# Game Visuals (Kata Rasa → Teknik Grafis)

Menerjemahkan deskripsi rasa user ("bikin berkilau", "kok kayak plastik", "mau sinematik") jadi teknik grafis yang tepat, lalu membuktikannya di dalam permainan. Beda dari suite `threejs-aaa-*` (produksi grafis Three.js mendalam) dan `create-game-assets` (membuat aset): skill ini lapisan diagnosis engine-neutral — cocok untuk bounty web, Roblox, dan video simulasi MVR saat keluhannya soal rasa visual, bukan aset.

> Diadaptasi dari gamedev-skills/awesome-gamedev-agent-skills (Apache License 2.0, commit 2edd54a, 21 Des 2026) — penulisan ulang Bahasa Indonesia, bukan salinan. Dinilai ulang & dipasang 23 Des 2026.

## Cara kerja

1. Baca adegan yang ada: art direction, kamera, cahaya, perangkat target, dan momen efek itu penting. Pilih satu perubahan yang terlihat + cara menilainya. User yang bilang "bikin berkilau" tak perlu memilih render pipeline.
2. Petakan kata ke efek (contoh pola):
   - "Berkilau" → glint mengikuti sudut pandang di metal, highlight riak air, atau semburan singkat saat item diambil. Jaga jangan bersaing dengan pickup asli.
   - "Lantai berkilau/bergetar saat bergerak, perbaiki" → curigai aliasing: normal map halus, filtering tekstur, tepi subpiksel, pantulan tajam saat kamera pan pelan.
   - "Cahaya jendela memenuhi ruangan" → cahaya tak langsung dari permukaan sekitar (baked/dinamis); menaikkan exposure saja ikut mengubah jendelanya.
   - "Neon menerangi gang" → huruf emissive + halo terkendali + cahaya berwarna di aspal; matikan halo, tanah harus tetap menangkap cahaya.
   - "Kayak plastik" → variasikan roughness di skala tepat; cek metal vs cat, pantulan environment, color space tekstur, ukuran sumber cahaya.
   - "Sinematik" → komposisi, sumber cahaya beralasan, kedalaman berlapis, nilai gelap-terang terkendali, siluet fokus; pemain & bahaya tetap terbaca.
   - "Tajam kayak 4K" → cek terpisah: ukuran output, render scale, detail tekstur, filtering, skala UI, kejernihan gerak. Baca dimensi frame sebenarnya.
3. Hormati syarat teknis eksplisit (mis. ray tracing perangkat keras): verifikasi perangkat/API/engine/setting benar-benar mendukung dan efeknya benar-benar jalan; bila terhalang, sebut celahnya dan bedakan pratinjau dari fallback. Bila yang diminta hanya tampilannya, pilih pendekatan termurah yang mencapai rasa itu di perangkat target (PC user VGA 1 GB, VM tanpa GPU — tier diturunkan, verifikasi akhir di browser PC).
4. Verifikasi dalam gerak, bukan screenshot diam: aliasing, kebocoran cahaya, dan pantulan hanya terbukti saat kamera bergerak. Bandingkan sebelum/sesudah pada momen yang sama.
