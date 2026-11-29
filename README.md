# Josh Thweny

Independent security researcher in Chester, UK. I work on reverse engineering, vulnerability research and the security of AI tooling: coding agents, MCP servers, and the apps people build with them.

I run **[OHMYVIBECODE LTD](https://ohmyvibecode.com)**, a one-person security practice, and I build **[KrillMind](https://krillmind.com)**, a desktop app for the OpenClaw coding agent.

---

## 🔐 OhMyVibeCode: security for AI-built software

Apps built with Cursor, Claude Code, Lovable, Bolt or v0 tend to break in the same places: service-role keys in client bundles, tables with no row-level policies, server actions that skip session checks, and agent tools that act on untrusted text.

I review that code, help fix what I find, and re-test the fixes.

- **Vibe-coded app security review**: source, database rules, auth, webhooks and deployment config
- **AI agent and LLM evaluation**: tool permissions, MCP servers, prompt and retrieval boundaries, human-in-the-loop gates
- **Remediation and fix verification**: patches, missing policies, regression tests, and a re-check on the fixed commit
- **Authorised penetration testing** of systems you own, under written Rules of Engagement

Every engagement starts with signed authorisation from the asset owner.

→ [Services](https://ohmyvibecode.com/services) · [Methodology](https://ohmyvibecode.com/methodology) · [Contact](https://ohmyvibecode.com/contact)

### Free to read

- 📋 **[Vibe-Coded App Top 10](https://ohmyvibecode.com/checklist)**: ten read-only checks you can run on your own app, each with a fix
- 📄 **[Sample security review report](https://ohmyvibecode.com/research)**: a full review of a demo booking app, from a leaked service-role key to missing headers, with re-test results

---

## 🦐 KrillMind: code from the seabed

A Mac desktop app for [OpenClaw](https://openclaw.ai). You type at the bottom of a submarine window, and the agent writes its replies into the condensation on the glass.

- Connects to your local OpenClaw gateway using your existing config, with no key to paste in
- Files panel that reads the agent's workspace straight from disk
- Full settings for providers, agents, memory, skills, MCP servers and channels
- A live-rendered sea where the seabed changes every launch

→ [krillmind.com](https://krillmind.com) · [Code](https://github.com/jthweny/krillmind) · [Download](https://github.com/jthweny/krillmind/releases)

---

## 📌 Selected work

<!-- Replace with your pinned repos: one line each on what it is and why it matters. -->

| Project | What it is |
|---|---|
| [**krillmind**](https://github.com/jthweny/krillmind) | Desktop app for the OpenClaw coding agent |
| [**crawl**](https://apps.apple.com/us/app/crawl/id431946352) | iOS app maker that runs on your phone · [App Store](https://apps.apple.com/us/app/crawl/id431946352) |
| [**bruteforce-spec**](https://github.com/jthweny/bruteforce-spec) | For people who spare no cost: force compute into amazing one-shot projects |

---

## 🧪 Research and advisories

Advisories and technical write-ups are published on [ohmyvibecode.com/research](https://ohmyvibecode.com/research) once fixes have shipped and disclosure is complete.

<!-- Add entries as they go live, e.g.:
- 2026-12 · *How easily do AI agents believe a fake environment?* Findings from the localhost study
- CVE-XXXX-XXXXX · Short title · Vendor
-->

---

## 📫 Contact

- Work enquiries: **hello@ohmyvibecode.com**
- Found a vulnerability in something of mine? See the [disclosure policy](https://ohmyvibecode.com/disclosure) or [security.txt](https://ohmyvibecode.com/.well-known/security.txt)
- KrillMind bugs and ideas: [open an issue](https://github.com/jthweny/krillmind/issues)

<sub>OHMYVIBECODE LTD · Registered in England and Wales · Company no. 16985807</sub>
