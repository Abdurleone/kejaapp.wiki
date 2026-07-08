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

## Next

- Keep payments off-platform unless the product scope changes later.
- Username is currently immutable (assigned once at registration, no "change username" flow anywhere) — revisit if users ask to customize it.
- Mobile: owner workspace covers listing + creating properties, but editing an existing listing, image management, and the received-inquiries view are still web-only. The web admin console covers user management, but mobile has no admin console at all, and review moderation UI is missing on both web and mobile.
- Mobile: verify on an actual iOS device/simulator (Android is verified via emulator).
- Mobile: expand test coverage beyond the initial API-client/formatter/component tests (screens, navigation, context providers).
- DevOps: pick a real hosting target and wire up an actual deploy step (CI currently builds/publishes images but doesn't deploy anywhere).
- Revisit the `eslint`/`jest` version holds once `eslint-config-expo`/`eslint-plugin-react`/`jest-expo` publish compatible releases.
- Clarify whether `README_CLOUD.md`'s GCP Cloud Run/Cloud Storage setup is live or aspirational, and whether the incomplete FCM push-notification endpoint should be finished.
