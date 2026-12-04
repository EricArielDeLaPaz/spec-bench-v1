> **REMINDER (End of Week 2 — V1 Ship!):** Keep AI OFF | Push & enable GitHub Pages on `spec-bench-v1`, then tell Gemini you completed **Week 2** before starting the fresh `spec-bench` React repo!

# Vanilla V1 Ship Day 9 — Keyboard-Only QA Pass & Ship Spec Bench V1 to GitHub Pages

> **Track:** Week 2 | Day 12 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 1h QA Audit / 3h Polish, Docs & Deploy  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Ship your first 100% hand-coded, AI-free web app live to the internet and verify it passes a strict mouse-free keyboard and Lighthouse accessibility audit.

---

## Part 1: Study Block

**Primary Resource:** GitHub Pages Docs (Free): https://docs.github.com/en/pages

### Target Modules & Lessons
- [ ] GitHub Pages Quickstart (15 min) — Publishing a static repo from the `main` branch.
- [ ] Chrome Lighthouse Accessibility Audit (15 min) — Running and interpreting automated WCAG checks.

### What to Focus On (UX Engineer Lens)
- Mouse-free end-to-end testing: navigate the entire Spec Bench app using only `Tab`, `Shift+Tab`, `Enter`, `Space`, Arrow keys, and `Escape`.

### What to Skip or Skim
- Skip custom domain setup for V1—save your clean production URL for the final React + TypeScript production deploy at `ericarieldelapaz.tech/spec-bench` in Week 6.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/README.md`
- `spec-bench-v1/ (final polish & GitHub push)`

### Engineering & UX Requirements
- [ ] Run a full mouse-free QA walkthrough: switch components, toggle Light/Dark, toggle X-Ray, open & close the Production Dialog, switch all 4 Handoff tabs, filter tokens, and copy a Markdown spec using keyboard only.
- [ ] Run Chrome DevTools -> Lighthouse (Accessibility & Best Practices) and resolve every flagged issue until Accessibility hits 100.
- [ ] Verify `200%` text zoom mode on both desktop (1280px) and mobile (390px) viewports with zero clipped text or overlapping buttons.
- [ ] Write a concise `README.md` explaining Spec Bench V1's purpose, what you built with zero frameworks, and how to run it locally.
- [ ] Push `spec-bench-v1` to GitHub (`git remote add origin ... && git push -u origin main`) and enable GitHub Pages so you have a live V1 URL.

### UX Engineer Craft Notes
- Take 10 minutes to jot down 3 things that felt clunky in Vanilla JS (like manual `innerHTML` re-rendering and keeping state in sync). You are about to watch React solve all three next week.

---

## Definition of Done (Verification Checklist)

- [ ] Live GitHub Pages URL loads cleanly with zero 404 asset errors and zero console errors.
- [ ] Lighthouse Accessibility score is 100.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "chore(v1): finalize keyboard QA, README, and ship Spec Bench V1 to GitHub Pages"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours. Then message Gemini that you completed Week 2!)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- GitHub Docs: Publishing a site with GitHub Pages
- Chrome DevTools: Lighthouse overview
