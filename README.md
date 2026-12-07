# 🛡️ Achilles — The Intelligent Browser

> **Research with clarity.** A browser built for thinkers — designed for synthesis, verification, and distraction-free flow.

![Status](https://img.shields.io/badge/status-concept%2Fprototype-orange)
![License](https://img.shields.io/badge/license-MIT-blue)
![Made with](https://img.shields.io/badge/made%20with-AI%20%2B%20%E2%9D%A4%EF%B8%8F-green)

---

## 📖 Overview

**Achilles** is an AI-powered browser that turns everyday, scattered browsing into a **structured, trustworthy, and distraction-free research workflow**. It blends AI synthesis, clean reading, source verification, and automated insight generation — helping users move from messy multi-tab research to clear, ready-to-use knowledge, quickly and effortlessly.

Unlike traditional browsers (Chrome) or single-answer AI browsers (Comet), Achilles is purpose-built around a **Research Flow Engine** and a **Truth Layer** that verify information, surface contradictions across sources, and automatically convert multi-tab browsing into organized summaries, comparison matrices, and briefs.

---

## 🚩 The Problem

- **Fragmented Information Journey** — Users jump between search engines, articles, PDFs, videos, and notes, requiring repeated searches and manual comparisons across tabs.
- **High Cognitive Load** — Unverified, unstructured information forces users to spend significant time evaluating credibility and piecing together insights themselves.
- **Inefficient & Time-Consuming** — Manual note-taking, copy-pasting, and tool-switching slow understanding and hurt output quality.
- **Lack of Trust & Clarity** — Misinformation, contradictory sources, and cluttered pages lead to confusion and low confidence in conclusions.

### Who it's for
| Persona | Pain Points | Core Needs |
|---|---|---|
| **Aarav — Research Analyst** | Verifying credibility, long research times, poor content presentation | Better synthesis across topics, distraction-free environment |
| **Anand — University Student** | Switching between tabs, distraction, struggles with volume, misaligned tools | Organized topic clusters, quick support drafting |

---

## 💡 Our Solution — RxFlow

Achilles turns everyday browsing into a structured, trustworthy, and distraction-free research workflow by combining AI synthesis, clean reading, verification, and automated insight generation.

**USP:** The **Truth Layer** and **Research Flow Engine** verify information, surface contradictions, and automatically turn multi-tab browsing into organized summaries, matrices, and briefs — reducing overload and bringing instant clarity.

---

## ✨ Core Features

| Feature | Description |
|---|---|
| 🔍 **Truth Layer** | Verifies information across sources and flags contradictions to build trust |
| 🔁 **Research Flow Engine** | Converts multi-tab browsing into structured summaries, briefs, and comparison matrices |
| 🤖 **Contextual Side-Kick** | Drag text to save, convert into an email, note, or task for instant productivity |
| 📑 **Synthesis Workspace** | Single-view AI summary with citations from top sources — no manual tab scanning |
| 🎭 **Lens & Focus Modes** | View the same page differently (Student, Analyst, Executive, Creator); strips ads and clutter for deep reading |
| 🧭 **Role-Based Analysis** | Tailors output and views based on the user's role/persona |
| 🧠 **Memory & Workspace Graph** | Links related research, notes, and outputs into a connected knowledge graph |
| ⚡ **Agentic AI Integration** | Autonomous "Side-Kick" agent executes research requests and builds structured results |

### Product Interface Highlights
- **Search Bar** — Primary input for AI-synthesized research queries
- **Research Tools** — One-click actions: Summarize, Compare X vs Y, Generate Brief, Explain Simply, Research Trends
- **Workspace** — Stores and organizes all saved research, notes, and AI-generated output

---

## 📊 Impact (Projected)

- **60%** reduction in research time
- Clarity over confusion — reduced cognitive overload
- Better concept retention via Lens Mode
- Lower mental fatigue via distraction-free, structured reading

---

## 🌍 Market Opportunity

| Metric | 2024 | 2030 (Projected) |
|---|---|---|
| **TAM** | $45B | $110B |
| **SAM** | $12B | $30B |
| **SOM** | $350M | $1B |

- Global Web Performance Market: **$6.17B (2024) → $12.63B by 2032** (~9.35% CAGR)
- Global Productivity Tools Software Market: **$64.24B (2024) → $189.64B by 2031** (~14.49% CAGR)
- Google Chrome currently holds **~66–70%** of global browser market share (2024–25)

**SWOT Snapshot**
- **Strengths:** Purpose-built for deep research; consolidates fragmented tools into one browser
- **Weaknesses:** Requires behavior change; may feel "heavy" for casual users
- **Opportunities:** Academic + enterprise partnerships; rising AI adoption for productivity
- **Threats:** Fast-moving AI competition; growing trust/privacy/data expectations

---

## 🚀 Go-to-Market Strategy

| Phase | Duration | Objective | Target |
|---|---|---|---|
| **Phase 1** | 2 years | Pilot Launch | Analysts, students, content creators |
| **Phase 2** | 1 year | User Base Expansion | Universities + research labs |
| **Phase 3** | 2 years | Mass Adoption | Enterprise product teams |
| **Long Term** | — | Global Research Ecosystem | Policy, academia, enterprise knowledge ecosystems |

### Revenue Model
- **Individual:** Freemium → $5–$12/month personal premium
- **Enterprise:** $8–$20/user/month, tiered by usage, bulk discounts 15–35%
- **Academic:** $3–$8/student/year, lab bundle pricing, free 6-month pilots for early universities

---

## 🗂️ Repository Structure (Suggested)

Since this repo currently starts from a pitch deck, here's a recommended structure to build it out as an actual engineering project:

```
achilles/
├── README.md                     ← this file
├── LICENSE
├── docs/
│   ├── pitch-deck.pdf            ← original deck (renamed, e.g. Achilles_Pitch_Deck.pdf)
│   ├── market-research.md        ← TAM/SAM/SOM breakdown, sources
│   ├── personas.md                ← Aarav & Anand persona docs
│   └── architecture.md           ← system design (Truth Layer, Research Flow Engine, etc.)
├── src/
│   ├── browser/                  ← core browser shell (Electron/Chromium extension/etc.)
│   ├── truth-layer/              ← source verification & contradiction detection
│   ├── research-flow-engine/     ← multi-tab synthesis, briefs, matrices
│   ├── sidekick-agent/           ← agentic AI assistant logic
│   ├── lens-modes/               ← Student/Analyst/Executive/Creator view renderers
│   └── workspace/                ← memory graph, saved research, notes
├── design/
│   ├── wireframes/
│   ├── ui-mockups/
│   └── brand-assets/             ← logo, color palette (from deck: green #1a9e6e-ish, dark text)
├── prototype/                    ← Figma export, clickable prototype, or MVP demo
├── tests/
└── .gitignore
```

### What to push right away
1. **This README.md**
2. **The pitch deck PDF** (rename clearly, e.g. `Achilles_Pitch_Deck_v1.pdf`) under `/docs`
3. **A `LICENSE` file** (MIT is common for early-stage/open concepts)
4. **A `.gitignore`** (Node/Python/whatever stack you plan to use)
5. **`docs/architecture.md`** — even a rough sketch of how Truth Layer / Research Flow Engine / Side-Kick will technically work (LLM APIs, browser extension vs. full browser, data flow)
6. **`docs/roadmap.md`** — turn the 3-phase GTM strategy into engineering milestones
7. Any early **wireframes/mockups** (even the deck's UI screenshot) under `/design`
8. If you've started code — even a rough Chrome extension skeleton or a Next.js landing page — push that under `/src` or `/prototype` so the repo shows active progress, not just a deck

> 💡 Tip: If this is a hackathon/pitch-only repo for now, keep it lightweight — README + deck + a one-page landing site are usually enough to make the repo look credible to viewers (recruiters, investors, teammates).

---

## 👥 Team

- **Nitin**
- **Mritunjoy Hazra**

*(IIT Kharagpur)*

---

## 📄 License

This project is currently a concept/prototype. Add a `LICENSE` file (MIT/Apache 2.0 are common defaults) once you decide how you want the code shared.

---

## 🔗 Links

- 📎 Pitch Deck: `/docs/Achilles_Pitch_Deck_v1.pdf`
- 🌐 Product Demo / Waitlist: https://achilles-mind-browser.lovable.app/
- 📬 Contact: _add team email or LinkedIn_
