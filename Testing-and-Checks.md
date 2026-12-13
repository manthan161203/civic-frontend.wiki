# Testing and checks

Every check is a `make` target, and CI calls the same targets a developer runs locally, so the two
cannot drift. Run `make check` before opening a pull request; it runs everything CI runs, one step
at a time.

## The checks

| Target | What it checks |
|---|---|
| `make lint` | ESLint in both apps. Both always run, so one report shows every finding |
| `make typecheck` | `tsc --noEmit` in the console, the app and all four packages |
| `make i18n-check` | Mobile translations: key parity across English, Gujarati and Hindi, matching `{params}`, and no untranslated literal text (see [Translations](Translations)) |
| `make tokens-check` | `admin/app/tokens.css` matches `packages/ui-tokens` |
| `make test` | The admin Jest suite |
| `make build-admin` | A production Next.js build of the console |
| `make build-mobile-web` | An Expo web export of the mobile app into `mobile/dist` |
| `make api-types-check` | `packages/api-types` matches a backend checkout |

## Lint

- Both ESLint configs turn on `no-undef` and `react/jsx-no-undef`. The mobile config also turns
  on `import/default`. Never switch these off to make lint pass.
- The mobile config refuses `href: null` on routes in `app/`. Hidden tabs use
  `HIDDEN_TAB_OPTIONS` instead, because a redirect to a route with `href: null` froze sign-in on
  the web.
- A few React Compiler rules warn rather than fail in mobile until the screens they flag are
  rewritten.

## Type checking

Both apps are moving from JavaScript to TypeScript one feature folder at a time. Every
`tsconfig.json` is strict, with `allowJs` until the migration ends. The four packages are
TypeScript already. `@civic/api-types` includes compile-time tests (`__typetest__.ts`) whose
assertion is that `tsc` passes.

## Tests

- **Admin:** Jest with jsdom (`admin/jest.config.js`), tests in `admin/__tests__/`, grouped by
  area (issues, workers, map, layout, ui, ...). The shared packages are tested here too:
  `api-client`, `domain` and `ui-tokens`.
- **Live API tests** against a running backend are opt-in: set `RUN_LIVE_API_TESTS=1`.
- **Mobile** has no unit test runner yet. It is covered by ESLint, `tsc`, the i18n check and the
  web export build.

```bash
make test                                   # the admin suite
npm run test:watch --workspace admin        # watch mode
npm run test:coverage --workspace admin     # with coverage
```

Every bug fix ships with a test or a lint rule that would have caught it.

## Builds as smoke tests

`make build-admin` and `make build-mobile-web` produce real production builds. They catch import
errors, server/client boundary mistakes in Next, and anything that only fails when bundled. Both
copy the MapLibre worker first (`scripts/copy-maplibre-worker.mjs`).

## Checking UI changes

UI changes are checked in a browser before they count as done: the console at
`http://localhost:3000` and the mobile web build at `http://localhost:8081` in Chrome's device
mode, with no console errors, in light and dark, and with reduced motion on. Release builds of
the mobile app also go through `mobile/DEVICE-CHECKLIST.md` on a real device.

## CI

`.github/workflows/ci.yml` runs on every push and pull request to `development` and `production`.
A newer run on the same branch cancels the older one.

| Job | Steps |
|---|---|
| Lint and types | `make install`, `make lint`, `make i18n-check`, `make typecheck`, `make tokens-check` |
| Admin tests | `make install`, `make test` |
| Builds (admin, mobile web) | `make install`, `make build-admin`, `make build-mobile-web` |
| API types match the backend | Checks out civic-backend `development`, installs it with uv, runs `make api-types-check` |

Both branches are protected: a pull request merges only when CI passes. Dependabot keeps the
GitHub Actions used by the workflows up to date.

---

Details in the repo:
[Makefile](https://github.com/manthan161203/civic-frontend/blob/development/Makefile),
[.github/workflows/ci.yml](https://github.com/manthan161203/civic-frontend/blob/development/.github/workflows/ci.yml),
[admin/jest.config.js](https://github.com/manthan161203/civic-frontend/blob/development/admin/jest.config.js),
[mobile/eslint.config.js](https://github.com/manthan161203/civic-frontend/blob/development/mobile/eslint.config.js)
