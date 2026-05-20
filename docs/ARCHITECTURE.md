# MUON-Atelier Architecture

## System Overview

MUON-Atelier is designed as a **layered pipeline** where each phase is an independently runnable module. Data flows unidirectionally through the pipeline, with a single human decision point at Phase 3 (selection) and Phase 6 (content provision).

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        MUON-Atelier Pipeline                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐          │
│  │ P1:      │───►│ P2:      │───►│ P3:      │───►│ P4:      │          │
│  │ Curation │    │ Capture  │    │Selection │    │Analysis  │          │
│  │ Engine   │    │ Engine   │    │  (User)  │    │ Engine   │          │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘          │
│       │               │               │               │                │
│       ▼               ▼               ▼               ▼                │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐          │
│  │ Ws       │    │ Cs       │    │ C(BEST)  │    │ Req_ai   │          │
│  │ URLs     │    │Captures  │    │Selection │    │Design    │          │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘          │
│                                                         │               │
│                    ┌─────────────────────────────────────┘               │
│                    ▼                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐          │
│  │ P5:      │───►│ P6:      │───►│ P7:      │    │ Output   │          │
│  │Content   │    │Generation│    │Refinement│───►│ website  │          │
│  │Gap       │    │          │    │          │    │ v1..vₙ   │          │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘          │
│       │                                                         │       │
│       ▼                                                         │       │
│  ┌──────────┐                                                    │       │
│  │Req_human │  ← User provides content here                      │       │
│  └──────────┘                                                    │       │
│       │                                                          │       │
│       └──────────────────────────────────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────┘
```

## Module Architecture

### P1: Curation Engine

```
┌──────────────────────────────────────────┐
│            Curation Engine               │
├──────────────────────────────────────────┤
│                                          │
│  ┌────────────┐     ┌──────────────┐     │
│  │ Source     │────►│ Rate Limiter │────►│
│  │ Adapters   │     │ (1 req/3s)   │     │
│  └────────────┘     └──────────────┘     │
│       │                                   │
│       ├── awwwards_adapter.py             │
│       ├── godly_adapter.py                │
│       ├── siteinspire_adapter.py          │
│       └── ...                             │
│                                          │
│  ┌────────────┐     ┌──────────────┐     │
│  │ Ranker     │────►│ Cache Layer  │────►│ Ws
│  │ (24h TTL)  │     │ (SQLite)     │     │
│  └────────────┘     └──────────────┘     │
│                                          │
└──────────────────────────────────────────┘
```

**Data Flow:**
1. Cron/on-demand trigger → iterate over active source adapters
2. Each adapter: HTTP GET → parse gallery HTML → extract URLs + rank data
3. Rate limiter ensures polite scraping (1 request per 3 seconds per domain)
4. Ranker computes composite score: `α·popularity + β·recency + γ·tier`
5. Cache: store in SQLite with 24h TTL, return cached if fresh
6. Output: sorted `Ws` list (top N = configurable, default 10)

### P2: Capture Engine

```
┌──────────────────────────────────────────┐
│            Capture Engine                │
├──────────────────────────────────────────┤
│                                          │
│  Ws ──► ┌────────────┐    ┌───────────┐ │
│         │ Headless    │───►│ Asset     │ │
│         │ Browser     │    │ Extractor │ │
│         │ (Playwright)│    └───────────┘ │
│         └────────────┘         │         │
│              │                 │         │
│              ▼                 ▼         │
│         ┌────────────┐    ┌───────────┐ │
│         │ Screenshot │    │ HTML/CSS  │ │
│         │ Capture    │    │ Extractor │ │
│         └────────────┘    └───────────┘ │
│              │                 │         │
│              └──────┬──────────┘         │
│                     ▼                    │
│              ┌──────────────┐            │
│              │ Capture      │────► Cs    │
│              │ Packager     │            │
│              └──────────────┘            │
└──────────────────────────────────────────┘
```

**Implementation Notes:**
- Playwright for headless Chromium (reliable, full JS support)
- Two screenshots: viewport (1920×1080) + full-page scroll capture
- HTML extraction: serialized DOM (after JS execution, before any lazy-load gaps)
- CSS extraction: inline styles + external stylesheet contents (concatenated, deduplicated)
- Asset detection: scan for `@font-face`, `import`, CDN script tags (GSAP, Three.js, etc.)
- Color palette extraction: CSS custom properties → computed style sampling → K-means for dominant colors

### P3: Selection Interface

```
┌──────────────────────────────────────────┐
│          Selection Interface             │
├──────────────────────────────────────────┤
│                                          │
│  ┌──────────────┐   ┌──────────────┐    │
│  │ Gallery View │   │ Preview Pane │    │
│  │ (grid of     │   │ (modal zoom) │    │
│  │  thumbnails) │   └──────────────┘    │
│  └──────┬───────┘                        │
│         │                                │
│         ▼                                │
│  ┌──────────────┐                        │
│  │ Detail Panel │                        │
│  │ - style tags │                        │
│  │ - tech stack │                        │
│  │ - colors     │                        │
│  │ - "Select"   │────► C(BEST)           │
│  └──────────────┘                        │
└──────────────────────────────────────────┘
```

### P4: Design Analysis Engine

```
┌──────────────────────────────────────────┐
│        Design Analysis Engine            │
├──────────────────────────────────────────┤
│                                          │
│  C(BEST) ──► ┌──────────────────────┐    │
│              │ Multi-Modal Analyzer  │    │
│              │ - Vision: screenshot  │    │
│              │ - Code: HTML/CSS/JS   │    │
│              │ - Meta: open-design   │    │
│              └──────────┬───────────┘    │
│                         │                 │
│         ┌───────────────┼───────────────┐ │
│         ▼               ▼               ▼ │
│  ┌────────────┐  ┌────────────┐  ┌─────┐  │
│  │ Layout     │  │ Typography │  │Color│  │
│  │ Analyzer   │  │ Analyzer   │  │ ... │  │
│  └────────────┘  └────────────┘  └─────┘  │
│         │               │               │  │
│         └───────┬───────┴───────┬───────┘  │
│                 ▼               ▼          │
│          ┌────────────┐  ┌────────────┐    │
│          │ Component  │  │ Animation  │    │
│          │ Detector   │  │ Analyzer   │    │
│          └────────────┘  └────────────┘    │
│                 │               │          │
│                 └───────┬───────┘          │
│                         ▼                  │
│                  ┌──────────────┐          │
│                  │ Confidence   │          │
│                  │ Aggregator   │          │
│                  └──────────────┘          │
│                         │                  │
│                         ▼                  │
│                  ┌──────────────┐          │
│                  │ Req_ai       │────────► │
│                  │ (YAML spec)  │          │
│                  └──────────────┘          │
└──────────────────────────────────────────┘
```

**Analysis Strategies:**

| Dimension | Strategy | Tools |
|-----------|----------|-------|
| Layout | Parse HTML structure → identify section boundaries → extract grid system | BeautifulSoup, CSS parser |
| Typography | Extract `font-family`, `@font-face` rules, computed `font-size` | CSS parser, Google Fonts API |
| Colors | Parse CSS custom properties → extract hex/rgb → K-means cluster → assign roles | colormath, scikit-learn |
| Animation | Detect GSAP/Framer/ScrollTrigger scripts → parse animation config | Regex, source detection |
| Components | Identify repeated HTML patterns → categorize (card/nav/hero/form) | DOM diffing, pattern matching |

### P5: Content Gap Analyzer

```
┌──────────────────────────────────────────┐
│        Content Gap Analyzer              │
├──────────────────────────────────────────┤
│                                          │
│  Req_ai ──► ┌────────────────────┐       │
│  Prompt₁ ──►│ Intent Classifier  │       │
│             │ (portfolio/gallery │       │
│             │  /landing/etc.)    │       │
│             └────────┬───────────┘       │
│                      │                   │
│                      ▼                   │
│             ┌────────────────────┐       │
│             │ Requirement        │       │
│             │ Generator          │       │
│             │ (Rule-based + LLM) │       │
│             └────────┬───────────┘       │
│                      │                   │
│                      ▼                   │
│             ┌────────────────────┐       │
│             │ Req_human          │──────►│
│             │ (Actionable        │       │
│             │  checklist)        │       │
│             └────────────────────┘       │
└──────────────────────────────────────────┘
```

### P6: Generation Engine

```
┌──────────────────────────────────────────┐
│           Generation Engine              │
├──────────────────────────────────────────┤
│                                          │
│  Req_ai ──► ┌────────────────────┐       │
│  Req_human─►│ Prompt Composer    │       │
│  Prompt₁ ──►│ (Layered template) │       │
│             └────────┬───────────┘       │
│                      │                   │
│                      ▼                   │
│             ┌────────────────────┐       │
│             │ Agent Spawner      │       │
│             │ (Claude Code/Codex │       │
│             │  /OpenCode via ACP)│       │
│             └────────┬───────────┘       │
│                      │                   │
│                      ▼                   │
│             ┌────────────────────┐       │
│             │ Output Validator   │       │
│             │ - HTML validity    │       │
│             │ - Design fidelity  │       │
│             │ - Asset integrity  │       │
│             └────────┬───────────┘       │
│                      │                   │
│                      ▼                   │
│             ┌────────────────────┐       │
│             │ Website v1         │──────►│
│             │ (Standalone HTML)  │       │
│             └────────────────────┘       │
└──────────────────────────────────────────┘
```

## Data Model (Core Types)

```python
@dataclass
class CuratedDesign:
    source_url: str
    title: str
    rank_score: float
    tier: str  # T1-T4
    source_adapter: str
    captured_at: datetime

