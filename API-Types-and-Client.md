# API types and client

Both apps talk to the backend through three shared packages. Screens never use axios directly
and never hand-write a request or response type.

| Package | Role |
|---|---|
| `@civic/api-types` | Types and a role map generated from the backend |
| `@civic/api-client` | The one HTTP client both apps configure |
| `@civic/domain` | Labels, dates, phone formatting and location helpers |

## @civic/api-types

The backend's own OpenAPI document is the source of truth. The package holds:

| File | Made by | Contents |
|---|---|---|
| `openapi.json` | generator | A key-sorted snapshot of the backend spec, so changes diff cleanly |
| `src/schema.d.ts` | openapi-typescript | Every path, operation and schema |
| `src/models.d.ts` | generator | Friendly aliases for the models (`IssueResponse`, ...) |
| `src/helpers.d.ts` | by hand | `RequestBody`, `ResponseBody`, `QueryParams`, `PathParams` |
| `src/endpoint-access.js` | derived from backend source | Which roles may call each route |
| `src/field-access.js` | by hand | Which fields are admin-only and which a mobile user may see |

Roles are not part of OpenAPI, so `endpoint-access.js` is derived from the backend's Python source
by `scripts/derive-endpoint-access.py`. Both apps read `ADMIN_ROLES` and `ENDPOINT_ACCESS` from it
for routing and for showing only the buttons the backend would allow.

Naming the route instead of the model means a backend rename breaks the call site at compile time:

```ts
import type { RequestBody, ResponseBody } from '@civic/api-types';

type Body = RequestBody<'/api/v1/issues', 'post'>;
type Res  = ResponseBody<'/api/v1/issues', 'get'>;
```

### Regenerating

After a backend API change, regenerate from a backend checkout. The backend only needs its
dependencies installed (`uv sync`); no server or database has to run, because the spec is read
straight from the FastAPI app.

```bash
make api-types                               # uses ../civic-backend by default
make api-types BACKEND_DIR=/path/to/civic-backend
make api-types-check                         # fails if the committed types are stale
```

CI checks out the backend's `development` branch and runs `make api-types-check`, so a stale
package fails the build. Never edit the generated files; regenerate them.

A few rules from the package README: build no UI on fields the backend ignores, never offer
internal comments to citizens, and never share a comment cache between the two apps.

## @civic/api-client

Each app calls `createApiClient` once with its base URL and token storage
(`admin/src/api/http.js`, `mobile/src/api/client.js`), and screens use the returned `get`,
`post`, `put`, `patch` and `del`.

What the client does:

- **Auth.** A bearer token (mobile) or cookie mode with CSRF (console). A 401 triggers **one
  shared refresh** and a replay; only a failed refresh ends the session (`onSessionEnded`).
  Auth paths never trigger a refresh.
- **Request ids.** Every request carries an `X-Request-ID` (mobile uses expo-crypto UUIDs).
- **Envelope.** `/api/v1` responses come as `{ success, data, message, errors, request_id }`; the
  client unwraps `data`, and lists arrive as `{ items, total, page, size }`.
- **Idempotency.** Every `/api/v1` POST, PATCH and DELETE gets a random `Idempotency-Key`, reused
  by its retries, so the server answers a repeat with the first response. A timeout can never send
  a broadcast twice.
- **Retries with backoff** only for repeatable requests: GET, HEAD, OPTIONS, PUT, or a write with an
  idempotency key. Never for an answer that names a reason in `errors[].code`, and a 503 only when
  it carries `Retry-After`.
- **Errors.** Every failure becomes an `ApiError` with a `kind`, a `message`, `fieldErrors`, the
  server's `code` and the `requestId`. `isOffline` is set only when the device has no connection;
  mobile passes NetInfo's view as `isOnline`.

Error kinds: `network`, `timeout`, `canceled`, `unauthenticated`, `forbidden`, `validation`,
`notFound`, `conflict`, `rateLimited`, `server`, `client`, `unknown`.

Show errors with the helpers, never by digging into an axios response:

```ts
import { getErrorMessage, getFieldErrors } from '@civic/api-client';

try {
  await api.post('/api/v1/issues', body);
} catch (error) {
  notifyError(getErrorMessage(error, 'Could not file the report.'));
  setErrors(getFieldErrors(error) ?? {});
}
```

## @civic/domain

Values both apps need, defined once:

| Module | Contents |
|---|---|
| `roles.ts` | `USER_ROLES` (citizen, worker, ward, taluka and district admin, super admin) and `getRoleLabel` |
| `issues.ts` | Issue types, statuses and priorities with `getIssueTypeLabel`, `getIssueStatusLabel`, `getIssuePriorityLabel` |
| `languages.ts` | `APP_LANGUAGES`, `getLocaleTag`, `getLanguageNativeName` |
| `dates.ts` | `formatDate`, `formatDateTime`, `formatRelativeTime`, with a fallback where the JS engine lacks `Intl.RelativeTimeFormat` |
| `phone.ts` | Indian phone number normalisation |
| `locations.ts` | The district, taluka, ward tree: scope filters, path lookups, ward labels, the one-level-at-a-time picker helpers |
| `media.ts` | `getImageUrl`, which turns a photo path from the API into a full URL |
| `validation.ts` | `isValidEmail` |

Every label function takes an optional language (`en`, `gu`, `hi`) and falls back to English.
The packages are tested from the admin Jest suite (`admin/__tests__/`).

---

Details in the repo:
[packages/api-types/README.md](https://github.com/manthan161203/civic-frontend/blob/development/packages/api-types/README.md),
[packages/api-client/README.md](https://github.com/manthan161203/civic-frontend/blob/development/packages/api-client/README.md),
[packages/api-client/src/errors.ts](https://github.com/manthan161203/civic-frontend/blob/development/packages/api-client/src/errors.ts),
[packages/domain/src/index.ts](https://github.com/manthan161203/civic-frontend/blob/development/packages/domain/src/index.ts),
[Makefile](https://github.com/manthan161203/civic-frontend/blob/development/Makefile)
