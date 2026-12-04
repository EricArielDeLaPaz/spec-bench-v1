> **REMINDER:** Keep AI OFF in VS Code | Upgrade `spec-bench` in place | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# TypeScript Day 2 — Type Narrowing, Utility Types, Generics & Typed Data/Hooks

> **Track:** Week 4 | Day 20 of 36  
> **Project Phase:** Build 3 — TypeScript Upgrade (spec-bench)  
> **Time Budget (4 hrs):** 2h Study / 2h Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Master type narrowing, utility types (`Partial`, `Pick`, `Omit`, `Record`), and basic generics so your Spec Bench dataset, Markdown exporter, and custom hooks are 100% type-safe.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn TypeScript (Free) + Total TypeScript Beginner's TS (Free)

### Target Modules & Lessons
- [ ] Scrimba Learn TypeScript — Module 1: TypeScript Fundamentals, Lessons 17–30 (~1.0 hr): Type narrowing (`typeof`, `instanceof`), function return types, `void`, `any` (why to avoid it), Utility Types (`Partial`, `Omit`), Generics.
- [ ] Total TypeScript Beginner's Tutorial — Exercises 7–14 (~45 min).

### What to Focus On (UX Engineer Lens)
- Writing a generic hook: `function useLocalStorage<T>(key: string, initialValue: T)`—so whatever shape you store comes back strongly typed automatically.
- Using `instanceof HTMLElement` to safely narrow `document.activeElement` in your Telemetry hook.

### What to Skip or Skim
- Do not dive into advanced conditional/mapped type gymnastics—everyday unions, interfaces, narrowing, and 1-parameter generics cover 95% of Design Engineer work.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/data/specs.ts`
- `spec-bench/src/utils/exportSpec.ts`
- `spec-bench/src/hooks/useLocalStorage.ts`
- `spec-bench/src/hooks/useKeyboardTelemetry.ts`

### Engineering & UX Requirements
- [ ] Migrate `src/data/specs.js` -> `src/data/specs.ts` and annotate `export const COMPONENT_SPECS: readonly ComponentSpec[] = [...]`; fix any missing fields TypeScript catches.
- [ ] Migrate `src/utils/exportSpec.js` -> `src/utils/exportSpec.ts` with explicit parameter and return types (`formatMarkdownHandoff(spec: ComponentSpec): string`).
- [ ] Migrate `src/hooks/useLocalStorage.js` -> `src/hooks/useLocalStorage.ts` as a generic hook `useLocalStorage<T>(key: string, initialValue: T): [T, React.Dispatch<React.SetStateAction<T>>]`.
- [ ] Migrate `src/hooks/useKeyboardTelemetry.js` -> `src/hooks/useKeyboardTelemetry.ts` returning `TelemetrySnapshot`, using proper DOM type narrowing (`document.activeElement instanceof HTMLElement`) instead of `any`.

### UX Engineer Craft Notes
- Watch VS Code catch typos inside `specs.ts` immediately—if you misspell `'foundations'` as `'foundation'`, TypeScript highlights it in red before you ever open the browser.

---

## Definition of Done (Verification Checklist)

- [ ] All 4 files (`specs.ts`, `exportSpec.ts`, `useLocalStorage.ts`, `useKeyboardTelemetry.ts`) pass `npm run typecheck` with zero `any` types.
- [ ] Hovering over `useLocalStorage` in VS Code infers the exact stored preference type automatically.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "refactor(ts): migrate specs data, markdown exporter, and custom hooks to strict TypeScript"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- TypeScript Handbook: Narrowing
- TypeScript Handbook: Utility Types
- TypeScript Handbook: Generics
