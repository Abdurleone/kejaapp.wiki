# Testing

Each package (`backend/`, `frontend/`, `mobile/`) has its own test suite and ESLint flat config.

## Running tests

```bash
npm test                # everything: backend, frontend, mobile
npm run test:backend
npm run test:frontend
npm run test:mobile
```

## Linting

```bash
npm run lint             # everything
npm run lint:backend
npm run lint:frontend
npm run lint:mobile
```

## Backend tests

Uses Node's built-in `node:test` runner (no Jest/Mocha). Covers:

- Route handlers and middleware, driven through the real Express app over real HTTP via [supertest](https://github.com/ladjs/supertest) (`tests/app.test.js`) — auth/validation guard-rail cases, no live database needed.
- Controllers (auth, properties, favorites, inquiries, viewing requests, reviews, feedback, admin, saved searches, device tokens).
- Models and schema validation.
- Services (notifications, push notifications, saved-search matching, cost calculations, image fingerprints).
- Scheduled jobs (`backend/tests/jobs/`) — each sweep's idempotency (skips records it already processed) is asserted directly.
- Password hashing and token utilities.
- Admin moderation and agency verification workflows.

Most tests mock Mongoose model methods directly (`mock.method(User, "findOne", ...)`) via the `describe`/`it`/`mock` helpers in `backend/tests/helpers/nodeTestCompat.js`.

### Real-database integration tests

`backend/tests/integration/apiFlows.integration.test.js` and `backend/tests/integration/mongodb.integration.test.js` exercise the app over real HTTP against a real MongoDB — registration/login (including the username-conflict-with-suggestions flow), property CRUD, inquiries, viewing requests, reviews/ratings, favorites, and platform feedback. These are **opt-in**: they skip themselves unless `TEST_MONGODB_URI` is set.

```bash
TEST_MONGODB_URI="mongodb://127.0.0.1:27017" TEST_MONGODB_DB_NAME=kejaapp_test npm run test:backend
```

CI runs this automatically against a `mongo:7` service container on every push/PR.

## Frontend tests

Also `node:test`, covering:

- API helper utilities (`apiFetch`, token management, URL building, error/`suggestions` passthrough).
- Frontend utilities (formatting, role checks, view routing, property filters).
- Page component integration — using source-regex assertions (`readSource` + `assert.match` against the raw `.jsx` text) rather than full DOM rendering. See `frontend/tests/page-components.test.js` for the pattern.
- Responsive CSS guardrails (breakpoints, overflow protection).
- An opt-in **end-to-end auth flow** integration test (`frontend/tests/auth-flow.integration.test.js`) that hits a real running backend — register, login, fetch current user, save/remove favorites. Enabled with `RUN_AUTH_E2E=true`.

## Mobile tests

Jest + `jest-expo` + React Native Testing Library (19 suites, 94 tests), covering:

- API client logic (query string building, auth token/base URL storage, `apiFetch` success/error paths including `suggestions` passthrough).
- Formatting utilities (currency, rating summary, status labels).
- Pure-function modules: `screens/workspace/propertyForm.js`, `navigation/roleTabs.js`.
- Context providers: `ThemeContext`, `SettingsContext` (+ its standalone `resolveAssetUrl` helper), `AuthContext` (session restore on mount, login/register/logout, push-registration wiring) — each via a small test-consumer component.
- Every bottom-tab screen (RNTL render tests, with `api/index.js` and the relevant context hooks mocked): a shared component (`MessageView`), `DashboardScreen`, `DiscoverScreen`, `SavedScreen`, `WorkspaceScreen`, `MoversScreen` (directory and mover-dashboard views), `RequestsScreen`, `NotificationsScreen`, `FeedbackScreen` (submitter and admin-responder views), `AccountScreen`, `PropertyEditScreen`, `AdminScreen`.

A real quirk found writing these: under this React 19 + `jest-expo` + RNTL combination, two synchronous `fireEvent.press` calls with no `waitFor`/flush in between can corrupt the *next* test's render (comes back as an empty tree), even across unrelated tests. Every multi-interaction test flushes after each `fireEvent` call rather than chaining them synchronously.

Still not exhaustive — Discover's sub-screens (`PropertyDetailScreen`, `InquiryFormScreen`, `ViewingRequestFormScreen`, `MoverRequestFormScreen`), the auth screens, `LandingView`, and `AdminUserDetailScreen` remain untested (see [Roadmap](Roadmap#next)).

## Before opening a pull request

Run whichever package(s) you touched (or everything, if unsure) — see [Contributing](Contributing) for the full checklist and branch/PR conventions.
