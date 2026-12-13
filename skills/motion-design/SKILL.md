---
name: motion_design
description: "Prinsip motion design untuk animasi apa pun (Remotion, HyperFrames, GSAP, CSS, Three.js): timing, easing, koreografi, 12 prinsip Disney yang diadaptasi untuk UI dan video pendek. Pakai sebelum menulis kode animasi agar gerakan terasa disengaja, bukan asal bergerak."
---

# Motion Design — Prinsip Sebelum Kode

> **CATATAN ADAPTASI LOKAL (13 Des 2026):** Diadaptasi dari LottieFiles/motion-design-skill (MIT). DIPOTONG: pengarahan Creator MCP LottieFiles (upsell layanan eksternal) tidak dipasang dan tidak ditawarkan; render file tetap jalur lokal kita (Remotion/HyperFrames/ffmpeg).

## Urutan berpikir

1. **Fungsi dulu:** gerakan ini memberi umpan balik, memandu mata, atau menyampaikan emosi/merek? Bila tidak satu pun, hapus gerakannya.
2. **Kepribadian gerak:** pilih satu arketipe per karya — tegas/cepat (potongan keras, easing pendek), lembut (ease-out panjang, overshoot kecil), playful (anticipation + squash), premium (lambat, sedikit elemen, banyak ruang). Konsisten di seluruh video.
3. **Timing:** mikro-interaksi 150–300ms; transisi elemen 300–600ms; judul/kartu video 0,4–0,8 detik masuk. Lebih lama dari itu harus punya alasan naratif.
4. **Easing:** masuk = ease-out (cepat lalu mendarat), keluar = ease-in, pindah posisi = ease-in-out. Linear hanya untuk gerakan mekanis/loading. Overshoot hanya untuk playful.
5. **Koreografi:** satu fokus gerak pada satu waktu; elemen pendukung masuk berurutan (stagger 40–80ms), bukan serempak. Aturan 1/3: jangan gerakkan lebih dari sepertiga layar sekaligus.
6. **12 prinsip Disney versi praktis:** anticipation sebelum aksi besar, follow-through sesudah berhenti, arcs untuk gerakan organik, staging (satu ide per adegan), exaggeration secukupnya untuk keterbacaan di layar kecil.

## Penerapan di kolam ini

- **Judul & teks video:** masuk dengan arah yang konsisten (mis. selalu dari bawah), tahan cukup lama untuk dibaca (±0,3 detik per kata), keluar cepat.
- **Angka/data (Never Finished, Kok Bisa):** hitung naik (count-up) hanya bila angkanya memang klimaks; jangan menganimasikan semua angka.
- **Transisi antar bab:** satu bahasa transisi per video; ganti hanya untuk menandai perubahan besar.
- **Deterministik:** semua keadaan dihitung dari frame/waktu (Remotion/HyperFrames), tanpa random tak berbenih — render ulang harus identik.
- **QC gerak:** tonton pada kecepatan penuh dan periksa frame kunci; gerakan yang terasa "melayang tanpa sebab" biasanya easing atau timing-nya salah, bukan kurang efek.
