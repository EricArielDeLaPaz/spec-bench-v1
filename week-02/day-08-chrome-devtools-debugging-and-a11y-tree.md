> **REMINDER:** Keep AI OFF in VS Code (`.vscode/settings.json`) | Use relative paths (`./...`) | Run the Git Save & Push snippet at the end of today (and stop Codespace if using one).

# DevTools & Debugging Day 5 — Chrome DevTools Breakpoints, Call Stack & Accessibility Tree Audits

> **Track:** Week 2 | Day 08 of 36  
> **Project Phase:** Build 1 — Vanilla V1 (spec-bench-v1)  
> **Time Budget (4 hrs):** 1h 30m Study / 2h 30m Build  
> **Rule:** Disable AI inline codegen/autocomplete during the Build Block. Use official docs and Chrome DevTools first.

---

## Today's Objective

Stop guessing with random `console.log` statements—master Chrome DevTools breakpoints, watch expressions, and the Accessibility Tree pane to debug UI bugs and verify ARIA output systematically.

---

## Part 1: Study Block

**Primary Resource:** Chrome for Developers Official Docs (Free): https://developer.chrome.com/docs/devtools/javascript

### Target Modules & Lessons
- [ ] Debug JavaScript in Chrome DevTools (45 min) — Setting line-of-code breakpoints, stepping over/into functions, inspecting Scope & Call Stack.
- [ ] Chrome DevTools Accessibility Reference (45 min) — Inspecting the Accessibility Tree, computed ARIA properties, and Contrast Ratio overlays.

### What to Focus On (UX Engineer Lens)
- How to step line-by-line through your `keydown` focus-trap handler while inspecting `event.key` and `document.activeElement`.
- Comparing the DOM Tree vs. the Accessibility Tree in DevTools (this is what screen readers actually see).

### What to Skip or Skim
- Skip Performance flame-graphs and Memory Heap Snapshots for now—focus on Sources (JS debugger), Elements (CSS/Layout), and Accessibility.

---

## Part 2: Spec Bench Build Block (VS Code)

### Files to Create / Update
- `spec-bench-v1/scripts/dialog-demo.js`
- `spec-bench-v1/scripts/telemetry.js`
- `spec-bench-v1/styles/components.css`

### Engineering & UX Requirements
- [ ] Set a breakpoint inside your `keydown` listener in `dialog-demo.js`, trigger `Shift+Tab` on the first modal button, and step through the execution line-by-line to verify wrap-around focus works without off-by-one bugs.
- [ ] Open DevTools -> Elements -> Accessibility pane and inspect both Production Spec and Anti-Pattern Dialogs; confirm the Production Dialog exposes `name: 'Archive Design Token?'`, `role: 'dialog'`, and `modal: true`.
- [ ] Use Chrome DevTools Color Picker contrast checker on every foreground/background pair in both Light Mode and Dark Mode; adjust any token falling below 4.5:1 (text) or 3.0:1 (focus ring / UI borders).
- [ ] Add roving arrow-key navigation (`ArrowRight` / `ArrowLeft` / `Home` / `End`) to the 4 Handoff Panel tabs per W3C ARIA APG Tabs rules and debug it with breakpoints.
- [ ] Verify keyboard focus behavior when switching components in the Left Rail—ensure focus never gets stranded on a removed/hidden DOM node.

### UX Engineer Craft Notes
- Reading error stack traces slowly from top to bottom (file name -> line number -> exact TypeError message) is a core senior skill. Practice reading the full error before touching your code.

---

## Definition of Done (Verification Checklist)

- [ ] You can set a breakpoint, inspect a variable in Scope, and step through a function in Chrome DevTools without `console.log`.
- [ ] ArrowLeft / ArrowRight navigates smoothly across the 4 Handoff Panel tabs.
- [ ] Every Light and Dark mode text token passes WCAG 2.2 AA contrast in DevTools.

---

## Save & Push Today's Progress to GitHub (Final 10 Minutes)

```bash
# 1. Check what changed today
git status

# 2. Stage all changes and commit
git add .
git commit -m "fix(v1): add roving arrow-key tab navigation and resolve DevTools a11y/contrast findings"

# 3. Push today's progress to GitHub (works in Local VS Code & Codespaces)
git push
```
*(If using Codespaces, stop your Codespace right after `git push` so you don't burn free core-hours.)*

## Official Docs Quick-Lookup (Don't Memorize — Look It Up)

- Chrome DevTools: Pause code with breakpoints
- Chrome DevTools: Accessibility features reference
- W3C ARIA APG: Tabs Pattern
