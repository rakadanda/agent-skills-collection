# Pembaca Kontrak Bahasa Awam (Contract Reader)

Menganalisis kontrak dalam bahasa sederhana: mengidentifikasi klausul penting dan titik kewaspadaan, menilai keberpihakan tiap klausul, dan menghasilkan pertanyaan yang harus diajukan sebelum menandatangani.

> Diadaptasi dari vantaflow/claude-skills-collection (skill `contract-reader`, MIT; naskah asal Prancis) — diadaptasi 29 Nov 2026; rujukan yurisdiksi digeneralisasi. ⚠️ Analisis ini informatif dan BUKAN nasihat hukum. Untuk kontrak berdampak signifikan (sewa komersial, kerja, pengalihan usaha, kemitraan), sarankan konsultasi pengacara/notaris sebelum tanda tangan.

## Kapan dipakai

- "Telaah kontrak ini", "jelaskan klausul ini", "apa yang sebenarnya saya tandatangani", membaca syarat & ketentuan/CGV, sewa, NDA, lisensi, kontrak jasa.

## Alur kerja

1. **Identifikasi jenis & konteks** — jenis kontrak (sewa, kerja, jasa, jual beli, lisensi perangkat lunak, NDA, SaaS, pengalihan hak…), para pihak (siapa menandatangani apa; siapa pihak yang lebih kuat ekonominya), hukum yang berlaku, dan taruhannya (nilai, durasi, reversibilitas) — taruhan mengkalibrasi tingkat kewaspadaan. Bila dokumen belum diberikan, minta teks/ekstrak kuncinya.
2. **Ringkasan eksekutif bahasa awam (5–8 baris)** — komitmen tiap pihak, durasi & tanggal berlaku, harga/imbalannya, syarat keluar dalam satu frasa.
3. **Tabel analisis per klausul** — untuk tiap bagian signifikan: Klausul | Isinya (bahasa sederhana) | Menguntungkan · Netral · Merugikan (bagi user) | Titik kewaspadaan. Jangan menyederhanakan berlebihan dan jangan mengarang data.
4. **Periksa titik kritis secara sistematis** (termasuk yang ABSEN — ketiadaan pun risiko):
   - Kewajiban & tanggung jawab: kewajiban hasil vs upaya; jaminan; plafon tanggung jawab — ada? wajar?
   - Durasi & keluar: tanggal mulai efektif (tanda tangan/penyerahan/pembayaran?), perpanjangan otomatis — batas pemberitahuan persis + cara notifikasinya, pengakhiran dini (denda/indemnitas/alasan yang diterima).
   - Keuangan: syarat pembayaran & denda telat, klausul revisi harga/indeksasi, pengembalian dana saat pengakhiran.
   - HKI: siapa memegang hak atas hasil; lisensi atau pengalihan; eksklusif atau tidak; nasib unsur yang sudah ada sebelumnya.
   - Klausul restriktif: non-kompetisi (durasi, wilayah, sektor, kompensasinya), non-solicitation (klien dan/atau karyawan), eksklusivitas (siapa membebankan ke siapa).
   - Sengketa: arbitrase atau pengadilan; pengadilan/arbitrase yang berwenang (tempat, jenis); hukum yang berlaku.
   - Klausul yang sering abusif (tandai, tanpa menyatakan ilegal): pengakhiran sepihak tanpa alasan untuk satu pihak, pembatasan tanggung jawab nyaris total bagi pihak dominan, perubahan tarif sepihak tanpa pemberitahuan, pengalihan kontrak tanpa persetujuan pihak lain.
5. **Hasilkan 5–8 pertanyaan konkret sebelum tanda tangan** — disesuaikan dengan kontraknya (pola: "Apa yang terjadi bila saya keluar setelah 6 bulan — berapa biaya persisnya?", "Apakah perpanjangan otomatis bisa dimatikan lewat email atau harus surat tercatat?").
6. **Rekomendasi akhir tiga tingkat** — Tanda tangan apa adanya (tak ada titik kritis, taruhan rendah) / Negosiasikan poin berikut dulu (daftar klausul + usulan tandingan) / Konsultasikan pengacara dulu (nilai tinggi, klausul sangat membatasi, atau hukum yang berlaku tak pasti).

## Pagar

- JANGAN PERNAH menyatakan klausul ilegal atau batal — itu penilaian hukum milik profesional.
- Jangan menganalisis kontrak tak lengkap seolah lengkap; tandai kekurangannya. Lampiran dan syarat umum adalah bagian kontrak — baca juga.
- Bahasa "sehari-hari" dalam kontrak bisa bermakna teknis berbeda (mis. "penyerahan" vs "penyediaan"); kontrak "standar" bisa memuat klausul tak lazim — baca tiap baris, dan rujukan ke dokumen lain bersifat kontraktual (minta dokumennya).
- Jangan terlalu menenangkan (lebih baik menandai keraguan daripada memperkecil risiko) dan jangan menganalisis kontrak sederhana (langganan bulanan yang bisa dibatalkan) sedalam sewa komersial.
- Praktik kini: pada kontrak SaaS/AI periksa klausul penggunaan data untuk pelatihan model dan portabilitas data; sarankan arsip kontrak bertanda tangan + korespondensi terkait selama durasi + minimal 5 tahun.
