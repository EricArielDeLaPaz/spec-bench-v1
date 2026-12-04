> **REMINDER:** Keep AI OFF in VS Code | Keep `base: '/spec-bench/'` in `vite.config.ts` | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# Storybook Day 5 — Storybook Setup, Theme Toolbar Decorator & Foundation Stories in TS

> **Track:** Week 5 | Day 29 of 36  
> **Project Phase:** Build 4 — Design Engineer Layer (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Install Storybook in `spec-bench`, wire a global Light/Dark + Accent toolbar switcher inside Storybook's canvas, and write strongly typed TypeScript stories (`Meta`, `StoryObj`) for your 4 Foundation components.

---

## Part 1: Study Block

**Primary Resource:** Storybook Official Docs & Tutorial (Free): https://storybook.js.org/tutorials/intro-to-storybook/react/en/get-started/

### Target Modules & Lessons
- [ ] Intro to Storybook for React — Setup, Simple Component, Composite Component (60 min).
- [ ] Storybook Docs: Writing Stories in TypeScript (`Meta<typeof Button>`, `StoryObj<typeof meta>`, `args`, `argTypes`, `autodocs`) (60 min).

### What to Focus On (UX Engineer Lens)
- Importing `../src/styles/app.css` inside `.storybook/preview.tsx` so Storybook uses your exact Tailwind v4 + Figma tokens.
- Adding a `globalTypes` theme toolbar in `.storybook/preview.tsx` so recruiters can flip Light/Dark mode right inside Storybook.

### What to Skip or Skim
- Delete the boilerplate example stories (`src/stories/*`) Storybook generates on init so your sidebar stays clean and purposeful.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/.storybook/main.ts`
- `spec-bench/.storybook/preview.tsx`
- `spec-bench/src/components/ui/Button.stories.tsx`
- `spec-bench/src/components/ui/Input.stories.tsx`
- `spec-bench/src/components/ui/Badge.stories.tsx`
- `spec-bench/src/components/ui/Switch.stories.tsx`

### Engineering & UX Requirements
- [ ] Run `npx storybook@latest init` inside `spec-bench` (Vite + React + TypeScript), remove demo boilerplate stories, and verify `npm run storybook` launches cleanly.
- [ ] Configure `.storybook/preview.tsx` to import `../src/styles/app.css`, wrap stories in `.root` (`isolation: isolate`), and add a custom Light/Dark `globalTypes` toolbar decorator setting `data-theme` on the preview container.
- [ ] Write strictly typed CSF3 stories (`satisfies Meta<typeof Component>`) with `tags: ['autodocs']` for `Button`, `Input`, `Badge`, and `Switch`.
- [ ] Cover every critical state per component: `Primary`, `Secondary`, `Ghost`, `Destructive`, `Disabled`, `ErrorState` (for `Input`), and `Checked` / `Unchecked` (for `Switch`).

### UX Engineer Craft Notes
- Pairing `tags: ['autodocs']` with JSDoc comments above your TypeScript interface properties generates clean, interactive API documentation tables automatically.

---

## Definition of Done (Verification Checklist)

- [ ] `npm run storybook` renders your 4 Foundation components with interactive Controls, Autodocs tables, and a working Light/Dark toolbar switcher.
- [ ] `npm run typecheck` passes across all `.stories.tsx` files.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(storybook): configure Storybook with theme decorator and typed Foundation stories"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Storybook Docs: Writing stories in TypeScript
- Storybook Docs: Toolbars & globals
