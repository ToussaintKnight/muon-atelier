# MUON-Atelier DESIGN.md

> **Status:** 🚧 Planning Phase
> **Version:** 0.1.0-draft
> **Compatible with:** Open Design Protocol v0.8

---

## 1. Identity

| Field | Value |
|-------|-------|
| Name | `muon-atelier` |
| Emoji | 🎨 |
| Description | AI-Powered Design-to-Code Pipeline: transforms design inspiration (Awwwards/Godly/SiteInspire) into production websites for artists, designers, and gallery runners |
| Category | `pipeline` |
| Scenario | `design-generation` |

## 2. Core Concepts

### 2.1 The Pipeline

```
[Inspiration Source] ──► [Capture] ──► [Analysis] ──► [Spec] ──► [Generation] ──► [Refinement]
       ↑                     ↑              ↑              ↑            ↑               ↑
   Tier 1-4 Galleries    HTML+SS       Req_ai       Req_human    Agent Exec      Iterative
```

### 2.2 Key Terminology

| Term | Definition |
|------|-----------|
| `Ws` | Set of trending/hot design URLs scraped from curation sources |
| `Cs` | Set of structured captures: `{(html, screenshot, metadata)₁..ₙ}` |
| `C(BEST)` | User-selected capture from Cs |
| `Req_ai` | Formal design requirements spec extracted from C(BEST) — includes layout, typography, color, spacing, animation |
| `Req_human` | Content requirements the user must provide (bio, images, palette, fonts) |
| `Prompt₁` | User's target description ("personal portfolio", "gallery showcase", "landing page") |

## 3. Pipeline States (State Machine)

### 3.1 Phase Transitions

```
INIT ──► CURATION ──► CAPTURE ──► SELECTION ──► ANALYSIS ──► GAP_FILL ──► GENERATION ──► REFINEMENT
         │              │              │            │             │              │
         │              ▼              │            │             │              │
         │        [Cs ready]           │            │             │              │
         ▼                             │            │             │              │
   [Ws ready]                          ▼            │             │              │
                                  [C(BEST)          │             │              │
                                   chosen]          ▼             │              │
                                              [Req_ai ready]      ▼              │
                                                            [Req_human           │
                                                             fulfilled]           ▼
                                                                             [v₁ ready]
```

### 3.2 Error States

| State | Trigger | Recovery |
|-------|---------|----------|
| `SCRAPE_FAILED` | Gallery API unavailable or rate-limited | Retry with exponential backoff, fallback to cached data |
| `ANALYSIS_LOW_CONFIDENCE` | Req_ai confidence < 0.6 | Flag for manual review, request user to supplement |
| `CONTENT_GAP_CRITICAL` | Missing essential content (no images, no bio text) | Block generation, surface actionable checklist to user |
| `GENERATION_FAILED` | Agent exits with error or produces invalid output | Retry with stricter constraints, reduce scope |
| `DRIFT_EXCEEDED` | Output deviates >40% from reference aesthetics | Flag, offer to re-analyze or adjust constraints |

## 4. Phase Specifications

### 4.1 P1: Curation Engine

**Input:** Configuration of target galleries
**Output:** `Ws = {url₁, url₂, ..., urlₙ, ranking}`

**Sources (Tiered):**

| Tier | Sources | Strategy |
|------|---------|----------|
| **T1: Top Curated** | Awwwards, Godly, SiteInspire | Daily scrape of "hot"/"featured" sections, rate-limited |
| **T2: Styled Niche** | Minimal Gallery, Httpster, Best Website Gallery | Weekly capture, broader filter |
| **T3: Functional** | Onepage Love, Lapa Ninja, Land Book | On-demand (targeted search) |
| **T4: Technical** | Maxibestof, Tabnav | On-demand (technical deep-dive) |

**Ranking Algorithm:**
```
Score(W) = α·popularity_index + β·recency_factor + γ·tier_weight
Where:
  tier_weight = {T1: 1.0, T2: 0.7, T3: 0.4, T4: 0.3}
  default: α = 0.4, β = 0.4, γ = 0.2
```

**Constraints:**
- Max 10 designs per run (configurable)
- Respect robots.txt and rate limits (1 req/3s per domain)
- Cache results for 24h to avoid redundant scraping

### 4.2 P2: Capture Engine

