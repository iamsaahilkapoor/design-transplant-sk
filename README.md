# design-transplant

> **Cross-domain UI reskinning for existing codebases.** Give your AI coding agent screenshots of *any* UI you love—even from a completely unrelated industry—and transplant its exact visual DNA, proportion math, and micro-details onto your working app without leaking source-domain clutter or breaking existing business logic.

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111318?style=flat-square)](https://agentskills.io)
[![Compatible With](https://img.shields.io/badge/Works_With-Antigravity_%7C_Claude_Code_%7C_Codex_%7C_Cursor-3B82F6?style=flat-square)](#installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

---

## Why `design-transplant`?

Most screenshot-to-code tools perform literal 1:1 cloning: feed them a ride-hailing app, and they generate maps, fare calculators, and driver cards. Conversely, asking an agent to *"apply this style to my existing app"* usually produces generic "vibe-coded" UI—bloated header stacks, multi-line pill blobs, random developer monospace fonts, rainbow alert boxes, and broken logic.

**`design-transplant` solves both problems.** It treats reference screenshots strictly as **geometry, proportion, color hierarchy, typography, and interaction physics**, strips out 100% of the source domain, grafts the design system onto your existing codebase through **7 ordered craft passes** and **11 ironclad UI hygiene rules**, and concludes with an optional **15-point Jakob's Law UX sweep**.

> **Example:** Feed it screenshots of a sleek crypto/fintech dashboard and transplant that exact atmospheric hero, crisp white card hierarchy, tabular numeric rhythm, and restrained monochrome pill system onto an expense-tracking app or a daily habit/learning app—with zero crypto widgets left behind and 100% of your existing state, hooks, and routes intact.

---

## Key Features

- **Cross-Domain Purge Gate:** Explicitly bans source-domain UI elements, copy, and iconography before a single line of code is written.
- **Reskin-Only Functional Contract:** Audits your existing codebase read-only first, locking every hook, state variable, route, handler, and edge state (`loading`, `empty`, `error`, `disabled`) so nothing breaks.
- **Hard-Stop Blueprint & Wireframe Approval:** Presents a quantitative **Transplant Blueprint**, **Pattern Transfer Matrix**, **Domain Purge List**, and **ASCII Screen Wireframes**—and halts for your `approve` before modifying files.
- **Persistent `DESIGN.md`:** Writes a three-layer token & layout specification (`DESIGN.md`) to your repo root so future coding sessions stay visually consistent without re-uploading screenshots.
- **7 Ordered Craft Passes (No One-Shot Slop):** Applies changes sequentially—Tokens → Layout Skeleton → Spacing & Proximity → Copy Fit & Overflow → Typography & Casing → Surface Hierarchy & Icons → Interactive States.
- **11 Ironclad UI Hygiene & Anti-Vibe-Code Rules:** Enforces a `<= 35%` mobile header chrome budget, single-line pills (`whitespace-nowrap`), non-collapsible dates/numbers (`tabular-nums`), progressive disclosure over dumped option lists, dedicated modal header bars, and a ban on rogue developer monospace fonts or stacked pastel alert boxes.
- **5-Lens Severity Audit & Flexible Visual QA:** Runs automated static checks (Accessibility & Touch, Layout Physics & Overflow, Visual DNA Fidelity, Functional Contract, Copy & Micro-Typography) and lets you choose whether to test live in a browser/device immediately or defer visual QA to your APK/IPA build.
- **Optional Phase 6 — Jakob's Law UX Sweep:** Audits the transplanted UI against 15 battle-tested usability heuristics (navigation tab counts, home/profile placement, discoverable `+` actions, `>= 44px` tap targets, pre-filled inputs, inline validation, empty-state CTAs, loading/saving feedback, and destructive confirmations) with explicit user approval before applying fixes.
- **Framework-Agnostic:** Auto-detects React/Tailwind, React Native/Expo, Capacitor, Flutter, SwiftUI, Vue, Svelte, or plain CSS/HTML.

---

## Installation

### Option 1: Universal Skills CLI (Recommended)
Install directly into Antigravity, Claude Code, Codex, Cursor, or Windsurf:

```bash
npx skills add iamsaahilkapoor/design-transplant-sk