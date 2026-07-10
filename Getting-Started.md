# Getting Started

## Prerequisites

- Node.js (the CI pipeline runs Node 22 — use that or later)
- A MongoDB instance: a local `mongod`, a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster, or `docker compose up mongodb` (see [Deployment](Deployment))
- Optional: Docker + Docker Compose, if you'd rather run the whole stack in containers

## Install

From the repo root:

```bash
git clone https://github.com/Abdurleone/kejaapp.git
cd kejaapp
npm install
```

This installs dependencies for the root workspace plus each of `backend/`, `frontend/`, and `mobile/` (each has its own `package.json`/`package-lock.json`).

## Configure the backend

```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env` and set at minimum:

- `MONGODB_URI` — your MongoDB connection string
- `JWT_SECRET` — a long random secret

For local development, `DB_REQUIRED=false` (the default in `.env.example`) lets the API start even if MongoDB is temporarily unreachable — health checks and non-DB routes stay up while you fix the connection, but database-backed routes will fail until it connects.

## Run the backend

From the repo root:

```bash
npm run dev
```

Or directly:

```bash
cd backend
npm install
npm run dev
```

The API is available at `http://localhost:5000`.

## Run the web frontend

```bash
npm run frontend
```

Starts the Vite dev server on `http://localhost:5173` (or the next open port, printed to the console, if that one's taken). The backend's development CORS config already allows these local frontend ports.

Build for production:

```bash
cd frontend && npm run build
```

## Run the mobile app

```bash
npm run mobile
```

Starts the Expo/Metro bundler. See **[Mobile App](Keja-App)** for how to open it in Expo Go, a simulator/emulator, or a browser preview, and how to point it at your backend from a physical device.

## Seed demo data

```bash
cd backend
npm run seed
```

This seeds 9 counties' worth of properties (Nairobi, Nakuru, Mombasa, Kisumu, Uasin Gishu, Kiambu, Nyeri, Machakos, Kakamega), matching movers (each with its own login account, affiliate relationships, and verification records in various states), reviews, inquiries, viewing requests, and agency verification records in various states.

Demo accounts (password `password123` for all of them) — each can also sign in with its username instead of its email (see [Authentication](Authentication)):

```text
tenant@example.com          -> smartdelta3452
grace.tenant@example.com    -> quietstream8312
landlord@example.com        -> mightyeagle9957
mary.landlord@example.com   -> tidystream8373
agency@example.com          -> crimsonsavanna9698
urban.agency@example.com    -> fairjungle5360
rejected.agency@example.com -> nimblelagoon9265
mover1@example.com          -> sleekpeak1396      (verified)
mover4@example.com          -> goldenivory1225     (pending verification)
mover6@example.com          -> brightmeadow6139    (rejected verification)
admin@example.com           -> primeprairie2890
```

## Run with Docker instead

```bash
cp .env.example .env   # set JWT_SECRET
docker compose up --build
```

Runs backend, frontend, MongoDB, and Redis together. Frontend at `http://localhost:8080`, backend at `http://localhost:5000`. See **[Deployment](Deployment)** for details on the containers, health checks, and object storage.

## Next steps

- **[Testing](Testing)** — run the test suites and linters before you commit anything.
- **[API Reference](API-Reference)** — every backend endpoint.
- **[Troubleshooting](Troubleshooting)** — MongoDB connection errors, Expo/Android emulator setup.