**Input:** `Ws` (URLs)
**Output:** `Cs = {capture₁, .., captureₙ}`

Each capture contains:
```json
{
  "source_url": "https://www.awwwards.com/sites/example",
  "timestamp": "2026-05-20T15:00:00Z",
  "html": "<!DOCTYPE html>...",
  "screenshot_path": "captures/2026-05-20/example.png",
  "metadata": {
    "title": "Example Portfolio",
    "technologies": ["GSAP", "Three.js", "React"],
    "design_style": ["minimal", "editorial"]
  },
  "assets": {
    "fonts": ["Inter", "Playfair Display"],
    "colors": ["#1a1a1a", "#ffffff", "#c9a96e"],
    "animations": ["scroll-reveal", "parallax"]
  }
}
```

**Extraction Pipeline:**
1. Load URL in headless browser (Playwright/Puppeteer)
2. Wait for full render (interactive state)
3. Capture: full-page screenshot + viewport screenshot
4. Extract: raw HTML, CSS, JS (minified → formatted)
5. Analyze: detect animation libraries, font families, color palette
6. Package: structured capture object

### 4.3 P3: Selection (Human)

**Input:** `Cs`
**Output:** `C(BEST)` — user's choice

**Interface Requirements:**
- Display captures as visual gallery (screenshot thumbnails)
- Show metadata: style tags, tech stack, color palette
- Allow zoom/preview on hover
- "Select as reference" button

**Selection Criteria (User Guidance):**
- 🎯 *How close is this to your target aesthetic?*
- 🔧 *Does the layout match your content structure?*
- 🎨 *Can you see your brand in this color palette?*

### 4.4 P4: Design Analysis Engine

