# Visual DNA & Proportion Extraction Rubric (Domain-Blind)

Use in Phase 1. Record exact values or high-confidence pixel estimates. Never use source-domain nouns or vague adjectives (`clean`, `modern`, `sleek`, `premium`).

## 1. Where Richness Lives vs. Quiet Chrome
- **Focal Richness Moments (Max 1–2 per viewport):** Where does the reference spend visual drama? (e.g., *full-bleed dark atmospheric gradient hero header*, *single dark stat chart*).
- **Quiet Chrome Areas:** Everywhere else must stay neutral and restrained—no competing gradients, colored drop shadows, or loud multi-color badges fighting the focal point.

## 2. Surface & Elevation Hierarchy
- **Level 0 (Canvas):** Exact hex (e.g., `#F5F6FA`).
- **Level 1 (Primary Card / Sheet):** Exact hex (e.g., `#FFFFFF`), border (`1px solid rgba(...)` or none), shadow profile (`x y blur spread alpha`).
- **Level 2 (Recessed / Subtle Fill):** Inputs, inner pills, icon wells, stat chips (`#F0F2F7`).
- **Level 3 (Floating / Overlay):** Modals, bottom sheets, top floating bars (backdrop dim opacity, blur radius).

## 3. Color System (Three-Layer Tokens)
- **Primitives:** Exact hex values sampled from screenshots.
- **Tinted Neutral Ramp:** Notice whether grays are cool-tinted (slate/indigo bias), warm-tinted (stone/sand), or pure monochrome. Lock all borders, muted text, and subtle fills to that exact tint.
- **Semantic Roles:**
  - `bg.canvas`, `bg.surface`, `bg.surfaceSubtle`, `bg.hero`, `bg.inverse`
  - `text.primary`, `text.secondary`, `text.muted`, `text.onHero`, `text.onAccent`
  - `border.subtle`, `border.strong`, `border.focus`
  - `accent.primary`, `accent.subtleTint`
  - `status.success`, `status.warning`, `status.danger`, `status.info`
- **Accent Discipline:** Max percentage of viewport using `accent.primary` (typically `< 5%`).

## 4. Spatial Math & Proportion Ratios
- **Base Grid:** `4px` or `8px` (all padding/margin/gap values must be multiples of this grid).
- **Screen Horizontal Padding:** Exact px (e.g., `16px` or `20px`).
- **Vertical Section Gap:** Exact px between distinct sections (e.g., `24px`) vs. internal card padding (e.g., `16px`) vs. tight intra-group gap (e.g., `4px–8px`).
- **Hero / Overlap Geometry (if present):** Measure the exact vertical proportion of the hero relative to the viewport (e.g., `~30%` height) and how elements sit at the transition seam (e.g., *do action buttons sit directly on the clean canvas, or inside a floating card?* Match the reference's actual structure—never invent extra wrapper boxes).
- **Concentric Border-Radius Math:** Record outer container radius (`R_outer`), container padding (`P`), and inner element radius (`R_inner = max(8px, R_outer - P)`).

## 5. Typography & Global Casing Lock
- **Font Pairing:** Display/heading, UI/body, and numeric/mono families (flag open-source equivalents if proprietary).
- **Global Casing Rule (Strict):**
  - Screen Titles: Lock ONE style across the entire app (e.g., `Title Case`, `24px`, `700`, `-0.02em` tracking).
  - Section Headers: Lock ONE style (e.g., `Title Case`, `16px`, `600`).
  - Micro-Labels / Eyebrows: Lock ONE style (e.g., `UPPERCASE`, `11px`, `600`, `+0.06em` tracking).
- **Numeric Discipline:** Enforce `tabular-nums` on all currency, metrics, percentages, and dates.

## 6. Component & Icon Grammar
- **Navigation Bar:** Height, docked vs. floating pill, item count, active state treatment (solid icon + bold label, pill fill, or dot indicator).
- **Iconography:** Single library, consistent size (`18px`/`20px`/`22px`), uniform stroke width (`1.5px` or `1.75px`), rounded vs. sharp caps.

## 7. Unseen Component Extrapolation (Forms, Selectors, Alerts, Detail Rows)
Never fall back to generic Tailwind/Material defaults for components not pictured in the reference screenshots. Derive their rules directly from the reference DNA:
- **Selectors & Choice Controls:** Define how 4+ choices are presented (default: compact dropdown trigger or bottom-sheet picker matching the reference's input style—never an expanded stack of full-width cards).
- **Key-Value Detail Rows:** Lock ONE exact anatomy for every detail row in the app:
  - Left Label: `13px`, `text.secondary`, `Title Case`, UI sans-serif, NO trailing colons (`Date`, not `Date:`).
  - Right Value: `14px`, `text.primary`, `font-weight: 500–600`, right-aligned, `tabular-nums` for numbers/dates.
- **Alerts & Warnings:** Derive from the reference's restraint. Use a single neutral/subtle surface with a `1px` border and a small semantic icon—never stacked pastel rainbow banners unless the reference explicitly uses them.
- **Monospace Policy:** Ban monospace fonts from UI labels, dates, captions, and helper text unless the reference screenshots explicitly use monospace as a primary brand typeface. Restrict monospace strictly to literal codes/IDs (e.g., `GSTIN`, `API keys`, `hashes`) if needed at all.