@dataclass
class DesignCapture:
    source: CuratedDesign
    html: str
    screenshot_path: Path
    thumbnail_path: Path
    detected_colors: list[str]
    detected_fonts: list[str]
    detected_technologies: list[str]
    screenshot_taken_at: datetime

@dataclass
class DesignRequirements:
    """Req_ai — the formal design spec"""
    source_capture: DesignCapture
    confidence: float
    
    layout: LayoutSpec
    typography: TypographySpec
    colors: ColorSpec
    spacing: SpacingSpec
    animations: list[AnimationSpec]
    components: dict[str, ComponentSpec]
    design_rules: list[str]
    
    generated_at: datetime

@dataclass
class ContentGap:
    """Req_human — what the user needs to provide"""
    required: list[ContentItem]  # must provide
    recommended: list[ContentItem]  # nice to have
    not_needed: list[str]  # explicitly out of scope
    target_type: str  # portfolio | gallery | landing | showcase
    generated_at: datetime

@dataclass
class ContentItem:
    key: str  # "personal_bio", "profile_photo"
    label: str  # "Personal Bio"
    description: str  # "50-200 words about who you are"
    format_hint: str  # "text", "image:800x800", "color_hex"
    required: bool
    provided: bool = False
    value: Any = None

@dataclass
class GeneratedWebsite:
    version: int
    html_path: Path
    assets_dir: Path
    generation_log: str
    fidelity_score: float
    feedback: list[FeedbackItem] = field(default_factory=list)
    created_at: datetime = field(default_factory=datetime.now)
