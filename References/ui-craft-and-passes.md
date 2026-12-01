---

### 4. `references/ui-craft-and-passes.md`

```markdown
# Phase 4: Ordered Reskin Passes & Ironclad UI Hygiene Rules

Never reskin a screen in one rushed pass. Execute the 7 passes in strict order, obeying every hygiene rule below.

---

## The 7 Ordered Reskin Passes

1. **Pass 1 — Token Layer:** Define all primitive and semantic tokens in the project's native theme system. Delete/replace legacy theme colors.
2. **Pass 2 — Layout Skeleton & Chrome Budget:** Fix screen outer margins, safe areas, modal headers, hero proportions, and consolidate bloated headers.
3. **Pass 3 — Spacing & Proximity:** Snap every margin/padding/gap to the `4px`/`8px` grid. Remove arbitrary values (`13px`, `17px`). Enforce smaller spacing *inside* a logical group than *between* groups.
4. **Pass 4 — Copy Fit & Overflow Hygiene:** Fix every wrapping collision, stacked date, multi-line pill, and clipped input *before* styling fonts or colors.
5. **Pass 5 — Typography & Casing Lock:** Apply exact font sizes, weights, line heights, tracking, `tabular-nums`, and the single global casing rule across every screen.
6. **Pass 6 — Surface Hierarchy, Color Restraint & Icons:** Apply Level 0–3 surfaces, concentric border radii, subtle hairline borders, unified icon stroke weights, and focal-richness discipline.
7. **Pass 7 — Interactive States & Functional Verification:** Style pressed, active, focused, disabled, loading, empty, and error states; verify every handler and binding from Phase 2.

---

## Ironclad UI Hygiene Rules (Zero Exceptions)

### 1. Viewport Chrome Budget (Anti-Header-Bloat)
- On mobile viewports, the combined top bar + title + tabs + search + filters MUST stay within **30–35% of screen height** (max 3 compact rows above the first content card).
- Never stack 4–6 separate bars (Nav → Title → Action buttons → Segmented tabs → Filter chips → Search bar → Dropdown). Consolidate: put primary actions (`+`, refresh, filter sheet trigger) in the top bar or title row, and collapse secondary filters (company dropdown, sort, override) into a clean filter chip or bottom sheet.

### 2. Zero Multi-Line Pills, Chips, or Badges
- Every pill, status badge, filter chip, and compact CTA button MUST enforce single-line text (`whitespace-nowrap` / `numberOfLines={1}`).
- Never let a pill wrap into a tall 2- or 3-line oval blob (e.g., `"Flag Discrepancy / to Accounts"` or `"Executive / (CEO)"`). If a label is too long for a compact pill, either shorten the label (`"Flag Issue"`, `"CEO"`), use a full-width rectangular/rounded button on its own row, or move it out of a pill.

### 3. Non-Collapsible Metadata & Numeric Lock
- Dates (`19 Nov 2026`), currency amounts (`₹14,500.00`), percentages (`0%`), and unit tags (`42 km`) MUST have `shrink-0 whitespace-nowrap tabular-nums` (or native equivalent).
- Flexible text siblings (`title`, `location`, `subtitle`) MUST have `min-w-0 flex-1` with clean single-line ellipsis (`truncate`) or intentional 2-line clamp—so they never crush adjacent dates or numbers into vertical stacks.

### 4. Modal, Sheet & Drawer Header Discipline
- Every modal or bottom sheet MUST have a dedicated top header row: `[Title / Identifier on Left]` + `[Close X Button (40–44px touch target) on Right]`, separated by at least `12px` gap and clean inner padding (`16px–20px`).
- Never float an `X` button over content or jam 3 columns (Title + Category Pill + Status Pill + Close X) onto one cramped line. Put secondary pills/metadata cleanly on a dedicated row *below* the title.

### 5. Horizontal Scroll & Input Edge Hygiene
- Horizontal chip/filter rows MUST bleed cleanly edge-to-edge with matching start/end padding (`px-4` / `contentContainerStyle={{ paddingHorizontal: 16 }}`) so chips never clip harshly against an inner margin wall.
- Input placeholders must be concise enough to fit cleanly on 360px–390px viewports without cutting off mid-word.

### 6. Touch Ergonomics & Spacing Rhythm
- Interactive tap targets (icons, back buttons, close buttons, nav tabs) must have a minimum hit area of `44x44px` (even if the visual icon is `20px`).
- **Law of Proximity:** Intra-group spacing (`4px–8px`, e.g., title to subtitle) < Card internal padding (`16px–20px`) <= Inter-section spacing (`20px–24px`).
- **No Unnecessary Wrapper Boxes:** Do not wrap already-structured rows (like a 4-icon quick action bar) inside extra floating cards unless the reference screenshot explicitly wraps them.

### 7. Progressive Disclosure Over Dumped Options
- **<= 3 options:** Segmented control or compact inline pills.
- **4+ options (categories, sub-categories, companies, filters):** MUST use a compact dropdown trigger or bottom-sheet selector showing the currently selected value (`1 line` height). Never dump 4–10 stacked selection cards onto a scrolling form screen.
- Secondary metadata (GPS coordinates, audit trails, policy notes) belongs in a collapsible disclosure, subtle 1-line caption, or info popover—never its own full-width card.

### 8. Zero Redundant Display & Micro-Copy Discipline
- **Show Once Rule:** Never display the same piece of data (date, payroll period, status, user name) twice in the same viewport. If it is in the header, do not repeat it in a card directly below.
- **1-Hint Maximum:** Any form field or action block may have at most **one** short helper line (`<= 8 words`). Delete redundant disclaimers, duplicate alert banners, and developer-sounding jargon (e.g., `(STRICT SOP LOCK)`, `Verified Coordinates:`).
- **One Icon Per Action:** Never pair both a leading icon and a trailing arrow on the same inline link/button unless it is a standard list-row chevron.

### 9. Strict Typography & Alignment Uniformity
- Never mix `UPPERCASE MONO` and `Title Case Sans` labels inside the same card or list. Every sibling row in a detail card must share the exact same font family, size, casing, and baseline alignment.
- Never center-align a stray footer caption inside a left-aligned card. Pick one alignment axis per container and hold it.

### 10. Anti-Vibe-Code Ban List (Unless Explicitly in Reference)
- **No Raw Scrollbars:** Always hide scrollbar tracks on horizontal chip/preset strips (`scrollbar-none` / `showsHorizontalScrollIndicator={false}`) and add trailing padding so the last chip breathes cleanly.
- **No Stacked Pastel Alert Boxes:** Consolidate multiple warnings on the same record into one compact, scannable notice banner with a clear hierarchy.
- **No Colored Left-Border Stripes** (`border-l-4`) or **> 2 Levels of Card Nesting** (Card inside Card inside Card).

### 11. Reference Anchor Rule (Synthesized Screens)
- Before rendering any component not pictured in the reference screenshots (forms, modals, settings, alerts), anchor it to a specific component in `DESIGN.md` (e.g., *"Selector trigger inherits Search Input radius/fill; Detail rows inherit Transaction List Row spacing"*). If an element introduces a new border style, font family, or badge color not in `DESIGN.md`, strip it down until it matches.