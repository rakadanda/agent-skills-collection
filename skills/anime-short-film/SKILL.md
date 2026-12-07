---
name: "animated_short_film"
description: "Skill dựng phim hoạt hình ngắn từ đầu đến cuối trên Muse AI: thu thập yêu cầu (thời lượng, ngôn ngữ, tỷ lệ khung hình), vẽ character sheets, chốt kịch bản story bible, keyframes, mega prompt từng cảnh, generate video, làm VO, dựng phim bằng ffmpeg. Tác giả: Đặng Hữu Sơn. Dùng khi user muốn làm phim hoạt hình ngắn từ con số 0 trên Muse AI."
---

# Animated Short Film Pipeline (Muse AI)

> **CATATAN ADAPTASI LOKAL (7 Des 2026):** Diadaptasi dari sonlovinbot-team/Muse-animated-short-film (MIT, © Đặng Hữu Sơn) — hasil audit statis BERSIH (satu-satunya kode di repo asal adalah skrip GitHub Actions penghapus blok iklan README, tidak ikut disalin; folder `.github` dan `docs/` tidak dipasang). Isi metodologi di bawah dipertahankan apa adanya (Bahasa Vietnam).
> **Penyesuaian jalur produksi di lingkungan ini:** tahap 5 di berkas asal memakai generate video AI langsung (`media-generation`) — jalur itu **TERBLOKIR untuk akun ini (403 wilayah), jangan dicoba**. Ganti tahap 5 dengan salah satu jalur yang hidup: (a) keyframe digerakkan Ken Burns + VO TTS, dirakit ffmpeg (pola slideshow naratif yang sudah terbukti di kolam ini), atau (b) render kode Lemo-Opuscar untuk gaya yang cocok. Character sheet, story bible, keyframe match-cut, mega prompt, VO, dan assembly (tahap 0–4, 6, 7) berlaku penuh tanpa perubahan. Bahasa proyek mengikuti user (Indonesia/Inggris), bukan default Vietnam.

**Tác giả:** Đặng Hữu Sơn
**Mô tả:** Skill dựng phim hoạt hình ngắn từ đầu đến cuối trên Muse AI — từ một ý tưởng thô thành file MP4 hoàn chỉnh: nhân vật, kịch bản, hình ảnh, video, thuyết minh và dựng phim.

## Purpose
Dẫn dắt toàn bộ quy trình sản xuất một phim ngắn hoạt hình 2D trên Muse AI — từ ý tưởng đến file MP4 hoàn chỉnh — theo pipeline đã kiểm chứng trong dự án "The Last Lantern" (8 cảnh, nhân vật on-model, match-cut liền mạch).

## Giai đoạn 0 — Thu thập đầu vào (BẮT BUỘC, hỏi trước mọi thứ)
Hỏi user 3 câu dưới đây trước khi làm bất cứ việc gì. Chưa có đáp án thì chưa sang giai đoạn 1.

### 1. Thời lượng phim mong muốn là bao lâu?
- Mỗi clip video generate ra dài khoảng **10 giây** (chuẩn của media-generation).
- **Số cảnh = làm tròn lên (thời lượng mong muốn ÷ 10).**
- Ví dụ:
  - Muốn phim ~60 giây → 60 ÷ 10 = **6 cảnh**
  - Muốn phim ~80 giây → 80 ÷ 10 = **8 cảnh**
  - Muốn phim ~45 giây → 4,5 → **5 cảnh** (tổng 50 giây, cắt gọn ở khâu dựng) hoặc giảm còn 4 cảnh
- Chốt con số cảnh với user ngay tại bước này — mọi giai đoạn sau đều dựa vào con số này.

### 2. Ngôn ngữ chính là gì?
- **Tiếng Việt / Tiếng Anh / ngôn ngữ khác** (theo yêu cầu của user).
- Ngôn ngữ đã chọn quyết định: ngôn ngữ VO, ngôn ngữ của VO_SCRIPT.md, và ngôn ngữ dùng khi thảo luận kịch bản với user.

