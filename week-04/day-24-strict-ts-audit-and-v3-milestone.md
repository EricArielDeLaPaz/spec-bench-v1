> **REMINDER (End of Week 4 — Strict TS V3!):** Keep AI OFF | Push + tag `v3-react-ts` to GitHub, then tell Gemini you completed **Week 4** before starting Tailwind v4, Base UI & Storybook!

# TypeScript Ship Day 6 — Strict Type Audit (Zero `any`), Strict Flags & V3 Checkpoint

> **Track:** Week 4 | Day 24 of 36  
> **Project Phase:** Build 3 — TypeScript Upgrade (spec-bench)  
> **Time Budget (4 hrs):** 1h Audit / 3h Refactor & Polish  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Harden `tsconfig.json` by removing `allowJs`, enabling unused-variable checks, auditing every component for zero `any` types, and locking in a bulletproof React + TypeScript V3 foundation before Week 5's Design System stack.

---

## Part 1: Study Block

**Primary Resource:** TypeScript TSConfig Reference (Free): https://www.typescriptlang.org/tsconfig

### Target Modules & Lessons
- [ ] Review strict compiler flags (`strict`, `noUnusedLocals`, `noUnusedParameters`, `noUncheckedIndexedAccess`) (~30 min).

### What to Focus On (UX Engineer Lens)
- Turning on `noUncheckedIndexedAccess: true`—it forces you to handle `undefined` whenever you index into an array (`tokens[0]`), preventing runtime crashes.

### What to Skip or Skim
- Don't over-abstract generic factories—keep every component easy for another designer or engineer to read in 30 seconds.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/tsconfig.json`
- `spec-bench/src/ (strict audit across all files)`

### Engineering & UX Requirements
- [ ] Remove `allowJs: true` from `tsconfig.json` and enable `noUnusedLocals: true`, `noUnusedParameters: true`, and `noUncheckedIndexedAccess: true`.
- [ ] Search the entire `src/` folder for `: any`, `as any`, and `@ts-ignore`—eliminate every single occurrence.
- [ ] Verify every interactive component still passes a full keyboard-only walkthrough (`Tab`, `Shift+Tab`, arrows, `Escape`, `Enter`, `Space`).
- [ ] Commit and push your clean V3 milestone to GitHub (`git tag v3-react-ts`).

### UX Engineer Craft Notes
- You now have genuine React + TypeScript fluency built from scratch without AI crutches. Everything in Weeks 5–6 layers industry-standard Design Engineering tooling right on top of this solid base.

---

## Definition of Done (Verification Checklist)

- [ ] `npm run typecheck` and `npm run build` pass with strict flags enabled and zero `any` occurrences.
- [ ] Full app runs smoothly in dev and production preview (`npm run preview`).

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Verify strict TypeScript & build before saving
npm run typecheck && npm run build

# 2. Check what changed today
git status

# 3. Stage, commit, tag V3 milestone, and push to GitHub
git add .
git commit -m "chore(ts): enforce strict tsconfig flags, remove all any types, and tag V3 milestone"
git tag v3-react-ts
git push origin main --tags
```
*(If using Codespaces, stop your Codespace right after pushing. Then message Gemini that you completed Week 4!)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- TypeScript TSConfig Reference: strict & noUncheckedIndexedAccess
