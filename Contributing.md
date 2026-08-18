# Contributing

The canonical, always-up-to-date contributing guide lives in the repo:
[CONTRIBUTING.md](https://github.com/Abdurleone/jakezapp/blob/main/docs/CONTRIBUTING.md). This page is a quick summary — if anything here conflicts with it, trust the repo file.

## Quick summary

1. Fork/branch, `npm --prefix backend install && npm --prefix frontend install && npm --prefix mobile install` (the root `package.json` has no `workspaces` field, so a plain root `npm install` doesn't install any of the three packages), `cp backend/.env.example backend/.env` and fill in `MONGODB_URI`/`JWT_SECRET` — see [Getting Started](Getting-Started).
2. Make your change, matching existing patterns in the file/area you're editing (see [Architecture](Architecture)).
3. Before opening a PR, run whichever package(s) you touched:
   ```bash
   npm run lint:backend  && npm run test:backend
   npm run lint:frontend && npm run test:frontend
   npm run lint:mobile   && npm run test:mobile
   ```
   Or just `npm run lint && npm test` for everything. See [Testing](Testing) for what each suite covers.
4. `main` is protected — all changes land through a pull request (squash-merged), no direct pushes.
5. Open the PR using the repo's [PR template](https://github.com/Abdurleone/jakezapp/blob/main/.github/PULL_REQUEST_TEMPLATE.md) — Summary, Related issue, Test plan.

## Code of Conduct

Participation in this project means agreeing to the [Code of Conduct](https://github.com/Abdurleone/jakezapp/blob/main/docs/CODE_OF_CONDUCT.md) (Contributor Covenant v2.1).

## Reporting bugs / requesting features

Use the repo's [issue templates](https://github.com/Abdurleone/jakezapp/issues/new/choose) — a structured bug report or feature request form, not a blank issue.

## Security vulnerabilities

**Don't** open a public issue for these — see [SECURITY.md](https://github.com/Abdurleone/jakezapp/blob/main/docs/SECURITY.md) for how to report privately via GitHub Security Advisories.
