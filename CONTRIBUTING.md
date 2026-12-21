# Contributing to ARA 2681 — Meteorologist · Soils

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Principles
- **Local-first:** works offline from `index.html`, no build, server, account, trackers or remote fonts.
- **i18n parity:** every string in EN, PT and ES with matching keys; one locale alone is incomplete.
- **Specific, real content:** tie weather to observable soil behaviour — infiltration, runoff, crusting, frost heave, drying depth.
- **Safety:** observation support only; official forecasts and local agronomy stay authoritative.

## Workflow
1. Edit `index.html`, READMEs, `docs/guide.md` or `examples/scenarios.md`.
2. Keep EN/PT/ES in parity: same structure and facts, natural wording.
3. Run tests before committing:

   ```bash
   node tests/run.mjs
   ```

4. All checks pass: files, trilingual markers, banner, workflows.
5. Small descriptive commits, one concern each.

## Meteorologist notes
State rainfall amount and intensity, antecedent moisture and texture when adding guidance; a storm on sand and a storm on clay are different events for soil.

## Pull requests
Explain changes, locales touched, and paste the `node tests/run.mjs` result.
