> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# JavaScript Day 4 — Live Keyboard & ARIA Telemetry HUD + Vanilla Dialog Focus Trap

> **Track:** Week 2 | Day 07 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Build Spec Bench's signature engineering feature—the Live Keyboard & ARIA Telemetry HUD—plus a real working Dialog comparing Production focus-trapping against an Anti-Pattern broken modal.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn JavaScript (Free): https://scrimba.com/learn-javascript-c0v

### Target Modules & Lessons
- [ ] Module 6: Practice Time — Part 3 (~30 min) — `const`/`let`, template strings, `localStorage`, event listeners, dynamic rendering.
- [ ] Modules 7–8: Build a Mobile App (~1.5 hrs — watch the JavaScript & object iteration parts `Object.values`/`Object.entries`; skip Firebase setup).

### What to Focus On (UX Engineer Lens)
- Keyboard events (`event.key`, `event.shiftKey`, `event.preventDefault()`).
- Focus tracking (`focusin` event on `document`, inspecting `document.activeElement` and `.getAttribute('role')` / `'aria-modal'` / `'aria-expanded'`).

### What to Skip or Skim
- Skip Firebase database setup and realtime DB rules in Scrimba's Mobile App module—Spec Bench is frontend-first.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/scripts/telemetry.js`
- `spec-bench-v1/scripts/dialog-demo.js`
- `spec-bench-v1/scripts/app.js`

### Engineering & UX Requirements
- [ ] Create `scripts/telemetry.js` that listens to `keydown` and `focusin` events on `document`.
- [ ] Update the dark **Live Keyboard & ARIA Telemetry HUD** in real time with: last key pressed (highlighted inside `<kbd>`), active element tag + ID (`button#confirm`), active `role` attribute (or implicit role), live ARIA state (`aria-modal`, `aria-selected`, `aria-checked`, or `aria-pressed`), and `Focus Trap: Active / Inactive`.
- [ ] Create `scripts/dialog-demo.js` implementing a real interactive `Dialog` ('Archive Design Token?' with Cancel and Confirm buttons) inside the Interactive Stage.
- [ ] In **Production Spec** mode: opening the dialog moves focus to the first focusable button inside it, traps `Tab` and `Shift+Tab` inside the modal, closes on `Escape` or backdrop click, sets `role='dialog'` and `aria-modal='true'`, and returns focus to the trigger button when closed.
- [ ] In **Anti-Pattern** mode: render a styled `<div>` modal that intentionally skips `role='dialog'`, ignores `Escape`, does NOT trap `Tab` (letting focus escape behind the backdrop!), and drops focus on close—so anyone testing it immediately sees the HUD flag the broken behavior.

### UX Engineer Craft Notes
- Building a vanilla JS focus trap by hand ONCE is a rite of passage for UX Engineers—it makes you appreciate why Base UI exists in Week 5 and lets you answer focus-management interview questions effortlessly.

---

## Definition of Done (Verification Checklist)

- [ ] Pressing `Tab`, `Shift+Tab`, `Enter`, or `Escape` updates the Telemetry HUD instantaneously.
- [ ] In Production Spec mode, pressing `Tab` 10 times never escapes the open Dialog, and pressing `Escape` closes it and puts the gold focus ring right back on the trigger button.
- [ ] In Anti-Pattern mode, pressing `Tab` visibly escapes behind the modal and the HUD reads `role='none' | Focus Trap: Inactive`.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): build live keyboard/ARIA telemetry HUD and production vs anti-pattern Dialog"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: Element: keydown event
- MDN: Document.activeElement
- W3C ARIA APG: Dialog (Modal) Pattern
