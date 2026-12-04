> **REMINDER (Day 1 Setup):** Turn OFF AI in VS Code (`.vscode/settings.json`), use relative paths (`./styles/...`) so GitHub Pages works cleanly, push to `spec-bench-v1` at the end of today, and stop your Codespace (if using one) after pushing.

# HTML/CSS Day 1 — Semantic Studio Shell & Root Design Tokens

> **Track:** Week 1 | Day 01 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Eliminate blank-file paralysis by scaffolding Spec Bench V1 from scratch using semantic HTML5 landmarks, a clean CSS reset, and your Figma-style :root token architecture.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn HTML and CSS (Free): https://scrimba.com/learn-html-and-css-c0p

### Target Modules & Lessons
- [ ] Module 1: Build & Deploy Your First Website (14 lessons, 76 min) — HTML document structure, headings, buttons, inputs, anchor tags, lists, and semantic HTML basics.
- [ ] Module 2: Build a Google.com Clone (19 lessons, 82 min) — Linking CSS, inline vs. block elements, classes, box model (margin, padding, border, border-radius), centering, and Flexbox intro.

### What to Focus On (UX Engineer Lens)
- Use Emmet (`!` + `Tab` in VS Code) to generate the HTML5 boilerplate instead of memorizing `<!DOCTYPE html>`.
- Distinguish semantic landmarks (`<header>`, `<nav>`, `<aside>`, `<main>`, `<section>`) from generic `<div>` containers.
- Notice how CSS padding + border + width interact with `box-sizing: border-box`.

### What to Skip or Skim
- Skip deploying the Scrimba personal website and Google clone—your GitHub repo for Spec Bench replaces those exercises.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/index.html`
- `spec-bench-v1/styles/tokens.css`
- `spec-bench-v1/styles/base.css`

### Engineering & UX Requirements
- [ ] Initialize a local Git repo inside a fresh `spec-bench-v1` folder (`git init`) and open it in VS Code with AI code completion disabled.
- [ ] Create `index.html` using `!` + `Tab`, set `<title>Spec Bench — Component & Accessibility Workbench</title>`, and link `./styles/tokens.css` and `./styles/base.css` (always use `./` relative paths, never leading `/`).
- [ ] Build the semantic HTML skeleton for all 5 Spec Bench zones: Top QA Bar (`<header>`), Left Component Rail (`<aside>` with `<nav aria-label='Components'>`), Interactive Stage (`<section aria-labelledby='component-title'>`), Live Telemetry HUD (`<section aria-label='Keyboard and ARIA Telemetry'>`), and 4-Tab Handoff Panel (`<section aria-label='Handoff Specification'>`).
- [ ] Populate the Left Rail with two semantic groups (`FOUNDATIONS`: Button, Input, Badge, Switch; `COMPOSED (BASE UI)`: Tabs, Select, Dialog, Drawer) using real `<button type='button'>` elements inside `<ul>`/`<li>` lists—never clickable `<div>`s.
- [ ] Create `styles/tokens.css` defining your `:root` light-mode tokens: surface palette (`--bg-canvas`, `--bg-surface`, `--bg-subtle`, `--bg-hud`), text palette (`--text-primary`, `--text-secondary`, `--text-inverse`), border & gold accent (`--border-subtle`, `--accent-gold`, `--ring-focus`), 4px spacing scale (`--space-1` through `--space-8`), radii, and font stacks.
- [ ] Create `styles/base.css` with a clean CSS reset (`*, *::before, *::after { box-sizing: border-box; }`), default body typography bound strictly to your `:root` tokens (zero raw hex codes in `base.css`).

### UX Engineer Craft Notes
- Figma Mental Model: `:root` CSS Custom Properties are the exact code counterpart of Figma Variable Collections.
- WCAG 2.2 Baseline: Give every interactive button a minimum height of 36–44px (well above the 24x24px WCAG 2.2 Target Size Minimum) and add a skip link (`<a href='#main-stage' class='skip-link'>Skip to interactive stage</a>`) as the first element in `<body>`.

---

## Definition of Done (Verification Checklist)

- [ ] Opening `index.html` via VS Code Live Server renders all 5 structured sections cleanly without broken CSS links.
- [ ] Running DevTools -> Elements confirms zero raw `<div>`s used where `<header>`, `<nav>`, `<aside>`, `<main>`, or `<button>` belong.
- [ ] Zero hardcoded hex colors appear in `styles/base.css`—every color references `var(--...)`.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

> Create an empty public repo named `spec-bench-v1` on GitHub first (unchecked README / .gitignore / License).

**Option A — Local VS Code (First-Time Repo Setup):**
```bash
git init
git branch -M main
git status
git add .
git commit -m "feat(v1): scaffold semantic HTML studio shell and root CSS design tokens"
git remote add origin https://github.com/EricArielDeLaPaz/spec-bench-v1.git
git push -u origin main
```

**Option B — GitHub Codespace (Already Linked to `spec-bench-v1`):**
```bash
git status
git add .
git commit -m "feat(v1): scaffold semantic HTML studio shell and root CSS design tokens"
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: HTML elements reference (Landmarks)
- MDN: Using CSS custom properties (variables)
- MDN: The CSS box model
