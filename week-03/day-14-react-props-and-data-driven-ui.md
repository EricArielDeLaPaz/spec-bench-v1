# React Day 2 — Data-Driven React: Props, `.map()` Lists & Reusable Spec Tables

> **Track:** Week 3 | Day 14 of 36  
> **Project Phase:** Build 2 — React V2 (spec-bench)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Eliminate hardcoded UI markup by driving your Component Sidebar, Token Map table, APG Keys checklist, and Foundation components (`Badge`, `Button`) purely through React props and `.map()`.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn React (Free): https://scrimba.com/learn-react-c0e

### Target Modules & Lessons
- [ ] Section 2: Data-Driven React (22 lessons, 2.3 hrs) — Passing props, destructuring props, mapping arrays of data into JSX elements, why stable `key` props matter, spreading/passing objects.

### What to Focus On (UX Engineer Lens)
- Never use array index (`i`) as a React `key` when a stable ID (`spec.id`, `token.cssToken`) exists.
- Passing `children` prop so components like `<Button>Confirm</Button>` and `<Badge>WCAG 2.2 AA</Badge>` compose like real HTML.

### What to Skip or Skim
- Keep prop shapes flat and explicit rather than blindly spreading huge objects (`{...item}`), which prepares you for clean TypeScript interfaces in Week 4.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/data/specs.js`
- `spec-bench/src/components/ui/Button.jsx`
- `spec-bench/src/components/ui/Badge.jsx`
- `spec-bench/src/components/handoff/TokenMapTable.jsx`
- `spec-bench/src/components/handoff/ApgKeysList.jsx`

### Engineering & UX Requirements
- [ ] Move your `COMPONENT_SPECS` dataset into `spec-bench/src/data/specs.js`.
- [ ] Update `ComponentSidebar.jsx` to render both `FOUNDATIONS` and `COMPOSED (BASE UI)` groups dynamically using `.filter()` and `.map()` with `key={spec.id}`.
- [ ] Build reusable `<Button variant='primary' size='md'>` and `<Badge tone='success'>` components in `src/components/ui/` that accept `children`, `variant`, and `className` props.
- [ ] Build `TokenMapTable.jsx` accepting a `tokens` prop and mapping rows cleanly into a semantic `<table>`.
- [ ] Build `ApgKeysList.jsx` accepting a `keys` prop and rendering `<kbd>` keycap badges alongside each keyboard rule.

### UX Engineer Craft Notes
- Notice how clean `TokenMapTable.jsx` is compared to V1's template-string `innerHTML` concatenation—zero manual DOM clearing required.

---

## Definition of Done (Verification Checklist)

- [ ] Zero React `'Each child in a list should have a unique key prop'` warnings appear in the console.
- [ ] Passing any component object from `specs.js` into `TokenMapTable` and `ApgKeysList` renders its exact rows automatically.

---

## Git Checkpoint (Final 10 Minutes)

```bash
git add .
git commit -m "feat(v2): make sidebar, token map, APG list, and Button/Badge prop-driven"
```

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Passing Props to a Component
- react.dev: Rendering Lists
