# What's Live

A snapshot of what's actually deployed and working right now, separate from the repo's [CHANGELOG.md](https://github.com/Abdurleone/kejaapp/blob/main/docs/project/CHANGELOG.md) (full history) and [Roadmap](Roadmap) (shipped/next at a feature level). This page answers one question: **if someone opens the app right now, what do they get, and what's still missing?** Last updated 2026-08-20.

**Recovered from a production outage since the last update**: `kejaapp-backend` briefly went fully down (crash-looping on a missing `MONGODB_URI` - a Render dashboard-only secret this service instance didn't have set). Confirmed fixed: `/api/health` now reports `database.status: "connected"`, and a full real-browser pass against the live URL confirms the app works end-to-end again. See [Roadmap](Roadmap)'s Completed section for the full incident writeup.

**A real, currently-live bug is merged but NOT yet deployed** - see "What's pending" below for the full status. Pick this up first tomorrow.

**Also caught while updating this page**: this page previously said the old two-origin setup (separate frontend/backend URLs) still applied - it doesn't. The two origins were consolidated a while back (see the repo's CHANGELOG.md "Consolidate Web + API onto One Render Origin" entry); this page just hadn't been updated to match since. Fixed below.

## Live URL

- `https://kejaapp-backend-7iu3.onrender.com` — one URL for both the web app and its API (the `-7iu3` suffix is real and permanent — the unsuffixed name was already taken by another Render account). The web app used to be served from a separate `kejaapp-frontend.onrender.com` static site before the two origins were consolidated — closing out a cross-origin CSRF cookie problem at the source. **Correction**: that old service isn't actually deleted - it's still deployed and responding on Render, just unused since nothing links to it anymore. Not urgent, but worth a deliberate delete-or-keep decision - see What's pending.
- Still on Render's default `*.onrender.com` subdomain — no custom domain is wired up yet.

## Infrastructure

| Piece | Status |
|---|---|
| Backend + frontend (one Render web service, Docker) | Live, free plan |
| Redis (Render managed Key Value) | Live, free plan — rate limiting/caching |
| MongoDB | Atlas cluster (external to Render, not on a free Render product) |
| Object storage (property images) | Backblaze B2, S3-compatible, free tier. **Live and verified** — found broken via a live Playwright run against production (`S3_ENDPOINT`, then `S3_PUBLIC_BASE_URL`, were both bare hostnames instead of full URLs), fixed in both Render's dashboard and in code (startup validation now catches a bad value immediately instead of failing opaquely on first use). Confirmed working end-to-end afterward with a real file upload through the production UI |
| Malware scanning (ClamAV) | **Not deployed** — needs more RAM than the free plan allows; uploads skip scanning rather than erroring |
| CI (GitHub Actions) | Enabled, but every job fails immediately — an account-level GitHub billing lock, not a code issue. No automated CI actually runs right now. |
| Kubernetes (`k8s/`) | Reference/alternative path only — not deployed anywhere. Still genuinely two-origin (frontend/backend as separate Services) — the Render consolidation above doesn't apply here. |
| Error tracking (Sentry) | Wired and **verified working locally** on both backend and mobile - real test events confirmed landing in both Sentry projects. **Not yet set on Render** or as an EAS secret, so production errors still aren't reported anywhere but local logs |
| Uptime monitoring (UptimeRobot, free tier) | **Live** - two HTTP monitors (5-minute interval, email alert) poll the health endpoints in production; both confirmed `up` |
| Web push notifications | **Live in production** - the public VAPID-key endpoint confirmed returning a real key against the live URL, meaning the VAPID keys are now set on Render. Mobile push (Expo) is unaffected either way - separate delivery channel |
| Support KejaApp (voluntary M-Pesa) | Wired and **verified locally against the "not configured" state** (no real Daraja credentials exist in this dev environment). **Not yet confirmed set on Render** - `/support`'s "Pay via M-Pesa" would fail cleanly with "not configured" if unset. Unrelated to any tenant/landlord/agency/mover payment — see [Payments](Payments) |

Known free-tier tradeoffs: the web service spins down after 15 minutes idle (cold start on the next request); single backend instance (no horizontal scaling).

## Authentication

| Method | Web | Mobile | Backend |
|---|---|---|---|
| Email/username + password | ✅ Live | ✅ Live | ✅ Live |
| Google Sign-In | ✅ Live, verified in production | ⏸️ Paused | ✅ Live, verified in production |

Google Sign-In's backend and web button both went live and were verified directly against the production site: the endpoint correctly moved from a 503 ("not configured") to a real 401 ("Invalid Google credential") once `GOOGLE_CLIENT_ID` was set, and the web button correctly went from absent to Google's own rendered widget once `VITE_GOOGLE_CLIENT_ID` was set — both confirmed with a real headless-browser pass against the live site, not just local tests.

Mobile is paused because `expo-auth-session`'s Google provider needs separate iOS and Android OAuth client IDs (not just the Web one reused for backend/frontend), and getting Android's SHA-1 fingerprint requires the account owner's own EAS login — not something doable on their behalf. See [Authentication](Authentication) for the exact resume steps.

## Theme

System/Light/Dark on both web and mobile — System (OS-preference-following, live-updating) is the default for new installs; a manual choice still overrides and persists.

## What's pending

- **Login fix (PR #276) merged to main but blocked from deploying by a Render/Google Cloud outage - resume here first**: loginUser was fixed so a Google-only account (real googleId, no password) attempting a password sign-in gets a clean "Invalid credentials" instead of a raw Mongoose "Path password is required" error - see CHANGELOG.md in the repo for the full root cause. Confirmed still NOT live as of 2026-08-20 ~17:00 UTC: a direct test against the real production /api/auth/login endpoint (a throwaway test account, created and cleaned up in the same live database, no real user affected) still returned the old raw error. Every Manual Deploy attempt failed with a "Service Unavailable" dialog and zero build logs - traced to a genuine Render status-page incident ("Deployment Issues," identified 16:12 UTC, upstream Google Cloud problem): free-tier Web Service builds/deploys/spin-up were deliberately disabled platform-wide while Render mitigates it. The currently-running container stayed healthy and served traffic throughout - just stuck on the pre-fix commit until Render lifts the freeze. Next step: check status.render.com for resolution, retry Manual Deploy, then re-verify.
- **Sentry DSNs**: wired end-to-end on both backend and mobile (real events verified locally). Still need `SENTRY_DSN` set on **kejaapp-backend** in Render, and `EXPO_PUBLIC_SENTRY_DSN` as an EAS secret, before production errors actually reach Sentry. Mobile production builds will also need a `SENTRY_AUTH_TOKEN` EAS secret for source-map upload.
- **Daraja credentials for Support KejaApp**: code is built, tested, and locally verified against the "not configured" state. The account owner already has a paybill/till; setting the real values in Render's dashboard is what's left (or confirming they already are - not re-verified this pass, since testing it live would trigger a real payment attempt). See [Payments](Payments).
- **Mobile Google Sign-In**: register iOS (`com.kejaapp.mobile`, no cert needed) and Android (`com.kejaapp.mobile` + SHA-1 from `eas credentials`) OAuth client IDs in Google Cloud Console. Needs the account owner's own EAS login first.
- **CI billing lock**: GitHub Actions is enabled but every job fails with "your account is locked due to a billing issue" — needs clearing at github.com/settings/billing.
- **Custom domain**: still on default `*.onrender.com` subdomains.
- **Stray `kejaapp-frontend` Render service still exists**: still deployed and responding, just unused since nothing links to it anymore. Needs the account owner's own call (delete it, since nothing depends on it, or leave it) - not something to act on unilaterally.
- **Mobile iOS verification**: only ever verified on a real Android emulator; iOS device/simulator testing is still outstanding.
- **`eslint`/`jest` version pinning**: both `frontend/` and `mobile/` are deliberately held back a major version (peer-dependency incompatibilities) — revisit once the ecosystem catches up.
- **Username changes**: usernames are permanent after registration by design — revisit only if users actually ask for it.

See [Roadmap](Roadmap)'s "Next" section for the full, evolving list — this page just calls out the ones with the most immediate user-facing or operational impact.
