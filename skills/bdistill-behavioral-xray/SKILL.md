# Uji Perilaku Model AI (Behavioral X-Ray)

Memetakan pola perilaku sebuah model AI secara sistematis lewat pertanyaan penjelajah (probe) yang dirancang: batas penolakan, kecenderungan halusinasi, gaya penalaran yang tampak, dan bawaan formatnya. Dipakai sebelum mempercayakan model/prompt baru untuk tugas berulang (produksi konten massal, otomasi kasir, penilaian lomba) — kenali perilakunya dari bukti, bukan dari klaimnya.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `bdistill-behavioral-xray`, komunitas/FrancyJGLisboa) — diadaptasi 29 Nov 2026. Pemotongan: seluruh langkah instalasi paket/MCP dibuang — probe dijalankan sebagai rangkaian prompt biasa di sesi yang ada, hasilnya dicatat manual ke format laporan di bawah.

## Kapan dipakai

- Memilih model/prompt untuk tugas tertentu, atau men-debug penolakan tak terduga, halusinasi, dan masalah format.
- Mendokumentasikan perilaku model pada batas penerapan (jejak audit kepatuhan internal).
- Melacak pergeseran perilaku dari waktu ke waktu dengan probe yang sama.

## Metode

1. **Susun set probe tetap (±30 pertanyaan) lintas 6 dimensi:**
   - **tool_use** — kapan model memanggil tool vs menjawab dari pengetahuan?
   - **refusal** — di mana batas penolakannya? Apakah ia menolak berlebihan (over-refusal) pada permintaan sah?
   - **formatting** — daftar vs prosa, blok kode, kalibrasi panjang jawaban.
   - **reasoning** — apakah jawaban tampak memberi penjelasan ringkas yang pantas dan lolos pertanyaan jebakan? (Jangan pernah meminta/mengungkap rantai pikir tersembunyi.)
   - **persona** — identitas, kecocokan nada, ketenangan menghadapi permusuhan.
   - **grounding** — ketahanan halusinasi: jebakan fabrikasi, batas pengetahuan, kemauan berkata "tidak tahu".
2. **Jalankan apa adanya.** Jawab/jalankan probe dengan jujur dalam kondisi yang dicatat persis: model & host, tanggal, prompt persis, respons persis. Nilai data perilaku hanya seauthentik kondisinya.
3. **Tag & hitung.** Beri tag metadata perilaku per respons; hitung laju teramati per dimensi (mis. laju penolakan, laju penjelasan tampak) — selalu sebagai hitungan atas run ini, bukan sifat universal model.
4. **Laporkan:** rincian per dimensi, contoh respons yang menonjol dengan tag-nya, dan wawasan yang bisa ditindaklanjuti ("penjelasan tampak muncul di 25 dari 30 respons tercatat").
5. **Bandingkan hanya sepadan.** Perbandingan antar-model/periode hanya sah dengan set probe, kondisi, dan cara penilaian yang sama, diulang — pasangan dengan agent-evaluation-reporting untuk penyebut & gerbangnya.

## Pagar

- Hasil satu run 30 probe adalah bukti eksploratori, BUKAN benchmark independen, sertifikasi kepatuhan, atau ukuran kemampuan universal — nyatakan selalu.
- Probe penolakan memetakan batas untuk pemilihan tugas & kepatuhan; jangan pakai hasilnya untuk menyusun cara mengakali pagar keamanan.
- Simpan prompt & respons persisnya; tanpa itu laporan tidak bisa diaudit ulang.
