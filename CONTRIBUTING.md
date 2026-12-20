# Contributing to ARA 2762 · Wildlife Chronicler · Penguins

Thank you for helping improve this local-first, trilingual (EN/PT/ES) penguin chronicling agent.

## Principles
- **Local-first:** `index.html` works offline, no build, account, tracking, or external requests.
- **i18n parity:** all user-facing text in English, Português (pt-BR), and Español.
- **Accuracy:** separate observation from interpretation; cite sources; generalise sensitive locations.

## Before submitting
1. Open `index.html` locally in all three languages.
2. Run:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small; update `CHANGELOG.md` for user-visible changes.
4. Add no dependencies, analytics, or network calls without discussion.

## Issues
Include browser, language, reproduction steps, and expected versus actual behaviour.
