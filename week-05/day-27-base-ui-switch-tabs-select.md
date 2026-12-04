> **REMINDER:** Keep AI OFF in VS Code | Keep `base: '/spec-bench/'` in `vite.config.ts` | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# Base UI Day 3 — Headless Primitives with `@base-ui/react`: Switch, Tabs & Select

> **Track:** Week 5 | Day 27 of 36  
> **Project Phase:** Build 4 — Design Engineer Layer (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Install `@base-ui/react` and build 3 accessible, token-styled headless components (`Switch`, `Tabs`, `Select`) alongside their intentionally flawed Anti-Pattern counterparts so users can feel real WAI-ARIA keyboard behavior.

---

## Part 1: Study Block

**Primary Resource:** Base UI Official Docs (Free): https://base-ui.com/react/overview/quick-start

### Target Modules & Lessons
- [ ] Base UI Overview: Quick Start (including `.root { isolation: isolate; }` stacking context rule) (20 min).
- [ ] Base UI Handbook: Styling (`data-[checked]`, `data-[selected]`, `data-[highlighted]`, `data-[disabled]`) (40 min).
- [ ] Base UI Component Docs: `Switch`, `Tabs`, and `Select` (60 min).

### What to Focus On (UX Engineer Lens)
- How Base UI exposes live interaction state through `data-*` attributes (`data-[checked]:bg-gold`, `data-[selected]:border-gold`, `data-[highlighted]:bg-subtle`)—pairing effortlessly with Tailwind v4.
- How `Select` handles type-ahead search, `ArrowUp`/`ArrowDown`, `Home`/`End`, and portal positioning automatically.

### What to Skip or Skim
- Don't memorize every sub-part name—keep Base UI's component anatomy snippet open beside VS Code.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/styles/app.css`
- `spec-bench/src/components/ui/Switch.tsx`
- `spec-bench/src/components/ui/Tabs.tsx`
- `spec-bench/src/components/ui/Select.tsx`
- `spec-bench/src/components/stage/AntiPatternDemos.tsx`

### Engineering & UX Requirements
- [ ] Install Base UI (`npm i @base-ui/react`) and add `.root { isolation: isolate; }` on your `#root` wrapper in `app.css` so Base UI portals always stack cleanly above page content.
- [ ] Upgrade `src/components/ui/Switch.tsx` using Base UI `Switch.Root` and `Switch.Thumb`, styled via Tailwind `data-[checked]:` utilities.
- [ ] Build `src/components/ui/Tabs.tsx` wrapping Base UI `Tabs.Root`, `Tabs.List`, `Tabs.Tab`, `Tabs.Indicator`, and `Tabs.Panel`.
- [ ] Build `src/components/ui/Select.tsx` wrapping Base UI `Select.Root`, `Select.Trigger`, `Select.Portal`, `Select.Positioner`, `Select.Popup`, and `Select.Item` (e.g., choosing a Design Token Tier or Contrast Target).
- [ ] Add clean `Anti-Pattern` counterparts for `Switch`, `Tabs`, and `Select` in `AntiPatternDemos.tsx` (e.g., non-keyboard `<div>` switch, non-roving tabs, unfocusable custom dropdown) and verify the Live Telemetry HUD exposes the difference!

### UX Engineer Craft Notes
- Test your Base UI `Select` with your keyboard: press `Space` to open, type the first letter of an option, press `ArrowDown`, hit `Enter`—and watch your Telemetry HUD light up with live ARIA roles.

---

## Definition of Done (Verification Checklist)

- [ ] `Switch`, `Tabs`, and `Select` all use `@base-ui/react` primitives styled strictly with your Tailwind v4 tokens.
- [ ] Flipping between `Production Spec` and `Anti-Pattern` on all 3 components demonstrates unmistakable keyboard and Telemetry HUD differences.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(ui): build Base UI Switch, Tabs, and Select with Tailwind tokens and anti-pattern comparisons"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Base UI: Quick Start & Styling Handbook
- Base UI: Switch, Tabs, and Select API
