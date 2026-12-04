> **REMINDER (Live Deploy Day!):** Targeting `ericarieldelapaz.tech/spec-bench` (+ `/storybook/`) via GitHub Pages (`actions/deploy-pages`) | Push to `main` to trigger live CD!

# CI/CD Deploy Day 5 — Continuous Deployment: Live Spec Bench + Storybook at `ericarieldelapaz.tech/spec-bench`

> **Track:** Week 6 | Day 35 of 36  
> **Project Phase:** Build 5 — Production Pipeline & CI/CD (spec-bench)  
> **Time Budget (4 hrs):** 1h 30m Study / 2h 30m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Ship both the live **Spec Bench** workbench (`ericarieldelapaz.tech/spec-bench`) AND your live **Storybook** documentation site (`ericarieldelapaz.tech/spec-bench/storybook/`) automatically on every merge to `main` using GitHub Actions + GitHub Pages CD.

---

## Part 1: Study Block

**Primary Resource:** GitHub Pages + GitHub Actions Deployment Docs (Free): https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

### Target Modules & Lessons
- [ ] GitHub Docs: Deploying static artifacts with `actions/configure-pages`, `actions/upload-pages-artifact`, and `actions/deploy-pages` (45 min).
- [ ] Vite Docs: Deploying a Static Site to GitHub Pages (`base: '/spec-bench/'`) + Storybook static build (`-o dist/storybook`) (45 min).

### What to Focus On (UX Engineer Lens)
- Serving both your live app AND Storybook cleanly from one unified build output (`dist/` -> `ericarieldelapaz.tech/spec-bench` and `dist/storybook/` -> `ericarieldelapaz.tech/spec-bench/storybook/`).
- Ensuring `deploy` only runs on `push` to `main` *after* your `quality-gate` job (`typecheck`, Playwright/axe WCAG tests, and builds) passes green!

### What to Skip or Skim
- Skip setting up Vercel unless you specifically want separate PR preview subdomains (`spec-bench.ericarieldelapaz.tech`)—GitHub Pages automatically mounts your `spec-bench` repo right under `ericarieldelapaz.tech/spec-bench`.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/vite.config.ts`
- `spec-bench/package.json`
- `spec-bench/src/components/layout/TopQaBar.tsx`
- `spec-bench/.github/workflows/ci.yml`

### Engineering & UX Requirements
- [ ] Verify `base: '/spec-bench/'` is set in `vite.config.ts` so every JS, CSS, and font asset resolves cleanly under your custom domain subpath.
- [ ] Add a unified production build script in `package.json`: `'build:all': 'npm run build:tokens && npm run build && npm run build-storybook -o dist/storybook'`.
- [ ] Add a `'Storybook'` link in `TopQaBar.tsx` pointing to `./storybook/index.html` (`target='_blank' rel='noopener noreferrer'`) using a relative path so it works both locally and under `/spec-bench/`.
- [ ] In your `spec-bench` GitHub repo -> **Settings -> Pages**, set **Source** to **GitHub Actions**.
- [ ] Add a `deploy` job in `.github/workflows/ci.yml` (`needs: quality-gate`, `if: github.ref == 'refs/heads/main' && github.event_name == 'push'`, `permissions: pages: write, id-token: write`) that runs `npm run build:all`, uploads `./dist` via `actions/upload-pages-artifact@v3`, and publishes via `actions/deploy-pages@v4`.
- [ ] Push to `main`, watch the CI quality gate and CD deploy jobs turn green, and test both `https://ericarieldelapaz.tech/spec-bench/` and `https://ericarieldelapaz.tech/spec-bench/storybook/`.

### UX Engineer Craft Notes
- Having ONE unified CI/CD pipeline where broken TypeScript or WCAG violations literally block deployment to `ericarieldelapaz.tech/spec-bench` is real production engineering—and a huge interview talking point.

---

## Definition of Done (Verification Checklist)

- [ ] `https://ericarieldelapaz.tech/spec-bench/` loads Spec Bench with zero 404 asset errors and zero console errors.
- [ ] Clicking the Storybook link opens `https://ericarieldelapaz.tech/spec-bench/storybook/` with working Light/Dark toolbar, Controls, Interactions, and Accessibility panel.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "chore(cd): deploy Spec Bench and live Storybook to ericarieldelapaz.tech/spec-bench via GitHub Pages"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- GitHub Docs: Using custom workflows with GitHub Pages
- Vite Docs: Deploying to GitHub Pages
- Storybook Docs: Publish Storybook
