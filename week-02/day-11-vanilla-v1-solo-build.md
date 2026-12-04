> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# Vanilla V1 Solo Day 8 — Solo Build: Complete All 4 Handoff Tabs & Interactive Component Demos

> **Track:** Week 2 | Day 11 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 0h Courses / 4h Pure Solo Build (MDN Lookups Only)  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Consolidate everything from Weeks 1–2 without any tutorial guidance by completing all 4 Handoff Panel tabs and interactive vanilla demos for `Button`, `Input`, `Switch`, `Tabs`, and `Dialog`.

---

## Part 1: Study Block

**Primary Resource:** Official Docs Only (MDN Web Docs + W3C ARIA APG)

### Target Modules & Lessons
- [ ] Zero courses today—practice solving problems independently using MDN, DevTools debugger, and your own code.

### What to Focus On (UX Engineer Lens)
- Building a clean `Props & States` tab that lets visitors toggle live props (e.g., `disabled`, `variant`, `error`, `size`) and watch the component on the Interactive Stage update immediately.
- Populating the `Code` tab with syntax-clean HTML/CSS snippets and a small `Copy Snippet` button.

### What to Skip or Skim
- Do NOT hand-roll complex `Select` listbox positioning or `Drawer` physics in vanilla JS—show clean semantic previews for those and save their full interactive behavior for Base UI in Week 5.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/scripts/demos/foundations.js`
- `spec-bench-v1/scripts/demos/tabs-demo.js`
- `spec-bench-v1/scripts/main.js`

### Engineering & UX Requirements
- [ ] Implement interactive **Props & States** controls for your core components (e.g., Button variant/disabled/size; Input error state with `aria-invalid='true'` + `aria-describedby`; Switch `role='switch'` + `aria-checked`).
- [ ] Build an interactive `Tabs` demo inside the Stage (separate from the Handoff Panel tabs) comparing Production roving arrow keys vs. Anti-Pattern clickable `<div>` tabs.
- [ ] Populate the `Code` tab with readable HTML + CSS token usage snippets inside `<pre><code>` for all 8 components, plus a working `Copy Code` button.
- [ ] Ensure the X-Ray overlay displays real `24px` / `44px target` measurement labels and `--bg-surface` / `--ring-focus` CSS token callouts cleanly on the active stage component.

### UX Engineer Craft Notes
- Pay attention to the friction you feel manually syncing DOM state across 4 tabs and 8 components—this exact friction is what will make React click instantly on Monday.

---

## Definition of Done (Verification Checklist)

- [ ] Every single tab (`Props & States`, `Token Map`, `APG Keys`, `Code`) displays meaningful, accurate content across all 8 components.
- [ ] Switching props in `Props & States` immediately updates the rendered component in the Interactive Stage.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v1): complete Props & States playground, Code tab, and Switch/Tabs demos"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- MDN: aria-invalid and aria-describedby
- W3C ARIA APG: Switch Pattern
