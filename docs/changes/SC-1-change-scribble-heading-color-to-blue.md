# Change note: SC-1

## Summary
Change Scribble heading color to blue

## What changed
Updated `.app-shell__title` in `frontend/src/styles/app.css` to use the existing `--brand` blue token.

## Decisions
Used the established brand token (`#2563eb`) rather than introducing a new color. This visual-only change does not need a behavior test.

## How each criterion is met
- The top-level Scribble heading uses the blue brand color via `color: var(--brand)` in `.app-shell__title`.

## How to verify
Run `cd frontend && npm run build`; inspect the app shell title styling in `frontend/src/styles/app.css`.

## Tests
- `cd frontend && npm run build` — passed.
- `cd frontend && npm test` — passed (1 test file, 2 tests).
- Typecheck — included in the build (`tsc -b`), passed.
- Lint — no lint script is configured in the frontend package.

## Docs updated
Added this change note. No user documentation changes are needed for this styling adjustment.

## Open questions
None.