```

## Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Scraping | Playwright + httpx + BeautifulSoup | Reliable headless browser + fast HTTP |
| Storage | SQLite (cache) + Filesystem (captures) | Zero-infrastructure, portable |
| Analysis | Python (Pillow, colormath, sklearn) | Rich ecosystem for image/CSS analysis |
| Spec Format | YAML (open-design compatible) | Human-readable, machine-parseable |
| Agent Protocol | ACP (Agent Communication Protocol) | Compatible with Claude Code, Codex, Gemini CLI |
| UI (Selection) | Simple React or static HTML | Lightweight, fast to prototype |
| Orchestration | Python CLI + cron | Simple, debuggable |

## Project Structure

```
muon-atelier/
├── README.md
├── .gitignore
├── LICENSE
├── pyproject.toml
├── src/
│   ├── __init__.py
│   ├── cli.py                  # Main CLI entry point
│   ├── pipeline/
│   │   ├── __init__.py
│   │   ├── curation.py         # P1: Curation Engine
│   │   ├── capture.py          # P2: Capture Engine
│   │   ├── selection.py        # P3: Selection Interface
│   │   ├── analysis.py         # P4: Design Analysis
│   │   ├── gap_fill.py         # P5: Content Gap Analyzer
│   │   ├── generation.py       # P6: Generation Engine
│   │   └── refinement.py       # P7: Refinement Loop
│   ├── adapters/
│   │   ├── base.py             # Base adapter class
│   │   ├── awwwards.py
│   │   ├── godly.py
│   │   ├── siteinspire.py
│   │   ├── minimal_gallery.py
│   │   └── ...
│   ├── analyzers/
│   │   ├── layout.py
│   │   ├── typography.py
│   │   ├── colors.py
│   │   ├── animation.py
│   │   └── components.py
│   ├── models/
│   │   └── types.py            # Core data models
│   ├── store/
│   │   ├── cache.py            # SQLite cache layer
│   │   └── filesystem.py       # Filesystem asset storage
│   └── utils/
│       ├── browser.py          # Playwright helper
│       ├── rate_limiter.py
│       └── fidelity.py         # Fidelity scoring
├── docs/
│   ├── DESIGN.md               # Full design spec
│   ├── ARCHITECTURE.md         # This document
│   └── FLOW.md                 # Flow diagram
└── tests/
    ├── test_curation.py
    ├── test_capture.py
    ├── test_analysis.py
    └── test_fidelity.py
