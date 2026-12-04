# CI/CD Deploy Day 5 — Continuous Deployment: Live Spec Bench + Live Storybook on Vercel

> **Track:** Week 6 | Day 35 of 36  
> **Project Phase:** Build 5 — Production Pipeline & CI/CD (spec-bench)  
> **Time Budget (4 hrs):** 1h 30m Study / 2h 30m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Ship both the live **Spec Bench** workbench AND your live **Storybook** documentation site with automatic Continuous Deployment on every merge to `main` plus PR preview URLs.

---

## Part 1: Study Block

**Primary Resource:** Vercel Docs (Free Hobby Tier): https://vercel.com/docs/deployments/git + Chromatic Free Tier (Optional)

### Target Modules & Lessons
- [ ] Vercel Docs: Deploying Vite React apps via GitHub integration & Preview Deployments (45 min).
- [ ] Building Storybook into a clean static subfolder (`dist/storybook`) OR deploying Storybook separately on Vercel / Chromatic (45 min).

### What to Focus On (UX Engineer Lens)
- Serving Storybook cleanly at `your-app.vercel.app/storybook` (by running `npm run build && npm run build-storybook -o dist/storybook` in one build script) OR as a paired Vercel project—both give recruiters 1-click access.
- Adding a clean `'Storybook ↗'` link right in Spec Bench's Top QA Bar so reviewers jump effortlessly between the Workbench and Component Docs.

### What to Skip or Skim
- Skip custom Edge Functions or serverless APIs for now—keep your CD pipeline fast, deterministic, and zero-cost.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/package.json`
- `spec-bench/vercel.json`
- `spec-bench/src/components/layout/TopQaBar.tsx`

### Engineering & UX Requirements
- [ ] Add a unified production build script in `package.json`: `'build:all': 'npm run build:tokens && npm run build && npm run build-storybook -o dist/storybook'`.
- [ ] Add a link in `TopQaBar.tsx` pointing to `/storybook/index.html` (`target='_blank' rel='noopener noreferrer'`) so visitors can inspect your Storybook directly from the live app.
- [ ] Connect your GitHub `spec-bench` repo to Vercel (free Hobby account), set the Build Command to `npm run build:all` and Output Directory to `dist`.
- [ ] Verify that pushing a small commit to a branch generates a live Vercel Preview URL and merging to `main` auto-deploys both the live Spec Bench app and `/storybook/` within 60 seconds.

### UX Engineer Craft Notes
- Having ONE clean production link that opens Spec Bench AND links straight into a live, interactive Storybook (with working `play` tests and 0 a11y violations) is an instant recruiter magnet.

---

## Definition of Done (Verification Checklist)

- [ ] Production Vercel URL loads Spec Bench with zero 404s and zero console errors.
- [ ] Clicking the Storybook link opens your live published Storybook with working Light/Dark toolbar, Controls, and Accessibility panel.

---

## Git Checkpoint (Final 10 Minutes)

```bash
git add .
git commit -m "chore(cd): configure unified Vercel deployment for Spec Bench and live Storybook"
```

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Vercel Docs: Deploying Git Repositories
- Storybook Docs: Publish Storybook
