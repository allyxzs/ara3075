# Contributing to ARA 3075 — Dreamer

Thank you for helping the Dreamer grow the Enchanted Forests.

## Principles
- **Local-first**: no accounts, no tracking, no network calls for core features; data stays in the browser.
- **Trilingual parity (i18n)**: every user-facing string must exist in English, Portuguese (pt-BR) and Spanish (es) with equivalent meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Gentle by design**: dream content is personal; never shame, diagnose or over-interpret.

## Development
1. Open `index.html` directly in a browser — there is no build step.
2. Run the test suite before and after your change:

   ```sh
   node tests/run.mjs
   ```

3. Keep changes small and specific; one theme per commit with a clear message.
4. If you add a prompt, mood or symbol, add it in all three languages and extend `docs/guide.md` and `examples/scenarios.md`.
5. Verify the GitHub Pages build still serves `index.html` from the repository root.

## Pull requests
Describe what changed, which languages were touched, and paste the output of `node tests/run.mjs`. Screenshots in EN/PT/ES are welcome for interface changes.

## Contribuindo (PT)
Mantenha o projeto local-first, garanta paridade trilíngue (EN/PT/ES) em todo texto visível e rode `node tests/run.mjs` antes de enviar.

## Contribuir (ES)
Mantén el proyecto local-first, garantiza la paridad trilingüe (EN/PT/ES) en todo texto visible y ejecuta `node tests/run.mjs` antes de enviar.
