> **REMINDER (Start of Week 4 — TypeScript):** Stay in the same `spec-bench` repo (upgrade in place) | Keep AI OFF in VS Code | Run `npm run typecheck` + Git Save & Push at the end of today.

# TypeScript Day 1 — TypeScript Setup, Interfaces, Literal Types & Spec Schema

> **Track:** Week 4 | Day 19 of 36  
> **Project Phase:** Build 3 — TypeScript Upgrade (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Upgrade `spec-bench` in place to strict TypeScript and model your entire Design System & Handoff schema with interfaces and literal union types so invalid component IDs or variants cannot compile.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn TypeScript (Free) + Total TypeScript Beginner's TS (Free)

### Target Modules & Lessons
- [ ] Scrimba Learn TypeScript — Module 1: TypeScript Fundamentals, Lessons 1–16 (~1.1 hrs): Basic types, object types, nested objects, optional properties (`?`), arrays, literal types, and union types (`'a' | 'b'`).
- [ ] Total TypeScript Beginner's Tutorial (Free, https://www.totaltypescript.com/tutorials/beginners-typescript) — Exercises 1–6 (~45 min).

### What to Focus On (UX Engineer Lens)
- Union of string literals (`type ComponentId = 'button' | 'input' | 'badge' | 'switch' | 'tabs' | 'select' | 'dialog' | 'drawer'`)—this gives you instant VS Code autocomplete everywhere.
- Strict `tsconfig.json` (`strict: true`) so TypeScript actually catches bugs early.

### What to Skip or Skim
- Skip Module 3 (TypeScript in Express) completely—it is backend Node/Express work.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/tsconfig.json`
- `spec-bench/package.json`
- `spec-bench/src/types/spec.ts`

### Engineering & UX Requirements
- [ ] Install TypeScript and React type packages in `spec-bench`: `npm i -D typescript @types/react @types/react-dom`.
- [ ] Create a strict `tsconfig.json` (`strict: true`, `noEmit: true`, `jsx: 'react-jsx'`, `allowJs: true` temporarily during migration) and add `'typecheck': 'tsc --noEmit'` to `package.json` scripts.
- [ ] Create `src/types/spec.ts` defining strict types for the entire workbench: `ComponentId`, `ComponentCategory`, `SpecMode`, `ThemeMode`, `AccentName`, `ZoomScale`, `HandoffTabId`, `TokenMapping`, `KeyboardRule`, `TelemetrySnapshot`, and `ComponentSpec`.
- [ ] Add `npm run typecheck` test to verify your new `src/types/spec.ts` file compiles cleanly.

### UX Engineer Craft Notes
- Setting `allowJs: true` during Days 19–23 lets you migrate files from `.js`/`.jsx` to `.ts`/`.tsx` one folder at a time while keeping your app running every single day—exactly how real teams migrate production codebases.

---

## Definition of Done (Verification Checklist)

- [ ] `npm run typecheck` runs cleanly with zero errors.
- [ ] `src/types/spec.ts` exports strongly typed contracts for every entity in Spec Bench with zero `any` types.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "chore(ts): configure strict TypeScript and define core Spec Bench domain types"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- TypeScript Handbook: Everyday Types
- TypeScript Handbook: TypeScript for JS Programmers
