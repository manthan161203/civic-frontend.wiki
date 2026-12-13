# Build and release

## Branches

| Branch | Meaning | Changes through |
|---|---|---|
| `development` | The default branch; where work lands | Pull requests from feature branches |
| `production` | What is live | A release pull request from `development` only |

Both branches are protected: pull requests only, CI must pass, no force-push and no deletion, for
admins too. Never push to either directly. CI runs on both.

## Day to day

1. Branch off `development` (for example `feat/...`, `fix/...`, `chore/...`).
2. Make one small change, run `make check`, and add the branch's line to the README's "Status and
   recent changes" table (see [Contributing](Contributing)).
3. Open a pull request into `development`. It merges when CI passes.

## Releasing the web images

A release ships two images: the **admin console** and the **mobile web app with the public
website**.

1. Open a release pull request from `development` into `production` (titled like
   `Release v1.2.0: ...`) and merge it when CI passes.
2. Tag the merge commit on `production` with a version `vX.Y.Z` and push the tag.
3. The **Release** workflow starts on the tag:
   - It checks that the tag looks like `vMAJOR.MINOR.PATCH`.
   - It builds and pushes two images to the GitHub Container Registry, tagged with the version:

     | Image | Dockerfile | Contents |
     |---|---|---|
     | `civic-admin` | `admin/Dockerfile` | The Next.js console as a standalone server |
     | `civic-web` | `mobile/Dockerfile.web` | nginx serving the Expo web build and the public website |

   - Public build settings (API address, site domain, map and sign-in client ids, error-reporting
     settings) come from GitHub repository variables. None of them is secret: they end up in the
     browser bundle.
4. The **deploy** job waits for approval in the GitHub `production` environment. Once a
   maintainer approves, it asks the server to release that version of the frontend. The server
   side (compose files, release and rollback scripts) lives in civic-backend's `deploy/` folder.

To redeploy or roll back, run the Release workflow by hand with an existing tag; it skips the
image build and deploys images already in the registry.

```bash
git switch production && git pull --ff-only
git tag v1.2.1
git push origin v1.2.1
```

## Android builds (EAS)

The app is built with EAS Build. The profiles in `mobile/eas.json`:

| Profile | Purpose |
|---|---|
| `development` | A development client for local work, internal distribution |
| `staging` | An internal test build, with the version code auto-incremented |
| `production` | The Google Play build, with the version code auto-incremented |

- The app version is kept remotely by EAS (`appVersionSource: remote`), and `autoIncrement` raises
  the Android `versionCode` on every staging and production build, so no build is rejected for a
  reused code.
- `APP_ENV` selects the app's name, package and rules in `mobile/app.config.js`. Packages are
  `tech.civicseva.app` for production, plus `.staging` and `.dev` variants. The production package
  is the permanent Play listing id and is never changed.
- Production builds hide Aadhaar sign-in and refuse an `http://` or local API address.
- Production values come from EAS environment variables, and the Firebase config is an EAS file
  variable, since git-ignored files are not uploaded to cloud builds.
- Release builds keep R8 rules for libraries that need them, so minification cannot break
  launch.

```bash
cd mobile
npx eas-cli build -p android --profile staging       # an internal test build
npx eas-cli build -p android --profile production    # the Play build
npx eas-cli submit -p android --profile production   # upload to Google Play
```

### Google Play

The `production` submit profile uploads to the Play **internal testing** track as a draft. A
maintainer then reviews the draft in the Play Console and rolls it out to testers. Before a
release, the build goes through `mobile/DEVICE-CHECKLIST.md` on a real device.

The Android permissions are kept to what Play accepts without extra declarations: location,
camera and microphone. Photos come from the system photo picker, so storage and media permissions
are blocked, and voice notes play only in the foreground. A new permission needs a reason in the
Play Console before it ships.

---

Details in the repo:
[.github/workflows/release.yml](https://github.com/manthan161203/civic-frontend/blob/development/.github/workflows/release.yml),
[admin/Dockerfile](https://github.com/manthan161203/civic-frontend/blob/development/admin/Dockerfile),
[mobile/Dockerfile.web](https://github.com/manthan161203/civic-frontend/blob/development/mobile/Dockerfile.web),
[mobile/eas.json](https://github.com/manthan161203/civic-frontend/blob/development/mobile/eas.json),
[mobile/app.config.js](https://github.com/manthan161203/civic-frontend/blob/development/mobile/app.config.js)
