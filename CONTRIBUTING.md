# Contributing to ARA 2607 — Earth Cartographer · Volcanoes

Thanks for helping improve this local-first, trilingual (EN/PT/ES) volcano cartography agent.

## Principles
- **Local-first:** `index.html` works offline with no account, server, tracking, or external assets.
- **i18n parity:** all user-visible strings, legends, and place-name guidance exist in English, Portuguese (pt-BR), and Spanish.
- **Honest maps:** date every layer, cite sources, show uncertainty as bands rather than false hard boundaries, and defer to official hazard maps.
- **Specific content:** crater/caldera rims, lava-flow ages, lahar drainages, and evacuation-route guidance stay concrete for the Earth Cartographer role and Volcanoes theme.

## Before you commit
1. Open `index.html` and switch through EN / PT / ES.
2. Run:

   ```bash
   node tests/run.mjs
   ```

   CI runs the same command on push and pull requests.
3. Keep `docs/guide.md` and `examples/scenarios.md` in three-language parity.

## Commits and issues
Short imperative messages, focused commits, `CHANGELOG.md` for user-visible changes, and test results in pull requests. Issues should include map area, language, browser, and reproduction steps; flag safety-critical map errors in the title.
