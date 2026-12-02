# Deteksi Business Email Compromise (BEC) — Penipuan Faktur & Ganti Rekening

Metode mengenali dan menghentikan BEC: penipuan di mana penyerang menyamar sebagai atasan, supplier, atau mitra tepercaya untuk mengelabui korban agar mentransfer uang atau mengubah data pembayaran — sering TANPA tautan/berkas berbahaya, murni rekayasa sosial. Konteks user: TB Pilar Utama membeli dari supplier (jalur pembayaran & faktur adalah permukaan serang nyata), dan user sendiri mengelola pembayaran lintas kanal jualan (Facebook, Gumroad, Lynk.id) — satu email "rekening kami berubah" palsu yang lolos bisa berarti uang toko melayang tanpa bisa ditarik kembali.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `detecting-business-email-compromise`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026.

Pemetaan framework asal: NIST CSF PR.AT-01, DE.CM-09, RS.CO-02, DE.AE-02; MITRE ATT&CK T1566.002 (phishing: tautan spearphishing), T1534 (phishing internal), T1114.002 (pengumpulan email jarak jauh), T1657, T1078.004 (akun awan valid); D3FEND: Restore Object, Restore Configuration, Application Configuration Hardening, Application Hardening, Disable Remote Access; MITRE ATLAS AML.T0052, AML.T0088; NIST AI RMF GOVERN-6.2, MAP-5.2; MITRE F3: T1672 Email Spoofing, F1032 Impersonate Official, F1036 New Vendor Setup, F1005.006 Change of Payment Details, F1025.003 Wire Transfer, F1022 Delete Relevant Emails.

## Kapan dipakai

- Ada email/WhatsApp/pesan yang meminta transfer, mengubah nomor rekening tujuan, atau mengirim faktur dari pihak yang "dikenal" — sebelum uang bergerak.
- Menyusun aturan main pembayaran toko agar penipuan jenis ini gagal secara prosedur, bukan bergantung pada kewaspadaan sesaat.
- Menyelidiki dugaan akun email/WA rekanan atau akun sendiri dibajak dan dipakai meminta pembayaran.

## Lima pola BEC (klasifikasi FBI IC3)

1. **Penipuan "atasan"** — menyamar sebagai pemilik/atasan, minta transfer mendesak & rahasia.
2. **Akun dibajak** — email/WA pegawai atau rekanan sungguhan diretas, lalu dipakai meminta pembayaran ke rekening penyerang.
3. **Faktur palsu** — "supplier" mengirim faktur dengan nomor rekening yang sudah diganti (pola paling relevan untuk toko: supplier bahan bangunan adalah target tiruan yang masuk akal).
4. **Penyamaran pihak resmi** — mengaku pengacara, bank, atau instansi; mendesak & mengancam kerahasiaan.
5. **Pencurian data** — meminta data sensitif (daftar gaji, data pelanggan, dokumen pajak) dengan dalih administratif.

## Indikator deteksi (cek berurutan, berhenti di red flag pertama yang keras)

- **Nama tampilan cocok, alamat tidak**: nama pengirim "Supplier X" tetapi domain/alamat sebenarnya berbeda satu-dua huruf (typosquatting) atau memakai domain email gratis padahal biasanya domain perusahaan.
- **Reply-To berbeda dari From** — balasan diam-diam diarahkan ke penyerang.
- **Bahasa mendesak + rahasia**: "segera", "jangan beri tahu siapa pun", "sedang rapat, tidak bisa ditelepon" — kombinasi urgensi & larangan verifikasi adalah tanda paling khas.
- **Instruksi pembayaran BARU**: nomor rekening/nama bank berubah, nama penerima tidak cocok dengan nama supplier, atau metode berubah (tiba-tiba minta kripto/kartu hadiah = vonis langsung penipuan).
- **Pola tak lazim**: pengirim pertama kali menghubungi bagian keuangan, jam kirim aneh, gaya bahasa/formats faktur berbeda dari riwayat (nomor faktur melompat, logo buram, total dibulatkan aneh).
- **Benang percakapan terputus**: pesan datang sebagai email/WA baru, bukan balasan dalam riwayat transaksi yang berjalan.

## Kontrol proses (pertahanan utama — teknis nomor dua)

1. **Verifikasi di luar kanal (out-of-band) WAJIB** untuk setiap perubahan data pembayaran & setiap transfer pertama ke rekening baru: telepon/video ke nomor yang SUDAH tersimpan dari transaksi lama (bukan nomor yang tertulis di pesan mencurigakan itu), dan konfirmasi lisan menyebut nominal + nomor rekening tujuan.
2. **Aturan dua kunci**: transfer di atas ambang yang ditetapkan user tidak jalan dari satu persetujuan/pesan tunggal — jeda verifikasi minimal, walau pengirim mengaku pemilik sendiri.
3. **Daftar rekening resmi berkunci**: nomor rekening supplier dicatat satu kali dari sumber tepercaya; email/pesan TIDAK bisa mengubah daftar itu — perubahan hanya lewat verifikasi lisan + dicatat tanggal & siapa mengonfirmasi.
4. **Faktur dicocokkan tiga arah**: pesanan (apa yang dipesan) ↔ surat jalan/penerimaan barang ↔ faktur. Salah satu tidak cocok = tahan pembayaran.
5. **Tidak ada pengecualian "mendesak"**: urgensi justru memicu verifikasi penuh, bukan melewatkannya. Ini ditulis sebagai aturan toko agar kasir/keluarga berani menolak tekanan.

