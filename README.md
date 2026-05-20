# MUON-Atelier 🎨

**AI-Powered Design-to-Code Pipeline for Artists, Designers & Gallery Runners**

> *"Atelier" — an artist's workshop where inspiration becomes craft.*

MUON-Atelier is a structured pipeline that transforms web design inspiration into production-ready websites. It bridges the gap between curated design excellence (Awwwards, Godly, SiteInspire, etc.) and AI-powered code generation, guided by human creative intent.

## The Problem

Artists, designers, and gallery runners need beautiful websites but lack:
- Time to code from scratch
- Budget for custom design agencies
- A bridge between *"I like this style"* and *"here's my site"*

## The Solution

A 6-phase pipeline that treats great design as *source material* — not just inspiration:

```
Design Inspiration ──► Reverse Engineering ──► Requirements ──► Content Gap Analysis ──► AI Generation ──► Refinement
     (Curation)         (Analysis)             (Spec)          (Human-in-loop)          (Execution)       (Iteration)
```

## Quick Start (Coming Soon)

```bash
# Clone the repo
git clone https://github.com/ToussaintKnight/muon-atelier.git

# See the full design spec
cat docs/DESIGN.md

# Run the pipeline (TBD)
./atelier --curate    # Step 1-2: Scrape & convert
./atelier --analyze   # Step 4: Generate requirements
```

## Pipeline Overview

| Phase | Input | Output | Who |
|-------|-------|--------|-----|
| **P1: Curation** | Design galleries (Awwwards, Godly, etc.) | `Ws = {W₁..Wₙ}` — hot designs | Scraper Agent |
| **P2: Capture** | `Ws` | `Cs = {(html, screenshot)₁..ₙ}` — structured captures | Capture Agent |
| **P3: Selection** | `Cs` | `C(BEST)` — user's chosen design | 👤 **User** |
| **P4: Analysis** | `C(BEST)` + [open-design](https://github.com/nexu-io/open-design) | `Req_ai` — formal design requirements | Analysis Agent |
| **P5: Content Gap** | `Req_ai` + user prompt | `Req_human` — user, we need X, Y, Z | Gap Agent → 👤 **User** |
| **P6: Generation** | `Req_ai` + `Req_human` + prompt | `website_v1` — executable output | Execution Agent |
| **P7: Refinement** | `v1` | `v2..vₙ` — iterative polish | 👤 **User** → Agent |

## Key Design Principles

1. **Fidelity over Creativity** — The generated site should faithfully reproduce the reference design aesthetics before introducing original elements
2. **Minimize Drift** — Every translation step (screenshot → spec → code) is designed to preserve visual intent
3. **Human-in-the-Loop** — The user provides the creative direction and content; AI handles execution
4. **Open Protocol** — Outputs are open-design compatible, usable with Claude Code, Codex, or any coding agent

## Relationship to Open Design

MUON-Atelier acts as a **front-end pipeline** to [Open Design](https://github.com/nexu-io/open-design):

- **Open Design** = the execution engine (spawns agents, manages artifacts, applies design systems)
- **MUON-Atelier** = the upstream pipeline (curation → analysis → spec generation → content discovery)

Together they form a complete design-to-deployment workflow.

## License

MIT — because design inspiration should flow freely.
