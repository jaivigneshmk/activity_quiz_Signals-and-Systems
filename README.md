# SIGNAL ARENA – Live Classroom Quiz Competition

A real-time multiplayer classroom quiz competition platform built for engineering classrooms:

- **Subject:** `24EC601 – Discrete Time Signal Processing`
- **Topic:** `UNIT I – Classification of Signals`
- **Question Bank:** 15 progressively graded MCQs (5 Easy, 5 Moderate, 5 Challenging) — strictly signals, no system classification questions
- **Timer:** Server-synchronized 60-second countdown with Pause / Resume / Early Close / Auto-Expiry
- **Scoring:** **1 mark** per correct answer (max 15 marks); `0` for incorrect/unanswered
- **Reveal & Ranking Flow:** Answers, marks, and ranks stay strictly hidden after each individual question. Once **all 15 questions finish**, every answer + explanation and the **final rankings** (highest correct answers → fastest cumulative answering time) are revealed together!

---

## Key Features

- **Host Command Center:** Authenticated host login, unique 6-character room code, shareable join link, offline-ready QR code, live participant roster with pre-start removal, question editor (edit prompts, options, correct answers, explanations before starting), late-join & answer-locking policies, pause/resume/close/reveal/next/end controls, and per-student live submission monitor.
- **Classroom Presentation Mode:** Full-screen high-contrast projector view designed for lecture halls (clean QR lobby, giant 60s countdown ring, submission bar, answer breakdown, animated top-5 leaderboard, and final podium with confetti).
- **Participant Experience:** Mobile-first join flow via link/QR or room code, duplicate-name protection (case-insensitive per room), virtual waiting lobby, answer lock confirmation, live rank updates, and seamless disconnect/reconnect recovery.
- **Security & Fair Play:**
  - Host-only controls strictly enforced server-side (participants are rejected if they emit host events).
  - Correct answers, explanations, and future questions are **never** sent to participants before the host closes the question.
  - All response times and scores are calculated using the **server clock** — participant device clocks are never trusted.
  - Password hashing uses Node `scrypt` + timing-safe comparison; random 256-bit session tokens stored in the database.
- **Complete 8-Table Relational Database Schema:**
  1. `hosts`
  2. `quiz_rooms`
  3. `participants`
  4. `questions`
  5. `quiz_sessions`
  6. `answers`
  7. `scores`
  8. `leaderboard`

---

## Architecture Overview

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Tailwind CSS v4, Framer Motion, Lucide Icons, Canvas Confetti |
| Real-Time Backend | Node.js 24, Express, Socket.IO, TypeScript |
| Local / Zero-Config DB | Built-in `node:sqlite` (`WAL` mode, all 8 relational tables, persisted in `./data/signal-arena.db`) |
| Cloud PostgreSQL Option | Complete Supabase migration with RLS policies, PL/pgSQL RPCs, and Realtime (`supabase/migrations/001_signal_arena.sql`) |
| QR Generation | Local `qrcode` library (works completely offline on classroom LAN / hotspot) |

---

## Quick Start (Classroom / Local Development)

### Prerequisites
- **Node.js 22.5+** (recommended **Node.js 24+**, which includes `node:sqlite` with zero native build steps)
- `npm`

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Copy `.env.example` to `.env` and update the host credentials before deploying:
```bash
cp .env.example .env
```

```env
PORT=3001
CLIENT_ORIGIN=http://localhost:5173
# Optional: set this when deploying behind a public domain or LAN IP so QR codes point to it
# PUBLIC_BASE_URL=http://192.168.1.50:3001

HOST_EMAIL=host@signalarena.edu
HOST_PASSWORD=SignalArena2026!
HOST_NAME=Dr. Faculty Host

DATABASE_PATH=./data/signal-arena.db
```

> **Note:** Never commit `.env` or secret keys to version control.

### 3. Run in Development Mode
```bash
npm run dev
```
- Frontend (Vite): `http://localhost:5173`
- Backend + Socket.IO API: `http://localhost:3001`

### 4. Run Production Build Locally (Single Server for Whole Classroom)
```bash
npm run build
npm start
```
Open `http://localhost:3001` (or `http://<YOUR_LAPTOP_LAN_IP>:3001` so students on the same Wi-Fi/hotspot can scan the QR code and join!).

---

## Default Host Login

On first startup, the server automatically seeds the host account configured by `.env`:
- **Email:** `host@signalarena.edu` (or `HOST_EMAIL`)
- **Password:** `SignalArena2026!` (or `HOST_PASSWORD`)

> Always change `HOST_PASSWORD` in `.env` before running a graded classroom competition.

---

## Scoring & Tie-Breaker Rules