```

## Deployment Model

```
┌──────────────────────────────────────────────┐
│             Local Machine (macOS)             │
│                                               │
│  ┌──────────────┐  ┌────────────────────┐    │
│  │ MUON-Atelier  │  │ Playwright / Chrom │    │
│  │ CLI/TUI       │  │ Headless Browser   │    │
│  └──────┬───────┘  └────────────────────┘    │
│         │                                     │
│         ▼                                     │
│  ┌──────────────────────────────────┐         │
│  │ Open Design Daemon (optional)    │         │
│  │ localhost:3000                    │         │
│  └──────────────┬───────────────────┘         │
│                 │                              │
│                 ▼                              │
│  ┌──────────────────────────────────┐         │
│  │ Coding Agent (Claude Code/Codex) │         │
│  │ Child process via ACP             │         │
│  └──────────────────────────────────┘         │
│                                               │
└──────────────────────────────────────────────┘
```

## Constraints & Limits

| Parameter | Default | Max |
|-----------|---------|-----|
| Designs per curation run | 10 | 50 |
| Capture screenshot resolution | 1920×1080 | 3840×2160 |
| Max HTML per capture | 1MB | 5MB |
| Cache TTL | 24h | 7d |
| Generation retries | 2 | 5 |
| Fidelity threshold | 0.7 | — |
| Source request rate | 1/3s | 1/s |

## Future Considerations

1. **Multi-user workspace** — each user gets isolated pipeline state
2. **Persistent gallery** — past captures indexed for re-use
3. **Design system registry** — extracted Req_ai specs as reusable templates
4. **CI/CD integration** — push generated sites to Vercel/Netlify automatically
5. **Feedback model** — learn from user selections to improve ranking
