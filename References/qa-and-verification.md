# Phase 5: 5-Lens Severity Audit & Visual QA Protocol

## Part 1: Mandatory 5-Lens Audit (Fix All Critical & High Before Reporting)

Evaluate every modified screen and modal through these 5 lenses in order:

### Lens 1 — Accessibility & Touch Ergonomics (`Critical`)
- Contrast ratio `>= 4.5:1` for body text and `>= 3:1` for large text/UI controls (verify from actual hex tokens, not guesses).
- Every button, icon, close `X`, and nav item has a `>= 44x44px` tap target.
- Proper safe-area padding at top status bar and bottom gesture bar.

### Lens 2 — Layout Physics & Overflow Hygiene (`Critical` / `High`)
- **Zero Chrome Bloat:** First content card is clearly visible above the fold (header stack `<= 35%` viewport height).
- **Zero Multi-Line Pills:** Every badge, chip, and compact button renders on a single line (`whitespace-nowrap`).
- **Zero Crushed Metadata:** No dates, currency values, or unit tags wrap vertically (`shrink-0 whitespace-nowrap tabular-nums`).
- **Clean Modal Headers:** Dedicated header row; close button never overlaps badges or content.
- **Clean Edge Scrolling:** Horizontal chip lists have proper start/end padding; no clipped placeholders.

### Lens 3 — Visual DNA Fidelity & Anti-Slop (`High`)
- Surface hierarchy (Level 0 → 1 → 2 → 3) matches `DESIGN.md` with zero leftover old-theme classes or rogue hex codes.
- Concentric border radii (`R_inner = R_outer - padding`) look optically balanced.
- Quiet chrome discipline: accent/gradients appear only in designated focal moments.
- Zero unnecessary wrapper boxes or arbitrary spacing values off the `4px`/`8px` grid.

### Lens 4 — Functional Contract & States (`Critical` / `Medium`)
- Every hook, handler, route, and data binding from Phase 2 is intact and verified.
- Loading, empty, error, disabled, and active states are styled in the new system.
- **Domain-Leakage Scan:** Zero terms, widgets, or icons from the Phase 3 Domain Purge List exist anywhere in the codebase.

### Lens 5 — Copy & Micro-Typography (`Medium`)
- **Global Casing Lock:** Every screen title follows the exact same casing rule (no mixing `ALL CAPS` and `Title Case`).
- One icon family and consistent stroke weight across all screens.

### Build Verification
- Run the project's native check (`tsc --noEmit`, `npm run lint`, `npm run build`, `flutter analyze`, etc.) and report exact pass/fail status.

---

## Part 2: User-Directed Visual QA Checklist

After reporting the audit summary and asking whether the user wants to test immediately or defer to their APK/IPA/release build, use this checklist (live or as a handoff):

- [ ] **Above-the-Fold Rhythm:** Does the first content card appear cleanly without being pushed down by stacked header bars?
- [ ] **Hero & Transition Seam:** Does the primary hero/action transition match the reference proportions without awkward floating boxes?
- [ ] **Single-Line Integrity:** Are all status pills, filter chips, dates, and rupee/currency amounts cleanly single-line with zero wrapping collisions?
- [ ] **Modal/Detail Drawers:** Does opening a detail modal show a clean header with breathing room around the close button?
- [ ] **Cross-Tab Consistency:** Do all tabs share identical title casing, outer margins, card radii, and bottom nav alignment?
- [ ] **Real-Data End-to-End Check:** Do core flows (creating, filtering, approving, viewing details) work cleanly with zero regressions?

- **Progressive Disclosure Check:** Zero forms dumping 4+ stacked option cards where a compact dropdown/sheet picker belongs; zero visible horizontal scrollbar tracks on chip strips.
- **Zero Redundancy & Copy Bloat:** No field (date, status, payroll) displayed twice on the same screen; max 1 short helper line per form section; no stacked duplicate pastel alert banners.
- **Strict Font & Label Uniformity:** Zero rogue developer monospace fonts on UI labels, dates, or captions; zero mixed label casing (`UPPERCASE:` vs `Title Case:`) inside the same card.
- **Reference Anchor Check:** Every synthesized component (forms, alerts, detail drawers) maps cleanly to tokens and anatomy in `DESIGN.md` with zero unanchored Tailwind/Material defaults.