## Pemantauan kompromi akun (akun sendiri & sinyal rekanan)

- Waspadai login tak dikenal/impossible travel pada email & akun platform (notifikasi login dari kota/perangkat asing) — akun yang dibajak adalah bahan baku pola #2.
- Pada layanan email yang mendukungnya, periksa aturan kotak masuk/ penerusan (forwarding & inbox rules) yang tidak pernah dibuat sendiri — penyerang memakai aturan untuk menyembunyikan balasan & faktur asli (kaitan ATT&CK T1114.003).
- Rekanan yang tiba-tiba "ganti nomor/email/rekening" di tengah transaksi berjalan = perlakukan sebagai dugaan kompromi sampai verifikasi lisan membuktikan sebaliknya.

## Bila terlanjur transfer

1. Hubungi bank pengirim SEGERA (jam yang sama) minta pembekuan/recall ke bank penerima — kecepatan menentukan peluang dana masih bisa ditahan.
2. Amankan bukti: simpan email/pesan asli lengkap dengan header & nomor rekening tujuan; jangan hapus benang percakapan.
3. Laporkan ke kepolisian + kanal pelaporan penipuan resmi; serahkan kronologi tertulis.
4. Bila akun sendiri yang dibajak: cabut semua sesi, ganti kata sandi dari perangkat bersih, aktifkan/periksa 2FA, periksa aturan penerusan — lalu lanjutkan dengan playbook respons insiden.

## Validasi pertahanan

- Uji berkala (simulasi internal): kirim pesan uji bergaya BEC ke proses pembayaran toko — pertahanan lolos bila pembayaran TAHAN dan verifikasi lisan terjadi, bukan bila pesan "terlihat mencurigakan".
- Tinjau daftar rekening resmi tiap ada supplier baru/berubah; catat tanggal verifikasi terakhir per supplier.

## Skenario kerja

**Skenario: "supplier" ganti rekening di tengah musim ramai.**
1. Pesan masuk mengaku dari supplier utama: faktur bulan ini + pemberitahuan rekening baru "karena migrasi bank", minta dibayar sebelum pengiriman berikutnya.
2. Cek indikator: alamat pengirim mirip tetapi bukan alamat yang biasa dipakai; pesan berupa benang baru, bukan balasan riwayat pemesanan; ada tekanan "barang ditahan sampai lunas".
3. Tiga red flag keras (alamat beda, benang baru, rekening berubah) → pembayaran DITAHAN, bukan dinegosiasi.
4. Verifikasi lisan ke nomor supplier yang tersimpan dari transaksi lama: supplier menyatakan tidak pernah ganti rekening → penipuan terkonfirmasi.
5. Tindakan: laporkan alamat/nomor rekening penipu ke bank pengirim sebagai data pencegahan, simpan bukti, beri tahu siapa pun di toko yang mungkin menerima pesan serupa, dan catat pola ini di playbook respons insiden sebagai contoh lokal.

**Skenario: akun sendiri dicurigai dibajak.**
Pelanggan melapor menerima permintaan transfer "dari toko" yang tidak pernah dikirim → perlakukan sebagai kompromi akun: periksa sesi login & aturan penerusan email, cabut sesi asing, ganti kata sandi dari perangkat bersih, umumkan kanal resmi toko lewat permukaan lain (Halaman/grup) agar pelanggan tidak membayar ke penipu.

## Pemotongan dari versi asal

- Perkakas enterprise (Microsoft Defender for O365 Anti-BEC, Proofpoint Email Fraud Defense, Abnormal Security, SIEM/gateway rules) dibuang dari syarat — diganti pemeriksaan manual terstruktur + kontrol proses, yang memang penentu di skala ini; aturan gateway disebut hanya sebagai konsep (tandai nama VIP dari domain luar, Reply-To mismatch) untuk diterapkan di filter email apa pun yang tersedia.
- Skrip pendamping repo asal (`scripts/agent.py`, `scripts/process.py`) tidak dibawa; adaptasi ini metodologi saja.

## Batas

- Skill ini tidak memindahkan uang dan tidak memverifikasi rekening atas nama user: keputusan & eksekusi transfer tetap di tangan user, skill ini memastikan keputusan itu melewati gerbang verifikasi.
- Dugaan terhadap rekanan disampaikan sebagai permintaan verifikasi, bukan tuduhan — sebagian "red flag" punya penjelasan sah (supplier sungguhan ganti bank); yang tidak boleh berubah adalah prosedurnya: verifikasi dulu, transfer kemudian.
