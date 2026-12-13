# Contributing

## Branches and pull requests

- Branch off `development`. Name the branch after the kind of change: `feat/...`, `fix/...`,
  `chore/...`, `docs/...`, `build/...`, `refactor/...`.
- Keep each pull request small and about one thing. No unrelated refactors or reformatting.
- Run `make check` before opening a pull request. It runs everything CI runs.
- Open the pull request into `development`. It merges when CI passes.
- **Never push to `development` or `production` directly.** Both are protected: pull requests
  only, CI must pass, no force-push, no deletion. `production` changes only through a release pull
  request (see [Build and Release](Build-and-Release)).

## Commit messages

Use [Conventional Commits](https://www.conventionalcommits.org/) for subjects, optionally with a
scope:

| Type | For |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `docs` | Documentation only |
| `test` | Tests only |
| `build` | Build system, dependencies, Docker, EAS |
| `ci` | CI workflows |
| `chore` | Maintenance, such as regenerated API types |
| `perf` | A performance improvement |

```
fix(mobile): stop Android release builds crashing on launch

- add R8 keep rules for WorkManager and Room
- document why in app.config.js
```

The body is a short bullet list. Commits stay small.

## The README status line

**Every branch updates the README files** so a reader understands the repo as it is after the
merge:

- Fix any section of the root `README.md`, `admin/README.md` or `mobile/README.md` that the change
  makes wrong (commands, settings, folders).
- Add **one line** for the branch to the top of the root README's "Status and recent changes"
  table: the PR number, the branch name, and what changed. For example:

```
| #110 | `fix/report-voice-note` | The report's voice note survives going back a step |
```

A pull request without its README line is not finished.

## Code rules worth knowing

- New code goes in `src/features/<domain>/` in each app, in TypeScript. Route files only render a
  screen.
- Every API call goes through `@civic/api-client`; show errors with `getErrorMessage`.
- Every colour, size and duration comes from `@civic/ui-tokens`; no hex literals, no literal
  milliseconds. A new value goes into the package first.
- Every text a mobile user sees goes through `t()`, with a key in English, Gujarati and Hindi.
- Never edit generated files in `packages/api-types/src`; run `make api-types`.
- Client code reads only `NEXT_PUBLIC_*` and `EXPO_PUBLIC_*` values, never a secret. Never commit
  `.env`, `.env.local` or credentials.
- Never retry a non-idempotent request unless it carries an idempotency key.
- No `console.log`; use the app's logger. No empty `catch {}`.
- Names say what a thing is, in full words: `timeoutMs`, `radiusKm`, `isActive`. Hooks start with
  `use`.
- When something is removed, remove everything only it used in the same change: screens,
  components, API functions, query keys, env keys, tests and doc references.
- Ask before adding a dependency, changing a shared package, changing app config
  (`app.config.js`, `eas.json`, `next.config.mjs`, `metro.config.js`) or adding a top-level folder.
- Every bug fix ships with a test or a lint rule that would have caught it.

Markdown docs in the repo are named in UPPER-KEBAB-CASE (`docs/DESIGN-SYSTEM.md`).

---

Details in the repo:
[README.md](https://github.com/manthan161203/civic-frontend/blob/development/README.md),
[admin/README.md](https://github.com/manthan161203/civic-frontend/blob/development/admin/README.md),
[mobile/README.md](https://github.com/manthan161203/civic-frontend/blob/development/mobile/README.md)
