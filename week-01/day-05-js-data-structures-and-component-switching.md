> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# JavaScript Day 2 — Arrays, Objects & Data-Driven Component Spec Switching

> **Track:** Week 1 | Day 05 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Model all 8 Spec Bench components as structured JavaScript objects and arrays, and wire up the Left Component Rail and Production Spec vs. Anti-Pattern mode switch.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn JavaScript (Free): https://scrimba.com/learn-javascript-c0v

### Target Modules & Lessons
- [ ] Module 3: Build a Blackjack Game (~2 hrs) — `if`/`else if`/`else` conditionals, booleans, arrays, `for` loops, logical operators (`&&`, `||`), objects and object properties.
- [ ] Module 4: Practice Time — Part 2 (~30 min) — Objects, functions, loops, and conditional drills.

### What to Focus On (UX Engineer Lens)
- Modeling structured UI data as an array of objects (each object representing one component's title, category, WCAG badge, tokens array, and APG keyboard rules array).
- Using conditionals cleanly to switch between `'production'` and `'anti-pattern'` rendering modes.

### What to Skip or Skim
- Don't spend extra time customizing Blackjack card visuals—focus on how state variables (`isAlive`, `hasBlackJack`) drive UI updates.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/scripts/specs-data.js`
- `spec-bench-v1/scripts/app.js`
- `spec-bench-v1/index.html`

### Engineering & UX Requirements
- [ ] Create `scripts/specs-data.js` defining an array `COMPONENT_SPECS` containing objects for all 8 components (`button`, `input`, `badge`, `switch`, `tabs`, `select`, `dialog`, `drawer`).
- [ ] Give each component object: `id`, `name`, `category` (`'foundations'` or `'composed'`), `wcagLevel` (`'WCAG 2.2 AA'`), `summary`, `antiPatternFlaw` (a 1-sentence explanation of what breaks in the Anti-Pattern view), `tokens` (array of `{ figmaVar, cssToken, value, contrast }`), and `apgKeys` (array of `{ key, behavior }`).
- [ ] Track two state variables in `app.js`: `let activeComponentId = 'dialog'` and `let activeSpecMode = 'production'` (or `'anti-pattern'`).
- [ ] Write a `selectComponent(id)` function that finds the matching spec object using a loop, updates the Stage Header title, updates `aria-current='page'` on the active Left Rail button, and calls `renderActiveSpec()`.
- [ ] Wire the `Production Spec` vs. `Anti-Pattern` segmented toggle so flipping modes updates `activeSpecMode`, toggles the green WCAG badge vs. a red/amber warning badge, and displays the component's specific `antiPatternFlaw` callout.

### UX Engineer Craft Notes
- This single source of truth (`COMPONENT_SPECS`) is the exact architecture React apps use—starting with clean data structures now makes Week 3's React rebuild effortless.
- Use `aria-current='page'` on the currently selected sidebar item so assistive tech announces which component is active.

---

## Definition of Done (Verification Checklist)

- [ ] Clicking any of the 8 items in the Left Rail updates the Stage Header, active gold highlight bar, and `aria-current='page'`.
- [ ] Switching between `Production Spec` and `Anti-Pattern` updates the stage status badge and explains the exact accessibility flaw for that component.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): model 8 component specs in JS data and wire sidebar + mode switching"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: Working with objects
- MDN: Loops and iteration
- MDN: aria-current attribute
