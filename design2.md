# Presentation Deliverable Rules
- Target Output: Always generate slides in a downloadable PowerPoint format (.pptx).
- Slide Geometry: Widescreen 16:9 aspect ratio.
- Canvas Space: Treat the web layout widths as relative boundaries inside a fixed presentation canvas.

## PowerPoint Adaptation Layer (Universal PPT Rules)

The original Cal.com-inspired system is optimized for responsive web layouts. When adapting this system into fixed 16:9 PowerPoint presentations, apply the following presentation-specific compensation rules. These rules are universal and must apply to all future PPT generations regardless of topic.

### 1. PowerPoint Font Rendering Compensation

PowerPoint renders Korean fonts and mixed English/Korean text wider and visually heavier than web browsers. Short labels that fit in web layouts can unexpectedly wrap, overflow, or be compressed inside PPT text boxes.

This is especially likely in:
- top navigation labels
- CTA labels
- category tabs
- short UI labels
- compact product UI fragments
- mixed-language labels
- bold or black font weights

#### Textbox Width Priority
Never solve text overflow primarily by:
- enabling auto-fit
- shrinking font size aggressively
- compressing tracking
- forcing multi-line labels inside compact UI controls

Instead:
- expand the text box width first
- preserve typographic integrity
- maintain single-line rendering for navigation, CTA, tab, and short UI labels whenever possible

#### Safe Width Baseline
Use the following as a PowerPoint layout safety baseline:

| Baseline Item | Value |
|---|---|
| Font | `에이투지체 9 Black` |
| Size | `10pt` |
| Minimum safe textbox width | `2.7cm` |

This is **not** the recommended visual style for nav or UI labels. It is the worst-case sizing baseline used to estimate minimum text box width under the widest expected rendering condition.

Default nav and short UI labels should still use lighter styles such as:
- `에이투지체 5 Medium`
- `에이투지체 7 Bold`
- `나눔스퀘어 네오 Bold`

The `에이투지체 9 Black / 10pt / 2.7cm` rule exists only to prevent overflow and unexpected wrapping.

#### PowerPoint Textbox Rules
For all nav, CTA, tab, badge, and short UI labels:
- Disable text auto-fit and shrink-to-fit behavior.
- Disable automatic overflow compression.
- Use manual text box width expansion as the first correction.
- Keep labels single-line unless the component is intentionally designed as a multi-line editorial label.
- Test long English labels such as `Overview`, `Ecosystem`, `Marketplace`, `Takeaway`, and similar terms against the safe-width baseline.

### 2. Editorial Density Compensation

Web SaaS spacing systems create excessive empty space when directly ported into a fixed presentation canvas. PowerPoint slides require higher information density, tighter editorial rhythm, and stronger slide-level composition while still preserving the clean Cal.com-like whitespace quality.

Presentation adaptation should behave like:

> compressed editorial SaaS presentation

not like:

> full-height responsive SaaS landing page

### 3. Universal PPT Spacing Compression

When adapting web spacing tokens into presentation slides, use approximately:

`Web spacing × 0.72 ~ 0.80`

#### Recommended Mapping

| Web Spec | PPT Adapted |
|---|---|
| 96px | 72px |
| 48px | 36px |
| 32px | 24px |
| 24px | 18px |
| 16px | 12px |

Use these values as practical PowerPoint spacing targets, not as replacements for the original web tokens.

### 4. Vertical Rhythm Compression

Presentation slides should compress vertical spacing compared to responsive web pages.

Reduce spacing between:
- top navigation and hero/title blocks
- title and description
- description and content grid
- cards and captions
- chart and KPI areas
- slide body and source notes

Recommended compression:
- 20~35% tighter than the web implementation

The slide should still feel spacious, but not under-filled.

### 5. Card Density Adaptation

Large SaaS marketing cards can look empty inside slides. Feature cards, KPI cards, summary cards, and product-mockup cards must be sized for slide-level density.

#### Universal Rules
- Reduce card height by approximately 15~20% compared to direct web translation.
- Compress internal padding proportionally.
- Avoid oversized empty surfaces.
- Preserve hierarchy while increasing density.
- Prefer tighter editorial rhythm over landing-page spaciousness.
- Do not shrink the content until it becomes cramped; resize the container and rebalance the grid first.

### 6. Editorial Grid Cohesion

Charts, KPI blocks, summaries, and supporting text must feel like one unified editorial grid.

Avoid:
- isolated floating KPI cards
- disconnected side modules
- independently positioned metrics
- chart blocks that appear pasted from Excel
- large empty areas between related information

Prefer:
- aligned metric rows
- shared baselines
- connected information rhythm
- grouped chart + KPI compositions
- clear relationship between headline, explanation, visualization, and metric cards

### 7. Presentation Chart Styling Rules

All charts must remain native, editable PowerPoint chart objects connected to an Excel data sheet. However, their visual styling must follow editorial presentation standards rather than default spreadsheet aesthetics.

Avoid:
- heavy axes
- dark gridlines
- oversized bars
- default Excel styling
- chart areas that dominate the slide without hierarchy

Prefer:
- lighter gridlines
- thinner axes
- controlled bar widths
- restrained visual weight
- clear labels with sufficient spacing
- chart sizing that supports the headline rather than overpowering it
- KPI metrics integrated into the same grid as the chart

Charts should feel integrated into the brand composition, not pasted in as external reports.

### 8. Final Slide / Conclusion Rules

A dark footer-style slide alone is not enough for a strong presentation ending. The final slide must behave like a keynote conclusion, not a website footer.

Final slides should prioritize:
- one memorable central takeaway
- a strong concluding statement
- emotional closure
- concise strategic synthesis
- compact supporting summary cards

Avoid:
- ending on information density alone
- weak `Thank you` hierarchy
- footer-like layouts without narrative emphasis
- scattered summary items with no central message

Prefer:
- central hero takeaway
- compact 2-up or 3-up supporting summary
- strong visual closure
- clear final implication or next step

The audience should leave with one sentence they can remember.


### 9. Vertical Canvas Utilization

A presentation slide must not place the meaningful content only in the upper half of the canvas unless it is intentionally designed as a title, divider, or sparse keynote statement slide.

