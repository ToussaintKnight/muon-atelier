# MUON-Atelier Pipeline Flow

> Detailed state transitions, data artifacts, and decision points for each phase.

## Flowchart (Horizontal Pipeline)

```
Phase 1                    Phase 2                  Phase 3                    Phase 4
─────────                  ─────────                ─────────                  ─────────
┌──────────────┐          ┌──────────────┐         ┌──────────────┐          ┌──────────────┐
│  Curation    │          │  Capture     │         │  Selection   │          │  Analysis    │
│  Engine      │          │  Engine      │         │  (User)      │          │  Engine      │
└──────┬───────┘          └──────┬───────┘         └──────┬───────┘          └──────┬───────┘
       │                        │                        │                        │
       ▼                        ▼                        ▼                        ▼
  ┌─────────┐             ┌─────────┐              ┌─────────┐             ┌──────────┐
  │   Ws    │             │   Cs    │              │ C(BEST) │             │  Req_ai  │
  │ URLs    │             │Captures │              │Chosen   │             │  Design  │
  └─────────┘             └─────────┘              └─────────┘             └──────────┘
       ▲                        ▲                        ▲                        ▲
       │                        │                        │                        │
  ┌────┴────┐             ┌────┴────┐              ┌────┴────┐             ┌────┴────┐
  │2+ Adap- │             │Play-    │              │Gallery  │             │Multi-   │
  │ters per │             │wright   │              │UI (CLI  │             │modal    │
  │gallery  │             │Browser  │              │or TUI)  │             │Analyzer │
  └─────────┘             └─────────┘              └─────────┘             └─────────┘

        ╔══════════════════════════════════════════════════════════════════════════╗
        ║                    HUMAN-IN-THE-LOOP  BOUNDARY                            ║
        ║  ─────────────────────────────────────────────────────────────────────    ║
        ║  Phase 3: User selects the design they want                            ║
        ║  Phase 5: User provides their own content/assets                       ║
        ║  Phase 7: User provides iterative feedback                             ║
        ╚══════════════════════════════════════════════════════════════════════════╝

                        ▲
                        │
                        │ User Prompt₁ ("I need a portfolio for my graduation show")
                        │
                        ▼

Phase 5                    Phase 6                  Phase 7
─────────                  ─────────                ─────────
┌──────────────┐          ┌──────────────┐         ┌──────────────┐
│  Content Gap │          │  Generation  │         │  Refinement  │
│  Analyzer    │          │  Engine      │         │  Loop        │
└──────┬───────┘          └──────┬───────┘         └──────┬───────┘
       │                        │                        │
       ▼                        ▼                        ▼
  ┌─────────┐             ┌─────────┐              ┌─────────┐
  │Req_human│             │  v1     │              │  v2..vₙ │
  │Checklist│             │Website  │              │Final    │
  └─────────┘             └─────────┘              └─────────┘
       │                        │                        │
       ▼                        │                        │
  ┌──────────┐                  │                        │
  │  User    ├──────────────────┘                        │
  │Provides  │  (Req_human fulfilled → Phase 6)          │
  │ Content  │                                           │
  └──────────┘                  ┌────────────────────────┘
                                │ User feedback
                                ▼
```

## Detailed Phase Flow with Data Artifacts

### Phase 1: Curation Engine

```
START
 │
 ├─► Load configuration (enabled sources, max results)
 │
 ├─► For each source adapter:
 │    │
 │    ├─► Check cache (TTL = 24h)
 │    │    ├─► Cache HIT → return cached results
 │    │    └─► Cache MISS → proceed to scrape
 │    │
 │    ├─► Rate limiter check (1 req/3s per domain)
 │    │    └─► Wait if needed
 │    │
 │    ├─► HTTP GET gallery page
 │    │    ├─► SUCCESS → parse HTML → extract design URLs + metadata
 │    │    └─► FAIL → log error, skip source, continue
 │    │
 │    └─► Update cache with results
 │
 ├─► Rank all results by composite score:
 │      score = 0.4 * popularity + 0.4 * recency + 0.2 * tier_weight
 │
 ├─► Select top N (default: 10)
 │
 └─► RETURN: Ws = sorted list of {url, title, rank, tier, source}
```

**Artifact:** `Ws` — a JSON file at `.atelier/cache/ws_{date}.json`
```json
[
  {
    "source_url": "https://www.awwwards.com/sites/portfolio-example",
    "title": "Portfolio Example",
    "rank_score": 0.92,
    "tier": "T1",
    "source": "awwwards",
    "captured_at": "2026-05-20T15:00:00Z"
  }
]
```

### Phase 2: Capture Engine

