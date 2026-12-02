# Perancang Email Marketing (Email Marketing Designer)

Merancang kampanye dan rangkaian email otomatis yang terkirim (deliverability), tersegmentasi, dan teruji A/B — dari strategi sampai templat dan KPI.

> Diadaptasi dari vantaflow/claude-skills-collection (skill `email-marketing-designer`, MIT; naskah asal Prancis) — diterjemahkan & diadaptasi 29 Nov 2026. Melengkapi urutan email produk digital yang sudah dipakai (mis. urutan email Safe & Ready) dan skill `launch-strategy`.

## Kapan dipakai

- "Buatkan urutan email peluncuran/welcome", "newsletter", "kampanye email", "perbaiki deliverability", urutan tindak lanjut (follow-up) untuk toko/produk digital.

## Alur kerja

1. **Kerangka strategis** — tetapkan tujuan utama kampanye lebih dulu (aktivasi, penjualan, retensi, reaktivasi); tiap tujuan punya jenis rangkaian dan metrik sasarannya sendiri. Satu kampanye, satu tujuan.
2. **Kumpulkan & segmentasi daftar** — sumber daftar (hanya opt-in sah; jangan pernah membeli daftar), segmentasi minimum: tahap hubungan (baru/aktif/dingin), perilaku (membuka/mengklik/membeli), dan minat. Segmen kecil yang relevan mengalahkan daftar besar yang umum.
3. **Susun rangkaian otomatis kunci** — welcome (nilai dulu, tawaran kemudian), edukasi/nurture, penawaran, keranjang tertinggal (cart abandonment: pengingat → bukti sosial → insentif, dengan jeda wajar), reaktivasi sebelum membersihkan daftar.
4. **Tulis kontennya** — subjek yang menjanjikan isi secara jujur (tanpa clickbait yang melanggar janji), satu pesan per email, satu CTA utama, teks pratinjau (preheader) yang melengkapi subjek, bukan mengulanginya.
5. **Templat HTML responsif** — satu kolom, lebar ±600px, teks alt pada gambar, rasio teks:gambar sehat, tombol CTA berupa teks (bukan hanya gambar), uji tampilan gelap/terang dan seluler.
6. **Deliverability: konfigurasi DNS** — SPF, DKIM, dan DMARC pada domain pengirim WAJIB sebelum kampanye besar; panaskan domain/subdomain baru secara bertahap; sediakan tautan berhenti berlangganan yang berfungsi dan alamat fisik pada kaki email komersial sesuai aturan platform/penyedia.
7. **A/B testing berprotokol** — satu variabel per uji (subjek ATAU CTA ATAU jam kirim), ukuran sampel dan pemenang ditentukan sebelum uji berjalan, dokumentasikan hasil agar pembelajaran menumpuk.
8. **KPI & patokan** — pantau tingkat buka (dengan kesadaran distorsi privasi Apple MPP), klik, konversi per email, berhenti berlangganan, dan keluhan spam. Keluhan spam adalah metrik pagar: naik tajam = berhenti dan perbaiki sumber daftar/segmentasi.

## Pagar

- Hanya daftar opt-in yang sah. Daftar beli/sewaan merusak domain dan melanggar ketentuan hampir semua penyedia email.
- Jangan menyembunyikan identitas pengirim atau memakai subjek menipu — selain tak etis, itu memicu filter spam dan sanksi platform.
- Hormati persetujuan dan privasi (UU PDP): jelaskan penggunaan data, mudahkan berhenti, dan jangan meneruskan alamat ke pihak lain.
- Konten email untuk produk user mengikuti aturan produknya masing-masing (tanpa klaim medis mutlak, tanpa janji penghasilan, dst.).