#### Universal Rules
- The main content region of analytical, strategic, comparison, roadmap, and summary slides should visually occupy approximately **65–75% of the slide height**.
- Avoid layouts where the title, subtitle, and all content end around the upper 45–55% of the slide, leaving only a source note at the bottom.
- Large lower whitespace is acceptable only when it supports a deliberate focal composition, not when it appears as leftover canvas.
- Source notes alone do not count as lower-canvas utilization.

#### Practical Fixes
When the lower half feels empty:
- add a lower takeaway band
- move the interpretation block downward
- convert a one-row card layout into a two-row structure
- enlarge a chart/table block vertically only if it improves hierarchy
- add a compact conclusion strip that connects the slide to the next argument

### 10. Variable Vertical Rhythm

Do not start every slide from the same y-position template. Repeating the same top label → title → subtitle → content structure on every slide creates flat pacing and makes whitespace feel mechanical.

#### Universal Rules
- Vary the vertical center of gravity by slide type.
- Hero, section divider, analysis, comparison, chart, roadmap, and conclusion slides should not share identical vertical rhythm.
- Some slides may use a high title and low content band; others may use a centered hero statement, a full-width middle band, or a bottom-anchored interpretation block.
- Keep the system consistent, but avoid making every slide feel like the same template with different text.

#### Recommended Slide-Type Behaviors
- **Hero / Divider:** central or upper-central focal statement with minimal support.
- **Analysis:** title at top, evidence in the middle, interpretation anchored lower.
- **Comparison:** balanced table/card region that fills the middle-to-lower canvas.
- **Roadmap / Timeline:** wide horizontal band occupying the central and lower canvas.
- **Conclusion:** central takeaway first, supporting summary second.

### 11. Card Size-to-Content Density Matching

Card size must be determined by the amount and importance of the content inside the card, not only by the number of cards on the slide.

#### Problem
Large SaaS cards containing only 1–3 short lines look like empty boxes in a fixed slide canvas.

#### Universal Rules
- Do not use large cards for low-density content.
- If a card contains only a short label or one compact sentence, use a compact card, metric strip, badge row, icon row, or small tile instead.
- Use large cards only when they contain enough internal structure: headline + body, metric + explanation, mini UI fragment, chart, table, quote, or multi-line insight.
- Match internal padding to content density; sparse cards need tighter padding.
- Avoid oversized cards whose empty internal area exceeds the visual weight of their content.

### 12. Lower Anchor Requirement

Analytical and strategic slides need a lower visual or narrative anchor. Otherwise, the lower canvas reads as unused space.

#### Universal Rules
Every analytical, strategic, comparison, insight, or recommendation slide should include at least one of the following lower-anchor elements:
- conclusion strip
- interpretation band
- next-step statement
- full-width takeaway card
- dense chart/table block
- bottom-aligned process/timeline row
- compact implication statement

#### Source Note Rule
Do not leave the source note as the only element near the bottom of the slide. If sources are required, they should be visually subordinate but compositionally connected to the slide body, either under the content block or within a bottom structure.

### 13. Full-Width and Near-Full-Width Band Usage

Use full-width or near-full-width bands to create horizontal tension, connect related content, and prevent layouts from fragmenting into isolated floating cards.

#### Use Bands For
- key quotes
- strategic conclusions
- interpretation statements
- timeline and roadmap structures
- phase flows
- summary takeaways
- CTA or transition statements

#### Universal Rules
- Use a full-width or near-full-width band when a slide needs stronger horizontal structure.
- Dark bands should remain scarce and intentional, but may be used as strong editorial anchors within presentation slides.
- Light bands may use `{colors.surface-card}` or `{colors.surface-soft}` with hairline borders.
- Bands should connect to the slide argument, not act as decoration.
- A band can replace multiple weak cards when the message is singular.

### 14. Grid Hierarchy Rule

Avoid making every card in a 4–6 item grid equal in size, color, and weight. Equal grids are stable but often fail to show priority in presentation contexts.

#### Universal Rules
- For 4–6 items, avoid single-row layouts when they create excessive unused lower canvas.
- Prefer:
  - 2-row grids
  - 2+3 or 3+2 layouts
  - one featured item + supporting cards
  - one dark card + multiple light cards
  - large metric + compact explanations
  - asymmetric editorial grids
- At least one element should communicate priority through scale, surface, placement, or density.
- Use equal cards only when the purpose is intentionally neutral comparison.

### 15. Visual Mass Distribution

Whitespace feels intentional only when the slide has enough visual mass to balance it. Low-contrast cards, thin borders, and small text across the entire slide can make even moderate whitespace feel empty.

#### Universal Rules
- Each non-divider slide should include at least one dominant visual anchor:
  - large headline
  - dense product UI fragment
  - chart/table block
  - dark card or band
  - oversized metric
  - quote block
  - asymmetric featured card
- Avoid layouts where all elements have the same low visual weight.
- Increase contrast through hierarchy, not decoration.
- Use `{colors.surface-dark}` sparingly but confidently for featured interpretation, KPI, or conclusion blocks when the slide needs a strong anchor.


### 16. Typography Readability Floor

Recent slide reviews show that solving whitespace or density problems by shrinking typography creates a new problem: the deck begins to feel like a dense document rather than a readable presentation.

PowerPoint decks must maintain presentation-readable type sizes. If content does not fit at these thresholds, do **not** keep shrinking text. Reduce copy, split the slide, simplify the grid, or change the layout first.

#### Minimum Readability Thresholds

| Text Role | Preferred PPT Range | Hard Minimum |
|---|---:|---:|
| Hero title | 48–60pt | 44pt |
| Section divider title | 40–52pt | 36pt |
| Standard slide title | 28–36pt | 26pt |
| Long analytical slide title | 26–32pt | 24pt |
| Lead / subtitle | 16–20pt | 15pt |
| Body text | 14–16pt | 13pt |
| Card title | 16–20pt | 15pt |
| Card body | 13–15pt | 12pt |
| KPI number / large metric | 30–44pt | 28pt |
| KPI label | 13–16pt | 12pt |
| Caption / badge / tab | 11–13pt | 10.5pt |
| Source note | 8.5–10pt | 8pt |

