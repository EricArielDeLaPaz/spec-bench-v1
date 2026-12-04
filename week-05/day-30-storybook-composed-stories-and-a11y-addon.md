> **REMINDER (End of Week 5 — Storybook & A11y!):** Keep AI OFF | Verify 0 a11y violations in Storybook, push to GitHub, then tell Gemini you completed **Week 5** before Week 6 (Tokens, Motion & CI/CD)!

# Storybook A11y Day 6 — Composed Base UI Stories, Interactive `play` Functions & A11y Addon

> **Track:** Week 5 | Day 30 of 36  
> **Project Phase:** Build 4 — Design Engineer Layer (spec-bench)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Document your 4 complex Base UI components (`Tabs`, `Select`, `Dialog`, `Drawer`) in Storybook, enable automated WCAG auditing via `@storybook/addon-a11y`, and write interactive `play` functions simulating real keyboard users.

---

## Part 1: Study Block

**Primary Resource:** Storybook Official Docs (Free): https://storybook.js.org/docs/writing-tests/accessibility-testing

### Target Modules & Lessons
- [ ] Storybook Docs: Accessibility Testing (`@storybook/addon-a11y` powered by axe-core) (45 min).
- [ ] Storybook Docs: Interaction Testing (`play` functions using `within`, `userEvent`, `expect`) (60 min).

### What to Focus On (UX Engineer Lens)
- Writing `play` functions that click a trigger, assert the modal or menu opens via accessible role (`findByRole('dialog')`), press `Escape`, and verify focus returns to the trigger.
- Inspecting the Storybook **Accessibility** panel on both Light and Dark themes for every single component.

### What to Skip or Skim
- Save headless CI test execution (`@storybook/addon-vitest`) for Week 6 Day 33—today focus on authoring rock-solid stories and `play` functions.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/.storybook/main.ts`
- `spec-bench/src/components/ui/Tabs.stories.tsx`
- `spec-bench/src/components/ui/Select.stories.tsx`
- `spec-bench/src/components/ui/Dialog.stories.tsx`
- `spec-bench/src/components/ui/Drawer.stories.tsx`

### Engineering & UX Requirements
- [ ] Install and register `@storybook/addon-a11y` in `.storybook/main.ts` (if not already bundled by init).
- [ ] Write typed stories (`autodocs` enabled) for `Tabs`, `Select`, `Dialog`, and `Drawer`.
- [ ] Add `play` interaction functions on at least 4 stories: `Switch` (toggles via Space), `Tabs` (navigates tabs with ArrowRight), `Select` (opens and picks an option), and `Dialog` (opens, confirms `role='dialog'` is visible, closes on Escape, verifies focus return).
- [ ] Open the **Accessibility** panel in Storybook on all 8 component docs pages in both Light and Dark mode and resolve every violation until all 8 report **0 Violations**.

### UX Engineer Craft Notes
- Having working `play` functions that literally prove keyboard navigation and focus restoration inside Storybook is one of the strongest signals you can show a UX Engineering hiring manager.

---

## Definition of Done (Verification Checklist)

- [ ] All 8 components are documented in Storybook with working Controls and `autodocs`.
- [ ] Every `play` function passes green in Storybook's Interactions panel.
- [ ] `@storybook/addon-a11y` reports 0 WCAG violations across all 8 components in both Light and Dark themes.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(storybook): add Base UI stories, keyboard play tests, and verify zero a11y violations"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours. Then message Gemini that you completed Week 5!)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Storybook Docs: Accessibility testing
- Storybook Docs: Interaction testing (play functions)
