# What's Live

A snapshot of what's actually deployed and working right now, separate from the repo's [CHANGELOG.md](https://github.com/Abdurleone/kejaapp/blob/main/docs/project/CHANGELOG.md) (full history) and [Roadmap](Roadmap) (shipped/next at a feature level). This page answers one question: **if someone opens the app right now, what do they get, and what's still missing?** Last updated 2026-08-06.

## Live URLs

- Frontend: `https://kejaapp-frontend.onrender.com`
- Backend: `https://kejaapp-backend-7iu3.onrender.com` (the `-7iu3` suffix is real and permanent — the unsuffixed name was already taken by another Render account)
- Still on Render's default `*.onrender.com` subdomains — no custom domain is wired up yet.

## Infrastructure

| Piece | Status |
|---|---|
| Backend (Render web service, Docker) | Live, free plan |
| Frontend (Render static site) | Live, free plan |
| Redis (Render managed Key Value) | Live, free plan — rate limiting/caching |
| MongoDB | Atlas cluster (external to Render, not on a free Render product) |
| Object storage (property images) | Backblaze B2, S3-compatible, free tier. **Uploads are currently broken in production** — `S3_ENDPOINT` on Render is a bare hostname instead of a full URL, so every upload 500s with an opaque AWS SDK `TypeError: Invalid URL`. `config/env.js` now validates this at startup rather than failing silently on first use, but the actual value on Render still needs correcting — see "What's pending" |
| Malware scanning (ClamAV) | **Not deployed** — needs more RAM than the free plan allows; uploads skip scanning rather than erroring (`STORAGE_DRIVER`'s "empty = disabled" convention) |
| CI (GitHub Actions) | Enabled, but every job fails immediately — an account-level GitHub billing lock, not a code issue. No automated CI actually runs right now. |
| Kubernetes (`k8s/`) | Reference/alternative path only — not deployed anywhere, kept honest by CI's `k8s-smoke-test` job whenever CI runs |
| Error tracking (Sentry) | Wired in code on both backend (`SENTRY_DSN`) and mobile (`EXPO_PUBLIC_SENTRY_DSN`) — **neither DSN is set yet**, so errors are only logged/visible locally for now |
| Web push notifications | Wired and verified working locally (a real subscription against Google's FCM infrastructure) — **no VAPID keys set on Render yet**, so the Account page's "Enable notifications" toggle fails cleanly with a "not configured on the server yet" message in production. Mobile push (Expo) is unaffected — separate delivery channel |

Known free-tier tradeoffs: both web services spin down after 15 minutes idle (cold start on the next request); single backend instance (no horizontal scaling).

## Authentication

| Method | Web | Mobile | Backend |
|---|---|---|---|
| Email/username + password | ✅ Live | ✅ Live | ✅ Live |
| Google Sign-In | ✅ Live, verified in production | ⏸️ Paused | ✅ Live, verified in production |

Google Sign-In's backend (`POST /api/auth/google`) and web button both went live and were verified directly against the production site: the endpoint correctly moved from a 503 ("not configured") to a real 401 ("Invalid Google credential") once `GOOGLE_CLIENT_ID` was set, and the web button correctly went from absent to Google's own rendered widget once `VITE_GOOGLE_CLIENT_ID` was set — both confirmed with a real headless-browser pass against the live site, not just local tests.

Mobile is paused because `expo-auth-session`'s Google provider needs separate iOS and Android OAuth client IDs (not just the Web one reused for backend/frontend), and getting Android's SHA-1 fingerprint requires the account owner's own EAS login — not something doable on their behalf. See [Authentication](Authentication) for the exact resume steps.

## Theme

System/Light/Dark on both web and mobile — System (OS-preference-following, live-updating) is the default for new installs; a manual choice still overrides and persists.

## What's pending

- **Production image uploads are broken (`S3_ENDPOINT` misconfigured)**: `kejaapp-backend`'s `S3_ENDPOINT` on Render is a bare hostname, not a full URL — every property-image upload 500s. Set it to the full Backblaze B2 endpoint URL (`https://s3.<region>.backblazeb2.com`, from the B2 bucket's own details page) and redeploy — worth double-checking the B2 application key itself is still valid while there. Highest-priority item on this list — everything else here is a missing optional feature, this one actively breaks a core flow.
- **Sentry DSNs**: wired end-to-end on both backend (verified locally) and mobile (via the official Sentry wizard), but neither real DSN is set yet — set `SENTRY_DSN` on **kejaapp-backend** in Render, and `EXPO_PUBLIC_SENTRY_DSN` wherever mobile secrets are managed. Mobile production builds will also need a `SENTRY_AUTH_TOKEN` EAS secret for source-map upload.
- **VAPID keys for web push**: verified working end-to-end locally, but no real key pair is set on **kejaapp-backend** yet. A live Playwright run against production found that `render.yaml` never even declared `VAPID_PUBLIC_KEY`/`VAPID_PRIVATE_KEY`/`VAPID_SUBJECT` as Blueprint vars (unlike `SENTRY_DSN`) — fixed, so Render's dashboard now prompts for them. Still need generating (`npx web-push generate-vapid-keys`) and setting.
- **Mobile Google Sign-In**: register iOS (`com.kejaapp.mobile`, no cert needed) and Android (`com.kejaapp.mobile` + SHA-1 from `eas credentials`) OAuth client IDs in Google Cloud Console, then set `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID`/`EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID`/`EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID`. Needs the account owner's own EAS login first.
- **CI billing lock**: GitHub Actions is enabled but every job fails with "your account is locked due to a billing issue" — needs clearing at github.com/settings/billing.
- **Custom domain**: still on default `*.onrender.com` subdomains.
- **Mobile iOS verification**: only ever verified on a real Android emulator; iOS device/simulator testing is still outstanding.
- **`eslint`/`jest` version pinning**: both `frontend/` and `mobile/` are deliberately held back a major version (peer-dependency incompatibilities) — revisit once `eslint-config-expo`/`jest-expo`/`eslint-plugin-react` catch up.
- **Username changes**: usernames are permanent after registration by design — revisit only if users actually ask for it.

See [Roadmap](Roadmap)'s "Next" section for the full, evolving list — this page just calls out the ones with the most immediate user-facing or operational impact.
