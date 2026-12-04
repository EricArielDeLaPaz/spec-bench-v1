> **REMINDER:** Keep AI OFF in VS Code | Targeting `ericarieldelapaz.tech/spec-bench` | Run tests/checks + Git Save & Push at the end of today (and stop Codespace if using one).

# Motion Day 2 — Micro-Interactions with `motion/react` & `prefers-reduced-motion`

> **Track:** Week 6 | Day 32 of 36  
> **Project Phase:** Build 5 — Production Pipeline & CI/CD (spec-bench)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Add restrained, tactile UI physics using Motion (`motion/react`—formerly Framer Motion) while respecting accessibility through `MotionConfig` and a live Reduced Motion toggle in the Top QA Bar.

---

## Part 1: Study Block

**Primary Resource:** Motion Official Docs (Free): https://motion.dev/docs/react-quick-start

### Target Modules & Lessons
- [ ] Motion for React Quick Start: `motion.div`, `initial`, `animate`, `exit`, `transition` (45 min).
- [ ] Motion Docs: `AnimatePresence`, shared layout animations (`layoutId`), and Accessibility (`<MotionConfig reducedMotion='user'>`) (60 min).

### What to Focus On (UX Engineer Lens)
- Restraint: UX Engineers animate *meaning* (sliding tab indicator, crisp 180ms modal entrance, smooth drawer slide, toast entry/exit)—never bouncy gimmicks.
- Wiring `<MotionConfig reducedMotion={reducedMotion ? 'always' : 'user'}>` so both OS settings and your Top QA Bar switch disable motion cleanly.

### What to Skip or Skim
- Skip scroll-linked 3D marketing parallax effects—Spec Bench is a crisp productivity workbench.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/App.tsx`
- `spec-bench/src/components/layout/TopQaBar.tsx`
- `spec-bench/src/components/ui/Dialog.tsx`
- `spec-bench/src/components/ui/Drawer.tsx`
- `spec-bench/src/components/handoff/HandoffPanel.tsx`

### Engineering & UX Requirements
- [ ] Install Motion (`npm i motion`) and import strictly from `'motion/react'`.
- [ ] Wrap your root app in `<MotionConfig reducedMotion={reducedMotion ? 'always' : 'user'}>` and add a compact `Motion: Full / Reduced` control to the Top QA Bar (persisted in `localStorage`).
- [ ] Add a shared-element `layoutId='active-handoff-tab'` gold underline animation on the 4 Handoff Panel tabs.
- [ ] Enhance `Dialog` (subtle 0.97 -> 1 scale + fade), `Drawer` (crisp slide-in from right), and the `Copy Handoff Spec` Toast (`AnimatePresence` fade/slide) with snappy 160–220ms transitions.
- [ ] Verify that enabling `Reduced Motion` replaces spatial transforms with instant/subtle opacity changes without breaking visibility or focus.

### UX Engineer Craft Notes
- Always test reduced-motion mode alongside your Telemetry HUD—ensuring animations never delay focus movement into a Dialog or Drawer.

---

## Definition of Done (Verification Checklist)

- [ ] Tab indicator, Dialog, Drawer, and Toast feel crisp and responsive at 60fps.
- [ ] Toggling `Reduced Motion` immediately eliminates sliding/scaling animations while keeping every overlay 100% functional.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(motion): add motion/react micro-interactions with MotionConfig reduced-motion control"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Motion Docs: React Quick Start
- Motion Docs: MotionConfig & Accessibility
