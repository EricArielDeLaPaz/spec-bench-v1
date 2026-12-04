> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# JavaScript Day 1 — Variables, Functions & Wiring the Top QA Bar Controls

> **Track:** Week 1 | Day 04 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Bring your static Spec Bench shell to life with your first JavaScript file—connecting DOM elements to functions that toggle Light/Dark mode, theme accents, 200% zoom, and X-Ray overlays.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn JavaScript (Free): https://scrimba.com/learn-javascript-c0v

### Target Modules & Lessons
- [ ] Module 1: Build a Passenger Counter App (~1.5 hrs) — Linking `index.js`, `let` variables, numbers, strings, functions, DOM selection (`getElementById`), updating `.textContent`.
- [ ] Module 2: Practice Time — Part 1 (~30 min) — Variable drills, string concatenation, increment/decrement, rendering state updates.

### What to Focus On (UX Engineer Lens)
- Prefer `.textContent` over `.innerText` (faster and avoids layout reflows).
- Understand how `document.documentElement.dataset.theme` reads and sets `data-theme` on `<html>`.
- Always update `aria-pressed='true' | 'false'` on toggle buttons whenever their visual state changes.

### What to Skip or Skim
- Use `addEventListener` or clean JS wiring in Spec Bench rather than inline `onclick=''` HTML attributes (you'll deepen `addEventListener` on Day 6).

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/index.html`
- `spec-bench-v1/scripts/app.js`

### Engineering & UX Requirements
- [ ] Create `scripts/app.js` and link it in `index.html` using `<script src='scripts/app.js' defer></script>`.
- [ ] Write a `toggleTheme()` function that flips `document.documentElement.dataset.theme` between `'light'` and `'dark'`, updates the button label/icon, and sets `aria-pressed` accurately.
- [ ] Write a `setAccentSwatch(accentName)` function for your 3 Top Bar color swatches (e.g., `'gold'`, `'charcoal'`, `'slate'`) that updates `data-accent` on `<html>` and marks the active swatch with `aria-pressed='true'`.
- [ ] Write a `toggleZoom()` function switching `data-zoom` between `'100'` and `'200'` and updating button text (`100%` / `200%`).
- [ ] Write a `toggleXRay()` function switching `data-xray` between `'off'` and `'on'`, updating the button label (`X-Ray: OFF` -> `X-Ray: ON`) and `aria-pressed`.
- [ ] Add a live click counter or state preview inside your Foundation `Button` demo so clicking it demonstrates real DOM feedback.

### UX Engineer Craft Notes
- Using `defer` on `<script>` guarantees the HTML DOM finishes parsing before your JS tries to select elements—preventing the #1 beginner `null` TypeError.
- Screen-reader users rely on `aria-pressed` to know whether a toggle button like `X-Ray` is currently active.

---

## Definition of Done (Verification Checklist)

- [ ] Clicking Light/Dark, Swatches, 100%/200%, and X-Ray immediately updates the UI with zero errors in Chrome DevTools Console.
- [ ] Inspecting those 4 buttons in DevTools confirms `aria-pressed` flips between `'true'` and `'false'` on every click.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): wire Light/Dark, accent swatches, zoom, and X-Ray toggles in vanilla JS"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: HTMLElement.dataset
- MDN: Document.querySelector()
- MDN: aria-pressed attribute
