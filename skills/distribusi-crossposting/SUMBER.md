# Sumber — distribusi-crossposting (scan 19 Des 2026)

Ditulis sendiri (bukan salinan skill asing); pola diadaptasi dari kandidat GitHub yang diaudit:
- 419makers/social-crosspost (SkillMD) — caption pack per platform, draft-only, persetujuan manusia.
- NousResearch/hermes-agent optional-skills social-media-content-calendar (MIT) — kalender,
  anti-duplikat crosspost, handoff jujur bila tanpa konektor.
- CristianNorga/rsc-harness-opencode social-publisher — kalender CSV/JSON, varian native per kanal.
- coreyhaines31/marketingskills social — kalender/repurposing (sudah terwakili social-media-manager).
Kandidat yang ditolak: posteyai/skills + FO-13 instagram-crossposting (SaaS/API berbayar,
kredensial ke pihak ketiga), seb1n social-media-posting (generik, duplikat skill ada).

Fakta platform (dibaca 19 Des 2026):
- @everyone grup: lilachbullock.com, pilotposter.com, multiplegroupposter.com, blog.recurpost.com
  (membaca Help Centre Meta Okt–Nov 2026: tingkatan 100/200.000, 1×/hari, kuota 7 hari).
- Batch mentions @followers/@highlight: businessbasics.biz + designertofullstack.com
  (contoh batas @followers 1×/hari dari Meta; @highlight 3×/minggu sumber sekunder = MUNGKIN).
- IG broadcast channel >1.000 pengikut publik; TikTok bulletin board ≥50.000:
  smmtoolbox.com, postreadygo.com, surendarkumar.com.
- Konten duplikat/unoriginal & spam repetitif: zoyaapp.io, post2all.com, kreatix.cc, mgsapro.com
  (ringkasan panduan Meta Jul 2025–Mar 2026; konten sendiri lintas Halaman diizinkan,
  salinan duplikat dikurangi distribusinya).
- Graph API v27 (4 Nov 2026) `is_ai_generated` edit-only Halaman: publisherinabox.com, kompozy.io.

Tool: `~/workspace/tools-konten/distribusi/distribusi.py` — kode sendiri, stdlib Python,
tanpa lisensi pihak ketiga, tanpa jaringan/telemetri/key. Spintax engine asing
(spintax-core MIT, pySpintax MIT) tidak dipasang: kebutuhan {a|b|c} cukup 15 baris stdlib,
menghindari dependensi pip di VM RAM bebas ±218 MB.
