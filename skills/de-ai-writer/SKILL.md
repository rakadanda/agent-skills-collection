# Penghilang Bau AI pada Tulisan (De-AI Writer)

Menghilangkan pola tulisan khas AI ("AI tells") dari draf sebelum tayang: menilai dulu seberapa kuat bau AI-nya, menulis ulang melawan pola spesifik yang ditemukan, lalu memverifikasi hasil akhirnya. Versi asal menargetkan 35 pola bahasa Mandarin; adaptasi ini mempertahankan metodenya dan menerapkan daftar polanya pada teks Indonesia dan Inggris — bahasa kerja user.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `de-ai-writer`, hulu: jiawood2006/hermes-skills, MIT) — diadaptasi 29 Nov 2026. PEMOTONGAN: rujukan "mesin runnable opsional" dari repo asal DIBUANG — tidak ada kode unduhan yang dijalankan; skill ini metodologi teks murni.

## Kapan dipakai

- Caption, naskah, deskripsi produk, dan postingan terasa "ditulis AI": terlalu rapi, terlalu umum, penuh frasa pengisi.
- Sebelum produk digital (e-book KDP, planner, template) dikirim: teks harus berbunyi seperti ditulis orang yang tahu bidangnya.
- Menyelaraskan gaya ke suara penulis tertentu (kloning gaya dari contoh tulisan user sendiri).

## Metode

1. **Skor dulu, edit belakangan.** Baca draf dan daftarkan pola AI yang benar-benar muncul, beri skor kekuatan bau AI per bagian. Diagnosa mendahului penulisan ulang — jangan "memperbaiki secara umum".
2. **Tulis ulang melawan pola spesifik itu.** Tiap pola yang terdaftar mendapat perbaikan yang ditargetkan; bagian yang bersih tidak disentuh.
3. **Verifikasi hasil.** Baca ulang: apakah pola yang terdaftar sudah hilang, dan apakah fakta/angka/nama berubah selama penulisan ulang? Perubahan fakta = gagal, kembalikan.

## Pola AI yang diburu (daftar kerja ID/EN)

- Frasa pengisi & klise pembuka: "di era digital ini", "tidak dapat dipungkiri", "perlu diketahui bahwa", "in today's fast-paced world", "delve", "furthermore/moreover" bertumpuk.
- Struktur terlalu simetris: semua paragraf sama panjang, daftar selalu 3 atau 5 butir, tiap bagian ditutup kalimat rangkuman.
- Kata sifat kosong tanpa bukti: "luar biasa", "sangat penting", "revolusioner" — tanpa angka, nama, atau contoh konkret.
- Penghindaran posisi: semua sisi dibahas, tidak ada pendapat; kalimat pasif berantai; tidak ada detail spesifik yang hanya diketahui praktisi.
- Residu asisten: "Berikut adalah…", "Semoga membantu!", penyebutan diri sebagai AI, format yang menjawab prompt bukan pembaca.
- Pengulangan frasa yang sama persis antarparagraf dan transisi mekanis ("selain itu… selain itu…").

## Aturan

- Perbaikan terbaik sering berupa PENGHAPUSAN: buang kalimat pengisi daripada menggantinya dengan pengisi baru.
- Detail konkret dari konteks nyata (harga toko, nama tempat, angka lapangan) adalah penawar terkuat — masukkan hanya fakta terverifikasi, jangan mengarang detail agar terasa manusiawi.
- Jangan menjanjikan "lolos detektor AI"; hasil yang dijanjikan adalah tulisan yang lebih spesifik dan bisa dibaca, bukan skor detektor.
