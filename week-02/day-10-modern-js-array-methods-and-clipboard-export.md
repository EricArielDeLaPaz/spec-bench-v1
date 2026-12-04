> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# Modern JS Day 7 — Array Methods (.map/.filter), Async/Await & One-Click Markdown Spec Export

> **Track:** Week 2 | Day 10 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Master `.map()`, `.filter()`, `async`/`await`, and `try`/`catch`—the exact tools React uses for rendering lists and handling browser APIs—to build Spec Bench's Copy Handoff Spec export and Token filter.

---

## Part 1: Study Block

**Primary Resource:** javascript.info (Free): https://javascript.info/

### Target Modules & Lessons
- [ ] Array methods: `.find()`, `.filter()`, `.map()`, `.join()` (45 min)
- [ ] Async/await & Error handling (`try...catch`) (45 min)
- [ ] UI Pattern: Simple `debounce(fn, delay)` helper for search inputs (15 min)

### What to Focus On (UX Engineer Lens)
- Replacing manual `for` loops with `.find()`, `.filter()`, and `.map()`.
- Handling `navigator.clipboard.writeText()` asynchronously with `async`/`await` and `try`/`catch`.

### What to Skip or Skim
- Skip chaining complex `.reduce()` puzzles or writing custom Promise executors from scratch.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/scripts/utils/exportSpec.js`
- `spec-bench-v1/scripts/utils/debounce.js`
- `spec-bench-v1/scripts/main.js`

### Engineering & UX Requirements
- [ ] Refactor your component lookup, Token Map rendering, and APG Keys rendering to use `.find()` and `.map(...).join('')` instead of `for` loops.
- [ ] Create `scripts/utils/exportSpec.js` with `formatMarkdownHandoff(spec)` that generates a clean, ready-to-paste Markdown ticket containing the component title, WCAG 2.2 target level, Token Map table, APG Keyboard checklist, and ARIA requirements.
- [ ] Wire the Top QA Bar's **Copy Handoff Spec** button using `async`/`await` + `navigator.clipboard.writeText(markdown)` inside a `try`/`catch` block.
- [ ] Display an accessible confirmation toast (`role='status'` and `aria-live='polite'`) reading `'Copied Dialog Handoff Spec to clipboard'` for 2.5 seconds after copying (and an error state if clipboard permissions fail).
- [ ] Add a compact search/filter input above the Token Map table powered by `.filter()` and a 150ms `debounce` helper so users can filter tokens by Figma variable or CSS name.

### UX Engineer Craft Notes
- `aria-live='polite'` tells screen readers to announce your 'Copied!' toast automatically without interrupting what the user is currently doing.

---

## Definition of Done (Verification Checklist)

- [ ] Clicking `Copy Handoff Spec` copies valid, clean Markdown that pastes directly into GitHub, Notion, or Linear with intact tables.
- [ ] Typing `'focus'` into the Token Map filter narrows the visible rows smoothly via `.filter()` without lag.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): add async Copy Handoff Spec markdown export, live toast, and token filter"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: Array.prototype.map()
- MDN: Array.prototype.filter()
- MDN: Clipboard.writeText()
