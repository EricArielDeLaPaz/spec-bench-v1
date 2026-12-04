> **REMINDER:** Keep AI OFF in VS Code | Keep `base: '/spec-bench/'` in `vite.config.js` | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# React Day 5 — Side Effects (`useEffect`), Cleanup Functions & Custom Telemetry Hook

> **Track:** Week 3 | Day 17 of 36  
> **Project Phase:** Build 2 — React V2 (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Understand when (and when NOT) to use `useEffect`, write proper event-listener cleanup functions, and rebuild your Live Keyboard & ARIA Telemetry HUD + localStorage sync as clean React hooks.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn React (Free): https://scrimba.com/learn-react-c0e

### Target Modules & Lessons
- [ ] Section 4: Side Effects (18 lessons, 1.8 hrs) — What side effects are, `useEffect` dependency arrays, syncing with external browser APIs, cleanup functions to prevent memory leaks.

### What to Focus On (UX Engineer Lens)
- Always return a cleanup function (`return () => document.removeEventListener(...)`) when attaching global `keydown` or `focusin` listeners inside `useEffect`.
- Syncing React theme/zoom/X-Ray state to `document.documentElement.dataset` and `localStorage`.

### What to Skip or Skim
- Remember `react.dev`'s rule: never use `useEffect` for things that can be computed during render (like filtering a list or finding `activeSpec`).

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/hooks/useKeyboardTelemetry.js`
- `spec-bench/src/hooks/useLocalStorage.js`
- `spec-bench/src/components/layout/TelemetryHud.jsx`
- `spec-bench/src/App.jsx`

### Engineering & UX Requirements
- [ ] Create a custom hook `src/hooks/useKeyboardTelemetry.js` using `useEffect` to subscribe to `document` `keydown` and `focusin` events and return `{ lastKey, activeTag, role, ariaSummary, focusTrapped }`—with a proper cleanup function removing both listeners on unmount.
- [ ] Connect `TelemetryHud.jsx` to `useKeyboardTelemetry()` so the dark bar updates live across the entire React app.
- [ ] Create `src/hooks/useLocalStorage.js` (lazy initializer in `useState(() => ...)` + `useEffect` write-back) to persist user preferences cleanly.
- [ ] Add a `useEffect` in `App.jsx` that synchronizes `theme`, `accent`, `zoom`, and `xray` onto `document.documentElement.dataset` so all CSS tokens respond immediately.

### UX Engineer Craft Notes
- React StrictMode in development intentionally mounts, unmounts, and remounts effects once to expose missing cleanups. If your keydown logs fire twice, your cleanup function is missing!

---

## Definition of Done (Verification Checklist)

- [ ] Pressing keys updates the React Telemetry HUD cleanly without duplicate listeners under React StrictMode.
- [ ] Refreshing the browser restores Light/Dark mode, Accent, Zoom, X-Ray, and selected component from `localStorage`.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v2): implement useKeyboardTelemetry and useLocalStorage hooks with clean effects"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Synchronizing with Effects
- react.dev: You Might Not Need an Effect
- react.dev: Reusing Logic with Custom Hooks
