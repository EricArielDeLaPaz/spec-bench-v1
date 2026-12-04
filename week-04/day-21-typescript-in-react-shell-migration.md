> **REMINDER:** Keep AI OFF in VS Code | Upgrade `spec-bench` in place | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# TypeScript in React Day 3 — Typing React Props, State & Events across the Studio Shell

> **Track:** Week 4 | Day 21 of 36  
> **Project Phase:** Build 3 — TypeScript Upgrade (spec-bench)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Complete Scrimba's TypeScript-in-React module and migrate your Studio Shell (`App`, `TopQaBar`, `ComponentSidebar`, `TelemetryHud`, `HandoffPanel`) from `.jsx` to `.tsx`.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn TypeScript (Free): https://scrimba.com/learn-typescript-c03c

### Target Modules & Lessons
- [ ] Module 2: TypeScript in React (20 lessons, 52 min — ALL lessons!) — Typing `useState<T>`, typing React component props, `JSX.Element | null`, `AriaLiveStatus` challenge, imported types, and function/callback props.
- [ ] Optional quick drill: Start Scrimba's Solo Project *Typed Tenzies* (30 min) if you want an extra warm-up before touching Spec Bench.

### What to Focus On (UX Engineer Lens)
- Typing callback props explicitly (`onSelectComponent: (id: ComponentId) => void`).
- Typing React DOM events (`React.KeyboardEvent<HTMLDivElement>`, `React.ChangeEvent<HTMLInputElement>`).

### What to Skip or Skim
- Skip Scrimba Module 3 (TypeScript in Express, 72 min).

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/main.tsx`
- `spec-bench/src/App.tsx`
- `spec-bench/src/components/layout/TopQaBar.tsx`
- `spec-bench/src/components/layout/ComponentSidebar.tsx`
- `spec-bench/src/components/layout/TelemetryHud.tsx`
- `spec-bench/src/components/handoff/HandoffPanel.tsx`
- `spec-bench/src/components/handoff/TokenMapTable.tsx`
- `spec-bench/src/components/handoff/ApgKeysList.tsx`

### Engineering & UX Requirements
- [ ] Update `index.html` script entry to `src/main.tsx` and rename `main.jsx` -> `main.tsx` (narrowing `document.getElementById('root')` cleanly).
- [ ] Migrate `App.tsx`, `TopQaBar.tsx`, `ComponentSidebar.tsx`, and `TelemetryHud.tsx` with explicit `interface ...Props` declarations.
- [ ] Migrate `HandoffPanel.tsx`, `TokenMapTable.tsx`, and `ApgKeysList.tsx`, typing the tab `onKeyDown` handler with `React.KeyboardEvent<HTMLButtonElement>` and the filter input with `React.ChangeEvent<HTMLInputElement>`.

### UX Engineer Craft Notes
- Notice how typing callback props immediately tells you (and future teammates) the exact arguments a component emits without reading its implementation.

---

## Definition of Done (Verification Checklist)

- [ ] All layout and handoff components are `.tsx` and pass `npm run typecheck`.
- [ ] Passing a bogus string to `onSelectComponent('not-a-component')` produces a red squiggle in VS Code.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "refactor(ts): migrate studio shell and handoff panel components to strict TSX"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Using TypeScript
- React TypeScript Cheatsheet: Basic Props & Events
