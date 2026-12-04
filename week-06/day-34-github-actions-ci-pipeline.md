> **REMINDER:** Keep AI OFF in VS Code | Targeting `ericarieldelapaz.tech/spec-bench` | Run tests/checks + Git Save & Push at the end of today (and stop Codespace if using one).

# CI/CD Day 4 — Continuous Integration Pipeline with GitHub Actions

> **Track:** Week 6 | Day 34 of 36  
> **Project Phase:** Build 5 — Production Pipeline & CI/CD (spec-bench)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Automate your entire quality gate in the cloud—writing a GitHub Actions CI workflow that compiles tokens, typechecks TypeScript, runs real browser/WCAG tests, and verifies production builds on every push and pull request.

---

## Part 1: Study Block

**Primary Resource:** GitHub Actions Official Quickstart (Free): https://docs.github.com/en/actions/get-started/quickstart

### Target Modules & Lessons
- [ ] GitHub Actions Docs: Understanding workflows, triggers (`push`, `pull_request`), jobs, steps, `actions/checkout@v4`, and `actions/setup-node@v4` with npm cache (60 min).
- [ ] Playwright Docs: Running Playwright in GitHub Actions (`npx playwright install --with-deps chromium`) (45 min).

### What to Focus On (UX Engineer Lens)
- Reading CI logs cleanly when a cloud build fails (almost always a missing dependency, Node version mismatch, or forgotten `build:tokens` step).
- Practicing a real Pull Request workflow: create a feature branch, open a PR on GitHub, watch the green checks pass, then merge.

### What to Skip or Skim
- Skip Dockerfiles, Kubernetes manifests, and AWS Terraform—GitHub Actions + GitHub Pages (or Vercel) is the exact modern CI/CD stack for frontend/UX engineering teams.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/.github/workflows/ci.yml`

### Engineering & UX Requirements
- [ ] Create `.github/workflows/ci.yml` triggered on `push` to `main` and all `pull_request` events.
- [ ] Define a clean `quality-gate` job running on `ubuntu-latest` with Node 22 and npm caching.
- [ ] Run these 5 sequential verification steps in CI: (1) `npm ci`, (2) `npm run build:tokens`, (3) `npm run typecheck`, (4) `npx playwright install --with-deps chromium && npm test`, (5) `npm run build && npm run build-storybook`.
- [ ] Open a real test Pull Request on GitHub that introduces a deliberate TypeScript error—watch GitHub Actions flag the red X—then push the fix commit, watch all checks turn green, and merge into `main`.

### UX Engineer Craft Notes
- You can now legitimately speak from firsthand experience about CI/CD in interviews: 'Every PR to Spec Bench runs Style Dictionary token compilation, strict TypeScript checks, Playwright + axe-core WCAG tests, and production + Storybook builds in GitHub Actions.'

---

## Definition of Done (Verification Checklist)

- [ ] Your GitHub repository's **Actions** tab shows a green passing CI run on `main`.
- [ ] Both the main Vite app and static Storybook build cleanly inside GitHub Actions.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "ci(actions): add GitHub Actions quality gate for tokens, typecheck, a11y tests, and builds"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- GitHub Docs: Building and testing Node.js
- Playwright Docs: Continuous Integration (GitHub Actions)
