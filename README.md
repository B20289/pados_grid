# PadosGrid — Release 1

A competition-ready full-stack foundation for a neighbourhood energy reliability platform.

## Included
- `apps/web`: Next.js + TypeScript web portal with DISCOM, operator and resident views.
- `apps/mobile`: Expo / React Native app with role-based resident and operator screens.
- `apps/api`: FastAPI backend, SQLAlchemy models, demo simulation endpoints and PostgreSQL support.
- `database/schema.sql`: PostgreSQL schema and seed data.
- `docker-compose.yml`: PostgreSQL + API services.

## Important product boundary
This release is a software demonstration using simulated operational data. It does **not** control batteries, relays, transformers, meters or grid switches. Do not connect this software to electrical equipment. Actual operation requires utility-approved protection engineering, certified controllers, cybersecurity review and field validation.

## Quick start

### 1. Start the API and database
Install Docker Desktop, then from the project root:

```bash
docker compose up --build
```

API: http://localhost:8000  
API docs: http://localhost:8000/docs  
Health: http://localhost:8000/health

The API uses PostgreSQL when `DATABASE_URL` is configured. For a quick local API-only run, install `apps/api/requirements.txt` and run:

```bash
cd apps/api
uvicorn app.main:app --reload
```

The API falls back to seeded in-memory demo data if no database URL is supplied.

### 2. Start the web app
In a second terminal:

```bash
cd apps/web
npm install
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000.

Set `NEXT_PUBLIC_API_URL=http://localhost:8000` in `.env.local` if using the API.

### 3. Start the mobile app
In another terminal:

```bash
cd apps/mobile
npm install
cp .env.example .env
npx expo start
```

Set `EXPO_PUBLIC_API_URL` to the reachable API URL. For a physical phone, use your computer's LAN IP instead of `localhost`.

## Demo roles
The web portal has a role switcher for:
- DISCOM admin
- Local operator
- Resident

This is a demonstration role switcher, **not production authentication**. Supabase Auth environment variables are reserved for the next integration step. Do not use real personal or payment data in this build.

## API endpoints
- `GET /health`
- `GET /api/v1/overview`
- `GET /api/v1/colonies`
- `GET /api/v1/households`
- `GET /api/v1/outages`
- `POST /api/v1/outages`
- `GET /api/v1/assets`
- `GET /api/v1/simulation/day`
- `GET /api/v1/economics`

## Next engineering steps
1. Configure Supabase project and production-grade role-based authentication.
2. Replace seeded demo records with approved field data.
3. Add audit logs, consent, retention and privacy controls.
4. Validate battery dispatch calculations and energy balance against a reviewed model.
5. Integrate hardware only through a utility-approved, read-only telemetry gateway initially.
6. Conduct security, accessibility and field usability testing.
