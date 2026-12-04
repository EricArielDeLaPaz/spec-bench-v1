> **REMINDER (End of Week 3 — React V2!):** Keep AI OFF | Keep `base: '/spec-bench/'` | Push to GitHub at the end of today, then tell Gemini you completed **Week 3** before starting TypeScript!

# React Day 6 — `useRef` Focus Management, Accessibility Capstone & Ship React V2

> **Track:** Week 3 | Day 18 of 36  
> **Project Phase:** Build 2 — React V2 (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Master `useRef` for imperative DOM focus management (the #1 bridge between React and accessibility) and finish Spec Bench V2 with working React Dialog, Switch, and Tabs demos.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn React (Free): https://scrimba.com/learn-react-c0e

### Target Modules & Lessons
- [ ] Section 5: Capstone Project #1 — Tenzies (~2 hrs — pay special attention to the accessibility & `useRef` focus lessons!).
- [ ] Optional quick skim: Section 6 Assembly: Endgame's `aria-live` status pattern (you will revisit Typed Tenzies in Week 4).

### What to Focus On (UX Engineer Lens)
- Using `useRef()` to move focus programmatically (`confirmBtnRef.current?.focus()`) when a Dialog opens and restore focus (`triggerRef.current?.focus()`) when it closes.
- Adding visually hidden screen-reader status regions (`sr-only` + `aria-live='polite'`).

### What to Skip or Skim
- You do not need to finish every decorative detail of Capstone #2 (Assembly: Endgame) if you are at your 2-hour mark—invest that energy into Spec Bench V2.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/components/stage/DialogDemo.jsx`
- `spec-bench/src/components/stage/TabsDemo.jsx`
- `spec-bench/src/components/ui/Switch.jsx`
- `spec-bench/src/components/stage/InteractiveStage.jsx`

### Engineering & UX Requirements
- [ ] Build `DialogDemo.jsx` in React using `useRef` to manage initial focus inside the modal and return focus to the trigger button on close—supporting both Production Spec (trapped focus + `Escape`) and Anti-Pattern (broken `<div>` modal) views.
- [ ] Build `Switch.jsx` (`role='switch'`, `aria-checked`, toggles on `Space` and `Enter`) and `TabsDemo.jsx` inside the Interactive Stage.
- [ ] Add a live `aria-live='polite'` visually hidden region announcing mode switches (`'Switched to Anti-Pattern view for Dialog'`).
- [ ] Run `npm run build` to verify your React V2 production bundle compiles cleanly with zero errors and push to GitHub.

### UX Engineer Craft Notes
- Pause and compare V1 (Vanilla JS) vs. V2 (React): notice how clean state flow, reusable components, and `useKeyboardTelemetry` became. Next week, TypeScript will lock down every prop and contract.

---

## Definition of Done (Verification Checklist)

- [ ] `npm run build` succeeds cleanly with zero warnings or errors.
- [ ] Opening and closing the React Dialog moves and restores focus accurately via `useRef` and reports `Focus Trap: Active` in the Telemetry HUD.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v2): complete React Dialog/Switch/Tabs demos with useRef focus management"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours. Then message Gemini that you completed Week 3!)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Manipulating the DOM with Refs
- react.dev: useRef hook
