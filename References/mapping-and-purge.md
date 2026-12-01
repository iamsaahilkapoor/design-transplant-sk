# Phase 3: Transplant Blueprint & Screen Wireframes

Present all five sections below before requesting approval.

## 1. Visual DNA Summary (Numbers Only)
Concise table of extracted tokens: Canvas/Surface hexes, Neutral tint, Accent hex + usage cap, Font families, Global Casing Lock, Base Grid (`4px`/`8px`), Outer Margin, Card Padding, and Concentric Radius values.

## 2. Pattern Transfer Matrix
| Reference Pattern (Domain-Blind) | Target Screen / Component | Preserved Target Logic & State | Adaptation Notes |
| :--- | :--- | :--- | :--- |
| *e.g., Dark radial hero + bare 4-icon action row below* | `HomeScreen.tsx` | `totalSpend`, `onLogPress`, `pendingCount` | Actions sit directly on canvas; no extra wrapper box |

## 3. Domain Purge List (Strict Ban)
- **Banned UI Elements:** *(elements in screenshots that must never appear)*
- **Banned Copy & Nouns:** *(source-domain vocabulary)*
- **Banned Iconography:** *(source-domain icons)*

## 4. Screen-by-Screen Structural Wireframe & Chrome Budget
For EVERY target screen and modal, write a compact structural tree before coding. Verify that top chrome (nav + title + search + filters) never exceeds **30–35% of mobile viewport height**.

```text
SCREEN: [Screen Name]
Single Job: [One sentence stating the screen's primary purpose]
Chrome Budget Check: [Number of header rows] — [PASS / CONSOLIDATING X into Filter Sheet]

[Top Bar]       Left: Back/Avatar (40px)      | Right: Bell + Primary "+" (40px)
[Title Row]     Left: Screen Title (Title Case, 24px) + 1-line subtitle
[Filter Row]    Single horizontal scroll row (px-4 edge padding, gap-2, nowrap pills) + Search toggle/bar
[Content Area]  Card Stack (gap-3, card padding 16px):
                Row Top:    Left: Icon (40px) + Title (1-line truncate) | Right: Date (nowrap)
                Row Bottom: Left: Amount (tabular-nums, nowrap)         | Right: Status Pill (1-line nowrap)
[Bottom Nav]    Fixed 5-item bar (height 64px + safe-area-bottom)