> **REMINDER (New Repo `spec-bench`):** Copy `.vscode/settings.json` (AI OFF), set `base: '/spec-bench/'` in `vite.config.js` for `ericarieldelapaz.tech/spec-bench`, and push to your new `spec-bench` GitHub repo today.

# React Day 1 — Vite Scaffold, JSX & Composable Studio Shell

> **Track:** Week 3 | Day 13 of 36  
> **Project Phase:** Build 2 — React V2 (spec-bench)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Transition from raw HTML files to modern component architecture—scaffold your permanent `spec-bench` Vite + React repo and break the Studio Shell into clean composable components.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn React (Free): https://scrimba.com/learn-react-c0e

### Target Modules & Lessons
- [ ] Section 1: Static Pages (22 lessons, 2.4 hrs) — Why React, JSX rules (`className`, `htmlFor`, single root), composable custom components, organizing component files.

### What to Focus On (UX Engineer Lens)
- Thinking in a Component Tree: map each Spec Bench zone (TopBar, Sidebar, Stage, TelemetryHud, HandoffPanel) to its own focused component file.
- JSX differences from HTML (`className`, `htmlFor`, `aria-label`, self-closing `<input />`).

### What to Skip or Skim
- Skip memorizing older `ReactDOM.render` syntax—Vite's `createRoot` is the modern standard.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/ (new Vite + React repo)`
- `spec-bench/vite.config.js`
- `spec-bench/src/App.jsx`
- `spec-bench/src/components/layout/TopQaBar.jsx`
- `spec-bench/src/components/layout/ComponentSidebar.jsx`
- `spec-bench/src/components/layout/TelemetryHud.jsx`
- `spec-bench/src/styles/tokens.css`

### Engineering & UX Requirements
- [ ] Run `npm create vite@latest spec-bench -- --template react` in your workspace, install dependencies (`npm install`), copy `.vscode/settings.json` (AI OFF), add `base: '/spec-bench/'` in `vite.config.js` (for `ericarieldelapaz.tech/spec-bench`), and verify `npm run dev`.
- [ ] Copy your proven `tokens.css`, `base.css`, and `layout.css` from V1 into `spec-bench/src/styles/` and import them in `src/main.jsx` (keep your visual craft, rebuild the structure cleanly in React).
- [ ] Create composable static components: `TopQaBar.jsx`, `ComponentSidebar.jsx`, `InteractiveStage.jsx`, `TelemetryHud.jsx`, and `HandoffPanel.jsx`.
- [ ] Assemble all 5 components inside `src/App.jsx` using semantic landmarks (`<header>`, `<aside>`, `<main>`), keeping the skip-to-stage link intact.

### Vite Subpath Config (`spec-bench/vite.config.js`)

Add `base: '/spec-bench/'` so all JS, CSS, and font assets resolve cleanly under `https://ericarieldelapaz.tech/spec-bench/`:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  base: '/spec-bench/',
  plugins: [react()],
})
```

### UX Engineer Craft Notes
- This `spec-bench` repo is your permanent home for Weeks 3 through 6—keep folder naming clean (`src/components/layout/`, `src/components/ui/`, `src/data/`, `src/hooks/`).

---

## Definition of Done (Verification Checklist)

- [ ] `npm run dev` renders your full Spec Bench static shell with zero React console warnings.
- [ ] Every layout section lives in its own modular `.jsx` file imported cleanly into `App.jsx`.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

> Create a new empty public repo named `spec-bench` on GitHub first so it mounts at `ericarieldelapaz.tech/spec-bench`.

**Option A — Local VS Code (First-Time Repo Setup):**
```bash
git init
git branch -M main
git status
git add .
git commit -m "feat(v2): initialize Vite React repo and scaffold composable Spec Bench shell"
git remote add origin https://github.com/EricArielDeLaPaz/spec-bench.git
git push -u origin main
```

**Option B — GitHub Codespace (Already Linked to `spec-bench`):**
```bash
git status
git add .
git commit -m "feat(v2): initialize Vite React repo and scaffold composable Spec Bench shell"
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Your First Component
- react.dev: Writing Markup with JSX
- Vite Docs: Getting Started