```
FOR EACH W ∈ Ws:
 │
 ├─► Launch headless browser (Playwright)
 │
 ├─► Navigate to W.source_url
 │    └─► Wait for "networkidle" state (all resources loaded)
 │
 ├─► Capture full-page screenshot (PNG, 1920×1080 viewport)
 │    └─► Store: .atelier/captures/{date}/{slug}/screenshot.png
 │
 ├─► Capture viewport screenshot
 │    └─► Store: .atelier/captures/{date}/{slug}/viewport.png
 │
 ├─► Extract serialized HTML (after JS execution)
 │    └─► Store: .atelier/captures/{date}/{slug}/page.html
 │
 ├─► Extract CSS (inline + external)
 │    └─► Store: .atelier/captures/{date}/{slug}/styles.css
 │
 ├─► Detect technologies:
 │    ├── Check for GSAP, Three.js, Framer Motion, etc.
 │    ├── Check for font loaders (Google Fonts, Typekit)
 │    └── Check for CMS (WordPress, Webflow, etc.)
 │
 ├─► Extract dominant colors:
 │    ├── Parse CSS custom properties
 │    ├── Sample computed styles of key elements
 │    └── K-means clustering on screenshot (5 palette colors)
 │
 ├─► Package into structured capture object
 │
 └─► UPDATE progress: [1/10, 2/10, ...]
```

**Artifact:** `Cs` — a directory of captures at `.atelier/captures/{date}/`
```
.atelier/captures/2026-05-20/
├── manifest.json              # Index of all captures with metadata
├── portfolio-example/
│   ├── screenshot.png         # Full-page screenshot
│   ├── viewport.png           # Viewport screenshot
│   ├── page.html              # Serialized DOM
│   ├── styles.css             # Extracted CSS
│   ├── metadata.json          # Detected tech stack, colors, fonts
│   └── assets/                # Downloaded referenced assets
```

### Phase 3: Selection (User Interaction)

```
DISPLAY Cs as visual gallery:
 │
 ├─► Show screenshots as grid of thumbnails
 ├─► Each card shows: source, tier badge, detected tech stack
 ├─► On hover/click: show enlarged preview + metadata panel
 │
 ├─► User inspects options:
 │    ├── "This one matches my aesthetic" ❤️
 │    ├── "Show me more like this" 🔍
 │    └── "This isn't right" 👎
 │
 ├─► User selects one design → C(BEST)
 │
 └─► On selection:
      ├── Copy selected capture to .atelier/current/ (working directory)
      └── Prompt: "What are you building? (portfolio / gallery / landing / showcase)"
           └── User inputs → Prompt₁
```

### Phase 4: Analysis Engine

```
C(BEST) → Multi-modal analysis:
 │
 ├─► Layout Analysis
 │    ├── Parse HTML → identify semantic section boundaries
 │    ├── Detect grid system (columns, gaps, max-width)
 │    ├── Determine container type (fixed / fluid / full-bleed)
 │    └── Map section order and hierarchy
 │
 ├─► Typography Analysis
 │    ├── Extract @font-face rules and font-family declarations
 │    ├── Compute heading scale (h1 → h6 sizes and weights)
 │    ├── Detect body text properties (size, line-height, letter-spacing)
 │    └── Look up font source (Google Fonts, Adobe Fonts, self-hosted)
 │
 ├─► Color Analysis
 │    ├── Parse CSS custom properties → known color tokens
 │    ├── Extract computed colors from key elements
 │    ├── Map to roles: primary, secondary, accent, background, text
 │    └── Validate with CIEDE2000 color difference metrics
 │
 ├─► Animation Analysis
 │    ├── Detect animation libraries (GSAP, Framer, CSS animations)
 │    ├── Identify scroll-triggered vs time-triggered animations
 │    ├── Extract duration, easing, stagger configurations
 │    └── Map animations to elements
 │
 ├─► Component Detection
 │    ├── Identify repeated HTML patterns (cards, grids, nav items)
 │    ├── Categorize: hero, navigation, gallery, footer, contact
 │    └── Extract component structure and variations
 │
 ├─► Confidence Calculation
 │    └── Weighted average of all analyzers → confidence ∈ [0, 1]
 │         ├── ≥ 0.7 → auto-approve
 │         ├── 0.5-0.7 → flag sections with low confidence for human review
 │         └── < 0.5 → request human to supplement analysis
 │
 └─► Produce Req_ai (YAML spec)
```

### Phase 5: Content Gap Analysis

```
Req_ai + Prompt₁ → Content Gap Analysis:
 │
 ├─► Classify target type from Prompt₁:
 │    ├── "portfolio" → need: bio, profile photo, work samples
 │    ├── "gallery" → need: images, titles, artist statement
 │    ├── "showcase" → need: project descriptions, screenshots
 │    ├── "landing" → need: value prop, CTA, logo, testimonials
 │    └── "other" → classify with LLM fallback
 │
 ├─► Cross-reference with Req_ai for specific needs:
 │    ├── Custom font detected? → need font license info
 │    ├── Image-heavy layout? → need N images of specific dimensions
 │    └── Specific color palette? → offer to use it or let user override
 │
 ├─► Generate checklist:
 │    ├── Required items (generation cannot proceed without these)
 │    ├── Recommended items (nice to have, defaults provided)
 │    └── Not needed items (explicitly out of scope)
 │
 └─► Present Req_human to user:
      ┌─────────────────────────────────────┐
      │  📋 Content Checklist               │
      │                                      │
      │  ✅ REQUIRED:                        │
      │  [ ] Personal Bio (50-200 words)     │
      │  [ ] Profile Photo (800×800+)        │
      │  [ ] Work Samples (3-10 images)      │
      │                                      │
      │  🔶 RECOMMENDED:                     │
      │  [ ] Brand Color Palette (hex)       │
      │  [ ] Font Preference                 │
      │                                      │
      │  ❌ NOT NEEDED:                      │
      │  - Blog functionality                │
      │  - E-commerce integration            │
      └─────────────────────────────────────┘
```

