# Krikbuzz Live

A real-time, mobile-first cricket match centre built for sub-second ball updates, lossless WebSocket catch-up, over run predictions, moderated fan chat, and grounded AI commentary & Q&A.

## Features

- **M1 — Auth & Roles**: Signup and login with `scrypt` password hashing and HMAC-SHA256 Bearer JWTs. Server-side `fan` and `admin` role enforcement (`POST /api/matches/:id/simulate` is admin-only).
- **M2 — Live Feed & Accurate Scoreboard**: Every delivery is stored with a monotonically increasing `seq` number in SQLite (`node:sqlite` WAL mode). Scoreboard computes runs, wickets, legal-ball overs (`X.Y`), extras (`wd`, `nb`, `lb`, `b`), current run rate, and chase target / required run rate.
- **M3 — Lossless Realtime WebSocket Hub**: Native WebSocket hub at `/ws?matchId=<id>&since=<seq>` fans out balls immediately (<1s). Reconnecting clients send `since=<lastSeq>` and receive every missed ball strictly in ascending `seq` order (via a `syncing` buffer queue) before live deliveries resume — no gaps, no duplicates.
- **M4 — Over Predictions & Live Leaderboard**: Predict `0-5`, `6-10`, or `11+` runs before each over. Locked once the over begins, one prediction per fan per over, scored automatically when the over ends (`10` exact, `3` adjacent, `0` otherwise), live WebSocket leaderboard updates.
- **M5 — Fan Chat with Rate Limit & AI Moderation**: Real-time chat per match, sliding-window rate limit (**5 messages per 10 seconds** → HTTP `429`), and cricket-aware abuse moderation (fast rule filter + optional LLM escalation → HTTP `422`).
- **M6 — Non-Blocking AI**:
  - **(a) Ball Commentary**: Generated strictly asynchronously after the ball is committed & broadcast — never blocks the live feed. Uses only the ball JSON.
  - **(b) Ask the Match**: `POST /api/matches/:id/ask` answers from stored DB stats only, refuses out-of-scope questions (weather, salaries, etc.), and never invents numbers.
  - Works with **Gemini**, **Groq**, **OpenRouter**, or **OpenAI** (auto-detected from `.env`) **plus** a built-in deterministic grounded engine when no API key is configured.
- **M7 — Product Quality**: Responsive mobile-first broadcast UI with bottom nav on phones, 2-column stadium rail on desktop, tabular numerals (zero jitter), loading skeletons, empty/error states, retry actions, offline/catch-up banners, keyboard tab navigation, and `aria-live` announcements.
- **G1 — Multi-Instance Scaling with Redis Pub/Sub**: Set `REDIS_URL` or run `docker compose up --build` to launch `redis`, `app-1`, `app-2`, and `nginx` on `:8080` with WebSocket fan-out and simulator leader locking.
- **G2 — AI Innings Summary**: When an innings ends, an async summary card with headline and **3 highlights** is generated, stored, and broadcast live.

## Project Structure

```text
frontend/     # React + Vite + TypeScript UI (index.html, vite.config.ts, tsconfig.json, src/)
backend/      # Express API, WebSocket hub, simulator, AI adapter, SQLite DB
scripts/      # End-to-end smoke test suite
data/         # SQLite database file (created automatically at runtime)
dist/client/  # Production frontend build served by backend (and Vercel)
```

## Quick Start

```bash
npm install
npm run build
npm start
```

Open **http://localhost:3000**.

- Always-live demo match: `demo` (one ball every `2.4s`, looping forever with strictly increasing `seq`).
- Extra on-demand match: `mumbai-chennai` (driven via admin `POST /api/matches/mumbai-chennai/simulate`).
- Default admin credentials (override via `.env`):
  - Email: `admin@krikbuzz.live`
  - Password: `Admin@12345`

## Development

Run the API server and Vite dev server separately:

```bash
npm run dev:server   # API + WS on http://localhost:3000
npm run dev          # Vite HMR on http://localhost:5173 (proxies /api and /ws)
```

## Required API Contract

| Endpoint | Notes |
| --- | --- |
| `GET /api/health` | `{ "status": "ok", ... }` |
| `POST /api/auth/signup` | `{ email, password, name }` → `{ token, user }` (role forced to `fan`) |
| `POST /api/auth/login` | `{ email, password }` → `{ token, user }` |
| `GET /api/matches` | Lists matches with live scoreboard summary |
| `GET /api/matches/:id/balls?since=<seq>` | `{ balls: [...] }` strictly after `seq` |
| `WS /ws?matchId=<id>&since=<seq>` | Replays missed `type: "ball"` messages in order, then live |
| `POST /api/matches/:id/predictions` | Bearer auth · `{ innings, over, bucket }` (`0-5`, `6-10`, `11+`) |
| `GET /api/matches/:id/leaderboard` | Live ranked prediction leaderboard |
| `POST /api/matches/:id/chat` | Bearer auth · `{ text }` · `429` rate limit · `422` abuse block |
| `POST /api/matches/:id/ask` | `{ question }` → `{ answer, source }` |
| `POST /api/matches/:id/simulate` | Bearer auth · **admin role only** (`401` / `403` enforced) |

## Verification

Run the automated end-to-end smoke test against a running server:

```bash
npm run test:smoke
```

## Scaling Across 2 Instances (G1)

```bash
docker compose up --build
```

This starts Redis (`6379`), `app-1` (`3001`), `app-2` (`3002`), and Nginx (`8080`) with shared SQLite volume and Redis pub/sub fan-out across both WebSocket hubs.