For every question (60-second duration):
- **Correct Answer:** **1 mark**
- **Incorrect Answer:** **0 marks**
- **Unanswered:** **0 marks**

All answers, explanations, marks, and ranks remain hidden until **all 15 questions finish**. When the quiz ends, participants and the host receive:
1. **Final Ranks & Podium**
2. **All 15 Questions Answer Review** (correct option, explanation, class accuracy, and each participant's pick/mark/time)

**Final Ranking Order:**
1. Highest correct answers / total marks (out of 15)
2. Fastest cumulative answering time across **correctly answered** questions
3. Shared rank if both marks and total correct answering time are identical

---

## Supabase PostgreSQL Setup (Optional Cloud Schema)

The repository includes a complete Supabase migration in [`supabase/migrations/001_signal_arena.sql`](./supabase/migrations/001_signal_arena.sql) containing:
- All 8 relational tables (`hosts`, `quiz_rooms`, `participants`, `questions`, `quiz_sessions`, `answers`, `scores`, `leaderboard`)
- Strict Row Level Security (RLS) policies preventing participants from reading `correct_index`/`explanation` or mutating room state
- Atomic PostgreSQL RPC functions (`submit_answer`, `get_active_question`) using database `now()` clock
- Realtime replication enabled on `quiz_rooms`, `quiz_sessions`, `participants`, and `leaderboard`

To apply it:
1. Create a Supabase project.
2. Open **SQL Editor** and run `supabase/migrations/001_signal_arena.sql`.
3. Add your project keys (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) to `.env`.

---

## Automated Multiplayer Verification

Run the end-to-end automated test suite simulating **1 host + 6 concurrent participants**:

```bash
npm run test:e2e
```

It verifies:
- Scoring math (`141.67 > 133.33 > 116.67 > 0`) and tie-breaker / shared-rank logic
- All 15 DSP questions (5 Easy, 5 Moderate, 5 Challenging)
- Host authentication & rejection of invalid credentials
- Duplicate name prevention & invalid room code handling
- Participant RBAC blocking across all 8 host control events
- Zero answer/explanation/future-question leaks while a question is active
- Pre-start participant removal & question editing
- Answer locking (double submission rejection)
- Host pause/resume sync & blocked submissions while paused
- Disconnect & reconnect state preservation
- Server-side automatic timer expiration
- Final podium standings calculation

---

## Deployment Instructions

SIGNAL ARENA builds into a single lightweight Node.js server (`dist/` + `dist-server/`) that supports persistent WebSockets.

### Option A: Render / Railway / Fly.io (Recommended)
1. Push the repository to GitHub.
2. Create a new Web Service with:
   - **Runtime:** Node 24
   - **Build Command:** `npm install && npm run build`
   - **Start Command:** `npm start`
3. Set environment variables:
   - `PORT=3001` (or platform default)
   - `HOST_EMAIL` & a strong `HOST_PASSWORD`
   - `PUBLIC_BASE_URL=https://your-deployed-domain`
   - `DATABASE_PATH=/data/signal-arena.db` (attach a persistent volume at `/data`)
4. Share the generated room QR code or `/join/<CODE>` URL with your class.

### Option B: Classroom Local Wi-Fi / College LAN
1. Run `npm run build && npm start` on the instructor's laptop with `PUBLIC_BASE_URL=http://<LAPTOP_IP>:3001`.
2. Ensure firewall allows inbound TCP on port `3001`.
3. Open **Projector Mode** on the lecture hall screen — students scan the QR code from their phones on the same Wi-Fi.

---

## Project Structure

```
Signal_Quiz/
├── shared/
│   ├── types.ts              # Shared TypeScript interfaces & DTOs
│   ├── questions.ts          # 15 technically verified 24EC601 Unit I Signal MCQs
│   └── scoring.ts            # Correctness-first speed scoring & tie-breaker engine
├── server/
│   ├── db.ts                 # SQLite 8-table schema, scrypt auth, persistence layer
│   ├── engine.ts             # Authoritative state machine, timers, scoring & QR cache
│   └── index.ts              # Express REST API, Socket.IO real-time gateway, static host
├── supabase/
│   └── migrations/
│       └── 001_signal_arena.sql  # Production Supabase PostgreSQL + RLS + RPC schema
├── src/
│   ├── components/           # SignalBackground, Logo, CountdownTimer, Leaderboard,
│   │                         # AnswerReveal, WinnersPodium, QuestionEditorModal
│   ├── lib/                  # api.ts, socket.ts, timer.ts, sound.ts
│   └── pages/                # Landing, HostLogin, HostDashboard, PresentationMode,
│                             # ParticipantJoin, ParticipantArena
└── tests/
    └── multiplayer-test.ts   # Automated 1-host + 6-participant E2E test suite
```