### 3. Tỷ lệ khung hình: 16:9 (ngang) hay 9:16 (dọc)?
- Đây không chỉ là lựa chọn output — nó **ràng buộc toàn bộ ref đầu vào**.
- ⚠️ RÀNG BUỘC MẠNH — dán nguyên văn (tiếng Anh) vào mọi prompt generate ảnh/video của dự án:
  > **STRICT ASPECT RATIO LOCK:** The final output video MUST be **[16:9 landscape | 9:16 vertical — chọn 1]**. All reference images — character sheets, context sheets, keyframes, first-frame and last-frame images — MUST share this exact aspect ratio. Reference images are not only style and character guides; they directly condition the output framing and composition. Any reference image with a mismatched aspect ratio MUST be regenerated or cropped to the locked ratio before use. NEVER mix aspect ratios within a single project.
- CLI `media-generation`: 16:9 → `--orientation landscape`; 9:16 → `--orientation vertical`.
- Verify bằng ffprobe ở mọi giai đoạn: sai tỷ lệ = làm lại ngay, không để lọt xuống giai đoạn sau.

## Workflow
Làm theo đúng thứ tự 7 giai đoạn. Mỗi giai đoạn có prompt mẫu và checklist trong `references/`. Không bỏ qua giai đoạn nào.

1. **Character sheets** → `references/01-character-sheets.md`
   Vẽ character reference sheet cho từng nhân vật theo đúng tỷ lệ đã khóa ở Giai đoạn 0 (nhiều góc + biểu cảm). Đây là "khóa nhân vật" — mọi asset sau này đều phải nạp sheet này.
2. **Thảo luận & chốt kịch bản** → `references/02-story-and-script.md`
   Hỏi user để chốt logline, nhân vật, thế giới, rồi viết **Story Bible** (`STORY.md`): character lock chép nguyên văn, style lock, luật continuity, từng cảnh (beat, first/last frame, VO, nhạc). Số cảnh = con số đã chốt ở Giai đoạn 0.
3. **Keyframes** → `references/03-keyframes.md`
   Vẽ K1..K(N+1) keyframe đúng tỷ lệ đã khóa, mỗi keyframe nạp character sheet làm ref. Keyframe cuối cảnh N = keyframe đầu cảnh N+1 (luật match-cut).
4. **Mega prompt từng cảnh** → `references/04-mega-prompts.md`
   Viết 1 mega prompt copy-paste cho mỗi cảnh: global locks (kèm STRICT ASPECT RATIO LOCK) + thứ tự nạp ref + FIRST FRAME / MOTION / CAMERA / LAST FRAME / SOUND / MUSIC / VO.
5. **Generate video** → `references/05-video-generation.md`
   Chạy `media-generation` cho từng cảnh (nạp sheet + first/last frame), verify on-model, continuity và tỷ lệ khung hình bằng ffprobe.
6. **Làm VO** → `references/06-vo-production.md`
   Viết kịch bản VO kiểu kể chuyện bằng ngôn ngữ đã chọn ở Giai đoạn 0 (không nói liên tục, ~60% thời lượng), thu bằng TTS hoặc để user thu ngoài.
7. **Dựng phim** → `references/07-assembly.md`
   Normalize về độ phân giải chuẩn của tỷ lệ đã khóa (16:9 → 1280×720; 9:16 → 720×1280), 24fps bằng ffmpeg, nối các cảnh, mix VO đúng timecode, verify file cuối.

> Trước khi bắt đầu dự án mới, đọc `references/08-lessons.md` — 10 bài học xương máu từ dự án "The Last Lantern".

