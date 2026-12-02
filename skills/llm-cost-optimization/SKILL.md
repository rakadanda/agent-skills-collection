# Optimasi Biaya LLM (LLM Cost Optimization)

Menurunkan biaya fitur LLM tanpa kehilangan kualitas yang membenarkannya: akuntansi token, prompt caching, pemangkasan konteks, routing model, batching, dan batas keluaran.

> Diadaptasi dari nimadorostkar/Claude-Skills-collection (skill `llm-cost-optimization`, MIT) — diadaptasi 29 Nov 2026. Bukan untuk belanja infrastruktur cloud; untuk memilih model yang lebih murah lihat keahlian pemilihan model.

## Kapan dipakai

- "Tagihan OpenAI/LLM kami terlalu tinggi", "biaya token tak terkendali", "token ini pergi ke mana saja".
- Menyiapkan prompt caching atau mengaudit fitur AI yang boros (relevan: operasi agen dan produk AI yang dijual ke klien).

## Alur kerja

1. **Ukur token pergi ke mana** — input vs output; di dalam input: system prompt, tools, konteks hasil retrieval, riwayat percakapan. Jawabannya kerap bukan yang diduga siapa pun.
2. **Cache awalan yang stabil** — bila system prompt dan tools identik antar panggilan, prompt caching memangkas biayanya ±90%. Biasanya kemenangan terbesar dan termurah.
3. **Pangkas konteks, bukan kualitas** — mengambil 20 potongan saat 5 cukup berbiaya 4× lipat dan sering menghasilkan jawaban LEBIH BURUK. Ukur kualitas pada tiap nilai k.
4. **Rutekan ke model lebih kecil** — kebanyakan tugas tak butuh model terbesar. Ukur model kecilnya sebelum berasumsi ia tak mampu.
5. **Batch yang tidak interaktif** — API batch lazimnya separuh harga untuk pekerjaan yang bisa menunggu. Klasifikasi semalam tak butuh panggilan sinkron.
6. **Batasi keluaran** — token output berbiaya 3–5× token input. `max_tokens` yang longgar "untuk jaga-jaga" adalah biaya tetap yang terus berjalan; perintahkan model menjawab langsung tanpa pembuka bertele-tele.

## Aturan yang mengikat

- Prompt caching menuntut awalan yang identik byte-per-byte. Stempel waktu, ID permintaan, atau urutan tools yang teracak di awal prompt menonaktifkannya diam-diam — tak ada yang sadar, kecuali tagihan.
- Riwayat percakapan adalah biaya yang tumbuh tanpa ada yang memutuskan menumbuhkannya. Kompaksi di atas ambang (mis. 8k token).
- Percobaan ulang (retry) yang mengirim ulang seluruh konteks membayar konteks itu lagi. Anggaran retry adalah kendali biaya, bukan hanya keandalan.
- Atribusikan biaya per fitur dan per penyewa/pelanggan. Tanpa atribusi, optimasi biaya adalah tebakan, dan pola pakai satu pelanggan bisa menggerus margin tanpa terlihat.
- Panggilan termurah adalah yang tidak dilakukan: cache JAWABANNYA, bukan hanya prompt-nya — banyak panggilan produksi adalah pertanyaan yang sudah pernah diajukan (cache semantik untuk near-duplicate; contoh sumber: 31% pertanyaan nyaris duplikat → penghematan terbesar kedua setelah pemangkasan retrieval).

## Keluaran

- Daftar pendorong biaya berperingkat, perubahan dengan penghematan terukur tanpa regresi kualitas, dan pelacakan biaya per fitur agar kenaikan berikutnya terlihat. Contoh acuan sumber: satu fitur support $18.400/bln → $3.300/bln dari empat perbaikan struktural, tanpa perubahan kualitas terukur.
