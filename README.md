# Spec Bench — 6-Week UX Engineer Curriculum & Daily Build Specs

A 36-day (4 hrs/day, Mon–Sat, Sundays off) hands-on curriculum that takes you from blank-file HTML/CSS to shipping **Spec Bench** — a Figma-to-Code Component Spec & Accessibility Handoff Workbench powered by React, TypeScript, Tailwind CSS v4, `@base-ui/react`, Storybook, Style Dictionary (W3C DTCG), Motion, Vitest/axe-core, GitHub Actions CI, and GitHub Pages CD (`ericarieldelapaz.tech/spec-bench`).

> **REMINDER:** Turn OFF AI in VS Code (`.vscode/settings.json`), push to GitHub at the end of every day (and stop your Codespace if using one), and check in with Gemini after completing each week!

## Weekly Check-In & Workflow Rules

1. **Unzip & Open:** Keep `spec-bench-curriculum/` outside your code repos (e.g., as a sibling folder) so study checklists don't clutter GitHub.
2. **Disable AI Per Workspace:** Add `.vscode/settings.json` with `chat.disableAIFeatures: true` and `editor.inlineSuggest.enabled: false` inside both `spec-bench-v1/` and `spec-bench/`.
3. **Local VS Code vs. GitHub Codespaces:** Either works! If you use **Codespaces**, use a **2-core machine**, only open it for your ~2-hour Build Block, **still run `git add .` / `git commit` / `git push` every day**, and **Stop Codespace** right after pushing so you stay comfortably under the free 180 core-hours/month student allowance.
4. **Custom Domain Subpath (`ericarieldelapaz.tech/spec-bench`):** Always use relative paths (`./styles/...`, `./storybook/index.html`) in V1 & V2, and set `base: '/spec-bench/'` in `vite.config.js` / `vite.config.ts` starting Week 3.
5. **End-of-Week Check-In:** Every Saturday (Days 6, 12, 18, 24, 30, 36), push your code and message Gemini that you completed that week for a review and next-week prep.


## Master 36-Day Index

