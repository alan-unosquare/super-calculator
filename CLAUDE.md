# Super Calculator

## Project overview
A beginner-friendly Angular calculator built for teaching purposes. It supports
the standard operations (+, −, ×, ÷), percent, sign toggle, and a light/dark
theme switch. The codebase is intentionally small (a single root component) so
students can focus on Angular fundamentals: component state, event binding,
and unit testing.

## Tech stack
- Angular 19 (standalone components, no NgModules)
- TypeScript 5.7
- Karma + Jasmine for unit tests

## How to run
- Install: `npm install`
- Dev server: `npm start` → http://localhost:4200
- Tests: `npx ng test --watch=false --browsers=ChromeHeadless`
  (there is no `test` script in `package.json` yet — Karma must be run via `ng test` directly,
  or add a `"test": "ng test"` script)

## Project structure
- `src/app/app.component.ts` — all calculator logic and state (display, operands, operator, theme)
- `src/app/app.component.html` — template with the button grid
- `src/app/app.component.css` — styles, including the light/dark theme rules
- `src/app/app.component.spec.ts` — unit tests (Karma + Jasmine)
- `requirements.md` — workshop exercise instructions for this repo

## Exercises
This branch (`parte-3`, built on `parte-2` and `parte-1`) has all workshop exercises completed:
- **Part 1** — `pressToggleSign()`, `pressPercent()`, and `toggleTheme()` (+ light mode CSS) are implemented in `app.component.ts` / `app.component.css`.
- **Part 2** — all 12 previously-pending unit tests in `app.component.spec.ts` are written and passing.

If you land on a branch/commit where these are still `TODO` or `pending(...)`, treat them as intentional student placeholders, not bugs — see `requirements.md` for the exact expected behavior.

## Coding conventions
- No comments beyond what clarifies non-obvious behavior (this repo favors verbose teaching comments in the starter files, but new code should stay terse).
- Follow the existing test pattern in `app.component.spec.ts`: `component.pressX(...)` calls, then `fixture.detectChanges()`, then assert on `fixture.nativeElement.querySelector('.display__value')`.
- Keep all calculator logic in `AppComponent` — this is a single-component teaching app, don't introduce services/modules unless the app's scope grows.
