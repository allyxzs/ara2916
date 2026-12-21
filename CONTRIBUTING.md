# Contributing to ARA 2916 — Organizer

Thank you for helping the Organizer give everything a clear home. This is a local-first, trilingual (EN/PT/ES) Organization agent: a single `index.html` page with no build step, account or network dependency.

## Ground rules
- **Local-first:** inventories, locations and household details stay on the device. No trackers, analytics, remote fonts, CDNs or uploads.
- **i18n parity:** every user-facing string exists in English, Português (PT-BR) and Español with the same meaning; keep the three READMEs in step.
- **Organizer focus:** zones, sorting piles, labels, inventories, paper/digital filing and reset routines. Advice must be concrete and finishable in one sitting.
- **Accessibility:** labels, focus order, contrast and touch targets work for everyone in the household.

## Making a change
1. Edit `index.html` or the docs directly; nothing to install or build.
2. Walk the full flow in EN, PT and ES in a browser.
3. Run the checks:

   ```sh
   node tests/run.mjs
   ```

4. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
5. Add a line to `CHANGELOG.md` under Unreleased.

## Pull requests
- One topic per pull request, clear title (for example `Add donation-date reminder in PT/ES`).
- Say what a household can now organise that it could not before, and note the `node tests/run.mjs` result.
- CI (`.github/workflows/ci.yml`) runs the same command; Pages deploys `main` via `.github/workflows/pages.yml`.

## Português
Mantenha local-first (dados no aparelho, sem rastreadores nem rede), paridade i18n EN/PT/ES e o foco do Organizador: zonas, triagem, rótulos, inventários, arquivo de papel/digital e rotinas de reset. Abra a página nos três idiomas e rode `node tests/run.mjs` antes de enviar.

## Español
Mantén local-first (datos en el dispositivo, sin rastreadores ni red), paridad i18n EN/PT/ES y el foco del Organizador: zonas, clasificación, etiquetas, inventarios, archivo de papel/digital y rutinas de reinicio. Abre la página en los tres idiomas y ejecuta `node tests/run.mjs` antes de enviar.
