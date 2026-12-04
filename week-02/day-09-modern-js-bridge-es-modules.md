> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# Modern JS Day 6 — React-Ready Modern JS Syntax & ES Modules Refactor

> **Track:** Week 2 | Day 09 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Learn the exact modern ES6+ syntax from Scrimba's paid Advanced JS syllabus for free via javascript.info—arrow functions, destructuring, spread, ternaries, optional chaining, and ES Modules—and refactor Spec Bench cleanly.

---

## Part 1: Study Block

**Primary Resource:** javascript.info (Free): https://javascript.info/

### Target Modules & Lessons
- [ ] Arrow functions basics & Ternary operator (`? :`) (30 min)
- [ ] Destructuring assignment (objects & arrays) and Rest/Spread syntax (`...`) (45 min)
- [ ] Optional chaining (`?.`) and Nullish coalescing (`??`) (25 min)
- [ ] Modules, introduction (`import` / `export` with `<script type='module'>`) (20 min)

### What to Focus On (UX Engineer Lens)
- Object destructuring (`const { name, tokens, apgKeys } = spec;`)—you will write this in virtually every React component starting next week.
- ES Modules (`export const ...`, `import { ... } from './...'`) so your code stops polluting the global `window` scope.

### What to Skip or Skim
- Skip Prototypes, Classes/Inheritance, Generators, Symbols, `call`/`apply`/`bind`, and Proxy/Reflect.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/index.html`
- `spec-bench-v1/scripts/data/specs.js`
- `spec-bench-v1/scripts/hud/telemetry.js`
- `spec-bench-v1/scripts/demos/dialog.js`
- `spec-bench-v1/scripts/main.js`

### Engineering & UX Requirements
- [ ] Switch `index.html` to a single entry point: `<script type='module' src='scripts/main.js'></script>`.
- [ ] Organize your JavaScript into clean ES modules (`data/specs.js`, `hud/telemetry.js`, `demos/dialog.js`, `main.js`) with explicit named `export` and `import` statements.
- [ ] Refactor your rendering functions to use object destructuring (`const { figmaVar, cssToken, value, contrast } = token`), arrow functions, and ternary expressions where readability improves.
- [ ] Use optional chaining (`?.`) and nullish coalescing (`??`) in your Telemetry HUD when reading attributes from `document.activeElement` (e.g., `el?.getAttribute('role') ?? 'implicit'`).
- [ ] Use object spread (`prefs = { ...prefs, theme: nextTheme }`) when updating and saving user preferences to `localStorage` (immutability habit that carries straight into React!).

### UX Engineer Craft Notes
- Note: `<script type='module'>` requires running over a local server (VS Code Live Server) rather than `file://` due to browser CORS security.

---

## Definition of Done (Verification Checklist)

- [ ] Spec Bench runs cleanly from a single `<script type='module' src='scripts/main.js'>` tag with zero global variable leaks.
- [ ] Zero `TypeError: Cannot read properties of null` errors occur even if focus leaves the browser window (handled cleanly via `?.` and `??`).

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "refactor(v1): modularize JS with ES modules, destructuring, spread, and optional chaining"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- javascript.info: Destructuring assignment
- javascript.info: Optional chaining '?.'
- MDN: JavaScript modules
