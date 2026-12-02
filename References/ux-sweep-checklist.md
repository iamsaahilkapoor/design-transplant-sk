# Phase 6 (Optional): Jakob's Law & Familiar UX Sweep

Users spend most of their time on other apps—they expect yours to work the same way. Audit the transplanted UI against these 15 conventions without altering core business logic:

## Navigation & Mental Models
1. **Keep bottom nav to 3 to 5 tabs:** Never overcrowd primary tab bars (> 5 items) or hide core destinations when 3–5 tabs fit cleanly.
2. **Home left, Profile right:** Primary overview/home sits at the far-left slot; account/profile/settings sits at the far-right slot (or top-right avatar).
3. **Make the add/create button easy to find:** Primary creation actions (`+`, Log, New) must be immediately discoverable in the primary viewport without digging through menus.
4. **Use familiar icons and gestures:** Standard metaphors only (magnifying glass = search, bell = notifications, gear = settings, trash = delete, back arrow = pop). Never invent cryptic custom symbols for standard actions.
5. **Don't move common features:** Keep search, filters, notifications, and back navigation in expected standard positions—never relocate them purely to mimic a reference screenshot's quirks.

## Forms, Inputs & Touch Ergonomics
6. **Pre-fill what you already know:** Auto-populate known user defaults (current date, user profile/grade, location, active period) rather than forcing redundant manual entry.
7. **Make tap targets at least 44px:** Every interactive control, icon button, close `X`, chip, and row action must have a `>= 44x44px` hit area.
8. **Split long forms into sections:** Group lengthy forms into scannable, titled cards or progressive steps instead of an endless vertical wall of inputs.
9. **Ask only what's essential at signup / entry:** Keep onboarding and quick-entry flows minimal; defer optional metadata.
10. **Show errors next to the input:** Render inline validation messages directly beneath the offending field—never only in a distant toast at the top/bottom of the screen.

## States, Feedback & Safety
11. **Give empty screens a next action:** Every empty list or zero-state view must display a clear explanation plus a primary CTA button to create/add the first item.
12. **Keep advanced settings one tap away:** Tuck secondary/power options (overrides, exports, policy rules, bulk actions) behind a clean menu, gear icon, or sheet—one tap away, never cluttering the main canvas.
13. **Keep key navigation predictable:** Tab switches and back buttons must behave consistently across every screen; never hijack back navigation or swap tab bars mid-flow.
14. **Show loading, saving, and done:** Every async action (fetching, submitting, approving, exporting) must show clear skeleton/spinner loading states, disabled in-flight button states, and confirmation feedback on completion.
15. **Confirm before deleting data:** Destructive actions (delete, discard, reject, reset) must require an explicit confirmation dialog/sheet before executing.