> **REMINDER (End of Week 1):** Keep AI OFF in VS Code | Use relative paths (`./...`) | Push to GitHub at the end of today, then tell Gemini you completed **Week 1** for your Week 2 check-in!

# JavaScript Day 3 — addEventListener, Dynamic Table Rendering & localStorage Persistence

> **Track:** Week 1 | Day 06 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Replace manual HTML duplication with dynamic DOM rendering using template literals, wire clean `addEventListener` handlers across the 4 Handoff Panel tabs, and persist user QA settings in `localStorage`.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn JavaScript (Free): https://scrimba.com/learn-javascript-c0v

### Target Modules & Lessons
- [ ] Module 5: Build a Chrome Extension (~2.5 hrs) — `const` vs. `let`, `addEventListener()`, template strings (`` `${var}` ``), DOM rendering, `localStorage`, `JSON.stringify()` / `JSON.parse()`, truthy & falsy values, function parameters.

### What to Focus On (UX Engineer Lens)
- Use `const` by default and `let` only when a variable will be reassigned.
- Understand when to build DOM nodes safely (`document.createElement` + `.textContent`) vs. template literals for static trusted data.
- Save and restore a single JSON preferences object in `localStorage`.

### What to Skip or Skim
- Skip packaging or uploading an actual Chrome `.crx` extension to Chrome—focus purely on the JS concepts.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/scripts/app.js`
- `spec-bench-v1/index.html`

### Engineering & UX Requirements
- [ ] Audit `index.html` and ensure zero inline `onclick=` attributes exist—bind every button and tab via `addEventListener('click', ...)` in `app.js`.
- [ ] Write `renderTokenMap(tokens)` and `renderApgKeys(keys)` functions that dynamically populate the `Token Map` `<tbody>` and `APG Keys` list whenever the user selects any of the 8 components.
- [ ] Wire the 4 Handoff Panel tabs (`Props & States`, `Token Map`, `APG Keys`, `Code`) with real tab semantics (`role='tablist'`, `role='tab'`, `aria-selected`, `role='tabpanel'`, `hidden` attribute on inactive panels).
- [ ] Save the user's preferences (`{ theme, accent, zoom, xray, activeComponentId }`) to `localStorage` as JSON under the key `'spec-bench-prefs'` whenever any setting changes.
- [ ] On initial page load, read and parse `'spec-bench-prefs'` from `localStorage` (falling back safely to defaults if empty) so refreshing the page preserves Light/Dark mode, X-Ray, and the selected component.

### UX Engineer Craft Notes
- Test `localStorage` persistence in Chrome DevTools -> Application -> Local Storage to verify the exact JSON string stored.
- Always wrap `JSON.parse()` in a truthy check so a first-time visitor with empty storage never crashes the script.

---

## Definition of Done (Verification Checklist)

- [ ] Switching between all 8 components dynamically updates the Token Map table rows and APG Keys checklist.
- [ ] Clicking each of the 4 Handoff Panel tabs switches the visible panel and updates `aria-selected='true'` on only the active tab.
- [ ] Enabling Dark Mode + X-Ray and refreshing the browser restores both states automatically.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): dynamically render token map/APG tables, wire tabs, and persist prefs in localStorage"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours. Then message Gemini that you completed Week 1!)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: EventTarget.addEventListener()
- MDN: Window.localStorage
- MDN: Template literals
