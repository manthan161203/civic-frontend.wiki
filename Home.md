# Civic Seva frontend

Civic Seva is a platform for local civic issues. Citizens report problems they see around them
(a pothole, a broken streetlight, uncollected garbage, a blocked drain), field workers pick those
reports up and resolve them, and a hierarchy of admins (state, district, taluka and ward) manages
both the issues and the people working on them.

> **Civic Seva is an independent platform.** It is not an official or government service, and it
> is not run by or on behalf of any government body or local authority. In an emergency, call your
> local emergency number (112 in India) instead of filing a report.

## What this repository holds

`civic-frontend` contains every client of the platform, plus the code they share:

| Part | What it is | Where |
|---|---|---|
| Admin console | The web console admins work in | `admin/` (Next.js) |
| Mobile app | The app for citizens and workers, on Android, iOS and the web | `mobile/` (Expo) |
| Public website | The static homepage, contact, privacy, terms and Play Store pages | `mobile/website/` |
| Shared packages | The HTTP client, generated API types, shared labels and design tokens | `packages/*` |

The API itself lives in a separate repository,
[civic-backend](https://github.com/manthan161203/civic-backend) (FastAPI and PostgreSQL), with
[its own wiki](https://github.com/manthan161203/civic-backend/wiki). Every call the clients make
goes to the backend's versioned `/api/v1` routes.

## Who uses what

| Role | Uses | Main jobs |
|---|---|---|
| Citizen | Mobile app (or the web build of it) | Report issues, follow them, upvote, comment, rate a fix, earn points |
| Worker | Mobile app | Accept, start, block and resolve assigned tasks; share location while on duty |
| Ward, taluka and district admin | Admin console | Manage issues and workers in their own area |
| Super admin | Admin console | Everything above for the whole state, plus admins, overrides and settings |

Admins who sign in to the mobile app are sent to a screen that points them at the console.

## Stack at a glance

- **Admin console:** Next.js 16 (App Router), React 19, TanStack Query, zustand, Tailwind CSS v4, Jest.
- **Mobile app:** Expo SDK 58 with expo-router, React Native 0.88 and react-native-web, zustand,
  TanStack Query, Reanimated.
- **Shared:** TypeScript packages in one npm workspace with a single lockfile. Node.js 24.
- **Design:** one design system, Civic Seva 2.0, for the console, the app and the website.
- **Languages:** the mobile app speaks English, Gujarati and Hindi; the console is in English.

## Pages in this wiki

**Getting started**
- [Repo Layout](Repo-Layout): what each folder is and how they depend on each other
- [Run Locally](Run-Locally): install, make targets, environment variables

**The apps**
- [Admin Console](Admin-Console): pages, sign-in, roles and features
- [Mobile App](Mobile-App): citizen and worker flows, sign-in, offline, push, web build
- [Website](Website): the public static site
- [Translations](Translations): English, Gujarati and Hindi in the mobile app

**Shared code**
- [Design System](Design-System): tokens, components and icons
- [API Types and Client](API-Types-and-Client): generated types, the HTTP client, shared labels

**Working on it**
- [Testing and Checks](Testing-and-Checks): lint, types, tests, builds and CI
- [Build and Release](Build-and-Release): branches, release tags, images and Android builds
- [Release History](Release-History): every tagged release
- [Contributing](Contributing): commits, pull requests and the README rule

---

Details in the repo:
[README.md](https://github.com/manthan161203/civic-frontend/blob/development/README.md),
[admin/README.md](https://github.com/manthan161203/civic-frontend/blob/development/admin/README.md),
[mobile/README.md](https://github.com/manthan161203/civic-frontend/blob/development/mobile/README.md)
