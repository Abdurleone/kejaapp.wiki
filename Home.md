# KejaApp Wiki

KejaApp is a location-first rental platform for tenants, landlords, agencies, admins, and mover providers. It combines property listings, trusted agency verification, transparent pricing, reviews, notifications, platform feedback/testimonials, and relocation services — across a Node/Express/MongoDB backend, a React/Vite web app, and a React Native (Expo) mobile app.

This wiki is a navigable version of the project's documentation. The [README](https://github.com/Abdurleone/kejaapp#readme) in the repo is still the single source of truth and gets updated first — if anything here looks out of date, trust the README and the code over this wiki.

## Pages

- **[Getting Started](Getting-Started)** — install, environment setup, running each package, Docker.
- **[Architecture](Architecture)** — project structure, backend implementation, frontend implementation.
- **[Mobile App](Keja-App)** — Expo setup, running on device/emulator, EAS builds, troubleshooting.
- **[Features and User Stories](Features-and-User-Stories)** — what the app does, written as acceptance criteria per role.
- **[API Reference](API-Reference)** — every backend route, grouped by resource.
- **[Authentication](Authentication)** — JWT/refresh-token flow, email-or-username login, registration.
- **[Testing](Testing)** — how to run backend/frontend/mobile tests and linters.
- **[Deployment](Deployment)** — Docker Compose, Render, and Kubernetes deployment paths.
- **[Contributing](Contributing)** — how to propose a change, code style, PR process.
- **[Troubleshooting](Troubleshooting)** — common MongoDB/Expo setup issues.
- **[Governance and Policies](Governance-and-Policies)** — Code of Ethics, Terms of Service, Data Protection Policy, ISO 27001 self-assessment, and the rest of the `docs/` policy set.
- **[User Manual](User-Manual)** — a general guide plus a manual per role: [tenant](Tenant-Manual), [landlord & agency](Landlord-Agency-Manual), [mover](Mover-Manual), [admin](Admin-Manual).
- **[Roadmap](Roadmap)** — what's shipped, what's next.

## Quick facts

| | |
|---|---|
| Backend | Node.js, Express, MongoDB (Mongoose) |
| Web frontend | React 19 + Vite, manual routing (no react-router) |
| Mobile | React Native (Expo), iOS + Android from one codebase |
| Auth | JWT + HTTP-only refresh-token cookies, login by email or username |
| Tests | Node's built-in `node:test` (backend, frontend), Jest + RNTL (mobile) |
| License | [MIT](https://github.com/Abdurleone/kejaapp/blob/main/LICENSE) |

## Repo layout at a glance

```text
backend/    Node/Express/MongoDB REST API
frontend/   React + Vite single-page web app
mobile/     React Native (Expo) app for iOS/Android
docs/       Governance/policy docs, user manual, DevOps and scaling notes
k8s/        Kubernetes manifests (alternative deploy path to Render)
```

See [Architecture](Architecture) for the full breakdown of each package.
