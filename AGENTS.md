# Vector Siege

A tank combat game that runs in the browser, built with TypeScript, Three.js and Vite. It has no server and no
accounts. `docs/MAINTAINER_GUIDE.md` has the full guide, and `docs/ARCHITECTURE.md` explains the design.

## Commands

Use Node.js 22 or newer, and npm.

```bash
npm ci
npm run dev        # local game with hot reload
npm run check      # types, unit tests, build and the Sites test
npm run test:e2e   # browser tests; needs: npx playwright install chromium
```

Run `npm run check` and `npm run test:e2e` before a pull request. CI runs both.

## Rules

- Game rules live in `src/logic.ts`. Keep it free of Three.js and browser code, so tests can run it alone.
- `src/view.ts` draws the state and never decides it.
- Use the seeded random numbers in game rules, so a failure can be repeated.
- Put rules and edge cases in `src/logic.test.ts`. Use `tests/e2e/` only for what needs a real browser.
- All art and sound is made in code. This is an independent homage: never add names, art, audio or code from
  another game.
- Keep the keyboard controls, visible focus, reduced motion and narrow-screen layout working.
- The game needs no secrets. Don't add any.
- Deploying is a separate step. Ask first, then follow `docs/DEPLOYMENT.md`.

## Changes

Work on a branch and open a pull request against `main`. Don't commit AI tool state, such as new files in
`.claude-flow/` or `.claude/`.
