> **REMINDER:** Keep AI OFF in VS Code | Targeting `ericarieldelapaz.tech/spec-bench` | Run tests/checks + Git Save & Push at the end of today (and stop Codespace if using one).

# Testing Day 3 — Automated Browser Component & WCAG Tests (`@storybook/addon-vitest`)

> **Track:** Week 6 | Day 33 of 36  
> **Project Phase:** Build 5 — Production Pipeline & CI/CD (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Turn your Storybook stories and `play` functions into a real automated browser test suite using Vitest and Playwright—enforcing keyboard behavior and zero axe-core WCAG violations from the command line.

---

## Part 1: Study Block

**Primary Resource:** Storybook Vitest Addon Docs (Free): https://storybook.js.org/docs/writing-tests/integrations/vitest-addon

### Target Modules & Lessons
- [ ] Storybook Docs: Vitest Addon setup (`npx storybook add @storybook/addon-vitest`) and Playwright Chromium browser mode (60 min).
- [ ] Storybook Docs: Running automated accessibility checks (`a11y: { test: 'error' }`) in Vitest + writing 1–2 pure unit tests in Vitest (60 min).

### What to Focus On (UX Engineer Lens)
- Turning `parameters: { a11y: { test: 'error' } }` on in `.storybook/preview.tsx` so any WCAG contrast or ARIA regression fails the test suite automatically!
- Writing 2 fast unit tests for `formatMarkdownHandoff()` in `exportSpec.test.ts` so you practice both pure Vitest unit tests and browser component tests.

### What to Skip or Skim
- Do not also install Jest or Cypress—Vitest + Storybook Browser Mode covers both unit and real-browser component/a11y tests with one unified runner.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/vitest.config.ts`
- `spec-bench/.storybook/preview.tsx`
- `spec-bench/src/utils/exportSpec.test.ts`
- `spec-bench/package.json`

### Engineering & UX Requirements
- [ ] Install and configure Storybook's Vitest addon (`npx storybook add @storybook/addon-vitest`) along with Playwright's Chromium binary (`npx playwright install chromium`).
- [ ] Enable strict accessibility test assertions (`a11y: { test: 'error' }`) for all Production Spec stories.
- [ ] Add `src/utils/exportSpec.test.ts` testing that `formatMarkdownHandoff()` outputs the component name, Token Map table headers, and APG Keyboard section cleanly.
- [ ] Add `'test': 'vitest run'` to `package.json` and run `npm test` from your terminal—watch all unit tests, Storybook `play` tests, and axe WCAG checks execute in real Chromium and pass green.

### UX Engineer Craft Notes
- Intentional verification drill: temporarily delete the `aria-label` or break a button contrast token, run `npm test`, watch Vitest fail with the exact WCAG rule, then revert it. Seeing a test fail proves it actually protects you.

---

## Definition of Done (Verification Checklist)

- [ ] `npm test` runs all unit tests + all 8 Storybook browser/a11y test suites in Chromium and exits with code 0.
- [ ] You verified that breaking an ARIA label or contrast ratio causes `npm test` to fail.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "test(vitest): configure Storybook Vitest browser/a11y test suite and exportSpec unit tests"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Storybook Docs: Vitest addon
- Vitest Docs: Getting Started
