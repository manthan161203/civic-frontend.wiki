# Admin console

The admin console (`admin/`) is the web app where admins manage issues, workers, citizens, other
admins, announcements and the location hierarchy. It is built with Next.js 16 (App Router),
React 19, TanStack Query, zustand and Tailwind CSS v4. In production it is served at
`admin.civicseva.tech`.

## Signing in

| Method | Notes |
|---|---|
| One-time code | The admin enters their phone number and gets a 6-digit code. The screen says where the code went: by text, or to the account's masked email while the backend sends codes by email |
| Google | Google's own button. The console sends `create_account: false`, so only an existing admin account gets in |

An admin the backend marks as having to change their password is sent to **Change password**
first.

### Cookie sessions and CSRF

The console keeps no token in JavaScript. It signs in with the backend's **httpOnly cookies**:

1. Every request carries `X-Auth-Mode: cookie`, so the backend sets and reads session cookies
   instead of returning bearer tokens.
2. The backend also sets a readable `civic_csrf` cookie. On every write (POST, PUT, PATCH,
   DELETE) the client echoes its value in the `X-CSRF-Token` header; the backend refuses a
   cookie-authenticated write without it.
3. A 401 triggers one shared refresh call; only a failed refresh ends the session.

The backend's `CORS_ORIGINS` must list the console's origin. `NEXT_PUBLIC_AUTH_MODE=bearer` falls
back to bearer tokens in `localStorage`, for debugging only.

### Security headers

`admin/next.config.mjs` sends a Content Security Policy that lists only the hosts the console
actually uses (the API, the image CDN, the map style host, Google sign-in, and Google Maps when a
key is set), plus frame, nosniff, referrer and permissions headers, and HSTS in production. A new
third-party host must be added to that policy or the browser blocks it.

## Navigation

The sidebar has seven groups. It folds to icons, remembers collapsed groups per browser, and a
Ctrl/Cmd+K command palette lists the same pages.

| Group | Pages |
|---|---|
| Overview | Dashboard, Live map, Help |
| Issues | All issues, SLA monitor, Blocked tasks, Squads |
| Moderation | Flags, Disputes, Worker complaints, Issue types |
| People | Workers, Citizens, Admins |
| Communication | Notifications, Announcements, Bulk notifications, Messages |
| Insights | Analytics, AI insights, Surveys, Leaderboard |
| Settings | Locations, Geofences, Overrides |

The header has a search box, a Light/Dark switch, an alerts bell, a messages bell and the account
menu. The console opens in light mode.

## Role-limited screens

There are four admin tiers: **Super Admin** (the whole state), **District Admin**, **Taluka Admin**
and **Ward Admin**. Every tier sees only data inside its own area; the backend enforces this, and
the console hides what the backend would refuse. A route guard (`canVisit`) also blocks pages a
tier may not open, so typing the address does not help, and a sidebar group with no visible page
is left out.

| Page | Super | District | Taluka | Ward |
|---|---|---|---|---|
| Overrides | yes | | | |
| Locations, Issue types, Bulk notifications, Geofences | yes | yes | | |
| Admins, Surveys | yes | yes | yes | |
| Everything else (issues, workers, citizens, map, insights, messages, ...) | yes | yes | yes | yes |

Inside a page, individual actions are checked against a role map generated from the backend
(`ENDPOINT_ACCESS` in `@civic/api-types`), so a button appears only when the backend would allow
the call.

## Key features

- **Issues.** A server-paged table with filters, a side sheet for each issue (history, comments,
  photos), duplicates marked, bulk actions with a confirmation, assignment to a worker with
  suggestions, an auto-assign sweep, and a CSV export that keeps the current filters.
- **SLA monitor and blocked tasks.** Issues past their SLA or at risk, compliance by priority, and
  tasks workers have blocked, with a reply.
- **Squads.** Groups of workers assigned to an issue together.
- **Workers.** Invite, edit and deactivate workers, set their ward with a place picker, see the
  worker leaderboard and complaints about workers.
- **People.** Citizens, and (for higher tiers) admin accounts: add, edit, deactivate and
  reactivate, role changes and account deletion.
- **Moderation.** Flags (including ones raised by automatic moderation, badged as such), disputes
  with before and after photos, and custom issue types that can be approved, renamed or removed.
- **Announcements.** Posted only to places inside the admin's area, with a confirmation before
  publishing.
- **Messages.** Admin-to-admin messages, to anyone the backend's recipient list allows.
- **Notifications.** The admin's own inbox and alerts bell.
- **Geofences.** Draw an area on a map with a radius, edit it, send an alert to the people inside,
  and inspect past alerts.
- **Live map.** Issues on a map with a heat layer, a time view and an SOS banner for urgent reports.
- **Insights.** A dashboard with figures and charts, analytics with a PDF export, an AI-written
  insight summary shown after the figures it is based on, survey results with CSV export, and the
  leaderboard.
- **Overrides.** The super admin can grant another admin temporary access to extra places.

Maps are Google Maps when a browser key and Map ID are configured, and MapLibre with OpenFreeMap
tiles otherwise; pages only use the shared `CivicMap` wrapper.

---

Details in the repo:
[admin/README.md](https://github.com/manthan161203/civic-frontend/blob/development/admin/README.md),
[admin/src/components/layout/navigation.constants.ts](https://github.com/manthan161203/civic-frontend/blob/development/admin/src/components/layout/navigation.constants.ts),
[admin/src/api/permissions.js](https://github.com/manthan161203/civic-frontend/blob/development/admin/src/api/permissions.js),
[admin/next.config.mjs](https://github.com/manthan161203/civic-frontend/blob/development/admin/next.config.mjs),
[packages/api-client/src/client.ts](https://github.com/manthan161203/civic-frontend/blob/development/packages/api-client/src/client.ts)
