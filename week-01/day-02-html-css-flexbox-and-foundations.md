> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# HTML/CSS Day 2 — Flexbox Studio Bars & Foundation Components

> **Track:** Week 1 | Day 02 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Translate Figma Auto Layout fluency directly into CSS Flexbox and hand-code the Top QA Bar, Live HUD bar, and initial Foundation component markup (`Button`, `Badge`, `Input`).

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn HTML and CSS (Free): https://scrimba.com/learn-html-and-css-c0p

### Target Modules & Lessons
- [ ] Module 3: Build a Digital Business Card (72 min) — Relative file paths, `alt` attributes, Flexbox containers & items, `justify-content`, utility classes, CSS inheritance, colors, margin/padding shorthand, Git & GitHub intro.
- [ ] Module 4: Build a Space Exploration Site (44 min) — Background styling, Google Fonts / `@font-face`, `<span>`, IDs, color palettes, typography legibility.

### What to Focus On (UX Engineer Lens)
- Map Flexbox properties directly to Figma Auto Layout: `display: flex`, `flex-direction`, `justify-content`, `align-items`, and `gap`.
- Practice CSS inheritance (setting font-family and text color on `body` so children inherit automatically) and margin/padding shorthand.
- Import a crisp geometric sans (e.g., Inter or Plus Jakarta Sans) and a technical monospace (e.g., JetBrains Mono) via Google Fonts.

### What to Skip or Skim
- Skim the Unsplash background image and text-shadow lessons—Spec Bench uses a clean Swiss light/gold UI rather than photo backgrounds.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/index.html`
- `spec-bench-v1/styles/layout.css`
- `spec-bench-v1/styles/components.css`

### Engineering & UX Requirements
- [ ] Load your geometric sans-serif and monospace Google Fonts in `index.html` and bind them to `--font-sans` and `--font-mono` in `tokens.css`.
- [ ] Build the Top QA Bar with Flexbox (`justify-content: space-between; align-items: center; gap: var(--space-3)`): `SPEC BENCH` wordmark on the left; Light/Dark button, 3 theme swatch buttons, `100% / 200%` zoom button, `X-Ray: OFF` toggle button, and primary `Copy Handoff Spec` button on the right.
- [ ] Style the Stage Header with Flexbox: component title (`Dialog` or `Button`) on the left, and a segmented control (`Production Spec` with a green `WCAG 2.2 AA` pill + `Anti-Pattern`) on the right.
- [ ] Style the dark-charcoal **Live Keyboard & ARIA Telemetry HUD** bar using Flexbox (`align-items: center; justify-content: space-between`) with monospace `<kbd>` keycaps (`Tab`, `Esc`), active element slot, ARIA readout badges, and a status dot (`Focus Trap: Active`).
- [ ] Create `styles/components.css` and hand-code clean styles for your first 3 Foundation components inside the Interactive Stage: `Button` (primary, secondary, ghost variants), `Badge` (neutral, success, warning), and `Input` (with properly linked `<label for='...'>`, helper text, and error message slot).

### UX Engineer Craft Notes
- Use `<kbd>` elements for keycap indicators (`Tab`, `Esc`)—it is the semantic HTML element built specifically for keyboard input.
- Keep your `gap` values strictly on your 4px/8px spacing tokens (`var(--space-2)`, `var(--space-3)`, `var(--space-4)`).

---

## Definition of Done (Verification Checklist)

- [ ] The Top QA Bar, Stage Header, and Telemetry HUD align cleanly on a single row at 1280px+ without horizontal overflow.
- [ ] Every `<input>` has a matching `<label for='...'>`—clicking the label moves focus into the input.
- [ ] Typography clearly separates UI prose (`--font-sans`) from tokens/ARIA telemetry (`--font-mono`).

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): style top QA bar, telemetry HUD, and foundation components with Flexbox"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: Basic concepts of Flexbox
- MDN: <kbd> The Keyboard Input element
- MDN: <label> The Label element
