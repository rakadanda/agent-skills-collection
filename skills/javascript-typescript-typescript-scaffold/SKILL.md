# Kerangka Proyek TypeScript (TypeScript Scaffold)

Checklist merancang struktur proyek TypeScript yang siap produksi — pemilihan bentuk proyek, tata letak folder, konfigurasi compiler yang ketat, dan skrip baku — sebagai KEPUTUSAN STRUKTUR yang ditinjau dulu, bukan perintah menjalankan generator. Dipakai saat memulai aplikasi/tool Node-TypeScript baru untuk ekosistem user (tool bantu toko, dashboard, layanan pendamping superapp).

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `javascript-typescript-typescript-scaffold`, komunitas; risk: critical di katalog) — diadaptasi 29 Nov 2026. Pemotongan: semua perintah eksekusi scaffold (instal global pnpm, `pnpm create …`, `git init` otomatis) dan pin versi paket historis dibuang — versi paket selalu diverifikasi segar saat proyek benar-benar dibuat, dan pembuatan proyek adalah tindakan terpisah atas instruksi user.

## Kapan dipakai

- Memulai proyek TypeScript baru dan perlu struktur yang konsisten & aman-tipe sejak hari pertama.
- Menilai struktur proyek TS yang sudah ada terhadap pola baku.

## Metode

1. **Tentukan bentuk proyek dari kebutuhan:** aplikasi full-stack (SSR/SSG + rute API), SPA/klien murni, API Node (layanan backend), pustaka (paket dipakai ulang), atau CLI (otomasi). Bentuk menentukan tata letak — jangan mulai dari template favorit.
2. **Tata letak baku:**
   - `src/` — kode aplikasi (pisahkan `components/`/`routes/`/`lib/`/`hooks/` sesuai bentuknya); `tests/` sejajar, mencerminkan struktur src.
   - Berkas akar: `package.json`, `tsconfig.json`, `.env.example` (tersanitasi — nama variabel saja, TANPA nilai asli), `.gitignore` (wajib memuat `node_modules/`, `dist/`, `.env`).
3. **Compiler ketat sejak awal:** `strict: true`, target/modul modern (ES2022/ESNext, resolusi bundler bila memakai bundler), `noEmit` untuk proyek aplikasi, alias path (`@/*` → `src/*`) konsisten antara tsconfig dan konfigurasi build/test.
4. **Skrip baku di package.json:** `dev`, `build`, `start`, `lint`, `test`, `type-check` (`tsc --noEmit`). Proyek belum "selesai discaffold" sebelum `type-check` dan `test` hijau di mesin pembuat.
5. **Manajer paket & versi:** satu manajer paket per repo (kunci dengan lockfile); versi runtime & paket diverifikasi dari dokumentasi/rilis resmi saat pembuatan — jangan menyalin pin versi dari contoh lama mana pun.
6. **Uji terpasang sejak scaffold:** runner tes + berkas setup termasuk struktur awal, dengan minimal satu tes contoh yang membuktikan rantai build→test jalan.

## Pagar

- Skill ini tidak menginstal apa pun secara global, tidak menimpa proyek yang sudah ada, dan tidak menjalankan generator — pembuatan proyek aktual adalah langkah terpisah yang user minta secara eksplisit, di direktori baru yang kosong.
- `.env` asli tidak pernah masuk repo/contoh/laporan; yang boleh ada hanya `.env.example` tersanitasi.
- Struktur mengikuti kebutuhan proyek user, bukan sebaliknya: bila proyeknya Go (PilarBox) atau Python, skill ini tidak dipakai.
