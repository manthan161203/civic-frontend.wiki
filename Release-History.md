# Release history

Each release is a pull request from `development` into `production`, then a `vX.Y.Z` tag that
builds and deploys the admin console and web app images (see [Build and Release](Build-and-Release)).
Newest first.

| Tag | Date | Summary |
|---|---|---|
| `v1.2.0` | 2026-12-11 | Build 6 fixes and the mobile app in Gujarati and Hindi: every screen translated, an i18n check that fails on untranslated text, admin and mobile fixes from a full test run, and website Terms, robots, sitemap and share image (#96 to #108, released in #109) |
| `v1.1.3` | 2026-12-11 | Android fixes: release builds no longer crash on launch, issue lists work on Hermes, the status bar no longer overlaps sign-in, and long ward lists get a search box (#93, #94, released in #95) |
| `v1.1.2` | 2026-12-10 | A child safety standards page on the website, linked from every footer (#91, released in #92) |
| `v1.1.1` | 2026-12-10 | Ready for Google Play: the permanent package names, trimmed Android permissions, and the website's privacy and delete-account pages (#89, released in #90) |
| `v1.1.0` | 2026-12-10 | Civic Seva 2.0, one design across the homepage, admin console and mobile app: new tokens, Inter, Lucide icons, light by default, a new app icon and splash (#87, released in #88) |
| `v1.0.0` | 2026-12-10 | First tagged release: both apps fully on the backend's `/api/v1`, cookie sign-in for the console, tag-based release images, the public website with a contact form, and the `development` / `production` branch model (everything up to #85, released in #86) |

## What led up to v1.0.0

The work before the first tag happened between 2026-12-03 and 2026-12-10, in roughly this order:

| Stage | Pull requests | What changed |
|---|---|---|
| Tooling | #1 to #5 | npm workspaces with one lockfile, the Makefile, TypeScript config, CI, and the first round of crash and safety fixes |
| Shared packages | #6, #7, #25, #34 | `@civic/domain`, `@civic/api-client`, `@civic/ui-tokens`, shared labels and dates |
| Moving to `/api/v1` | #9 to #16, #39, #40, #69 to #76 | Locations, auth, profile, issues, feedback, admin domains and mobile domains, one by one, until neither app called a legacy path |
| Platform upgrades | #19, #22, #23 | Node 24, Expo SDK 54 to 58, React 19.3, Next 16.5 |
| Redesign | #21, #27 to #33, #41 to #45 | The first design brief, the console's grouped sidebar, dark mode, motion and command palette, and redesigned mobile screens |
| Reliability | #24, #46, #47, #55, #61, #64, #67, #68 | Idempotency keys, Google Maps with a MapLibre fallback, real FCM push tokens, error reporting without personal data, cookie sign-in and security headers |
| Production | #59, #82 to #85 | Google sign-in, production builds, release images, the public website and protected branches |

Pull requests titled `chore(api-types)` or "regenerate api types" only refresh
`packages/api-types` after a backend change.

The README's "Status and recent changes" table has one line per merged pull request.

## Seeing what is in a release

```bash
git log --oneline --merges v1.1.3..v1.2.0    # pull requests merged between two tags
```

The same comparison is on GitHub under the repository's tags.

---

Details in the repo:
[README.md](https://github.com/manthan161203/civic-frontend/blob/development/README.md),
[.github/workflows/release.yml](https://github.com/manthan161203/civic-frontend/blob/development/.github/workflows/release.yml)
