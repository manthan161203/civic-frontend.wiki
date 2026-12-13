# Run locally

## What you need

- **Node.js 24** (the exact version is in `.nvmrc`; the workspace requires 24.3 or newer).
- **make**.
- **The backend** running on `http://localhost:8000`. Follow the
  [civic-backend wiki](https://github.com/manthan161203/civic-backend/wiki) to start it and to
  create an admin account.
- For the phone build: **Expo Go** on a phone on the same Wi-Fi as your computer. Always use
  `npx expo`; never install a global `expo-cli`.

## Install and start

```bash
make install                          # npm ci for every workspace, from the root lockfile
cp admin/.env.example admin/.env.local
cp mobile/.env.example mobile/.env
make run-admin                        # admin console on http://localhost:3000
make run-mobile-web                   # mobile app in the browser on http://localhost:8081
make run-mobile                       # Expo dev server for Expo Go on a phone (scan the QR code)
```

Run the admin console and the mobile web build in separate terminals.

If the Expo Go in the app store does not support SDK 58 yet, install a matching Expo Go from
`npx expo start` on Android (press `a`), or through TestFlight on iOS.

## Make targets

`make help` lists every target. The ones you will use:

| Target | What it does |
|---|---|
| `make install` | Install every workspace from `package-lock.json` |
| `make run-admin` | Admin console with hot reload on port 3000 |
| `make run-mobile-web` | Mobile app in the browser on port 8081 |
| `make run-mobile` | Expo dev server on the LAN, for Expo Go |
| `make lint` | ESLint for both apps |
| `make typecheck` | `tsc --noEmit` in both apps and every package |
| `make test` | The admin Jest suite |
| `make i18n-check` | Mobile translation check (see [Translations](Translations)) |
| `make build-admin` / `make build-mobile-web` | Production builds, as smoke tests |
| `make tokens` / `make tokens-check` | Regenerate / verify the console's `tokens.css` |
| `make api-types` / `make api-types-check` | Regenerate / verify `packages/api-types` from a backend checkout |
| `make check` | Everything CI runs, one step at a time |
| `make clean` | Remove build output and caches (keeps `node_modules`) |

Heavy targets run at low priority with a capped Node heap, so a laptop stays responsive.

## Environment variables

Only public values go in these files: everything ends up in the browser or app bundle. Never
commit `.env` or `.env.local`; they are git-ignored. The variable names are below; the
`.env.example` files explain each one.

### Admin console (`admin/.env.local`)

| Variable | Needed | Purpose |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Yes | The backend, `http://localhost:8000` locally |
| `NEXT_PUBLIC_AUTH_MODE` | No | `cookie` (default) or `bearer` (keeps tokens in localStorage) |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`, `NEXT_PUBLIC_GOOGLE_MAPS_MAP_ID` | No | Google Maps for the web; without both, maps use MapLibre with free OpenFreeMap tiles |
| `NEXT_PUBLIC_MAP_STYLE_URL` | No | A different MapLibre style |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | No | Shows the Google sign-in button |
| `NEXT_PUBLIC_SENTRY_DSN` | No | Error reporting; blank turns it off |

### Mobile app (`mobile/.env`)

| Variable | Needed | Purpose |
|---|---|---|
| `APP_ENV` | Yes | `development`, `staging` or `production`; picks names, bundle id and rules in `app.config.js` |
| `EXPO_PUBLIC_API_URL` | Yes | The backend. On a phone, use your computer's LAN address, not `localhost` |
| `EXPO_PUBLIC_GOOGLE_MAPS_API_KEY` | No | Native maps on Android and iOS |
| `EXPO_PUBLIC_GOOGLE_MAPS_WEB_API_KEY`, `EXPO_PUBLIC_GOOGLE_MAPS_MAP_ID` | No | Google Maps in the web build; otherwise MapLibre |
| `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID`, `EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID` | No | Google sign-in; blank hides the button |
| `EXPO_PUBLIC_ADMIN_URL` | No | Where "Open Admin Panel" points; blank uses `http://localhost:3000` in development |
| `EXPO_PUBLIC_AADHAAR_ENABLED` | No | `false` hides Aadhaar sign-in |
| `EXPO_PUBLIC_SENTRY_DSN` | No | Error reporting; blank turns it off |

## Pointing at a local backend

1. Start the backend on port 8000.
2. The console signs in with httpOnly cookies, so the backend's `CORS_ORIGINS` setting must list
   `http://localhost:3000` (and `http://localhost:8081` for the mobile web build). A wildcard
   origin refuses cookies. The console and the API must also share a site: open both on
   `localhost`, not one on `localhost` and the other on a numeric loopback address.
3. For a real phone, set `EXPO_PUBLIC_API_URL` to `http://<your computer's LAN address>:8000` and
   make sure the backend listens on the LAN, not only on loopback.
4. With the backend's console SMS and email backends, sign-in codes are printed in the backend
   log instead of being sent.

Release builds of the mobile app refuse an `http://` or local API address, so a development URL
cannot ship by mistake.

## Gotchas

- Do not save a new `package.json` or `tsconfig.json` while `next dev` is running; Next may run
  `npm install` on its own and rewrite the lockfile. Stop the dev server first.
- Google sign-in on Android and iOS needs a development or store build; it is hidden in Expo Go.
- Push notifications need a development or store build; Expo Go and the web build run without.

---

Details in the repo:
[Makefile](https://github.com/manthan161203/civic-frontend/blob/development/Makefile),
[admin/.env.example](https://github.com/manthan161203/civic-frontend/blob/development/admin/.env.example),
[mobile/.env.example](https://github.com/manthan161203/civic-frontend/blob/development/mobile/.env.example),
[README.md](https://github.com/manthan161203/civic-frontend/blob/development/README.md)
