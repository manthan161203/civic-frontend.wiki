# Mobile app

The mobile app (`mobile/`) serves citizens and workers. It is an Expo SDK 58 app with expo-router
and React Native 0.88, and it runs on Android, iOS and in the browser. Admins who sign in are sent
to a "use the web console" screen with a link to the [Admin Console](Admin-Console).

## Signing in

| Method | Notes |
|---|---|
| Password | The default tab. A phone number or an email address, plus a password |
| One-time code | A 6-digit code (six boxes, paste and autofill). The screen says where it went; while the backend sends codes by email, this works for accounts with an email address |
| Google | Google's own button: the native SDK on Android and iOS (needs a development or store build, hidden in Expo Go), Google Identity Services on the web |
| Aadhaar | Shown only while `EXPO_PUBLIC_AADHAAR_ENABLED` is not `false`; production hides it |

New users create an account from either tab. Forgot password checks the code before the reset
step. Change password keeps the session, and appears as **Set a password** when the account has
none. Tokens are stored with `expo-secure-store` on devices and in `sessionStorage` on the web.

After sign-in the root layout routes by role: a forced password change first, then citizen setup
(home ward, language) for new citizens, then the citizen or worker tabs.

## Citizen flows

Tabs: **Home**, **Map**, **Report** (the saffron centre button), **Rewards**, **Profile**.
Alerts, announcements and the assistant chat open from Home.

- **Report an issue** in four steps: photo, place, details, check answers, then a confirmation
  with a reference number. A voice note can be recorded and is transcribed by the backend in
  English, Hindi or Gujarati. The backend can suggest a type and description from the photo,
  shown as editable chips. A report outside every ward goes back to the place step.
- **Duplicates.** Before filing, the app shows similar open issues within a few hundred metres.
  Following one (an upvote) adds weight to it instead of filing a duplicate; "Report it anyway"
  files the new one and tells the backend the citizen confirmed it is a different problem.
- **SOS.** After a blocking confirmation, an urgent hazard is reported at the phone's position,
  or at the saved home point when there is no fix. With neither, nothing is sent.
- **Home feed.** Issue cards, a ward health ring, search and filters in a sheet.
- **Map.** Open issues around the citizen, reloaded whenever the tab is opened.
- **Issue screen.** A status card and a 4-step track (Reported, Assigned, In progress, Resolved),
  photos, a timeline, comments, upvote and bookmark (instant, rolled back on error), and flagging.
- **After a fix.** The reporter can rate the resolution, dispute it (and later see the decision
  and the admin's note), reopen it after a confirmation, answer a survey, or report the worker.
- **Rewards.** Points, badges and leaderboards.
- **Announcements, notifications and ward subscriptions.** Follow wards to hear about them.
- **Profile.** Edit details, home location, language, change phone number (with a code to the new
  number, while the backend allows it), download my data as a JSON file, delete account.
- **Assistant.** A chat that answers questions from the citizen's own data.

## Worker flows

Tabs: **Today**, **Map**, **Tasks** (centre), **Stats**, **Profile**. Alerts open from Today;
rewards, history and shifts from Stats and Profile.

- **Tasks.** Assigned work with an SLA clock on each row, and a task map fitted to the tasks.
- **Task screen.** Accept, start, block with a reason (admins can reply), or resolve with an
  after-photo. The backend compares the after-photo with the before-photo, and the worker sees
  the result. Internal notes stay between staff.
- **Location sharing.** While on duty, the worker's position is sent every 30 seconds. The app
  asks for permission at most once per session; if location is refused, Today shows a note with a
  button to ask again.
- **Availability and shifts.** An on-duty switch and a weekly shift schedule.
- **Stats, rewards and history.** Finished tasks, points and the worker leaderboard.

## Offline queue

`src/api/offlineQueue.js` keeps actions taken without a connection in AsyncStorage and replays
them to `POST /api/v1/sync` when the connection returns, deduplicated by a client id. It covers
filing a report, accepting and starting a task, location updates and notes. An offline banner
shows while the device has no connection, and the app treats a request as offline only when the
device really is (NetInfo), not on every failure.

## Push notifications

The backend sends through Firebase Cloud Messaging. The app registers an FCM token from React
Native Firebase (loaded lazily, so Expo Go keeps working without it) and keeps it fresh;
`expo-notifications` handles the permission and shows notifications while the app is open. The
web build and Expo Go have no push.

A tapped notification is **routed by role**: a worker goes to the task screen, a citizen to the
issue screen, and a notification that names no issue opens the inbox. This works whether the app
was closed, in the background or open, and opening it marks the notification read. A push that
arrives while the app is open refreshes the inbox and shows a toast.

## Location picker

Places follow the backend's hierarchy: district, taluka, ward. The picker loads **one level at a
time** (districts, then a district's talukas, then a taluka's wards) and opens each level in a
full-height sheet, with a search box for long lists. A saved ward's parents are found by name. An
address picker on the map geocodes through the backend.

## Web build

The same code runs in the browser through react-native-web, served at `app.civicseva.tech` in
production. Differences on the web:

- Maps are Google Maps when a browser key and Map ID are set, otherwise MapLibre with OpenFreeMap.
- Google sign-in uses Google Identity Services; there is no push.
- Photos are sent as real files, and "Download my data" is a browser download.
- Tab screens sit in a centred column on wide windows.

Build it with `make build-mobile-web`; see [Build and Release](Build-and-Release) for the image.

---

Details in the repo:
[mobile/README.md](https://github.com/manthan161203/civic-frontend/blob/development/mobile/README.md),
[mobile/app/_layout.jsx](https://github.com/manthan161203/civic-frontend/blob/development/mobile/app/_layout.jsx),
[mobile/src/api/offlineQueue.js](https://github.com/manthan161203/civic-frontend/blob/development/mobile/src/api/offlineQueue.js),
[mobile/src/features/notifications/pushRouting.ts](https://github.com/manthan161203/civic-frontend/blob/development/mobile/src/features/notifications/pushRouting.ts),
[mobile/src/features/issues/home/useSosReport.ts](https://github.com/manthan161203/civic-frontend/blob/development/mobile/src/features/issues/home/useSosReport.ts)
