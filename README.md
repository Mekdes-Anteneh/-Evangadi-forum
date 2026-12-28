# AI-Powered Evangadi Forum

The project is split into an Express API (`backend/`) and a Vite/React single-page app (`frontend/`). Deploy them as separate services, with a reachable MySQL database.

## Requirements

- Node.js 22.12 or newer
- MySQL 8 or a compatible managed MySQL service
- A Gemini API key (required by the question/vector services)

## Configure the database

Create an empty database and import `backend/db/schema.sql` once. The schema contains `DROP TABLE` statements; importing it again will delete and recreate the tables.

Configure the backend's database connection using `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, and `DB_NAME`. Keep the database private and allow connections only from the backend service when your provider supports network restrictions.

## Deploy the backend

Create a Node.js web service with `backend/` as its working/root directory:

- Install command: `npm ci`
- Start command: `npm start`
- Health check path: `/health`

Set these environment variables in the hosting provider's secret/environment settings:

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | Platform-provided | Port for the HTTP server |
| `DB_HOST` | Yes | MySQL hostname |
| `DB_PORT` | No | MySQL port; defaults to `3306` |
| `DB_USER` | Yes | MySQL username |
| `DB_PASS` | Yes | MySQL password |
| `DB_NAME` | Yes | Existing database name |
| `JWT_SECRET` | Yes | Long, random secret; do not use the example value |
| `GEMINI_API_KEY` | Yes | Gemini API key |
| `FRONTEND_URL` | Yes in production | Primary frontend origin, such as `https://forum.example.com` |
| `CORS_ORIGINS` | No | Comma-separated additional allowed frontend origins |

`JWT_EXPIRES_IN`, `GEMINI_EMBEDDING_MODEL`, `GEMINI_TEXT_MODEL`, and the recommendation/search tuning variables in `backend/.env.example` are optional. The API health check is unauthenticated so hosting providers can probe it. Browser requests are restricted to the configured frontend origins; requests without an `Origin` header (for example, provider health checks) are still accepted.

## Deploy the frontend

Create a static site with `frontend/` as its working/root directory:

- Build command: `npm ci && npm run build`
- Publish/output directory: `dist`
- Build environment variable: `VITE_API_BASE_URL=https://your-backend.example.com`

Set `VITE_API_BASE_URL` to the backend's origin only—do not append `/api` or a trailing slash. Vite embeds `VITE_*` values into the public frontend bundle, so never put secrets in them.

Configure the static host to serve `index.html` for unknown paths (SPA/history fallback), so routes such as `/auth` and `/dashboard` work on direct visits and refreshes.

## Local development

1. Copy `backend/.env.example` to `backend/.env`, fill in the database and Gemini credentials, and initialize the database as above.
2. In `backend/`, run `npm ci` and then `npm start` (or `npm run dev` if `nodemon` is available).
3. Copy `frontend/.env.example` to `frontend/.env`.
4. In `frontend/`, run `npm ci` and then `npm run dev`.

The frontend defaults to the local API at `http://localhost:3777`; set `VITE_API_BASE_URL` to the deployed API origin when building for production. The API defaults to allowing the local Vite origin at `http://localhost:5173`.

## Deployment checks

- Confirm `GET https://your-backend.example.com/health` returns JSON with `"status":"ok"`.
- Confirm the deployed frontend can register/login and make authenticated API requests.
- Check backend logs for database connectivity and Gemini API errors.
- Provide persistent storage before enabling any feature that stores files on the server filesystem; many hosting services use ephemeral filesystems.
