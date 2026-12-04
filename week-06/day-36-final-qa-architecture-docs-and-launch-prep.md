> **REMINDER (Final Day 36 — Launch!):** Push final README & audit to GitHub, then tell Gemini you completed **Week 6 (All Done!)** for your LinkedIn, Portfolio, Resume & Phase 2 AI kickoff!

# Final QA & Docs Day 6 — Final Design Engineer Audit, Architecture README & Phase 2 / Portfolio Prep

> **Track:** Week 6 | Day 36 of 36  
> **Project Phase:** Build 5 — Production Pipeline & CI/CD (spec-bench)  
> **Time Budget (4 hrs):** 2h Final Audit & Polish / 2h Documentation & Portfolio Prep  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Finish like a staff-level Design Engineer—run final Lighthouse & WCAG 2.2 audits across the deployed URL, author a crisp architecture README, and prepare your Phase 2 AI backlog and portfolio/LinkedIn launch package.

---

## Part 1: Study Block

**Primary Resource:** WCAG 2.2 Quick Reference (Free): https://www.w3.org/WAI/WCAG22/quickref/

### Target Modules & Lessons
- [ ] Review the 4 key WCAG 2.2 UI criteria: Focus Not Obscured (2.4.11), Focus Appearance (2.4.13), Target Size Minimum (2.5.8), and Dragging Movements (2.5.7) (30 min).

### What to Focus On (UX Engineer Lens)
- Documenting engineering decisions (WHY Base UI over custom modals, WHY Tailwind v4 `@theme inline`, WHY Style Dictionary DTCG tokens, WHY Storybook Vitest CI) in your `README.md`.
- Updating your resume's Technical Skills section to split out a dedicated **Front-End Engineering** line backed by a 100% hand-coded production repo.

### What to Skip or Skim
- Hold off on starting Phase 2 AI coding today—celebrate shipping a complete, rock-solid V1.0 production system first!

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/README.md`
- `spec-bench/docs/PHASE-2-AI-BACKLOG.md`

### Engineering & UX Requirements
- [ ] Run Chrome Lighthouse (Desktop & Mobile) on your live production URL (`ericarieldelapaz.tech/spec-bench`) and verify Performance >= 95, Accessibility = 100, Best Practices = 100.
- [ ] Perform a complete mouse-free keyboard audit on the live deployed site across all 8 components (`Production Spec` vs. `Anti-Pattern`), Light/Dark, `200%` zoom, `Reduced Motion`, `X-Ray`, and `Copy Handoff Spec`.
- [ ] Write a clean, minimalist `README.md` including: Problem Solved, Live App & Live Storybook badges/links, Architecture Flow Diagram (`Figma DTCG JSON -> Style Dictionary -> Tailwind v4 @theme -> Base UI + React/TS -> Storybook + Vitest/axe -> GitHub Actions CI + GitHub Pages CD`), Key Decisions, and Local Dev commands.
- [ ] Create `docs/PHASE-2-AI-BACKLOG.md` outlining your next-step AI upgrade (e.g., Token-Constrained AI Handoff Checklist & WCAG Auditor using your real Spec Bench schema).
- [ ] Draft your portfolio case study outline and LinkedIn launch story now that every live artifact, CI badge, and Storybook link is shipped and verifiable.

### UX Engineer Craft Notes
- Zero-emoji, clean technical prose in your `README.md` matches your visual brand and reads immediately like a production open-source design system.

---

## Definition of Done (Verification Checklist)

- [ ] Live deployed app (`ericarieldelapaz.tech/spec-bench`) scores 100 on Lighthouse Accessibility with zero console errors.
- [ ] `README.md` clearly links the live Workbench, live Storybook, and green GitHub Actions CI status badge.
- [ ] You are ready to publish your portfolio update, resume upgrade, and LinkedIn breakdown.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "docs(launch): finalize architecture README, WCAG 2.2 audit, and Phase 2 AI backlog"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours. Then message Gemini that you completed Week 6!)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- W3C: What's New in WCAG 2.2
- GitHub Docs: Adding a workflow status badge
