# Plan: Elastic Cloud Serverless — Customer Presentation

## Decisions

- **File:** `index.html` (single self-contained file, no external dependencies)
- **Theme:** Elastic brand, dark
- **Slides:** 12 (under 15)
- **Source:** https://www.elastic.co/docs/deploy-manage/deploy/elastic-cloud/serverless

## Elastic Brand Palette (dark)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#0B0E14` | Page background |
| `--bg-card` | `#161A23` | Card/panel backgrounds |
| `--teal` | `#00BFB3` | Primary accent, Elasticsearch |
| `--blue` | `#0077CC` | Observability accent |
| `--pink` | `#F04E98` | Security accent |
| `--yellow` | `#FEC514` | Warning / highlight |
| `--text` | `#E0E5EE` | Body text |
| `--text-muted` | `#98A2B3` | Secondary text |

Font: system stack (`-apple-system, "Segoe UI", Roboto, Inter, sans-serif`) — no CDN.

Elastic logo mark: inline SVG (3 horizontal bars — teal / pink / teal).

## Slide Outline (12 slides)

| # | Title | Key Content |
|---|---|---|
| 1 | Title | Logo, "Deploy. Scale. Forget the infrastructure.", product pills |
| 2 | What is it? | Project model, traditional vs. serverless comparison box |
| 3 | Why Serverless? | 4 highlight cards: no capacity planning, always current, fully managed, pay-per-use |
| 4 | Three Project Types | 3-column card grid: Elasticsearch / Observability / Security |
| 5 | Elasticsearch Serverless | Vector search, APIs, RAG; best-for list |
| 6 | Observability Serverless | Logs/metrics/traces/APM; signal types |
| 7 | Security Serverless | SIEM, endpoint, CSPM, AI investigations |
| 8 | Architecture | Decoupled compute/storage diagram (CSS boxes); cache layer |
| 9 | Billing | Per-product usage metrics; 3 billing cards; key affordances |
| 10 | Comparison Table | Serverless vs. Hosted vs. Self-Managed across 6 dimensions |
| 11 | Considerations | API-key auth only, no project conversion, Logstash migration, CDN allowlist, region availability |
| 12 | Closing / CTA | CTA box, cloud.elastic.co, 3 stat badges |

## Layout Constraints

- All slide content must be **centered** (horizontally and vertically) within the viewport
- No content may overflow horizontally or vertically — every slide must fit entirely within `100vw × 100vh` with no scrollbars
- Content must not overlap or interfere with navigation controls:
  - Left/right nav arrow buttons occupy ~60px on each side — slide content must have sufficient horizontal padding to clear them
  - The progress bar (3px) sits at the very top — content must not extend into that zone
  - The slide counter sits bottom-right — content must not extend into that corner
- Use `max-width` and `clamp()` font sizes to ensure content scales down gracefully rather than overflowing at any viewport size

## Technical Structure

```
index.html
├── <style>   — CSS variables, layout, components (embedded)
├── #progress-bar   — 3px top bar, teal→blue gradient
├── #slide-counter  — "3 / 12" bottom-right
├── .nav-btn.prev / .next  — arrow buttons, visible on hover
├── #deck
│   └── <section class="slide"> × 12
└── <script>  — keyboard + click + swipe nav, URL hash deep-link
```

**Navigation:** Arrow keys (←→), Space to advance, Home/End, click right 85% → next / left 15% → prev, touch swipe. URL hash reflects current slide (`#3`), reload restores position.

## Build Steps

1. Write `index.html` with embedded CSS, 12 slide sections, embedded JS
2. Open in browser: `xdg-open /home/joey/Dev/serverless-deck/index.html`
3. Verify: navigation, progress bar, counter, dark theme, no network requests

## Verification Checklist

- [ ] 12 slides render, one at a time, full viewport
- [ ] Arrow keys and click navigation work
- [ ] Progress bar and counter update correctly
- [ ] URL hash updates and restores on reload
- [ ] Dark Elastic theme with correct accent colors
- [ ] DevTools Network tab shows zero external requests
- [ ] Slide count < 15
