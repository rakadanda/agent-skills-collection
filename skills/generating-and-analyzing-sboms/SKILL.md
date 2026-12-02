# SBOM — Membuat & Menganalisis Daftar Bahan Perangkat Lunak (Syft, Grype, Cosign)

SBOM adalah daftar bahan mesin-terbaca dari semua komponen & dependensi sebuah perangkat lunak — label kandungan untuk rantai pasok. Untuk user, ini alat praktis di tiga titik: (1) proyek sendiri (superapp billing, PilarBox, repo GitHub) — tahu persis dependensi apa yang ikut terkirim dan CVE mana yang menempel; (2) menilai paket/skill asing sebelum diadopsi — SBOM + pindai kerentanan melengkapi audit statis `audit-skills`; (3) rilis yang bisa dipercaya — SBOM ditandatangani (Sigstore/Cosign) sebagai atestasi asal-usul, sejalan dengan prinsip SLSA.

> Diadaptasi dari mukul975/Anthropic-Cybersecurity-Skills (skill `generating-and-analyzing-sboms`, Apache-2.0; proyek komunitas independen, bukan publikasi resmi Anthropic) — diadaptasi 29 Nov 2026. Pemetaan framework asal: NIST CSF ID.AM-08; MITRE ATT&CK T1195.001 (kompromi rantai pasok: dependensi & perkakas pembangunan) — teknik yang dideteksi/dimitigasi metode ini. Standar: CycloneDX (OWASP, fokus keamanan/VEX) & SPDX (Linux Foundation, ISO/IEC 5962, fokus lisensi/asal-usul); panduan CISA SBOM. PEMOTONGAN dari asal: perintah instalasi `curl … | sh` di berkas asal DIBUANG (lihat Batas) — diganti unduhan biner rilis resmi + verifikasi checksum/tanda tangan di Bagian 1.

## Kapan dipakai

- Setiap rilis aplikasi toko/billing: SBOM dibuat, dipindai, dan disimpan bersama artefaknya.
- Menambah dependensi besar atau mengadopsi paket/skill asing: hasilkan SBOM-nya, pindai, baca temuan sebelum percaya.
- CVE baru diumumkan: pindai ULANG SBOM lama yang tersimpan — tanpa membangun ulang apa pun — untuk tahu artefak mana yang kena.
- Menjawab pertanyaan "kita pakai log4j/versi X tidak?" dalam hitungan menit, bukan menebak.

## Bagian 1 — Pasang perkakas dengan aman (pengganti pola asal)

Jangan pernah memasang perkakas keamanan dengan mem-pipe skrip internet ke shell — itu menelan persis risiko yang hendak dicegah skill ini.

1. Unduh biner **Syft** & **Grype** (Anchore) dan **Cosign** (Sigstore) dari halaman rilis resmi GitHub masing-masing, versi tertentu (pin versi, jangan "latest" melayang).
2. Verifikasi berkas checksums rilis (`sha256sum -c`) dan, bila tersedia, tanda tangan/checksum yang ditandatangani Cosign oleh penerbit.
3. Catat versi + hash perkakas di catatan rilis; naik versi perkakas = ulangi verifikasi, bukan kebiasaan `curl | sh`.

## Bagian 2 — Hasilkan SBOM

Dua format, dua konsumen: CycloneDX untuk keamanan, SPDX untuk lisensi/asal-usul. Satu perintah Syft bisa mengeluarkan keduanya sekaligus.

```bash
# Dari direktori sumber (repo proyek sendiri)
syft dir:. -o cyclonedx-json=app.cdx.json -o spdx-json=app.spdx.json

# Dari image kontainer
syft myorg/app:1.4.2 -o cyclonedx-json=app.cdx.json
```

Aturan main: SBOM dibuat dari artefak yang BENAR-BENAR dirilis (image/tag final, bukan tebakan dari `package.json` saja); nama berkas memuat nama + versi artefak; SBOM disimpan bersama catatan rilis, diperlakukan sebagai data inventaris sensitif (ia memetakan permukaan serangan — jangan dipublikasikan sembarangan untuk sistem tertutup).

## Bagian 3 — Pindai kerentanan dengan Grype

```bash
# Pindai SBOM yang sudah ada (tanpa membangun ulang)
grype sbom:app.cdx.json -o table

# Laporan JSON untuk diolah/diarsipkan
grype sbom:app.cdx.json -o json > app.vulns.json
```