| Day | Focus | File Pathway |
| :--- | :--- | :--- |
| **HTML/CSS Day 1** | Semantic Studio Shell & Root Design Tokens | `spec-bench-curriculum/week-01/day-01-html-css-shell-and-tokens.md` |
| **HTML/CSS Day 2** | Flexbox Studio Bars & Foundation Components | `spec-bench-curriculum/week-01/day-02-html-css-flexbox-and-foundations.md` |
| **HTML/CSS Day 3** | CSS Grid Layout, Interactive States, Token Table & Dark Mode Tokens | `spec-bench-curriculum/week-01/day-03-html-css-grid-states-and-dark-tokens.md` |
| **JavaScript Day 1** | Variables, Functions & Wiring the Top QA Bar Controls | `spec-bench-curriculum/week-01/day-04-js-basics-and-qa-bar-controls.md` |
| **JavaScript Day 2** | Arrays, Objects & Data-Driven Component Spec Switching | `spec-bench-curriculum/week-01/day-05-js-data-structures-and-component-switching.md` |
| **JavaScript Day 3** | addEventListener, Dynamic Table Rendering & localStorage Persistence | `spec-bench-curriculum/week-01/day-06-js-events-dom-rendering-and-localstorage.md` |
| **JavaScript Day 4** | Live Keyboard & ARIA Telemetry HUD + Vanilla Dialog Focus Trap | `spec-bench-curriculum/week-02/day-07-js-keyboard-telemetry-hud-and-dialog.md` |
| **DevTools & Debugging Day 5** | Chrome DevTools Breakpoints, Call Stack & Accessibility Tree Audits | `spec-bench-curriculum/week-02/day-08-chrome-devtools-debugging-and-a11y-tree.md` |
| **Modern JS Day 6** | React-Ready Modern JS Syntax & ES Modules Refactor | `spec-bench-curriculum/week-02/day-09-modern-js-bridge-es-modules.md` |
| **Modern JS Day 7** | Array Methods (.map/.filter), Async/Await & One-Click Markdown Spec Export | `spec-bench-curriculum/week-02/day-10-modern-js-array-methods-and-clipboard-export.md` |
| **Vanilla V1 Solo Day 8** | Solo Build: Complete All 4 Handoff Tabs & Interactive Component Demos | `spec-bench-curriculum/week-02/day-11-vanilla-v1-solo-build.md` |
| **Vanilla V1 Ship Day 9** | Keyboard-Only QA Pass & Ship Spec Bench V1 to GitHub Pages | `spec-bench-curriculum/week-02/day-12-vanilla-v1-qa-and-github-pages-ship.md` |
| **React Day 1** | Vite Scaffold, JSX & Composable Studio Shell | `spec-bench-curriculum/week-03/day-13-react-static-shell-and-vite.md` |
| **React Day 2** | Data-Driven React: Props, `.map()` Lists & Reusable Spec Tables | `spec-bench-curriculum/week-03/day-14-react-props-and-data-driven-ui.md` |
| **React Day 3** | React State (Part 1): `useState`, Toggles & Interactive Stage Modes | `spec-bench-curriculum/week-03/day-15-react-state-part-1.md` |
| **React Day 4** | React State (Part 2): Controlled Inputs, Conditional Rendering & Handoff Tabs | `spec-bench-curriculum/week-03/day-16-react-state-part-2-forms-and-lifting-state.md` |
| **React Day 5** | Side Effects (`useEffect`), Cleanup Functions & Custom Telemetry Hook | `spec-bench-curriculum/week-03/day-17-react-side-effects-and-telemetry-hook.md` |
| **React Day 6** | `useRef` Focus Management, Accessibility Capstone & Ship React V2 | `spec-bench-curriculum/week-03/day-18-react-refs-focus-and-v2-capstone.md` |
| **TypeScript Day 1** | TypeScript Setup, Interfaces, Literal Types & Spec Schema | `spec-bench-curriculum/week-04/day-19-typescript-fundamentals-part-1.md` |
| **TypeScript Day 2** | Type Narrowing, Utility Types, Generics & Typed Data/Hooks | `spec-bench-curriculum/week-04/day-20-typescript-narrowing-generics-and-utils.md` |
| **TypeScript in React Day 3** | Typing React Props, State & Events across the Studio Shell | `spec-bench-curriculum/week-04/day-21-typescript-in-react-shell-migration.md` |
| **TypeScript UI Day 4** | Design-System-Grade Typed UI Primitives (`ComponentPropsWithoutRef`) | `spec-bench-curriculum/week-04/day-22-typed-foundation-ui-primitives.md` |
| **TypeScript Stage Day 5** | Migrate Interactive Stage, Demos & Props Playground to Strict TSX | `spec-bench-curriculum/week-04/day-23-typed-stage-and-playground.md` |
| **TypeScript Ship Day 6** | Strict Type Audit (Zero `any`), Strict Flags & V3 Checkpoint | `spec-bench-curriculum/week-04/day-24-strict-ts-audit-and-v3-milestone.md` |
| **Tailwind CSS Day 1** | Tailwind CSS v4 Setup & Token-Locked `@theme inline` Bridge | `spec-bench-curriculum/week-05/day-25-tailwind-v4-and-theme-tokens.md` |
| **Tailwind Variants Day 2** | Component Variant APIs (`cva` + `tailwind-merge`), Foundations & X-Ray Polish | `spec-bench-curriculum/week-05/day-26-tailwind-cva-variants-and-xray-polish.md` |
| **Base UI Day 3** | Headless Primitives with `@base-ui/react`: Switch, Tabs & Select | `spec-bench-curriculum/week-05/day-27-base-ui-switch-tabs-select.md` |
| **Base UI Overlays Day 4** | Headless Overlays with `@base-ui/react`: Dialog & Drawer | `spec-bench-curriculum/week-05/day-28-base-ui-dialog-and-drawer.md` |
| **Storybook Day 5** | Storybook Setup, Theme Toolbar Decorator & Foundation Stories in TS | `spec-bench-curriculum/week-05/day-29-storybook-setup-and-foundation-stories.md` |
| **Storybook A11y Day 6** | Composed Base UI Stories, Interactive `play` Functions & A11y Addon | `spec-bench-curriculum/week-05/day-30-storybook-composed-stories-and-a11y-addon.md` |
| **Token Pipeline Day 1** | Figma W3C DTCG JSON -> Style Dictionary Automated Token Build | `spec-bench-curriculum/week-06/day-31-figma-dtcg-tokens-and-style-dictionary.md` |
| **Motion Day 2** | Micro-Interactions with `motion/react` & `prefers-reduced-motion` | `spec-bench-curriculum/week-06/day-32-motion-and-reduced-motion-craft.md` |
| **Testing Day 3** | Automated Browser Component & WCAG Tests (`@storybook/addon-vitest`) | `spec-bench-curriculum/week-06/day-33-vitest-automated-storybook-a11y-tests.md` |
| **CI/CD Day 4** | Continuous Integration Pipeline with GitHub Actions | `spec-bench-curriculum/week-06/day-34-github-actions-ci-pipeline.md` |
| **CI/CD Deploy Day 5** | Continuous Deployment: Live Spec Bench + Storybook at `ericarieldelapaz.tech/spec-bench` | `spec-bench-curriculum/week-06/day-35-cd-github-pages-and-storybook-deploy.md` |
| **Final QA & Docs Day 6** | Final Design Engineer Audit, Architecture README & Phase 2 / Portfolio Prep | `spec-bench-curriculum/week-06/day-36-final-qa-architecture-docs-and-launch-prep.md` |