**Input:** `C(BEST)` + optional [open-design](https://github.com/nexu-io/open-design) design systems
**Output:** `Req_ai` — formal design requirements

**Analysis Dimensions:**

```yaml
layout:
  grid_system: "12-column" | "custom" | "free-form"
  sections: ["hero", "about", "work", "contact"]
  container: "fixed-width (1200px)" | "fluid" | "full-bleed"
  breakpoints:
    desktop: ">1024px"
    tablet: "768-1024px"
    mobile: "<768px"

typography:
  primary_font:
    family: "Inter"
    weights: [400, 600, 700]
    source: "Google Fonts"
  heading_scale: {"h1": "3rem", "h2": "2.25rem", "h3": "1.5rem"}
  body: {"size": "1rem", "line_height": 1.6}
  accent_font:
    family: "Playfair Display"
    usage: "display headings, pull quotes"

colors:
  palette:
    primary: "#1a1a1a"
    secondary: "#c9a96e"
    accent: "#e8d5b7"
    background: "#ffffff"
    text: "#1a1a1a"
    muted: "#6b7280"
  scheme: "light" | "dark" | "custom"

spacing:
  unit: "0.25rem"
  scale: [0, 1, 2, 3, 4, 6, 8, 12, 16, 20]
  section_gap: "6rem"
  content_gap: "2rem"

animation:
  libraries: ["GSAP", "Framer Motion", "CSS transitions"]
  patterns:
    - "fade-in-up on scroll"
    - "staggered card entrance"
    - "sticky header on scroll"

components:
  - "fixed navigation (transparent → solid on scroll)"
  - "hero with full-bleed image + overlay text"
  - "project grid (3-column masonry)"
  - "contact form (minimal, centered)"
  - "footer with social links + copyright"

design_rules:
  - "maintain 60-30-10 color balance"
  - "all interactive elements: 200ms ease-out"
  - "border-radius: 8px on cards, 0 on headers"
  - "max content width: 1200px, centered"
  - "mobile: stack grids to single column at 768px"
```

**Confidence Score:**
```
confidence = layout_match * 0.25 + typo_match * 0.25 + color_match * 0.2 + anim_match * 0.15 + comp_match * 0.15
Threshold: ≥ 0.7 → auto-approve, 0.5-0.7 → flag for review, < 0.5 → retry with human guidance
```

### 4.5 P5: Content Gap Analyzer

**Input:** `Req_ai` + `Prompt₁` (user's target description)
**Output:** `Req_human` — actionable content checklist

**Logic:**
```python
def analyze_content_gap(req_ai, prompt_1):
    gaps = []
    
    # Identify what content type is needed from target description
    target_type = classify_target(prompt_1)  # portfolio | gallery | landing | showcase
    
    match target_type:
        case "portfolio":
            gaps += ["Personal bio (50-200 words)", "Profile photo", "Work samples (3-10 images)", "Skills list"]
        case "gallery":
            gaps += ["Gallery images (5-30)", "Image titles + descriptions", "Artist statement"]
        case "showcase":
            gaps += ["Project descriptions", "Screenshots/demos per project", "Links to live projects"]
        case "landing":
            gaps += ["Value proposition (1 sentence)", "Call-to-action text", "Brand logo", "Social proof / testimonials"]
    
    # Cross-reference with Req_ai to detect specific needs
    if req_ai.typography.primary_font and not is_web_safe(req_ai.typography.primary_font):
        gaps += [f"Font license file for '{req_ai.typography.primary_font}' (or we'll use Google Fonts equivalent)"]
    
    if req_ai.colors.palette.primary == "#1a1a1a":
        gaps += ["Brand color palette (or we'll use the reference's detected palette)"]
    
    return {"checklist": gaps, "optional": [], "not_needed": []}
```

**Output Format:**
```markdown
## 📋 Content Checklist — Your Portfolio Website

We're building a **personal portfolio** inspired by [Reference Site].
Before generation starts, please provide:

### ✅ Required
- [ ] **Personal Bio** — 50-200 words about who you are
- [ ] **Profile Photo** — 800x800px minimum, JPEG/PNG
- [ ] **Work Samples** — 3-10 images, 1920x1080px preferred
- [ ] **Project Titles & Descriptions** — 1-2 sentences per project

### 🔶 Recommended
- [ ] **Brand Color Palette** — hex codes for primary/secondary/accent
- [ ] **Font Preference** — heading font + body font (or use reference defaults)

### ❌ Not Needed
- Contact form (we'll add a placeholder)
- Blog functionality (not in scope)
```

### 4.6 P6: Generation Engine

**Input:** `Req_ai` + `Req_human` + `Prompt₁`
**Output:** `website_v1` (standalone HTML or framework project)

**Execution Protocol:**
1. Compose system prompt from layers:
   - Base: official designer persona
   - Reference: Req_ai spec (the "what to build")
   - Content: Req_human assets (the "what to fill with")
   - Target: Prompt₁ context (the "who it's for")

2. Spawn coding agent (Claude Code / Codex / OpenCode):
   - Mode: `--acp --stdio` (Open Design protocol)
   - Rule: Turn 1 → emit question form for discovery confirmation
   - Rule: Turn 3+ → produce `<artifact>` XML blocks

3. Apply fidelity constraints:
   - Visual: follow color palette ±10% CIELAB distance
   - Layout: maintain section structure order
   - Typography: use exact font families when available

4. Output validation:
   - HTML validity check
   - Responsive breakpoint verification
   - Asset integrity (no 404s)
   - Design alignment score (≥ 0.7 vs Req_ai)

### 4.7 P7: Refinement Loop

**Input:** `website_v1` + user feedback
**Output:** `website_v₂..ₙ`

**To-Do Management:**
```yaml
feedback_categories:
  structural:
    - "Add/remove sections"
    - "Reorder content blocks"
    - "Change layout grid"
  visual:
    - "Adjust colors"
    - "Resize/move elements"
    - "Change type scale"
  content:
    - "Update text"
    - "Replace images"
    - "Fix typos"
  interactive:
    - "Add/remove animations"
    - "Change hover effects"
    - "Modify transitions"
```

Each iteration:
1. Parse user feedback into structured `to-do`
2. Regenerate with stricter scope (only the affected components)
3. Re-verify against Req_ai baseline
4. Report diff: what changed, what stayed

## 5. Data Contract: Req_ai Format

```yaml
format_version: "1.0"
generated_at: "2026-05-20T15:00:00Z"
source_url: "https://www.awwwards.com/sites/example"
confidence: 0.87

reference:
  screenshot: "captures/2026-05-20/example.png"
  thumbnail: "captures/2026-05-20/example_thumb.png"

layout:
  type: "single-page"
  grid: "12-column"
  sections: ["navigation", "hero", "work", "about", "contact", "footer"]
  container: "centered, max-width 1200px"

typography:
  heading:
    font: "Playfair Display"
    weights: [600, 700, 900]
    scale:
      h1: {size: "clamp(2.5rem, 5vw, 4.5rem)", weight: 700, letter_spacing: "-0.02em"}
      h2: {size: "clamp(1.8rem, 3vw, 2.5rem)", weight: 600, letter_spacing: "-0.01em"}
      h3: {size: "clamp(1.3rem, 2vw, 1.75rem)", weight: 600}
  body:
    font: "Inter"
    weights: [400, 500]
    size: "1rem"
    line_height: 1.7
    letter_spacing: "0.01em"

colors:
  palette:
    primary: "#1a1a1a"
    secondary: "#c9a96e"
    accent: "#e8d5b7"
    background: "#fafaf9"
    surface: "#ffffff"
    text_primary: "#1a1a1a"
    text_secondary: "#6b7280"
    border: "#e5e7eb"
  scheme: "light"

spacing:
  unit: 4  # px
  scale: [0, 4, 8, 12, 16, 24, 32, 48, 64, 96]
  section_padding: "6rem 0"
  content_max_width: "1200px"

animations:
  - name: "hero-parallax"
    element: ".hero-image"
    trigger: "on-load"
    duration: 1200
  - name: "stagger-reveal"
    element: ".project-card"
    trigger: "on-scroll"
    stagger: 150
    duration: 600
  - name: "nav-blur"
    element: "header"
    trigger: "on-scroll > 100px"
    effect: "backdrop-blur(12px)"

components:
  navigation:
    style: "fixed-top"
    background: "transparent → rgba(255,255,255,0.9) on scroll"
    items: ["Work", "About", "Contact"]
  hero:
    layout: "full-bleed image + centered text overlay"
    image_aspect: "16:9"
    overlay_gradient: "linear-gradient(to top, rgba(0,0,0,0.6), transparent)"
  work_grid:
    columns: 3
    gap: "1.5rem"
    card_style: "image + title overlay on hover"
  contact:
    style: "minimal, centered"
    fields: ["name", "email", "message"]
  footer:
    columns: 3
    content: ["social links", "copyright", "back to top"]
```

## 6. Edge Cases & Error Handling

| Scenario | Behavior |
|----------|----------|
| Reference site uses flash/intro animation | Detection → flag as "non-standard UX pattern" → suggest alternatives |
| Reference site requires login | Skip with reason → suggest similar public site |
| Detected palette has 12+ colors | Compress to 5-color palette using K-means clustering |
| Reference uses custom proprietary font | Flag → suggest closest Google Font match |
| User provides 0 content items | Block generation, display "Minimum: 1 image + 50 words of text" |
| Generation produces empty/broken HTML | Auto-retry with stricter template, max 2 retries |
| User feedback contradicts Req_ai | Apply user feedback as override, document diff |

## 7. Fidelity Metrics (Drift Detection)

Each generation is scored against the reference:

```
Fidelity.score = 
    0.25 * color_distance(palette_ref, palette_out)  [CIEDE2000, threshold: 5]
  + 0.25 * layout_correlation(sections_ref, sections_out)  [IoU, threshold: 0.7]
  + 0.20 * type_scale_match(scale_ref, scale_out)  [exact ratio, threshold: 0.85]
  + 0.15 * spacing_similarity(grid_ref, grid_out)  [proportional diff, threshold: 0.8]
  + 0.15 * component_completeness(comps_ref, comps_out)  [precision@k, threshold: 0.75]

if score >= 0.7 → ✅ Accept
if score < 0.7  → ⚠️ Flag for review, show delta
```

## 8. Integration: open-design Protocol

MUON-Atelier uses open-design as the execution backend:

```
MUON-Atelier                     Open Design
┌─────────────────┐            ┌──────────────────────┐
│ Phase 1-3:      │  Req_ai    │ Execution Layer       │
│ Curation →      │ ────────►  │ - Composes prompts   │
│ Analysis →      │            │ - Spawns agents      │
│ Req_ai          │            │ - Manages artifacts  │
│                 │            │ - Applies design sys │
│ Phase 5:        │  Req_human │                      │
│ Content Gap     │ ────────►  │ - Injects content    │
└─────────────────┘            └──────────────────────┘
```

**Compatibility:**
- `Req_ai` maps to open-design's `DESIGN.md` format
- Phase 6 can spawn any open-design-compatible coding agent
- Artifact output follows `<artifact>` XML protocol
