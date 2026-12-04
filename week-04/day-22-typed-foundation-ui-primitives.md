> **REMINDER:** Keep AI OFF in VS Code | Upgrade `spec-bench` in place | Run `npm run typecheck` + Git Save & Push at the end of today (and stop Codespace if using one).

# TypeScript UI Day 4 — Design-System-Grade Typed UI Primitives (`ComponentPropsWithoutRef`)

> **Track:** Week 4 | Day 22 of 36  
> **Project Phase:** Build 3 — TypeScript Upgrade (spec-bench)  
> **Time Budget (4 hrs):** 1h 30m Study / 2h 30m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Learn the exact TypeScript pattern every Design Systems Engineer uses—extending native HTML element prop types so your `Button`, `Input`, `Badge`, and `Switch` accept every native ARIA and DOM attribute automatically.

---

## Part 1: Study Block

**Primary Resource:** Total TypeScript Beginner's TS (Exercises 15–18) + React TypeScript Cheatsheet (Free)

### Target Modules & Lessons
- [ ] Total TypeScript Beginner's Tutorial — Exercises 15–18 (~45 min).
- [ ] React TypeScript Cheatsheet: Wrapping/Mirroring an HTML Element (`ComponentPropsWithoutRef<'button'>` and `ComponentPropsWithRef<'input'>`) (~45 min).

### What to Focus On (UX Engineer Lens)
- Extending `React.ComponentPropsWithRef<'button'>` so your `<Button>` supports `type`, `disabled`, `aria-expanded`, `onClick`, and `ref` natively (React 19 passes `ref` directly as a prop!).
- Strict discriminated/union prop variants (`variant?: 'primary' | 'secondary' | 'ghost' | 'destructive'`, `size?: 'sm' | 'md' | 'lg'`).

### What to Skip or Skim
- Skip older `React.forwardRef` boilerplate if you are on React 19 (check `package.json`); otherwise learn `forwardRef` briefly if on React 18.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/components/ui/Button.tsx`
- `spec-bench/src/components/ui/Input.tsx`
- `spec-bench/src/components/ui/Badge.tsx`
- `spec-bench/src/components/ui/Switch.tsx`

### Engineering & UX Requirements
- [ ] Migrate `Button.tsx` to extend `React.ComponentPropsWithRef<'button'>` with strict `variant` and `size` unions, defaulting `type='button'` to prevent accidental form submits.
- [ ] Migrate `Input.tsx` to extend `Omit<React.ComponentPropsWithRef<'input'>, 'size'>` adding required `label: string`, optional `helperText?: string`, and `error?: string`.
- [ ] Migrate `Badge.tsx` with strict `tone?: 'neutral' | 'success' | 'warning' | 'danger' | 'gold'`.
- [ ] Migrate `Switch.tsx` with strict `checked: boolean`, `onCheckedChange: (checked: boolean) => void`, and `label: string` props.

### UX Engineer Craft Notes
- Notice how `Omit<React.ComponentPropsWithRef<'input'>, 'size'>` uses the `Omit` utility type you learned on Day 20—because native HTML `<input>` already has a numeric `size` attribute that conflicts with `'sm' | 'md' | 'lg'`!

---

## Definition of Done (Verification Checklist)

- [ ] All 4 Foundation UI components compile cleanly with `npm run typecheck`.
- [ ] VS Code autocompletes both custom variants (`variant='primary'`) AND native ARIA attributes (`aria-describedby`, `disabled`) on your components.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(ts): type Button, Input, Badge, and Switch extending native HTML element props"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- React TypeScript Cheatsheet: Wrapping/Mirroring HTML Elements
- TypeScript Handbook: Omit<Type, Keys>
