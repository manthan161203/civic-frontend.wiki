# Repo layout

The repository is one npm workspace with a single `package-lock.json` at the root. The workspace
members are the two apps and every folder under `packages/`.

```
civic-frontend/
├── admin/               Next.js admin console
├── mobile/              Expo app for citizens and workers (Android, iOS, web)
│   └── website/         the public static website
├── packages/
│   ├── api-client/      @civic/api-client: the one HTTP client
│   ├── api-types/       @civic/api-types: types generated from the backend
│   ├── domain/          @civic/domain: shared labels, dates, locations
│   └── ui-tokens/       @civic/ui-tokens: design tokens
├── scripts/             small build helpers shared by both apps
├── docs/                design system, icons and other notes
├── .github/workflows/   CI and Release
├── Makefile             every common task (run `make help`)
└── package.json         workspace definition, Node >= 24.3
```

## admin/

The web console for super, district, taluka and ward admins.

| Path | What it holds |
|---|---|
| `app/` | One folder per page (`app/dashboard/<page>/`), plus `login/` and `change-password/` |
| `src/features/<domain>/` | API calls and query hooks per domain (`adminIssues`, `adminWorkers`, `adminPeople`, `adminComms`, `adminOversight`, `insights`, `map`, `notifications`, ...) |
| `src/api/` | The configured HTTP client, role checks (`permissions.js`), query keys |
| `src/components/` | UI primitives (`ui/`), the map wrapper (`map/`), the sidebar, header and command palette (`layout/`) |
| `src/lib/`, `src/store/` | Logger, theme, chart colours, motion, toasts; zustand stores |
| `__tests__/` | The Jest suite, including tests for the shared packages |

## mobile/

The Expo app. Routes are files under `app/` (expo-router); everything else lives in `src/`.

| Path | What it holds |
|---|---|
| `app/(auth)/` | Sign-in, register, code entry, Aadhaar, forgot, reset and change password |
| `app/(citizen)/` | Citizen tabs and screens (home, map, report, rewards, profile, ...) |
| `app/(worker)/` | Worker tabs and screens (today, tasks, map, stats, shifts, history, ...) |
| `app/issue/[id]`, `app/task/[id]` | The issue screen and the worker's task screen |
| `src/features/<domain>/` | API calls, hooks and components per domain (`issues`, `workers`, `notifications`, `rewards`, `sync`, ...) |
| `src/api/` | The configured HTTP client, secure token storage, network status and the offline queue |
| `src/components/ui/` | The Civic Seva 2.0 primitives |
| `src/i18n/` | The in-house translation module and the dictionaries |
| `src/theme/` | `useTheme()` over the design tokens, and font loading |
| `website/` | The public website (see [Website](Website)) |

## packages/

| Package | Purpose |
|---|---|
| `@civic/api-client` | Creates the axios-based client both apps use: tokens or cookies, refresh, retries, idempotency keys, envelope unwrap, `ApiError` |
| `@civic/api-types` | TypeScript types and a role map generated from the backend's OpenAPI document and source |
| `@civic/domain` | Roles, issue types, statuses and priorities with their labels in three languages; dates; phone formatting; location helpers; `getImageUrl` |
| `@civic/ui-tokens` | Colours (light and dark), type, space, radius, elevation and motion; generates the console's `tokens.css` |

See [API Types and Client](API-Types-and-Client) and [Design System](Design-System).

## scripts/

`copy-maplibre-worker.mjs` copies the MapLibre web worker into an app's `public/` folder. The apps
run it automatically before their dev server and their builds.

## How the parts depend on each other

```
admin ─┬─> @civic/api-client ──> (axios)
       ├─> @civic/api-types
       ├─> @civic/domain
       └─> @civic/ui-tokens  (as generated Tailwind classes in admin/app/tokens.css)

mobile ┬─> @civic/api-client
       ├─> @civic/api-types
       ├─> @civic/domain
       └─> @civic/ui-tokens  (through useTheme())

both apps ──HTTP──> civic-backend /api/v1
```

- The packages never depend on the apps, and the two apps never import from each other.
- A value both apps need (a label, a date format, a colour) has exactly one home in `packages/`.
- Both apps pin React to the exact version the Expo SDK needs, and the workspace holds a single
  copy of React. React is upgraded only together with Expo.
- Add a dependency to one app with `npm install <name> --workspace admin` (or `mobile`), from the
  root, never inside an app folder on its own.

---

Details in the repo:
[package.json](https://github.com/manthan161203/civic-frontend/blob/development/package.json),
[admin/README.md](https://github.com/manthan161203/civic-frontend/blob/development/admin/README.md),
[mobile/README.md](https://github.com/manthan161203/civic-frontend/blob/development/mobile/README.md),
[packages/](https://github.com/manthan161203/civic-frontend/tree/development/packages)
