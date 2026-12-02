# Pengembang Ekstensi Chrome MV3 (Chrome Extension Developer)

Membangun ekstensi Chrome Manifest V3 kelas produksi: service worker, content script, dan halaman UI sebagai konteks terpisah yang berkomunikasi lewat message passing tervalidasi, dengan izin seminimal mungkin.

> Diadaptasi dari sickn33/agentic-awesome-skills (skill `chrome-extension-developer`, komunitas) — diadaptasi 29 Nov 2026. Audit: AMAN — panduan defensif eksplisit (tanpa eval/innerHTML, tanpa menyimpan kredensial, tanpa memperluas izin secara senyap).

## Kapan dipakai

- Bila workflow user butuh ekstensi pendamping: mis. alat bantu kasir/pencetakan dari browser, penangkap data halaman untuk riset produk, atau otomasi kecil di permukaan web yang dipakai berulang.
- Migrasi ekstensi lama Manifest V2 → V3, atau debugging komunikasi antar-konteks ekstensi.

Bukan untuk: ekstensi Safari/Firefox murni, atau pengembangan web biasa yang tidak menyentuh API ekstensi.

## Prinsip arsitektur

1. **MV3 saja** — service worker menggantikan background page; ia efemeral (bisa mati kapan pun), jadi jangan menyimpan state hanya di memori dan jangan mengandalkan `setTimeout/setInterval` — pakai `chrome.alarms` untuk jadwal.
2. **Pemisahan konteks tegas** — service worker (tanpa DOM), content script (akses DOM halaman, dunia terisolasi), UI (popup/options/side panel). Setiap konteks hanya memegang kemampuan yang ia butuhkan.
3. **Message passing tervalidasi** — `chrome.runtime.sendMessage` / `chrome.tabs.sendMessage`; periksa `sender.id` dan bentuk payload sebelum bertindak; tangani `runtime.lastError`/penolakan promise; kembalikan `true` hanya bila respons asinkron benar-benar tertunda. Pesan dari content script/halaman diperlakukan tak tepercaya — tindakan istimewa butuh otorisasi terpisah.
4. **Izin paling kecil** — `permissions` seminimal fungsi; kemampuan tambahan sebagai `optional_permissions` yang diminta saat dibutuhkan, dengan alasan yang bisa dijelaskan ke user. Jangan pernah memperluas host permission secara senyap.
5. **Penyimpanan** — `chrome.storage.local`/`sync` menggantikan localStorage (tidak tersedia di service worker). JANGAN menyimpan kredensial/token di sync storage.
6. **API deklaratif** — pemfilteran/modifikasi jaringan lewat `declarativeNetRequest`, bukan blocking webRequest ala MV2.

## Keamanan (lantai)

- Tanpa `eval()`, tanpa `innerHTML` untuk data tak tepercaya — pakai `textContent` dan API DOM aman.
- Validasi semua input eksternal di content script sebelum diteruskan.
- Jangan mencatat data halaman atau kredensial ke log.

## Kerangka manifest (pola awal)

Manifest MV3 minimal menyatakan: `manifest_version: 3`, `action` (popup), `background.service_worker`, `content_scripts` dengan `matches` sesempit kebutuhan, dan `permissions` minimal (mis. `storage`, `activeTab`). Berkas yang dirujuk manifest harus benar-benar dibuat dan diuji — manifest bukan artefak jadi.

## Batas

- Perilaku messaging mengikuti dokumentasi versi Chrome target; uji di Chrome sungguhan sebelum menyatakan selesai.
- Ekstensi yang menyentuh akun/sesi user mengikuti aturan berdiri: tidak ada aliran login/kredensial yang dilakukan Muse.
