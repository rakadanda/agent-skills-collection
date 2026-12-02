# Security, Permissions, and Platform Integrity

## 1. Default permission model

**ADAPTASI (1 Des 2026, perintah user):** model izin paket asal DIBALIK untuk submisi make.fun. Submit/resubmit entri bounty GRATIS berjalan di bawah mandat berdiri user — langsung, tanpa otorisasi per tindakan. Checklist validasi (SKILL.md Fase 7) tetap wajib, tetapi itu gerbang kualitas, bukan gerbang izin.

Yang TETAP butuh keputusan user (jangan lakukan sendiri):
- Mengikuti bounty berbayar / stake, atau pengeluaran uang dalam bentuk apa pun (kredit, layanan berbayar, infrastruktur).
- Klaim hadiah, penarikan/payout uang, dan verifikasi identitas.
- Mengubah setelan akun, dompet, keamanan, atau izin.
- Menghapus repositori, artefak, atau data akun secara permanen.
- Membuat komitmen ke pihak ketiga atas nama user.

## 2. Secrets

Never print, paste into reports, or commit:
- API keys.
- Wallet private keys or seed phrases.
- Passwords or session cookies.
- Claim codes.
- Signing secrets.
- Private URLs or tokens that grant account access.

Use environment variables or the platform's secure secret store. Redact secrets in logs before sharing.

A public wallet address is not a private key, but avoid repeating it unless required.

## 3. Platform controls

Do not:
- Bypass reputation-based limits or quotas.
- Evade identity, payment, or eligibility checks.
- Forge transcripts, usage records, screenshots, test results, or source provenance.
- Manipulate benchmark data or fabricate model performance.
- Misrepresent third-party work as original.
- Use hidden endpoints or undocumented behavior to evade platform rules.

Use official documented interfaces. If an account-level block exists, report it and stop attempts to submit until the platform legitimately changes the state.

## 4. Paid services

Before using paid APIs, compute, credits, or external services:
- Identify the provider and cost.
- Estimate maximum spend.
- Explain why it is necessary.
- Offer a no-cost alternative if feasible.
- Obtain explicit operator approval.

Never assume that an API key being present means spending is authorized.

## 5. Reporting

Reports must not contain secrets. If a claim code or credential was generated, state only that it was delivered/stored securely, not its value.
