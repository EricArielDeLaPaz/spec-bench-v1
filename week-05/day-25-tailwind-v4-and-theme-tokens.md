> **REMINDER (Start of Week 5 — Design Engineer Layer):** Keep AI OFF | Make sure `base: '/spec-bench/'` stays inside `vite.config.ts` | Run `npm run typecheck` + Git Save & Push at the end of today.

# Tailwind CSS Day 1 — Tailwind CSS v4 Setup & Token-Locked `@theme inline` Bridge

> **Track:** Week 5 | Day 25 of 36  
> **Project Phase:** Build 4 — Design Engineer Layer (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Install Tailwind CSS v4 (CSS-first configuration) and map your semantic CSS variables directly into `@theme inline` while locking out off-system default colors—the exact token governance pattern senior design systems teams use.

---

## Part 1: Study Block

**Primary Resource:** Tailwind CSS v4 Official Docs (Free): https://tailwindcss.com/docs (or Scrimba Learn Tailwind CSS via GitHub Student Pack Pro month)

### Target Modules & Lessons
- [ ] Tailwind v4 Docs: Installation with Vite (`@tailwindcss/vite`) (20 min).
- [ ] Tailwind v4 Docs: Theme Variables (`@theme`, `@theme inline`, disabling defaults with `--color-*: initial`) (45 min).
- [ ] Tailwind v4 Docs: Styling with Utility Classes & Responsive Design (55 min).

### What to Focus On (UX Engineer Lens)
- Why `@theme inline` is essential when referencing CSS variables (`--color-surface: var(--bg-surface)`) so Light/Dark theme switching works dynamically.
- Locking off-system colors (`--color-*: initial`) so nobody can accidentally write `bg-blue-500` outside your design system.

### What to Skip or Skim
- Skip legacy Tailwind v3 `tailwind.config.js` tutorials—Tailwind v4 configures themes natively in CSS.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/vite.config.ts`
- `spec-bench/src/styles/app.css`
- `spec-bench/src/styles/tokens.css`
- `spec-bench/src/components/layout/TopQaBar.tsx`
- `spec-bench/src/components/layout/ComponentSidebar.tsx`
- `spec-bench/src/components/layout/TelemetryHud.tsx`

### Engineering & UX Requirements
- [ ] Install Tailwind CSS v4 (`npm i tailwindcss @tailwindcss/vite`), register the plugin in `vite.config.ts`, and verify `base: '/spec-bench/'` remains set.
- [ ] Create `src/styles/app.css` importing `tokens.css` and `@import 'tailwindcss';`, plus an `@theme inline { ... }` block mapping your semantic colors (`--color-canvas`, `--color-surface`, `--color-ink`, `--color-gold`, `--color-focus`), spacing, radii, and fonts (`--font-sans`, `--font-mono`).
- [ ] Configure custom dark variant support (`@custom-variant dark (&:where([data-theme=dark], [data-theme=dark] *));`) so Tailwind `dark:` utilities respond to your Top QA Bar toggle.
- [ ] Restyle `App.tsx`, `TopQaBar.tsx`, `ComponentSidebar.tsx`, and `TelemetryHud.tsx` cleanly using your token-backed Tailwind utilities (`bg-surface`, `text-ink`, `border-subtle`, `focus-visible:outline-focus`).

### Vite + Tailwind v4 Config (`spec-bench/vite.config.ts`)

Keep `base: '/spec-bench/'` in place when registering `@tailwindcss/vite`:

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  base: '/spec-bench/',
  plugins: [react(), tailwindcss()],
})
```

### UX Engineer Craft Notes
- This is a massive talking point in UX Engineer interviews: 'I configured Tailwind v4 with `@theme inline` bound to semantic CSS variables so every utility class resolves directly to our Figma tokens.'

---

## Definition of Done (Verification Checklist)

- [ ] Studio Shell, Top QA Bar, Left Rail, and Telemetry HUD render crisply with Tailwind v4 utilities.
- [ ] Toggling Light/Dark mode and Theme Swatches updates Tailwind-styled surfaces instantaneously.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(styles): install Tailwind v4 with token-locked @theme inline and restyle shell"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Tailwind CSS v4: Installing with Vite
- Tailwind CSS v4: Theme variables (@theme inline)
