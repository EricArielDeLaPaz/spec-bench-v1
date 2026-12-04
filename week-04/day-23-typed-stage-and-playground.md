> **REMINDER:** Keep AI OFF in VS Code | Upgrade `spec-bench` in place | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# TypeScript Stage Day 5 — Migrate Interactive Stage, Demos & Props Playground to Strict TSX

> **Track:** Week 4 | Day 23 of 36  
> **Project Phase:** Build 3 — TypeScript Upgrade (spec-bench)  
> **Time Budget (4 hrs):** 0h Courses / 4h Solo Engineering (Official TS Docs Only)  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Finish migrating every remaining `.jsx` file in `spec-bench`—including `useRef<HTMLButtonElement>(null)` focus targets, interactive demos, and the Props Playground—leaving zero plain JS files in `src/`.

---

## Part 1: Study Block

**Primary Resource:** Official Docs Only (TypeScript Handbook + react.dev TypeScript guide)

### Target Modules & Lessons
- [ ] Zero courses today—practice resolving real TypeScript compiler errors on your own code.

### What to Focus On (UX Engineer Lens)
- Typing `useRef<HTMLButtonElement | null>(null)` for Dialog focus return.
- Typing `PropsPlayground` state cleanly with a `DemoPropsState` interface.

### What to Skip or Skim
- Resist the urge to slap `as any` on a red squiggle—read the full TS error message from bottom to top and fix the actual type mismatch.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/components/stage/InteractiveStage.tsx`
- `spec-bench/src/components/stage/DialogDemo.tsx`
- `spec-bench/src/components/stage/TabsDemo.tsx`
- `spec-bench/src/components/handoff/PropsPlayground.tsx`
- `spec-bench/src/components/handoff/CodeSnippetPanel.tsx`

### Engineering & UX Requirements
- [ ] Migrate `InteractiveStage.tsx`, `DialogDemo.tsx`, `TabsDemo.tsx`, `PropsPlayground.tsx`, and `CodeSnippetPanel.tsx` to `.tsx`.
- [ ] Type all focus refs in `DialogDemo.tsx` (`triggerRef`, `confirmBtnRef`, `dialogRef`) accurately (`useRef<HTMLButtonElement>(null)`, `useRef<HTMLDivElement>(null)`).
- [ ] Ensure `PropsPlayground.tsx` passes strictly typed variant/size/boolean states into `InteractiveStage.tsx`.
- [ ] Verify zero `.js` or `.jsx` source files remain anywhere inside `src/`.

### UX Engineer Craft Notes
- Reading TypeScript's bottom-most error line first usually tells you the exact mismatched property in 2 seconds.

---

## Definition of Done (Verification Checklist)

- [ ] Zero `.js`/`.jsx` files remain inside `src/`.
- [ ] Both `npm run typecheck` and `npm run build` succeed with zero errors.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "refactor(ts): complete TSX migration for interactive stage, demos, and props playground"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Typing useRef
- TypeScript Handbook: Narrowing