## Output Contract
Kết thúc pipeline phải có:
- `STORY.md` — story bible đã chốt với user
- `character_sheets/` — sheet của mọi nhân vật, đúng tỷ lệ đã khóa
- `keyframes/` — K1..K(N+1), đúng tỷ lệ đã khóa
- `MEGA_PROMPTS.md` — mega prompt từng cảnh
- `videos/` — video từng cảnh, đã verify tỷ lệ + thời lượng
- `audio/` — VO từng cảnh (hoặc file user thu)
- `VO_SCRIPT.md` — kịch bản VO kèm timecode, đúng ngôn ngữ đã chọn
- File MP4 hoàn chỉnh: đúng tỷ lệ đã khóa, 24fps, có audio, đã verify bằng ffprobe, tổng thời lượng xấp xỉ thời lượng user yêu cầu ở Giai đoạn 0

## Operating Rules
1. **Giai đoạn 0 là bắt buộc:** không có thời lượng + ngôn ngữ + tỷ lệ khung hình thì không bắt đầu.
2. **STRICT ASPECT RATIO LOCK:** toàn bộ ref đầu vào (character sheets, context sheets, keyframes) phải cùng tỷ lệ với output. Ref sai tỷ lệ = vẽ lại, không dùng tạm.
3. **Khóa nhân vật:** mọi prompt generate ảnh/video đều phải nạp character sheet TRƯỚC TIÊN, rồi mới đến ref khác. Output lệch nhân vật = làm lại.
4. **Luật continuity:** frame cuối cảnh N = frame đầu cảnh N+1. Khi nối phim, các frame biên được share nên cut là vô hình.
5. **Luật realism (bắt buộc):** mọi hành động vật lý nhỏ trong prompt phải đúng cơ chế thực tế — mở cửa kính đèn trước khi đưa bấc vào châm lửa; bão xé rách đèn giấy / làm lửa chập chờn trong housing rung lắc; đèn lớn châm qua miệng mở phía dưới và khay lửa. Không bao giờ viết hành động phi logic (VD: đốt xuyên qua kính).
6. **Verify trước khi mix:** kiểm tra audio stream của clip gốc bằng ffprobe trước khi dựng — không giả định clip đang im lặng. Nếu có âm thanh nền thì giữ lại và duck dưới VO.
7. **Normalize trước khi nối:** mọi clip phải về cùng độ phân giải, fps trước khi concat.
8. **VO kể chuyện, không đọc liên tục:** mỗi cảnh 1–2 câu đặt đầu cảnh, chừa khoảng lặng cho hình ảnh/nhạc. Cảnh cảm xúc cao trào có thể để nhân vật "thở" thay vì VO.
9. Mọi con số user sẽ hành động theo (số cảnh, thời lượng, độ phân giải) phải lấy từ output tool thực tế hoặc từ tính toán ở Giai đoạn 0, không đoán.

---

## Lapisan Metodologi — dari claude-make-an-anime (adaptasi)

> **Catatan asal:** Lapisan ini diadaptasi (ditulis ulang, bukan salinan) dari lapisan metodologi plugin `makevoid/claude-make-an-anime` (lisensi MIT, © 2026 makevoid) — khususnya gagasan dari `references/planning.md`, `assets/plan-template.md`, `references/believable-motion.md`, dan `references/staging-and-review.md`. Mesin generasi plugin itu (API Fal berbayar + video gerak-penuh + ElevenLabs) SENGAJA TIDAK ikut diadaptasi: semua langkah di bawah hanya memakai jalur hidup di lingkungan ini — gambar AI bawaan, Ken Burns, TTS bawaan, dan ffmpeg. Persetujuan user: 7 Des 2026.

### A. Perencanaan per adegan — WAJIB sebelum produksi apa pun

Sebelum satu keyframe pun digambar, tulis tabel adegan (boleh di dalam `STORY.md` atau berkas `RENCANA.md` proyek) dengan satu baris per adegan:

