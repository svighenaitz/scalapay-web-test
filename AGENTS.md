# AGENTS.md

## Cursor Cloud specific instructions

This is a single Next.js 15 (React 19, TypeScript) app — a multi-step Italian-language signup form (`scalapay-form-test`). Yarn (v1) is the package manager (`yarn.lock`); Node 22 is used here.

Standard scripts live in `package.json` (`yarn dev`, `yarn build`, `yarn start`, `yarn test`, `yarn lint`, `yarn cy:run`). Dev server runs on `http://localhost:3000` (uses Turbopack). The flow starts at `/` → "START FILLING FORM" → `/form?step=1`.

Non-obvious gotchas:
- The tax code (codice fiscale) field has a mock async backend validator in `validation/validate.ts` that only accepts the exact value `ABCDEF85S14F112Y`. Use this to pass the account step.
- The birth-date picker only allows ages 18–120 (dates older than 18 years ago).
- `yarn test` (Jest): `__tests__/AccountStep.test.tsx` is currently broken at the repo state — it mocks `../components/useFormFieldChange`, but the hook actually lives at `hooks/useFormFieldChange.ts`, so that suite fails to run. This is a pre-existing test bug, not an environment issue; the other suites pass.
- Cypress (`yarn cy:run`) requires system libraries (e.g. libgtk, libnss3, libasound2) and a display to run the Electron browser; it is not needed for normal dev/test.
