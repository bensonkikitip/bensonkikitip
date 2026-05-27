### Ki Ip

**Product Manager · Builder · AI-native operator**

PM who builds. I run product end-to-end and ship the prototypes, tooling, and operating systems that make the work compound. I treat AI as leverage, not a feature — every project here is either a real product I wanted to exist, a tool that sharpens how product work gets done, or both.

What I care about: systems over features, learning velocity over output, precision in trust-sensitive products.

[LinkedIn](https://www.linkedin.com/in/kikitip/) · `bensonkikitip@gmail.com`

---

### Live

**[Trend Quill](https://trend-quill.pages.dev/)** — Personal AI trend-and-stock recommender. Daily news ingest via GitHub Actions, weekly Claude routine synthesizes multi-year tech trends into trend cards and a watchlist, then grades itself over 1mo / 2mo / 6mo / 1yr / 3yr horizons. Every trend cites a principle and a counter-evidence section; learnings feed back into the next synthesis. Research artifact, not a trading bot, no brokerage integration. Python + GitHub Actions.

**[Slo N Ready](https://apps.apple.com/il/app/slo-n-ready/id6764255379)** — Budget tracker for people who hate budgeting. Privacy-first by design: all data lives on-device (SQLite), no servers, no analytics, no network calls. CSV import with duplicate-safe parsing, rule-based auto-categorization, annual budget grid. Expo (SDK 54) + Expo Router. [Repo](https://github.com/bensonkikitip/slo-n-ready)

---

### In Development

**SDA Community** — Communication platform for Seventh-day Adventist church leaders. Groups, posts, events, digest emails, in-app inbox, leader-only publishing. Next.js 16 (App Router, server actions) + Supabase (Postgres + RLS + Magic Link) + Tailwind v4 + shadcn/ui. [Repo](https://github.com/bensonkikitip/sda-forum)

**SceneTalk** — iPad AAC (augmentative and alternative communication) app for TBI patients with acquired speech impairments. The wedge: symbols are photos of the patient's actual home, voices are their actual family. Faster verbal recovery rides along, per SLP literature on familiar audiovisual context. Swift, iPadOS 17+, CloudKit private DB for home / local-only encrypted for hospital. Bilingual EN/ES at launch. [Repo](https://github.com/bensonkikitip/SLPsoundboard)

---

### PM & Engineering Tooling

**[claudePM](https://github.com/bensonkikitip/claudePM)** — A file-based PM operating system for [Claude Code](https://claude.com/claude-code). Turns the CLI into a sharp PM thinking partner instead of a generic assistant: enforces causality language (Feature → Behavior → Outcome), routes requests through a skill tree to specialized playbooks (sprint planning, user research synthesis, strategic framing, decision frameworks), and loads a personal profile that shapes how Claude collaborates with you specifically. Workspace state (company context, stakeholders, tasks, projects) lives in `work/` and gets read on demand.

**codeclaude** *(private)* — Engineering-focused sibling of claudePM. Coding brain with TDD discipline (red-green-refactor, vertical slices, integration-style tests), planning protocol (grill → PRD → tracer-bullet issues), git guardrails, and an engineering skill tree. Same operating-system pattern as claudePM, different mandate.

---

### How I work

- **Vertical slices** — one tracer bullet end-to-end before any horizontal layer
- **Verify before claiming done** — run it, click through it, or have a test prove it
- **Tools as leverage** — if a workflow repeats, it becomes a playbook or a script
- **Causality language** — name the user, the behavior change, the tradeoff