#### Rules
- Do not reduce standard body copy below 13pt.
- Do not reduce card body copy below 12pt.
- Do not reduce KPI numbers below 28pt.
- Do not make analytical slide titles smaller than 24pt, even when they are long.
- If a title becomes too long, rewrite it into a shorter strategic sentence rather than reducing font size.
- If a card requires text below the hard minimum, the card is carrying too much content.
- If a slide requires global font shrinking to fit, split it into two slides or convert the layout into a table, timeline, flow, or featured-card composition.
- Source notes may be small, but they should not visually dominate the perception of the slide as a report. Keep them short and grouped with the content or lower anchor when possible.

#### Priority Order When Content Does Not Fit
1. Shorten copy.
2. Reduce the number of visible items.
3. Use a denser but clearer layout type.
4. Split into multiple slides.
5. Only then make minor font-size adjustments within the allowed readability range.

Never solve editorial density primarily through type shrinkage.


## Overview

Cal.com's marketing surface is a clean, friendly modern-SaaS interface — white canvas (`{colors.canvas}` — #ffffff) with black primary CTAs (`{colors.primary}` — #111111), custom **Cal Sans** display typography, and `{colors.surface-card}` (#f5f5f5) light-gray cards holding product UI fragments. The system reads as confidently engineered without trying to impress — every band has clear hierarchy, generous whitespace, and a single primary action.

