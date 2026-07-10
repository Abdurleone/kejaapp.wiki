# Roadmap

The canonical version of this list is the [README's Roadmap section](https://github.com/Abdurleone/kejaapp#roadmap) — check there first if this looks stale.

## Completed

- Backend proof-of-concept; auth, account management, property listings, property image management, saved properties, pricing, property inquiries, viewing requests, reviews, notifications, agency verification, admin moderation, movers, static web frontend, tests, seeding, and an Insomnia collection.
- React Native (Expo) mobile app MVP for iOS/Android — auth, discover/search, property detail, saved favorites, inquiries, viewing requests. Verified end-to-end on a real Android emulator, not just the Expo web preview.
- CI (GitHub Actions), Docker images for backend/frontend, docker-compose for local/staging, and health check endpoints.
- ESLint across all three packages wired into CI, Dependabot for weekly dependency updates, a Jest + React Native Testing Library setup for mobile.
- Seeded demo data expanded to 9 counties (11 available properties) with matching mover coverage; a property detail page + inquiry/viewing-request forms added to the web frontend.
- Fixed hidden star-rating summaries on Discover/Saved cards; seeded real review data; fixed a seeder bug that silently zeroed every property's rating on each reseed (a stringified ID passed into a raw Mongoose aggregation `$match`).
- Web owner workspace switched from hardcoded placeholder numbers to real, server-scoped data (`GET /api/inquiries/received` + `GET /api/properties/mine`).
- Skeleton loading UI (pulse animation) on all card/list-shaped loading states, web and mobile.
- Backend/HTTP log timestamps switched to Nairobi time (`Africa/Nairobi`, UTC+3) instead of UTC.
- Dependency upgrades via Dependabot: frontend to React 19 + Vite 8, mobile to Expo 57/React Native 0.86 (with `eslint`/`jest` deliberately held back pending `eslint-config-expo`/`jest-expo` compatibility).
- Fixed the landing page's "Sign in" button never rendering (the auth modal was nested inside the wrong branch of a ternary).
- Automated API testing: migrated to [supertest](https://github.com/ladjs/supertest), added a real-database end-to-end API flow test. Surfaced and fixed three real bugs along the way (a test-helper ordering bug, a rating-recompute cast bug, and a stale-cache-after-review bug).
- Built a role-aware Dashboard on both web and mobile, consuming the previously-unused `GET /api/dashboard/summary` endpoint — the first landlord/agency/admin-facing screen on mobile.
- Added Edit/Create listing flows for landlords/agencies on both web and mobile (previously only reachable via seeding/direct API calls).
- Consolidated the theme to a single dark-green, Kenya-flag-only palette with an explicit Light/Dark radio toggle.
- Corrected the admin role to match its user story: removed admin from every listing-management role check on the backend and frontend/mobile, replacing the web `AdminPage` placeholder with a real user-management console.
- A general UI/UX audit pass: error/success styling and Retry actions on pages/screens that previously dead-ended on failure, 44px touch-target fixes, `KeyboardAvoidingView` on remaining mobile forms, a sign-out confirmation dialog, keyboard-accessible admin table, skeleton placeholders, a shrunk logo asset, and a real `colors.greenDark` typo fix that made the mobile "Create listing" button invisible.
- **Platform feedback and testimonials**: tenants/landlords/agencies submit feedback, only admins respond, responding immediately publishes it as a landing-page testimonial. Surfaced and fixed a caching bug where the public feedback list wasn't invalidated on response.
- **Username login**: registration assigns (later: lets users choose) a username as an alternate login identifier. See [Authentication](Authentication) for the current behavior.
- Small alignment fixes on the Discover radius/location filters (web `.header-actions` vertical alignment, mobile "Near me" button touch-target height).
- **Follow-up to username login**: users now choose their own username at registration (free text) instead of receiving an auto-generated one, with up to 3 available suggestions shown on conflict. Generalized the backend's `ApiError`/error handler to carry structured extra data through to error responses.
- Community health files: `LICENSE`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, PR template, issue templates.
- **Real notification inbox** on web (`Notifications` tab) and mobile (a `Notifications` bottom tab) — the notification API existed already, but nothing before this called it; notifications only ever showed up as a bare unread count.
- **Saved-search alerts**: tenants save a Discover location + radius search; publishing a new listing that matches one notifies its owner. The matching logic reuses the exact same filter/geo-radius code the property list endpoint already used, extracted to a shared util to avoid a circular import.
- **Scheduled-jobs infrastructure** (standalone scripts + a Kubernetes `CronJob`, not an in-process timer — the backend runs multiple HPA-scaled replicas, and an in-process scheduler would fire once per replica) plus four sweeps: stale inquiry/viewing-request nudges (48h), upcoming-viewing reminders (24h, both sides), post-viewing review prompts (also flips the viewing to `completed`), and stale-listing nudges (14 days, zero inquiries).
- **Push notifications** on mobile via Expo's push service (not raw Firebase/FCM) — every notification above (and every one that already existed) also arrives as a push notification, best-effort. Found and removed a fully dead predecessor in the process: a `fcmTokens` array on the `User` model and a `POST /api/auth/fcm-token` endpoint that only ever wrote to it, with no Firebase/sending code behind it at all.
- Seeded demo images for properties that had none, added a "View details" link on mobile property cards, and added one-tap call/email/WhatsApp contact actions (plus a "Contact via {method}" shortcut) to the property detail view on both web and mobile.
- **Mobile light/dark mode toggle** (`ThemeContext`, persisted via AsyncStorage) — mobile never had one before. Icon-only sun/moon control in the top-right header of every screen, replacing the old inline "Dark mode" switch that only lived on the Account screen. Also redesigned the mobile Sign In screen with a branded gradient hero, hid the dev-only API server settings toggle behind `__DEV__`, and fixed the mobile landing page's gradient not filling the screen on short content.
- **Tenant-gated property details**: full property details (pricing, contact info, amenities) now require signing in as a tenant on both platforms, via a previously-unwired `canOpenPropertyDetails` helper — the Discover list itself stays public. Also removed the literal API base URL from the web frontend's footer tagline.
- **Movers became full accounts**: a new `mover` role (self-registers like tenant/landlord/agency), a `MoverVerification` workflow that's an exact structural mirror of agency verification (admin approve/reject, syncs `Mover.verified`), landlord/agency-managed affiliates, a new `MoverRequest` workflow modeled on `Inquiry` (tenant sends a request, mover accepts/declines/completes, tenant can cancel, notifications both ways), and a new `GET /api/properties/:id/movers` composite endpoint (owner's affiliates + verified movers within proximity, deduplicated) driving a "Movers for this move" section on the property detail page on both web and mobile. Shipped end-to-end on backend, web, and mobile in one pass, plus seed data covering all three verification statuses and affiliate relationships.
- **"Verified agency" badge**: shown next to a listing's owner on Discover cards and property detail (web and mobile) once that agency's verification is approved. Added a `verified` flag to `User` itself, synced by the existing agency approve/reject endpoints (mirroring the pattern `Mover.verified` already used).

## Next

- Keep payments off-platform unless the product scope changes later.
- Username is currently immutable (assigned once at registration, no "change username" flow anywhere) — revisit if users ask to customize it.
- Mobile: owner workspace covers listing + creating properties, but editing an existing listing, image management, and the received-inquiries view are still web-only. The web admin console covers user management, but mobile has no admin console at all, and review moderation UI is missing on both web and mobile.
- Mobile: verify on an actual iOS device/simulator (Android is verified via emulator).
- Mobile: expand test coverage beyond the initial API-client/formatter/component tests (screens, navigation, context providers).
- DevOps: pick a real hosting target and wire up an actual deploy step (CI currently builds/publishes images but doesn't deploy anywhere).
- Revisit the `eslint`/`jest` version holds once `eslint-config-expo`/`eslint-plugin-react`/`jest-expo` publish compatible releases.
- Clarify whether `README_CLOUD.md`'s GCP Cloud Run/Cloud Storage setup is live or aspirational.
- Push notifications only cover mobile — web browser push is a different mechanism and out of scope so far. The push-send path also only prunes tokens Expo's API rejects immediately; genuinely dead tokens that only fail later need a separate receipt-polling step, not implemented yet.
- Saved searches only support the location + radius filters Discover's UI already exposes — extending them to price/type/bedroom filters needs matching UI additions first.
- The scheduled-jobs thresholds (48h nudge, 24h reminder, 14-day freshness window) are fixed constants, not configurable.