### Phase 6: Generation

```
Wait for user to fulfill Req_human...
 │
 ├─► User provides content items
 │    ├── Text: bio, descriptions, skills list
 │    ├── Images: profile photo, work samples, gallery
 │    └── Options: palette overrides, font preferences
 │
 ├─► Compose generation prompt (layered):
 │    ├── Layer 1: "You are a design engineer..."
 │    ├── Layer 2: Req_ai spec (layout, typography, colors, animations)
 │    ├── Layer 3: User content (bio, images with paths)
 │    ├── Layer 4: Target context ("this is a graduation portfolio")
 │    └── Layer 5: Fidelity constraints ("match the reference within 70%+")
 │
 ├─► Spawn coding agent via ACP:
 │    ├── Claude Code: claude --acp --stdio -p "<composed prompt>"
 │    └── Collect stdout for <artifact> XML blocks
 │
 ├─► Agent execution:
 │    ├── Turn 1: Questions for clarification (if needed)
 │    ├── Turn 2-3: Write plan, confirm with user
 │    ├── Turn 4+: Generate HTML files
 │    └── Final: Emit <artifact> with complete HTML document
 │
 ├─► Validate output:
 │    ├── HTML well-formedness check
 │    ├── All asset paths resolve (no 404s)
 │    ├── Responsive: check at 3 breakpoints (desktop, tablet, mobile)
 │    └── Fidelity score vs Req_ai ≥ 0.7
 │
 └─► Return: website_v1 (standalone HTML + assets)
```

### Phase 7: Refinement Loop

```
website_v1 → Present to user:
 │
 ├─► User reviews output
 │    ├── "Looks good, ship it!" → DONE ✅
 │    ├── "Change the hero image" → structural
 │    ├── "Make the text bigger" → visual
 │    ├── "Update my bio paragraph" → content
 │    └── "Add hover effects on cards" → interactive
 │
 ├─► User feedback → structured to-do items:
 │    ├── [type: structural, target: hero, action: "swap image to X"]
 │    └── [type: visual, target: body, action: "increase font-size to 1.125rem"]
 │
 ├─► Feed to agent with scope constraints:
 │    ├── "Only modify hero section"
 │    ├── "Keep all other sections identical"
 │    └── "Re-verify fidelity after change"
 │
 ├─► Agent produces v2:
 │    ├── Targeted edit (not full regeneration)
 │    └── Validate: unchanged sections still pass fidelity check
 │
 ├─► Present v2 to user...
 │
 └─► Loop until user says "ship it" or max N iterations
      └── Max 5 iterations by default
           └── After 5: "The core structure is stable at v5.
                Manual adjustments recommended for further refinement."
```

## Decision Tree

```
User wants website?
 │
 ├─► Have existing design inspiration?
 │    │
 │    YES──► Have specific URL?
 │    │        │
 │    │        YES──► P2: Capture single → P4: Analyze
 │    │        └──── NO──► P1: Curate → P2: Capture → P3: Select
 │    │
 │    └──── NO──► Use default template (optional P1 skip)
 │
 ▼
Has user described target (Prompt₁)?
 │
 YES──► P5: Content Gap Analysis
 └── NO──► Ask user "What are you building?"

 ▼
Has user provided content (Req_human)?
 │
 YES──► P6: Generate v1
 └── NO──► Present checklist → wait

 ▼
User happy with v1?
 │
 YES──► ✅ DONE. Output: final website
 └── NO──► P7: Refinement → collect feedback → P6: Generate v₂..ₙ
           └── Max 5 iterations
                └── After 5: suggest manual polish
```

## Fidelity Gate (Quality Check)

Every v₁..vₙ passes through this gate before being shown to the user:

```
website_html → Fidelity Gate:
 │
 ├─► 1. HTML Valid: passes W3C validator? [PASS/FAIL]
 │
 ├─► 2. Assets Inline: all images/assets load? [PASS/FAIL]
 │
 ├─► 3. Responsive: works at 1280px, 768px, 375px? [PASS/WARN/FAIL]
 │
 ├─► 4. Color Distance: palette ≤ 5 CIEDE2000 delta from Req_ai? [SCORE]
 │
 ├─► 5. Layout Match: section order preserved? [PASS/FAIL]
 │
 ├─► 6. Type Scale: heading ratios match Req_ai ±10%? [SCORE]
 │
 ├─► 7. Component Count: all required components present? [SCORE]
 │
 ├─► FIDELITY = weighted average of above (threshold: ≥ 0.7)
 │    │
 │    ├── ≥ 0.9 → ✅ Excellent
 │    ├── ≥ 0.7 → ✅ Acceptable
 │    └── < 0.7 → ⚠️ Auto-retry with stricter constraints
 │
 └─► RETURN: (status, score, details)
```