Type voice splits cleanly into two roles: **Cal Sans** (the brand's custom geometric display face — used for h1, h2, h3, and hero headlines) and **Inter** (used for everything else — body, buttons, nav, captions). Cal Sans uses weight 600 with negative letter-spacing (-0.5px to -2px depending on size) — it feels modern, slightly condensed, distinctly Cal.com.

Component voltage comes from **product UI fragments shown directly inside cards** — calendar widgets, scheduling forms, automation diagrams, integration tiles. Cal.com doesn't paint marketing illustrations of the product; it shows the actual product chrome at small scale embedded in the marketing flow.

The footer flips to `{colors.surface-dark}` (#101010) — a deep near-black that visually closes every long-scroll page. The footer is the only dark surface in the system; everything above stays white-with-light-gray-cards.

**Key Characteristics:**
- White canvas with black primary CTA (`{colors.primary}` — #111111). Buttons are `{rounded.md}` (8px) with confident weight-600 labels. Standard friendly-SaaS button.
- Custom `Cal Sans` display typeface for headlines (substituted with Inter weight 600 here). Negative letter-spacing on display sizes — geometric, precise, slightly condensed.
- Light-gray card surfaces (`{colors.surface-card}` — #f5f5f5) for feature cards, testimonials, and pricing tiers (non-featured). The featured pricing tier flips to `{colors.surface-dark}` (the only dark card on light pages).
- Product UI fragments embedded directly in cards — Cal.com shows real schedule pickers, calendar widgets, integration grids inside its marketing cards. Brand voltage from real product chrome at small scale.
- Nav-pill-group (`{component.nav-pill-group}`) — a small pill-radius wrapper around grouped nav segments (e.g., the sub-nav switcher between product views). The pill wrapper is one of the system's signature interactive components.
- Avatars are circular (`{rounded.full}`), 36px diameter, used in testimonial rows and team-listing surfaces.
- Footer is dark navy (`{colors.surface-dark}` — #101010) with light text (`{colors.on-dark-soft}` — #a1a1aa). The dark footer closes every page even though the body above is white.
- Spacing rhythm is `{spacing.section}` (96px) between major bands — tight enough to feel modern-SaaS but generous enough to breathe.
- Border radius is hierarchical: `{rounded.md}` (8px) for buttons + inputs, `{rounded.lg}` (12px) for content cards, `{rounded.xl}` (16px) for the hero app-mockup container, `{rounded.pill}` for nav-pill-group + badges, `{rounded.full}` for avatars + icon buttons.

## Colors

### Brand & Accent
- **Primary** (`{colors.primary}` — #111111): The dominant action color. All primary CTAs, h1/h2 display type. Press state shifts to `{colors.primary-active}` (#242424).
- **Brand Accent** (`{colors.brand-accent}` — #3b82f6): Used sparely on inline links and on a small badge / "Customer story" highlight. Cal.com is a near-monochrome brand — the blue appears rarely.
- **Badge Pastels** — A small pastel set for category badges and avatar fills: `{colors.badge-orange}` (#fb923c), `{colors.badge-pink}` (#ec4899), `{colors.badge-violet}` (#8b5cf6), `{colors.badge-emerald}` (#34d399). These appear on tag pills and small accent moments inside product UI fragments — never on hero CTAs.

### Surface
- **Canvas** (`{colors.canvas}` — #ffffff): The default page floor.
- **Surface Soft** (`{colors.surface-soft}` — #f8f9fa): Nav-pill-group background, very-soft section dividers.
- **Surface Card** (`{colors.surface-card}` — #f5f5f5): Feature cards, testimonial cards, badge pills, default avatar fills.
- **Surface Strong** (`{colors.surface-strong}` — #e5e7eb): Hairline border alternative; disabled button background.
- **Surface Dark** (`{colors.surface-dark}` — #101010): The footer background — the only dark surface on every page. Also used for the featured pricing tier card.
- **Surface Dark Elevated** (`{colors.surface-dark-elevated}` — #1a1a1a): Used for nested cards inside the dark footer or featured pricing card.
- **Hairline** (`{colors.hairline}` — #e5e7eb): The 1px border tone on light surfaces. Used on input borders, table dividers, content card outlines (sometimes).
- **Hairline Soft** (`{colors.hairline-soft}` — #f3f4f6): A barely-visible divider used between sections that share the white canvas.

### Text
- **Ink** (`{colors.ink}` — #111111): All headlines and primary text.
- **Body** (`{colors.body}` — #374151): Default running-text color.
- **Muted** (`{colors.muted}` — #6b7280): Secondary text — sub-headings, breadcrumbs, footer body.
- **Muted Soft** (`{colors.muted-soft}` — #898989): Tertiary text — captions, fine-print, copyright lines.
- **On Primary / On Dark** (`{colors.on-primary}` / `{colors.on-dark}` — #ffffff): Text on primary buttons and dark footer.
- **On Dark Soft** (`{colors.on-dark-soft}` — #a1a1aa): Footer body text — slightly muted white for the link rows.

### Semantic
- **Success** (`{colors.success}` — #10b981): Confirmation states, success badges in product UI.
- **Warning** (`{colors.warning}` — #f59e0b): Warning callouts.
- **Error** (`{colors.error}` — #ef4444): Validation errors.

## Typography

### Font Family
The system runs **Cal Sans** for display + brand wordmark and **Inter** for everything else. Cal Sans is Cal.com's custom geometric display typeface — slightly condensed, weight 600, negative letter-spacing. Inter handles body, buttons, navigation, captions, and tabular code blocks. The fallback stack walks `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif` for both families.

The split is functional:
- Cal Sans (display, 600 weight, -0.5 to -2px tracking) — h1, h2, h3
- Inter (body + UI, 400-600 weight, 0 letter-spacing) — paragraphs, labels, buttons, nav

### Hierarchy

| Token | Size | Weight | Line Height | Letter Spacing | Use |
|---|---|---|---|---|---|
| `{typography.display-xl}` | 64px | 600 | 1.05 | -2px | Homepage h1 ("The better way to schedule your meetings") — Cal Sans |
| `{typography.display-lg}` | 48px | 600 | 1.1 | -1.5px | Section heads ("Your all-purpose scheduling app") — Cal Sans |
| `{typography.display-md}` | 36px | 600 | 1.15 | -1px | Sub-section heads, card titles — Cal Sans |
| `{typography.display-sm}` | 28px | 600 | 1.2 | -0.5px | CTA-band heads, pricing tier prices — Cal Sans |
| `{typography.title-lg}` | 22px | 600 | 1.3 | -0.3px | Pricing plan names — Inter |
| `{typography.title-md}` | 18px | 600 | 1.4 | 0 | Feature card titles, intro paragraphs |
| `{typography.title-sm}` | 16px | 600 | 1.4 | 0 | Small card titles, list labels |
| `{typography.body-md}` | 16px | 400 | 1.5 | 0 | Default running-text |
| `{typography.body-sm}` | 14px | 400 | 1.5 | 0 | Footer body, fine-print |
| `{typography.caption}` | 13px | 500 | 1.4 | 0 | Badge labels, captions |
| `{typography.code}` | 14px | 400 | 1.5 | 0 | Code snippets, API examples — JetBrains Mono |
| `{typography.button}` | 14px | 600 | 1.0 | 0 | Standard button labels |
| `{typography.nav-link}` | 14px | 500 | 1.4 | 0 | Top-nav menu items |

### Principles
Cal Sans is the brand voice — every display headline uses it. Inter handles the supporting type. The boundary is strict: never put body copy in Cal Sans, never put a display headline in Inter. Cal Sans without negative letter-spacing reads as off-brand — the -0.5 to -2px tracking is part of the voice.

Display weight stays at 600 across all sizes — never 700, never 500. The middle weight is what makes Cal Sans feel modern and confident without becoming bombastic.

### Note on Fonts
The system must apply specific local fonts to the generated PPTX file elements using their EXACT full system font names including the exact weight suffix. Do not use 'font.bold = True' for thickness; instead, directly hardcode the full style name into 'font.name' and keep 'font.bold = False' to prevent rendering errors.

#### 1. Title & Headline Font: 페이퍼로지
- **Available Full Style Names:**
  - "페이퍼로지 1 Thin"
  - "페이퍼로지 2 ExtraLight"
  - "페이퍼로지 3 Light"
  - "페이퍼로지 4 Regular"
  - "페이퍼로지 5 Medium"
  - "페이퍼로지 6 SemiBold"
  - "페이퍼로지 7 Bold" (Default for standard titles, section heads, cards)
  - "페이퍼로지 8 ExtraBold"
  - "페이퍼로지 9 Black" (Default for high-impact hero titles)
- **Usage Strategy:**
  - For primary/hero headlines: Set font.name = "페이퍼로지 9 Black"
  - For standard slide titles and card headings: Set font.name = "페이퍼로지 7 Bold"
  - For minor sub-headers: Set font.name = "페이퍼로지 5 Medium"

#### 2. Body Text & Standard Labels Font: 에이투지체 & 나눔스퀘어 네오
Use "에이투지체" as the primary default font for running text, and "나눔스퀘어 네오" as the alternative/fallback option.

**Option A: 에이투지체 (Primary Default Body)**
- **Available Full Style Names:**
  - "에이투지체 1 Thin"
  - "에이투지체 2 ExtraLight"
  - "에이투지체 3 Light"
  - "에이투지체 4 Regular" (Default for standard running-text paragraphs)
  - "에이투지체 5 Medium"
  - "에이투지체 6 SemiBold"
  - "에이투지체 7 Bold" (Default for inline bold accents, table headers, captions)
  - "에이투지체 8 ExtraBold"
  - "에이투지체 9 Black"

**Option B: 나눔스퀘어 네오 (Alternative Body)**
- **Available Full Style Names:**
  - "나눔스퀘어 네오 Light"
  - "나눔스퀘어 네오 Regular" (Default for alternative body text)
  - "나눔스퀘어 네오 Bold" (Default for alternative bold emphasis)
  - "나눔스퀘어 네오 ExtraBold"
  - "나눔스퀘어 네오 Heavy"

#### 3. Python-pptx Implementation Rules
The python-pptx script must strictly assign the absolute full style string directly to the font.name attribute. Follow this blueprint:

- **When the design system requests a Primary Display Title:**
  run.font.name = '페이퍼로지 7 Bold'
  run.font.bold = False

- **When the design system requests a Heavy Hero Headline:**
  run.font.name = '페이퍼로지 9 Black'
  run.font.bold = False

- **When the design system requests Standard Body Copy / Paragraphs:**
  run.font.name = '에이투지체 4 Regular'
  run.font.bold = False

- **When the design system requests Bold Inline Points / Sub-labels:**
  run.font.name = '에이투지체 7 Bold'
  run.font.bold = False

## Layout

### Spacing System
- **Base unit:** 4px.
- **Tokens:** `{spacing.xxs}` 4px · `{spacing.xs}` 8px · `{spacing.sm}` 12px · `{spacing.md}` 16px · `{spacing.lg}` 24px · `{spacing.xl}` 32px · `{spacing.xxl}` 48px · `{spacing.section}` 96px.
- **Section padding:** `{spacing.section}` (96px) — the universal vertical rhythm between editorial bands in the original web system. For PPT, apply the PowerPoint Adaptation Layer and compress this to approximately 72px.
- **Card internal padding:** `{spacing.xl}` (32px) for feature cards and pricing tier cards; `{spacing.lg}` (24px) for testimonial and product-mockup cards. For PPT, adapt 32px to approximately 24px and 24px to approximately 18px.
- **Gutters:** `{spacing.lg}` (24px) between cards in 3-up grids; `{spacing.md}` (16px) inside footer columns. For PPT, reduce gutters when the slide feels under-filled, while preserving clear separation.

### Grid & Container
- **Max content width:** ~1200px centered on marketing pages.
- **Editorial body:** Single 12-column grid; hero band often uses 7/5 split (h1 left, app mockup card right).
- **Feature card grids:** 3-up at desktop, 2-up at tablet, 1-up at mobile.
- **Pricing grid:** 4-up at desktop, 2-up at tablet, 1-up at mobile.
- **Footer:** 4-column link list at desktop, wrapping to 2-up at tablet, 1-up at mobile.

### Whitespace Philosophy
Cal.com uses generous but not excessive whitespace — section padding sits at 96px (modern-SaaS standard), and card internal padding stays at 32px. The rhythm is calibrated for fast scanning: every band has a single h1 + h2 + supporting cards, never densely packed lists. The result reads as confident-not-shouting.

## Elevation & Depth

| Level | Treatment | Use |
|---|---|---|
| Flat | No shadow, no border | Body sections, top nav, hero bands |
| Soft hairline | 1px `{colors.hairline}` border | Inputs, table dividers, occasionally on cards |
| Card surface | `{colors.surface-card}` background — no shadow | Feature cards, testimonials |
| Subtle drop shadow | Faint shadow at low alpha | Pricing tier cards, hover-elevated states (the system uses `0 1px 2px rgba(0,0,0,0.05)` and `0 4px 12px rgba(0,0,0,0.08)`) |
| Featured tier | `{colors.surface-dark}` background, no shadow needed | The featured pricing tier inverts to dark surface — color contrast does the elevation work |

The elevation philosophy is **soft and modern** — small drop shadows on elevated cards, color-block contrast for emphasis. No heavy shadows, no neumorphism, no glassmorphism.

### Decorative Depth
- Calendar widgets and product UI fragments embedded inside marketing cards carry their own internal shadows from the product UI itself — these are not system tokens, they're product chrome shown as content.
- Avatar circles in testimonial sections sometimes carry pastel fill colors (`{colors.badge-orange}`, `{colors.badge-pink}`, etc.) — adds a small chromatic flourish without breaking the monochrome brand voice.

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.xs}` | 4px | Almost no use — reserved for badge accents |
| `{rounded.sm}` | 6px | Small inline buttons, dropdown items |
| `{rounded.md}` | 8px | Standard CTA buttons, text inputs, category tabs |
| `{rounded.lg}` | 12px | Content cards (feature cards, testimonial cards, pricing tier cards) |
| `{rounded.xl}` | 16px | Hero app-mockup card (a slightly larger radius for the marquee component) |
| `{rounded.pill}` | 9999px | Nav-pill-group, badge pills |
| `{rounded.full}` | 9999px / 50% | Avatars, icon buttons |

### Photography Geometry
Avatar photos use `{rounded.full}` (perfect circles) at 36px or 40px. Product UI fragments inside marketing cards retain their native chrome (which often has its own internal radii — e.g., calendar grid cells, button rows). Hero illustration zones use 16:9 or 4:3 ratios with `{rounded.xl}` corners.

## Components

### Top Navigation

**`top-nav`** — White nav bar pinned to the top of every page. 64px tall, `{colors.canvas}` background. Carries the Cal.com wordmark + logo at left (the lowercase "Cal.com" with the brand circle), primary horizontal menu (Product, Solutions, Resources, Pricing, Enterprise) center, right-side cluster with "Sign in" text-link, "Sign up free" `{component.button-primary}`, and a sometimes-visible language selector. Menu items in `{typography.nav-link}` (Inter 14px / 500).

**`nav-pill-group`** — A small pill-radius wrapper around 2-3 sub-nav segments (e.g., the product-mode switcher between "Personal" / "Teams" / "Enterprise"). Background `{colors.surface-soft}` with internal padding 6px, rounded `{rounded.pill}`. Active segment renders as a white-canvas pill with a subtle drop shadow inside the wrapper. The pill-in-pill treatment is one of Cal.com's signature interactive components.

### Buttons

**`button-primary`** — The signature primary CTA. Background `{colors.primary}` (#111111), text `{colors.on-primary}`, type `{typography.button}` (Inter 14px / 600), padding 12px × 20px, height 40px, rounded `{rounded.md}` (8px). Active state `button-primary-active` shifts to `{colors.primary-active}` (#242424).

**`button-secondary`** — White button with hairline outline. Background `{colors.canvas}`, text `{colors.ink}`, 1px hairline border, same padding + height + radius as primary.

**`button-icon-circular`** — 36 × 36px circular icon button. Background `{colors.canvas}`, hairline border, ink-color icon. Used for share, "view more", carousel arrows.

**`button-text-link`** — Inline text button, no background. Used for "Sign in" in the top nav and inline CTA links inside cards.

**`text-link`** — Inline body links in `{colors.ink}` (the brand keeps inline links monochrome). Underlined on hover (not documented per the no-hover policy, but mentioned for context).

### Cards & Containers

**`hero-band`** — White-canvas hero with a 7-5 grid: h1 + sub-headline + button row on the left, `{component.hero-app-mockup-card}` on the right. Vertical padding `{spacing.section}` (96px).

**`hero-app-mockup-card`** — A larger product-UI mockup card showing the actual Cal.com booking widget with calendar grid, time slots, and a primary "Confirm" button inside. Background `{colors.canvas}`, 1px hairline border, rounded `{rounded.xl}` (16px), subtle drop shadow. Used as the hero's right-side artifact.

**`feature-card`** — Used in 3-up feature grids ("With us, appointment scheduling is easy"). Background `{colors.surface-card}` (#f5f5f5), rounded `{rounded.lg}` (12px), internal padding `{spacing.xl}` (32px). Carries a small icon at top, an `{typography.title-md}` headline, and a body description in `{typography.body-md}`.

**`feature-icon-card`** — A simpler card variant used in 4-up feature grids on lower-density bands. Background `{colors.canvas}` with hairline border, rounded `{rounded.lg}`, padding `{spacing.lg}` (24px). Carries a small icon, `{typography.title-sm}` title, short description.

**`product-mockup-card`** — A card showing actual Cal.com product UI fragments (workflow editor, calendar grid, integration grid, automation flow). Background `{colors.canvas}`, rounded `{rounded.lg}`, padding `{spacing.lg}` (24px). The product UI inside has its own internal chrome — these cards display the product, they don't decorate around it.

**`testimonial-card`** — Used in customer-quote grids. Background `{colors.surface-card}`, rounded `{rounded.lg}`, padding `{spacing.lg}` (24px). Top row carries a `{component.avatar-circle}` + name + role; below sits the testimonial quote in `{typography.body-md}`.

**`pricing-tier-card`** — Standard tier card. Background `{colors.canvas}`, rounded `{rounded.lg}`, padding `{spacing.xl}` (32px). Carries the plan name in `{typography.title-lg}`, price in `{typography.display-sm}`, feature checklist in `{typography.body-md}`, and a `{component.button-primary}` at the bottom.

**`pricing-tier-card-featured`** — The featured tier (typically "Teams"). Background flips to `{colors.surface-dark}` (#101010), text inverts to `{colors.on-dark}`. The dark surface IS the featured-tier signal — no accent border, no badge, no scale shift.

### Inputs & Forms

**`text-input`** — Standard text input. Background `{colors.canvas}`, text `{colors.ink}`, type `{typography.body-md}`, rounded `{rounded.md}` (8px), padding 10px × 14px, height 40px. 1px hairline border in `{colors.hairline}`.

**`text-input-focused`** — Focus state. Border thickens or shifts to `{colors.ink}` for emphasis.

### Tags / Badges

**`badge-pill`** — Small pill label used for category tags ("Product", "Article", "New") and pastel-fill avatar substitutes. Background `{colors.surface-card}` or one of the badge pastels (`{colors.badge-orange}`, `{colors.badge-pink}`, etc.), text `{colors.ink}`, type `{typography.caption}` (13px / 500), rounded `{rounded.pill}`, padding 4px × 12px.

**`avatar-circle`** — 36px diameter, rounded `{rounded.full}`. Either holds a photo or a pastel fill with initials in `{typography.caption}`.

**`rating-stars`** — Inline star rating in `{colors.badge-orange}` (#fb923c). Used near testimonial avatars to display a 5-star satisfaction score.

### Tab / Filter

**`category-tab`** + **`category-tab-active`** — Used inside the nav-pill-group. Inactive: transparent background, `{colors.muted}` text. Active: `{colors.canvas}` background, `{colors.ink}` text, subtle drop shadow inside the pill-group wrapper. Padding 8px × 14px, rounded `{rounded.md}`.

### CTA / Footer

**`cta-band-light`** — A pre-footer "Smarter, simpler scheduling" CTA card. Background `{colors.surface-card}`, rounded `{rounded.lg}`, padding `{spacing.xxl}` (48px). Carries an h2 in `{typography.display-sm}`, a sub-line, and a `{component.button-primary}` centered.

**`footer`** — Dark navy footer that closes every page. Background `{colors.surface-dark}` (#101010), text `{colors.on-dark-soft}`. 4-column link list at desktop covering Product / Solutions / Company / Resources. Vertical padding 64px. The Cal.com wordmark sits at the top-left in `{colors.on-dark}`. The footer is the only dark surface on every page — the deliberate inversion visually closes the page.

## Do's and Don'ts

### Do
- Reserve `{colors.primary}` (#111111) for primary CTAs and h1/h2 type. Cal.com's button is near-black, not blue.
- Use Cal Sans for every display headline. Pair with Inter body. Never blur the boundary.
- Apply negative letter-spacing on display sizes (-0.5 to -2px). Cal Sans without it reads as off-brand.
- Use `{component.feature-card}` (light gray) and `{component.product-mockup-card}` (white with chrome) deliberately — the gray cards signal "abstract feature claim", white cards signal "look at the actual product".
- Embed real product UI fragments inside marketing cards. Don't paint marketing illustrations of the product when you can show the product itself.
- Keep avatar circles at 36px, perfect circles, sometimes with pastel fills. Avatars are the only place where badge pastels appear.
- Use `{component.nav-pill-group}` for grouped sub-nav segments. The pill-in-pill treatment is signature.
- End every page with the dark footer. The light-to-dark transition is part of the editorial rhythm.

### Don't
- Don't use accent colors (`{colors.brand-accent}`, badge pastels) on primary CTAs. The system is monochrome at the action layer.
- Don't bold display weight beyond 600. Cal Sans at 700 reads as bombastic.
- Don't use rounded radius beyond `{rounded.xl}` (16px) on cards. Larger radii read as consumer-app, not professional booking software.
- Don't put dark surface cards anywhere except the footer and the featured pricing tier. The dark surface is a deliberate, scarce signal.
- Don't repeat the same surface mode in two consecutive bands. Cal.com's pacing alternates white → light-gray → white → product-mockup-card → white → dark-footer.
- Don't add hover state styling beyond what the system already encodes — primary darkens on press; nothing else changes.

## Layout Adaptation Rules (Originally Responsive Behavior)

### Slide Density Modes (Mapped from Breakpoints)
- High-Impact Mode (Mobile Spec): Used for Title/Hero/Conclusion slides. Stack elements vertically (Headline on top, app-mockup/image directly below).
- Multi-Column Mode (Tablet/Desktop Spec): Used for Feature, Comparison, or Pricing slides. Arrange cards in 2-up, 3-up, or 4-up horizontal grids depending on content density.

### Touch Targets
- `{component.button-primary}` at minimum 40 × 40px.
- `{component.button-icon-circular}` at exactly 36 × 36 — slightly under WCAG's 44 × 44 but the centered icon and full-circle silhouette compensate.
- `{component.text-input}` height is 40px.
- `{component.category-tab}` rendered inside nav-pill-group has 8 × 14 padding; effective tap area meets 44px+ with the surrounding pill.

### Element Positioning Strategy (Mapped from Collapsing Strategy)
- Hero Layout: Follow the 7/5 split grid—Main concept and CTA buttons on the left, `{component.hero-app-mockup-card}` on the right.
- Component Scaling: When placing cards in grids, reduce or increase the number of columns (1 to 4) dynamically based on the number of items, rather than shrinking the card internal padding.

### Image Behavior
- Product UI fragments inside cards retain native aspect ratios; the cards themselves resize.
- Avatar photos crop to circles at every breakpoint.
- Hero app-mockup card scales proportionally on mobile — the calendar grid stays legible.

## Iteration Guide

1. Focus on ONE component at a time. Reference its YAML key directly (`{component.feature-card}`, `{component.pricing-tier-card-featured}`).
2. Variants of an existing component (`-active`, `-disabled`, `-focused`) live as separate entries in `components:`.
3. Use `{token.refs}` everywhere — never inline hex.
4. Never document hover. Default and Active/Pressed states only.
5. Display headlines stay Cal Sans 600 with negative letter-spacing. Body stays Inter 400. The trinity does not blur.
6. The dark footer is the only dark surface on most pages. Don't add other dark cards casually.
7. When in doubt about emphasis: bigger Cal Sans before bolder Cal Sans.

## Known Gaps

- The dembrandt frequency analyzer captured `Buttons: 0 variants` — Cal.com renders most CTAs as styled `<a>` link elements rather than `<button>` tags, which dembrandt's button selector doesn't capture. Button styles are documented from screenshot ground-truth + standard Cal Sans / Inter baselines.
- Cal Sans is licensed to Cal.com and not available as a public web font; substitutes are documented in the typography section.
- The badge pastel set (orange / pink / violet / emerald) is documented from observed avatar fill colors; exact hex values may shift seasonally.
- Animation and transition timings (calendar slot picker, schedule confirmation, integration grid hover-reveal) are not in scope.
- Form validation states beyond `{component.text-input-focused}` are not extracted — error / success states would need a sign-up or booking flow to confirm.
- The actual booking widget surface (cal.com/{username}) is the product, not a marketing surface; its spec is out of scope.
- Avatar photos in testimonial sections sometimes carry pastel circular fills with initials instead of photographs; both treatments coexist on the same page.


## Presentation Output Constraints
- EDITABLE CHARTS ONLY: Every graph, bar, or chart inside the generated .pptx file must be created as a native, fully editable PowerPoint chart object connected to an Excel data sheet. Never output flat images or un-editable shapes for data visualization.
- Editorial Chart Styling: Native charts must be visually integrated into the slide grid with light gridlines, restrained axes, controlled bar widths, and KPI blocks aligned to the same editorial system.
- No Hover/Interactive Animation: Render static, final presentation slide deliverables only.
- PowerPoint Adaptation Required: Apply the universal PowerPoint Adaptation Layer for font rendering compensation, text box sizing, spacing compression, card density, grid cohesion, vertical canvas utilization, visual mass distribution, typography readability floors, and final-slide composition.

## Calibrated PPT Production Rules From Actual Redesign QA

The following rules are calibrated from actual PowerPoint and PDF review. Apply these values to future PPT generations unless a specific deck has a stronger reason to diverge.

### 1. Presentation Readability Scale

The first redesign pass looked clean but too small in PDF/contact-sheet review. For presentation use, apply a stronger readability scale than the web-derived typography table.

#### Global Text Scale
- Start from the design-system typography values, then apply a **minimum 1.18x PowerPoint readability multiplier** to all non-footer text.
- For dense card and table text, use stronger scaling:
  - Tiny labels under 7pt: multiply by `1.12x` only if they are non-essential.
  - Small body/card text 7-9pt: multiply by `1.30x`.
  - Normal body/card text 9-13pt: multiply by `1.24x`.
  - Display text above 13pt: multiply by `1.16x`.
- Do not let primary card body text fall below **10.5pt** in final PPT.
- Do not let card headings fall below **14pt** in final PPT.
- Do not let chart axis labels or data labels fall below **8.5pt**, preferably **9-10pt**.
- Footer/source text may remain smaller, but should not be the only bottom-canvas element.

#### Practical Font Size Floors

| Element | Minimum Final PPT Size | Preferred Size |
|---|---:|---:|
| Cover / keynote headline | 42pt | 48-60pt |
| Slide claim title | 26pt | 30-34pt |
| Subtitle / support sentence | 12pt | 13-15pt |
| Card heading | 14pt | 16-18pt |
| Card body | 10.5pt | 12-14pt |
| Metric value | 28pt | 34-40pt |
| Metric label | 14pt | 16-18pt |
| Metric note | 11pt | 13-15pt |
| Chart axis / data label | 8.5pt | 9-10pt |
| Table cell text | 9pt | 10-11pt |
| Source/footer | 6.5pt | 7-8pt |

### 2. Canvas Fill And Whitespace Reduction

The Cal.com-inspired white space must not become empty slide space. If the slide looks like web UI zoomed out, enlarge the content system rather than only increasing fonts.

#### Content Scale
- After layout is built, the main content group should occupy **70-82% of slide width** and **62-76% of slide height** on analytical/content slides.
- Parent panels, card grids, chart blocks, and metric rails may be scaled by:
  - `1.08-1.12x` horizontally
  - `1.10-1.15x` vertically
- Keep minimum slide margins around **0.22in** on a 13.333in x 7.5in canvas.
- Header and footer can stay lighter, but the body content should not feel centered in a large unused white field.

#### Minimum Body Region
- For normal content slides, the body region should begin around **1.85-2.10in** from the top and extend to at least **6.10in**.
- Avoid ending meaningful content above **5.40in** unless the slide is intentionally a divider or sparse keynote slide.
- A source note alone does not count as lower-canvas use.

### 3. Parent Panel And Nested Card Alignment

When multiple cards sit inside a larger parent card or panel, the nested cards must align to the parent, not merely float visually inside it.

#### Nested Card Grid Rules
- All sibling cards inside one parent panel must share:
  - identical `x`
  - identical `width`
  - identical height unless content hierarchy intentionally differs
  - equal vertical gaps
  - matching internal text x offsets
- Do not manually place nested cards by eye. Calculate them from the parent panel:
  - `inner_x = parent_x + parent_padding_x`
  - `inner_w = parent_w - 2 * parent_padding_x`
  - `gap = (parent_h - 2 * parent_padding_y - n * card_h) / (n - 1)`
  - `card_y_i = parent_y + parent_padding_y + i * (card_h + gap)`
- Recommended parent padding for a right-side metric panel on 16:9 PPT:
  - horizontal padding: **0.42-0.50in**
  - vertical padding: **0.45-0.55in**
  - nested card height: **1.35-1.55in**
  - nested card gap: **0.35-0.45in**

#### Cover Metric Rail Example

For a right-side parent metric panel on a 13.333in x 7.5in slide:

| Element | Recommended Value |
|---|---:|
| Parent panel x | 7.62in |
| Parent panel y | 0.34in |
| Parent panel w | 5.08in |
| Parent panel h | 6.28in |
| Nested card x | 8.05in |
| Nested card w | 4.22in |
| Nested card h | 1.47in |
| Nested card y positions | 0.86in, 2.72in, 4.58in |
| Value text x offset | +0.35in |
| Value text y offset | +0.22in |
| Label text y offset | +0.84in |
| Note text y offset | +1.12in |
| Value text size | 35pt |
| Label text size | 18pt |
| Note text size | 15pt |

This example should be treated as a reusable geometry pattern for cover-slide metric rails and right-side summary panels.

### 4. Card Internal Text Placement

Text inside cards should look deliberately placed, not squeezed into web-sized UI fragments.

- Card internal left/right padding should be **0.22-0.36in**.
- Metric cards with large Korean values need at least **0.45in** vertical space for the value line.
- For 3-line metric cards, use this vertical rhythm:
  - value top: card_y + `0.18-0.24in`
  - label top: card_y + `0.78-0.88in`
  - note top: card_y + `1.06-1.16in`
- Disable automatic wrapping for short labels and metric values.
- Expand the text box before shrinking text.
- If a value contains arrows or symbols such as `인지→경험→확산`, allow extra width or slightly reduce only that value line after all alignment is correct.

#### Equal-Role Card Baseline Alignment

When cards play the same role in a grid, internal text positions must be identical across all cards. Do not allow each card's text to drift based on the text length.

- Every equal-role card in a grid must share the same:
  - card `x`, `y`, `w`, `h` pattern
  - number/index `x`, `y`, `w`, `h`
  - heading `x`, `y`, `w`, `h`
  - body/description `x`, `y`, `w`, `h`
  - text vertical anchor and alignment
- Number/index and heading must sit on one optical baseline.
- Body text must start at the same y-position in every card.
- If one body wraps and another does not, keep the top y-position identical and increase all card heights if needed.
- Do not center text vertically inside one card and top-align text inside another card in the same grid.

For a 3-column x 2-row agenda or contents grid on a 13.333in x 7.5in slide:

| Element | Recommended Value |
|---|---:|
| Card width | 4.02in |
| Card height | 1.16in |
| Card x positions | 0.36in, 4.66in, 8.96in |
| Card y positions | 1.92in, 3.60in |
| Number x offset | +0.28in |
| Number y offset | +0.28in |
| Heading x offset | +0.75in |
| Heading y offset | +0.23in |
| Body x offset | +0.28in |
| Body y offset | +0.72in |
| Number size | 16pt |
| Heading size | 18pt |
| Body size | 15pt |

This grid pattern should be used for contents, agenda, module overview, and chapter map slides.

#### Bottom Interpretation Band Alignment

Full-width dark bands must align their label and statement by centerline, not by rough visual placement.

- Band label and main sentence must share the same vertical center within **0.03in**.
- Use middle vertical alignment for both label and statement text boxes.
- The label should have a fixed-width zone; the statement should begin at a consistent x-position.
- For a 13.333in x 7.5in slide:
  - band x: **0.36in**
  - band w: **12.62in**
  - band h: **0.68-0.76in**
  - label x: **band_x + 0.32in**
  - statement x: **band_x + 1.42in**
  - label size: **12-13pt**
  - statement size: **17-18pt**

### 5. Chart And Table Stability

Editable charts are mandatory, but generation tools can create PPTX files that pass ZIP/XML checks while PowerPoint still refuses to open them.

#### Native Chart Rules
- Every chart must remain a native PowerPoint chart with an embedded Excel workbook.
- Validate chart count equals embedded workbook count.
- Prefer native **horizontal bar charts** for simple comparisons in generated PPTX.
- Avoid generated `column chart` output unless it has been opened successfully in the local PowerPoint environment.
- Use direct data labels and light gridlines; avoid legends when direct labels work.

#### Generated Table Rules
- If a generated native table causes PowerPoint open or repair issues, rebuild it as editable shape/text grid.
- Shape/text grids are acceptable for schedules, matrices, and non-data tables because they are still editable PowerPoint objects.
- Do not use shape/text grids for quantitative charts or graphs; those must stay native charts.

### 6. Verification Requirements

Package checks alone are not enough.

For every generated PPTX:
- Confirm file opens in Microsoft PowerPoint without repair.
- Confirm slide count.
- Confirm native chart part count.
- Confirm embedded workbook count.
- Export PDF and visually inspect at least a contact sheet.
- If PDF/contact-sheet text feels small, increase text and content scale before delivery.