- **Gerbang rilis/CI**: `grype sbom:app.cdx.json --fail-on high` membuat pipeline gagal pada temuan ≥ High. Kurangi derau temuan tak-tertambal dengan `--only-fixed` untuk gerbang Critical, sambil tetap mencatat sisanya.
- **Prioritas bukan sekadar CVSS**: urutkan perbaikan dengan sinyal eksploitasi nyata — CISA KEV (sudah dieksploitasi) & EPSS — di atas skor mentah; CVE High yang tidak terjangkau di konfigurasi kita boleh diturunkan dengan alasan tertulis (konteks VEX), bukan dihapus diam-diam.
- **Pindai ulang berkala**: setiap pembaruan basis data Grype, pindai ulang SBOM artefak yang masih beredar (termasuk image PilarBox yang sudah di tangan toko lain) — CVE baru menempel pada artefak lama yang tidak berubah.

## Bagian 4 — Tandatangani & verifikasi (Sigstore/Cosign, arah SLSA)

```bash
# Atestasi SBOM terikat pada image (kunci sendiri)
cosign attest --key cosign.key --predicate app.spdx.json --type spdxjson myorg/app:1.4.2

# Tanpa kunci (keyless, OIDC Fulcio + log Rekor)
cosign attest --predicate app.cdx.json --type cyclonedx myorg/app:1.4.2

# Konsumen/hilir memverifikasi sebelum percaya
cosign verify-attestation --key cosign.pub --type spdxjson myorg/app:1.4.2
```

- Kunci penandatanganan diperlakukan sebagai Sangat Rahasia (lihat skill proteksi data & audit kripto): terpisah dari repo, akses bernama, rotasi terdokumentasi.
- Ambil kembali SBOM teratestasi dari registry untuk dipindai ulang: `cosign download attestation …` → dekode payload → pindai dengan Grype (dekode base64 di sini adalah membaca format atestasi in-toto, bukan obfuskasi).
- Untuk rilis non-kontainer (binary Go PilarBox, paket aplikasi): lampirkan SBOM + checksum + tanda tangan pada catatan rilis GitHub; verifikasi adalah langkah wajib sebelum memasang pembaruan di perangkat toko.

## Bagian 5 — Triase paket mencurigakan (sambungan ke audit skill asing)

Saat menilai paket/dependensi asing (npm/PyPI/dll.) sebelum adopsi:

1. Hasilkan SBOM-nya di lingkungan sekali pakai; dependensi transitif yang tidak masuk akal (paket tak dikenal menarik paket jaringan/kredensial) = sinyal bahaya.
2. Pindai Grype: CVE kritis tak tertambal pada komponen inti = tunda adopsi.
3. Gabungkan dengan `audit-skills` (pola perilaku: skrip pasang, akses kredensial, eksfiltrasi) dan kewaspadaan salah-ketik nama paket (typosquatting) & kebingungan dependensi (nama paket internal muncul di registry publik) — SBOM menjawab "terdiri dari apa", audit statis menjawab "berperilaku apa"; keduanya perlu.

## Bagian 6 — Daftar periksa rilis

- [ ] SBOM CycloneDX (+ SPDX bila diminta konsumen/kepatuhan) dibuat dari artefak final.
- [ ] Hasil pindai Grype diarsipkan; tidak ada Critical/High terjangkau yang terbuka tanpa keputusan tertulis.
- [ ] SBOM ditandatangani/diattestasi; verifikasi diuji dari sisi konsumen.
- [ ] SBOM artefak beredar terdaftar untuk pindai ulang saat CVE baru muncul.
- [ ] Versi & hash perkakas (Syft/Grype/Cosign) tercatat; pemasangannya terverifikasi, bukan pipe-ke-shell.

## Batas

- SBOM hanya untuk perangkat lunak milik user atau yang user berhak nilai. SBOM pihak lain adalah data inventaris sensitif — perlakukan sesuai izin pemiliknya.
- SBOM bersih ≠ perangkat lunak aman: ia memetakan komponen & CVE yang DIKENAL; ia tidak mendeteksi malware tanpa CVE, logika berbahaya, atau kerentanan zero-day. Tetap pasangkan dengan audit statis & uji perilaku.
- Hasil audit statis atas skill asal: **POTONG** — temuan penentu: `SKILL.md:53-54` versi asal memasang Syft/Grype lewat `curl -sSfL … | sh` (piping skrip remote ke shell; menurut metode `audit-skills` pola ini sendiri cukup untuk menolak bagian tersebut). Bagian itu dibuang total dan diganti Bagian 1 di atas. Selebihnya bersih: `scripts/agent.py` menjalankan perkakas lewat `subprocess.run` berbentuk daftar argumen tanpa `shell=True`; base64 di `SKILL.md:151` adalah dekode payload atestasi Cosign yang sah. Tidak ada skrip asal yang dibundel dalam adaptasi ini.
