> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# HTML/CSS Day 3 — CSS Grid Layout, Interactive States, Token Table & Dark Mode Tokens

> **Track:** Week 1 | Day 03 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Complete the static visual polish of Spec Bench V1 using CSS Grid for the 2-column studio shell, semantic HTML tables for the Token Map, accessible focus rings, and a complete Dark Mode token set.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn HTML and CSS (Free) + MDN CSS Grid Guide

### Target Modules & Lessons
- [ ] Scrimba Module 5: Build a Birthday GIFt Site (20 lessons, 99 min) — `align-items`, `flex-direction`, `:hover` transitions, gradients, `<em>`/`<strong>`, and HTML `<table>`.
- [ ] MDN Reference (30 min): CSS Grid Layout Basics (`grid-template-columns`, `minmax()`, `gap`, responsive `@media` queries).

### What to Focus On (UX Engineer Lens)
- CSS Grid (`grid-template-columns: 240px 1fr`) for the outer studio shell (Left Rail + Right Workspace).
- Semantic `<table>` structure (`<thead>`, `<tbody>`, `<th scope='col'>`, `<td>`) for the Token Map.
- Difference between `:hover`, `:active`, and `:focus-visible` (never remove outlines without replacing them!).

### What to Skip or Skim
- Skip Scrimba Module 5 audio/video lessons and Module 6 (Hometown Homepage solo project)—Spec Bench V1 is your solo project.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/index.html`
- `spec-bench-v1/styles/tokens.css`
- `spec-bench-v1/styles/layout.css`
- `spec-bench-v1/styles/components.css`

### Engineering & UX Requirements
- [ ] Lay out the outer Spec Bench workspace using CSS Grid: a fixed `240px` Left Rail and a flexible `1fr` Main Workspace on desktop, collapsing cleanly to a stacked single-column layout below `860px` via `@media (max-width: 860px)`.
- [ ] Add the subtle dot-grid background pattern to the Interactive Stage using `radial-gradient` and CSS custom properties.
- [ ] Build the 4-tab bar (`Props & States`, `Token Map`, `APG Keys`, `Code`) with a gold bottom-border active indicator and build the semantic HTML `<table>` for the Token Map (`Figma Variable`, `CSS Token`, `Value / Contrast`).
- [ ] Add a complete `[data-theme='dark']` token block in `styles/tokens.css` overriding surfaces, text, borders, and focus ring values while maintaining WCAG 2.2 AA contrast (>= 4.5:1 for normal text, >= 3:1 for focus rings).
- [ ] Add crisp `:hover` transitions and a high-contrast gold `:focus-visible` ring (`outline: 2px solid var(--ring-focus); outline-offset: 2px;`) across every button, tab, and input.
- [ ] Add CSS rules for `[data-xray='on']` that outline stage elements with hairline dashed borders and display CSS spacing/token callout badges, plus `[data-zoom='200']` scaling stage text to `200%` without overlapping containers.

### UX Engineer Craft Notes
- Test Dark Mode and X-Ray right now by manually adding `data-theme='dark'` or `data-xray='on'` to `<html>` in DevTools—tomorrow JavaScript will toggle those exact attributes.
- WCAG 2.2 Focus Appearance: A 2px solid focus ring with 2px offset guarantees visibility even on dark buttons.

---

## Definition of Done (Verification Checklist)

- [ ] Pressing `Tab` through the entire page moves a crisp gold focus ring across every interactive control in logical reading order.
- [ ] Resizing the browser from 1440px down to 390px produces zero horizontal scrollbars.
- [ ] Manually toggling `data-theme='dark'`, `data-xray='on'`, and `data-zoom='200'` in DevTools transforms the UI cleanly with zero clipped text.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): add CSS Grid workspace, dark tokens, focus-visible rings, and X-Ray styles"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: CSS Grid Layout
- MDN: :focus-visible pseudo-class
- MDN: <table> HTML table basics
