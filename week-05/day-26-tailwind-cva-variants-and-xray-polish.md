> **REMINDER:** Keep AI OFF in VS Code | Keep `base: '/spec-bench/'` in `vite.config.ts` | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# Tailwind Variants Day 2 — Component Variant APIs (`cva` + `tailwind-merge`), Foundations & X-Ray Polish

> **Track:** Week 5 | Day 26 of 36  
> **Project Phase:** Build 4 — Design Engineer Layer (spec-bench)  
> **Time Budget (4 hrs):** 1h 45m Study / 2h 15m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Upgrade your 4 Foundation components (`Button`, `Input`, `Badge`, `Switch`) with production-grade variant APIs using `class-variance-authority` (`cva`) and `tailwind-merge`, plus crisp X-Ray spec overlays.

---

## Part 1: Study Block

**Primary Resource:** CVA Docs (Free): https://cva.style/docs + Tailwind v4 States & Responsive Docs

### Target Modules & Lessons
- [ ] CVA Docs: Getting Started & TypeScript `VariantProps` (45 min).
- [ ] Tailwind Docs: Hover, Focus, Disabled, Aria (`aria-invalid:`, `aria-checked:`), and Data (`data-[state=open]:`) variants (60 min).

### What to Focus On (UX Engineer Lens)
- Building a tiny `cn(...inputs)` utility combining `clsx` + `tailwind-merge` so consumers can safely pass custom `className` overrides without conflicting Tailwind classes.
- Using `VariantProps<typeof buttonVariants>` so your TypeScript prop types stay automatically synchronized with your CSS variants.

### What to Skip or Skim
- Keep compound variants minimal—only use them when a combination truly needs distinct styling.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/utils/cn.ts`
- `spec-bench/src/components/ui/Button.tsx`
- `spec-bench/src/components/ui/Input.tsx`
- `spec-bench/src/components/ui/Badge.tsx`
- `spec-bench/src/components/handoff/TokenMapTable.tsx`
- `spec-bench/src/components/stage/XRayOverlay.tsx`

### Engineering & UX Requirements
- [ ] Install `clsx`, `tailwind-merge`, and `class-variance-authority` (`npm i clsx tailwind-merge class-variance-authority`).
- [ ] Create `src/utils/cn.ts` exporting `cn(...inputs: ClassValue[])`.
- [ ] Refactor `Button.tsx`, `Input.tsx`, and `Badge.tsx` to define `cva(...)` variant tables and infer variant prop types with `VariantProps<typeof ...>`.
- [ ] Create a dedicated `XRayOverlay.tsx` helper component that—when `xray` is active—renders clean technical callouts (`24px`, `44px target`, `--bg-surface`, `--ring-focus`) around the active stage component without interfering with pointer clicks (`pointer-events-none`) or screen readers (`aria-hidden='true'`).
- [ ] Restyle `HandoffPanel.tsx` and `TokenMapTable.tsx` cleanly in Tailwind v4 and delete obsolete raw layout CSS files.

### UX Engineer Craft Notes
- Putting `pointer-events-none aria-hidden='true'` on X-Ray visual measurement lines guarantees your QA overlay never hijacks clicks or pollutes the Accessibility Tree.

---

## Definition of Done (Verification Checklist)

- [ ] Foundation components (`Button`, `Input`, `Badge`) have clean, type-inferred `cva` variant APIs.
- [ ] Toggling `X-Ray: ON` displays crisp spacing, target-size, and token callouts over the stage with zero click interference.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(ui): adopt cva + tailwind-merge variant APIs and build accessible X-Ray overlay"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- CVA: TypeScript VariantProps
- Tailwind CSS: Hover, focus, and other states
