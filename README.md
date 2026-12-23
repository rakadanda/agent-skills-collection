# Agent Skills Collection — 365 Ready-to-Use AI Agent Skills for Muse, Claude & LLM Agents

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-365-blue.svg)](CATALOG.md)

A curated collection of **365 ready-to-use AI agent skills** — practical `SKILL.md` playbooks that teach an AI agent *how* to do a job well: step-by-step procedures, hard rules learned from real work, checklists, and quality gates. Built and battle-tested in daily production use (content channels, SEO, cybersecurity audits, small-business operations, freelance services), now published so anyone can drop them into their own agent.

> **Ringkasan Bahasa Indonesia:** Koleksi 365 skill agen AI siap pakai dalam format `SKILL.md` — panduan kerja langkah-demi-langkah untuk agen AI (Muse, Claude, dan agen LLM lain): konten & YouTube, SEO & marketing, keamanan siber & bug bounty, bisnis & freelance, pengembangan perangkat lunak, dan produktivitas. Salin folder skill yang dibutuhkan ke direktori skills agen Anda, dan agen langsung bisa memakainya. Katalog lengkap ada di [CATALOG.md](CATALOG.md).

## 📚 Browse the catalog

**→ [CATALOG.md](CATALOG.md)** — every skill, grouped by category, with a one-line description.

| Category | Skills |
|---|---|
| Content, Video & Social Media | 107 |
| SEO & Digital Marketing | 18 |
| Cybersecurity & Bug Bounty | 45 |
| Business, Freelance & Finance | 20 |
| Software Development & Engineering | 104 |
| AI Agents, Research & Productivity | 71 |

## 🚀 Quick start

### Use with Muse / agent frameworks that read `SKILL.md`

1. Clone this repository:
   ```bash
   git clone https://github.com/rakadanda/agent-skills-collection.git
   ```
2. Copy the skill folders you want into your agent's skills directory, for example:
   ```bash
   cp -r agent-skills-collection/skills/cro ~/.claude/skills/
   # or copy everything:
   cp -r agent-skills-collection/skills/* ~/.claude/skills/
   ```
3. Start a new session — the agent discovers each skill from its `SKILL.md` and applies it when a matching task comes up.

### Use with any other LLM (ChatGPT, Gemini, local models, …)

Open the `SKILL.md` of the skill you need and paste it (or attach it) as instructions/context for your task. Each file is written to stand alone: goal, when to use it, procedure, rules, and limits.

### Use a single skill only

You don't need the whole collection — download just one folder from `skills/<skill-name>/` and drop it into your setup.

## 🧩 How a skill is structured

```
skills/<skill-name>/
├── SKILL.md        # the playbook: title, when to use, procedure, hard rules, limits
├── skill.yaml      # (some skills) machine-readable metadata
└── …               # (some skills) reference files, templates, language packs
```

Most skills are written in Indonesian (the working language they were forged in) with English titles and terms — they work as-is with multilingual models, and each one is easy to translate or adapt. Skills adapted from open-source projects keep their attribution and original license notes inside the file.

## ⚠️ Before you use

- These are **playbooks, not turnkey automations**: review a skill before running it in your environment, especially security-audit and outreach skills — several describe authorized-testing workflows that require the target owner's permission.
- A number of skills encode one operator's hard-won rules (platform limits, anti-spam fences, verification gates). Adapt the numbers and fences to your own situation.
- No credentials, API keys, or personal data are included — the collection was scanned before publishing.

## 🤝 Contributing

Issues and pull requests are welcome: new skills, translations, and improvements to existing playbooks. Please keep the format — one folder per skill, a `SKILL.md` inside, and a one-line entry in the catalog style.

## 📄 License

MIT — see [LICENSE](LICENSE). Individual skills adapted from other open-source projects retain their original attribution inside their `SKILL.md`.

---

*Keywords: ai agents, agent skills, skill.md, claude skills, llm agents, prompt engineering, ai playbooks, content automation, seo, cybersecurity, bug bounty, productivity.*
