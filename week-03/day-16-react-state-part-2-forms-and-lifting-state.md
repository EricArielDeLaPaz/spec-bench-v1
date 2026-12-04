> **REMINDER:** Keep AI OFF in VS Code | Keep `base: '/spec-bench/'` in `vite.config.js` | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# React Day 4 — React State (Part 2): Controlled Inputs, Conditional Rendering & Handoff Tabs

> **Track:** Week 3 | Day 16 of 36  
> **Project Phase:** Build 2 — React V2 (spec-bench)  
> **Time Budget (4 hrs):** 2h 15m Study / 1h 45m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Complete Scrimba's React State section—master controlled inputs, conditional rendering, and lifting state to power Spec Bench's 4-tab Handoff Panel, live Token Filter, and interactive Props Playground.

---

## Part 1: Study Block

**Primary Resource:** Scrimba — Learn React (Free): https://scrimba.com/learn-react-c0e

### Target Modules & Lessons
- [ ] Section 3: React State — Part 2 (Lessons 29–57 of 57, ~2.6 hrs) — Controlled inputs & forms, conditional rendering (`&&` and ternaries), passing state & handlers to child components, lifting state up.

### What to Focus On (UX Engineer Lens)
- Controlled inputs (`value={query} onChange={(e) => setQuery(e.target.value)}`).
- Clean conditional rendering for switching active Handoff Panel tabs and showing toast/error states.

### What to Skip or Skim
- Skip setting up external Anthropic/HuggingFace API keys inside Scrimba's Chef Claude demo—focus on the React state, forms, and conditional rendering mechanics.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench/src/components/handoff/HandoffPanel.jsx`
- `spec-bench/src/components/handoff/PropsPlayground.jsx`
- `spec-bench/src/components/handoff/CodeSnippetPanel.jsx`
- `spec-bench/src/components/ui/Input.jsx`

### Engineering & UX Requirements
- [ ] Build `HandoffPanel.jsx` managing `activeTab` (`'props' | 'tokens' | 'apg' | 'code'`) with proper `role='tablist'`, `role='tab'`, `aria-selected`, and roving arrow-key navigation via `onKeyDown`.
- [ ] Add a controlled search input inside `TokenMapTable.jsx` filtering displayed tokens live as the user types.
- [ ] Build `PropsPlayground.jsx` with controlled switches/selects (`variant`, `size`, `disabled`, `hasError`) and lift that demo-prop state to the parent so `InteractiveStage` renders the component with those exact live props.
- [ ] Build `Input.jsx` in `src/components/ui/` supporting controlled `value`, `onChange`, `label`, `helperText`, and `error` (automatically wiring `aria-invalid` and `aria-describedby` using React's `useId()` hook!).
- [ ] Port `formatMarkdownHandoff()` and wire the Top QA Bar's **Copy Handoff Spec** button with a state-driven accessible toast banner.

### UX Engineer Craft Notes
- React's `useId()` hook generates collision-free IDs for `<label htmlFor>` and `aria-describedby` even if you render 5 `<Input />` components on the same page.

---

## Definition of Done (Verification Checklist)

- [ ] Toggling any control in `Props & States` immediately updates the rendered Foundation component on the Interactive Stage.
- [ ] Typing into the Token Map filter updates rows instantly without losing focus on the input.
- [ ] Copying a Handoff Spec triggers the `aria-live='polite'` confirmation toast and auto-dismisses.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "feat(v2): build controlled Handoff tabs, Props Playground, accessible Input, and copy toast"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- react.dev: Sharing State Between Components
- react.dev: Conditional Rendering
- react.dev: useId hook