| Kolom | Isi |
|---|---|
| Adegan | Nomor + nama singkat |
| Tujuan cerita | Beat yang dilayani adegan ini (apa yang berubah bagi penonton: info baru, emosi, lelucon, payoff) — adegan tanpa tujuan = hapus atau gabung |
| Dialog per karakter | Baris dialog tiap tokoh (atau "narator saja"), ditulis persis; durasi adegan diturunkan dari panjang dialog, bukan sebaliknya |
| Keyframe yang dibutuhkan | Daftar keyframe (K-awal, K-akhir bila match-cut, sisipan) + referensi sheet/lokasi yang wajib dimuat |
| Arah gerak Ken Burns | Jenis gerak (zoom-in lambat, pan kiri→kanan, diam/hold), arah, dan alasannya terhadap isi adegan |
| Bunyi & musik | Cue musik adegan ini (mood, masuk/potong di mana), SFX yang direncanakan, level relatif terhadap VO |
| Kelas kesulitan & jatah revisi | Tenang / dialog / perspektif / gerak — menentukan jatah percobaan ulang (lihat aturan jatah di bawah) |

Aturan jatah revisi (disesuaikan dari disiplin anggaran plugin asal): adegan tenang = 1 percobaan; adegan dialog = 1–2; adegan perspektif/gerak yang sulit = 2–3, termasuk keyframe akhir ter-pin bila kontak/perjalanan penting. Adegan poros (klimaks, aksi penentu) dapat prioritas dari kolam revisi — kepentingan dijawab dengan jatah review lebih besar, BUKAN durasi lebih panjang.

Perencanaan juga mencatat: motif/prop yang ditanam awal dan dibayar di akhir (callback), serta versi sheet karakter yang berlaku (sheet hasil edit terbaru menang atas ekspor lama — selesaikan ketidakcocokan versi sebelum memprompt).

### B. Gerbang review believability per adegan — lolos/revisi tegas

Setiap adegan melewati gerbang ini DUA kali: (1) pada keyframe, sebelum rakitan; (2) pada draf rakitan adegan itu, sebelum mix final. Penilaian dilakukan dari keyframe diam + draf gerak Ken Burns — bukan dari janji prompt. Tulis catatan review singkat per adegan (lolos / revisi + alasan) di berkas proyek.

**Kriteria keras — gagal satu saja = REVISI, adegan tidak boleh lanjut:**

1. **Konsistensi karakter vs character sheet.** Wajah, rambut, pakaian, dan tanda khas cocok dengan sheet terkunci di semua keyframe adegan. Cek silang antar-keyframe dalam adegan yang sama: karakter tidak berganti rupa di tengah adegan. Marka/logo berulang harus dari artwork acuan yang sama; marka mengecil mengikuti putaran permukaan, tidak merusak siluet/wajah; periksa juga karakter lain dan latar — acuan tidak mencegah marka karangan muncul di tempat lain.
2. **Kontinuitas adegan.** Frame akhir adegan N = frame awal adegan N+1 (hukum match-cut tahap 3) — cek kaki, tangan, prop, kepemilikan benda, dan arah cahaya di kedua sisi potongan. Prop yang dipegang di satu frame tidak hilang/bertukar tangan tanpa sebab di frame berikut.
3. **Keterbacaan emosi/aksi dalam SATU frame diam.** Karena penonton kita melihat gambar diam bergerak pelan, emosi dan aksi adegan harus terbaca dari keyframe-nya saja, tanpa mengandalkan gerak. Uji: tunjukkan keyframe tanpa konteks — apakah jelas siapa melakukan apa dan merasakan apa? Bila tidak, perbaiki keyframe (pose/ekspresi/komposisi), bukan menambah gerak.
4. **Kesesuaian gerak Ken Burns dengan isi adegan.** Arah gerak kamera harus melayani isi: zoom-in untuk penekanan emosi/info, pan mengikuti arah perjalanan atau arah pandang tokoh, hold untuk dialog tenang. DILARANG gerak yang bertabrakan dengan isi — misalnya pan berlawanan arah perjalanan tokoh (efek "treadmill": dunia terasa jalan di tempat), zoom agresif pada adegan dialog, atau putaran penuh. Gerak parsial dan pelan selalu menang atas gerak spektakuler.
5. **Fisika & logika satu frame (perluasan Aturan 5).** Tokoh dan dunia harus tergambar sebagai SATU lukisan: arah cahaya pada tubuh sama dengan cahaya dunia di sekitarnya; ada kontak dan bayangan kontak dengan tanah/permukaan (tidak ada kaki melayang, tidak ada outline/halo tepi keras yang membuat tokoh terasa tempelan); benda latar jauh menjaga ukuran dan kelembutan wajarnya; anatomi terbaca sebagai satu rantai tersambung (bahu→siku→pergelangan→tangan; pinggul→lutut→kaki) dan tangan benar-benar dapat menjangkau benda yang dimanipulasi. Aksi dinilai dari mekanismenya, bukan hasilnya saja: lintasan benda ditulis lengkap (arah meleset pun ditentukan, bukan sekadar "tidak kena").
6. **Pin frame akhir untuk adegan sulit.** Untuk adegan perjalanan/kontak/perspektif yang menentukan, buat keyframe akhir sebagai edit dari keyframe awal yang hanya mengubah aksi yang dimaksud — kamera, horizon, dan tokoh diam tidak ikut berubah. Masukkan biaya keyframe ekstra ini ke rencana sejak awal (bagian A), bukan sebagai kejutan di tengah produksi.

