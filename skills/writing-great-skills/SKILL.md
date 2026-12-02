# Menulis Skill yang Baik (Writing Great Skills)

Referensi menulis & menyunting skill Muse agar perilakunya dapat diprediksi: skill yang baik membuat agen menempuh PROSES yang sama di setiap run (bukan keluaran yang sama). Dipakai setiap kali membuat/mengadaptasi skill kustom baru — termasuk alur tambang skill dari repo GitHub yang user kirim.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `writing-great-skills`, hulu mattpocock/skills, MIT) — diadaptasi 29 Nov 2026. Vonis audit: AMAN (referensi penulisan murni). Mekanika pemanggilan khas host asal (frontmatter `disable-model-invocation`, GLOSSARY.md) digeneralisasi ke konvensi Muse.

## Kapan dipakai

- Membuat skill kustom baru atau mengadaptasi skill asing (pasangan wajib audit-skills: audit menilai keamanan, skill ini menilai mutu tulisan).
- Mendiagnosis skill yang perilakunya menyimpang: terlalu panjang, sering berhenti di tengah, atau tidak terpanggil.

## Kosakata inti

- **Kata penuntun (leading word)**: konsep padat yang sudah hidup di pengetahuan model (mis. "gerbang", "tracer", "blameless") yang menambatkan satu wilayah perilaku dalam sedikit token. Kata yang sama di judul/deskripsi dan di isi memperkuat pemanggilan sekaligus pelaksanaan.
- **Beban konteks vs beban ingatan**: deskripsi skill yang selalu dimuat memakan konteks; skill yang hanya dipanggil manual memakan ingatan user. Pilih sadar; bila skill manual menumpuk, buat satu skill perute (lihat selector).
- **Kriteria selesai (completion criterion)**: kondisi penutup tiap langkah — harus bisa dicek (agen tahu beda selesai vs belum) dan tuntas ("setiap berkas terhitung", bukan "buat daftar perubahan"). Kriteria kabur mengundang **penyelesaian prematur**.
- **Tangga informasi**: (1) langkah di dalam SKILL.md — yang dikerjakan, berurutan; (2) referensi di dalam SKILL.md — aturan/fakta yang dirujuk saat perlu; (3) referensi eksternal — berkas terpisah yang dimuat hanya saat penunjuknya menyala. Turunkan materi yang hanya kadang perlu; jangan kubur yang selalu perlu.
- **Ko-lokasi**: definisi, aturan, dan peringatan satu konsep duduk di bawah satu judul yang sama.

## Disiplin menyunting

- **Sumber kebenaran tunggal**: tiap makna hidup di satu tempat; duplikasi menggelembungkan bobot semu dan menyulitkan perawatan.
- **Uji no-op per kalimat**: apakah kalimat ini mengubah perilaku dibanding bawaan model? Bila tidak, hapus seluruh kalimatnya (bukan dipangkas kata-katanya). Kata penuntun lemah ("teliti") yang sudah jadi bawaan = no-op; perbaiki dengan kata yang lebih kuat, bukan teknik lain.
- **Deskripsi**: muat kata penuntun di depan; satu pemicu per cabang — sinonim yang menamai cabang yang sama adalah duplikasi, lipat jadi satu; buang identitas yang sudah ada di isi.
- **Pemisahan skill**: pisah hanya bila potongannya membayar bebannya — karena kata penuntun berbeda yang harus terpanggil sendiri, atau karena langkah-langkah sesudahnya menggoda agen buru-buru menyelesaikan langkah di depannya (sembunyikan lewat pemisahan urutan).

## Mode gagal (untuk diagnosis)

- **Penyelesaian prematur** — langkah ditutup sebelum benar-benar selesai. Obat berurutan: tajamkan kriteria selesai dulu; hanya bila tetap kabur DAN terbukti terburu-buru, pisahkan langkah lanjutannya.
- **Duplikasi** — makna yang sama di >1 tempat.
- **Sedimen** — lapisan basi yang menumpuk karena menambah terasa aman dan menghapus terasa berisiko; nasib bawaan skill tanpa disiplin pangkas.
- **Sprawl** — skill terlalu panjang meski semua baris hidup: turunkan referensi ke belakang penunjuk, pisah per cabang.
- **No-op** — baris yang sudah dipatuhi model secara bawaan; bayar beban tanpa mengubah apa pun.

## Pagar

- Jangan menghapus pagar keamanan/kriteria penerimaan dengan dalih "no-op" tanpa bukti perilaku nyata.
- Redundansi yang disengaja (pengulangan gerbang otorisasi di skill berisiko) adalah pilihan sadar, bukan duplikasi yang harus dibersihkan.
- Mutu tulisan tidak menjamin perilaku deterministik; uji skill baru pada tugas representatif sebelum dianggap mapan.
