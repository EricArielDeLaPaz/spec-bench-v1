> **REMINDER:** Keep AI OFF in VS Code | Keep `base: '/spec-bench/'` in `vite.config.ts` | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# Base UI Overlays Day 4 — Headless Overlays with `@base-ui/react`: Dialog & Drawer

> **Track:** Week 5 | Day 28 of 36  
> **Project Phase:** Build 4 — Design Engineer Layer (spec-bench)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Complete your full 8-component production library by upgrading `Dialog` and building a slide-over `Drawer` using Base UI's overlay primitives, portals, focus trapping, and starting/ending CSS transitions.

---

## Part 1: Study Block

**Primary Resource:** Base UI Official Docs (Free): https://base-ui.com/react/components/dialog

### Target Modules & Lessons
- [ ] Base UI Docs: `Dialog` (Root, Trigger, Portal, Backdrop, Popup, Title, Description, Close) (45 min).
- [ ] Base UI Handbook: Animation (`data-[starting-style]` and `data-[ending-style]` for smooth mount/unmount transitions) (45 min).
- [ ] Check Base UI `Drawer` / sheet overlay patterns (15 min).

### What to Focus On (UX Engineer Lens)
- How Base UI automatically handles `aria-labelledby` (via `Dialog.Title`), `aria-describedby` (via `Dialog.Description`), focus trapping, scroll locking, and focus return.
- Ensuring your Live Telemetry HUD accurately detects `role='dialog'` and `Focus Trap: Active` inside the Base UI Portal!

### What to Skip or Skim
- Keep CSS transitions crisp and subtle today—you will add spring physics with `motion/react` in Week 6.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/components/ui/Dialog.tsx`
- `spec-bench/src/components/ui/Drawer.tsx`
- `spec-bench/src/components/stage/InteractiveStage.tsx`
- `spec-bench/src/hooks/useKeyboardTelemetry.ts`

### Engineering & UX Requirements
- [ ] Build `src/components/ui/Dialog.tsx` wrapping Base UI `Dialog` primitives for the `'Archive Design Token?'` confirmation workflow, styled with `data-[starting-style]` / `data-[ending-style]` opacity + scale transitions.
- [ ] Build `src/components/ui/Drawer.tsx` as a right-edge slide-over panel (e.g., `'Inspect Component Audit Trail'`) using Base UI Dialog/Drawer primitives with full keyboard trap, backdrop, and close button.
- [ ] Verify your `useKeyboardTelemetry` hook detects `role='dialog'` / `aria-modal` cleanly when focus moves inside a portaled Base UI Popup, and displays `Focus Trap: Active`.
- [ ] Wire all 8 components (`Button`, `Input`, `Badge`, `Switch`, `Tabs`, `Select`, `Dialog`, `Drawer`) inside `InteractiveStage.tsx` so every Left Rail item renders a live, playable Production Spec and Anti-Pattern comparison.

### UX Engineer Craft Notes
- Compare the ~35 lines of clean, accessible Base UI `Dialog.tsx` code against the brittle vanilla focus trap you wrote in Week 2—now you truly understand *why* teams rely on headless primitives.

---

## Definition of Done (Verification Checklist)

- [ ] All 8 Spec Bench components are live, playable, token-styled, and keyboard-verified.
- [ ] Opening `Dialog` or `Drawer` traps focus inside the portal, updates the Telemetry HUD, closes on `Escape`, and returns focus to the trigger button.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(ui): build Base UI Dialog and Drawer completing all 8 production components"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Base UI: Dialog component
- Base UI: Animation Handbook
