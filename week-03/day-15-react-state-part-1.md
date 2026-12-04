# React Day 3 — React State (Part 1): `useState`, Toggles & Interactive Stage Modes

> **Track:** Week 3 | Day 15 of 36  
> **Project Phase:** Build 2 — React V2 (spec-bench)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Master `useState` and event handlers in React by wiring your Top QA Bar switches, Left Rail component selection, and Production Spec vs. Anti-Pattern toggle without manual DOM mutations.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn React (Free): https://scrimba.com/learn-react-c0e

### Target Modules & Lessons
- [ ] Section 3: React State — Part 1 (Lessons 1–28 of 57, ~2.6 hrs) — Event listeners in React (`onClick`), `useState()`, flipping boolean state, updating state with callback form (`prev => !prev`), updating object/array state immutably.

### What to Focus On (UX Engineer Lens)
- Never mutate state directly (`prefs.dark = true` is a bug; always call `setPrefs(prev => ({ ...prev, dark: !prev.dark }))`).
- Derived state: compute `activeSpec = COMPONENT_SPECS.find(s => s.id === activeId)` during render instead of storing duplicate state.

### What to Skip or Skim
- Stop right around Lesson 28 today—do NOT rush all 5.2 hours of Section 3 in one day. Forms and lifting state come tomorrow.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/App.jsx`
- `spec-bench/src/components/layout/TopQaBar.jsx`
- `spec-bench/src/components/layout/ComponentSidebar.jsx`
- `spec-bench/src/components/stage/InteractiveStage.jsx`

### Engineering & UX Requirements
- [ ] Define core state in `App.jsx`: `activeComponentId`, `specMode` (`'production' | 'anti-pattern'`), `theme` (`'light' | 'dark'`), `accent`, `zoom` (`'100' | '200'`), and `xray` (boolean).
- [ ] Pass state values and setter callbacks down to `TopQaBar` and `ComponentSidebar` so clicking any sidebar item or QA switch updates the UI reactively.
- [ ] Compute `const activeSpec = COMPONENT_SPECS.find(c => c.id === activeComponentId)` as a derived variable rather than storing it in separate state.
- [ ] Wire the `Production Spec` vs. `Anti-Pattern` segmented toggle inside `InteractiveStage.jsx` so switching modes dynamically swaps the WCAG badge and flaw explanation banner.

### UX Engineer Craft Notes
- Rule of thumb in React: if a value can be calculated from existing state (`activeSpec` from `activeComponentId`), never put it in its own `useState`.

---

## Definition of Done (Verification Checklist)

- [ ] All 8 sidebar buttons, Light/Dark, Swatches, Zoom, X-Ray, and Production/Anti-Pattern toggles work reactively.
- [ ] React DevTools Components tab shows clean state updates with zero duplicated state.

---

## Git Checkpoint (Final 10 Minutes)

```bash
git add .
git commit -m "feat(v2): wire core workbench state, sidebar selection, and spec mode toggle with useState"
```

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: State: A Component's Memory
- react.dev: Updating Objects in State