**Kriteria lunak — catat, perbaiki bila jatah revisi masih ada:** pacing (berapa lama sebelum aksi/emosi utama muncul — nilai pada putaran kecepatan normal, bukan dari papan frame), adegan yang sengaja beku/panel diam boleh dipertahankan bila sesuai arahan yang disetujui (catat alasannya, jangan dianggap cacat otomatis), dan keseimbangan level musik antar-adegan tetangga (cek dengan telinga).

**Aturan gerbang:** kriteria keras tidak bisa dinegosiasikan oleh "sisanya bagus" — satu kegagalan membatalkan adegan. Bila user menemukan cacat anatomi/skala pada satu adegan, periksa juga adegan lain dengan penataan sama. Jangan pernah menulis catatan review "lolos putar" untuk sesuatu yang hanya diperiksa dari gambar diam bila geraknya belum dilihat; tandai dengan jujur mana yang belum terverifikasi.

### C. Dialog per karakter & skor per adegan (alat kita: TTS + pustaka musik)

1. **Satu tokoh = satu suara terkunci.** Setiap karakter punya satu suara TTS + setelan (kecepatan/nada) yang dicatat di `STORY.md` dan tidak berganti di tengah proyek/episode; narator adalah "karakter" tersendiri dengan kunci yang sama. Konsistensi casting inilah pengganti lip-sync di pipeline kita: karena tidak ada gerak mulut, kejelasan giliran bicara dijaga oleh perbedaan suara + jeda antarbaris.
2. **Dialog menentukan durasi.** Panjang adegan dihitung dari durasi dialog/VO aktual (hasil TTS diukur, bukan ditebak), sejalan Aturan 8 (VO tidak terus-menerus; sisakan ruang napas). Dialog bisik/lembut atau bahasa non-Latin wajib didengar ulang manusia sebelum diterima — jangan melemahkan penerimaan hanya karena transkrip otomatis ragu.
3. **Skor ditata per adegan, bukan satu trek global.** Setiap adegan punya entri di tabel perencanaan (bagian A): mood, titik masuk/keluar, dan level. Musik latar berada di bawah VO (ducking saat dialog), potongan musik mengikuti potongan adegan, dan kesinambungan skor antar-adegan diperiksa dengan telinga pada draf rakitan. Sumber musik = pustaka/berkas yang tersedia di proyek — tidak ada generator musik eksternal dalam pipeline ini.
4. **Kejadian bunyi-bunyian tinggal di SFX.** Peristiwa yang hanya terdengar (bel, ketukan, langkah) dicatat sebagai cue SFX di rencana, tidak ditulis sebagai beat visual — menyebutnya sebagai gambar bisa membuat model menggambar benda itu. Hindari menyebut nama benda yang tidak hadir tanpa perlu; bahkan penyebutan pengecualian bisa memancing model menggambarnya.
