# Exchange (`bino`)

A full-stack cryptocurrency exchange and live market explorer built with **Bun**, **Express**, **MongoDB**, **React**, and **TanStack Query**.

---

## Project Goal

Build a clean, production-patterned web application that separates **account security** from **public market data**:

1. **Authentication & Session Management**: Secure user accounts with `HttpOnly` JWT cookies, Zod runtime validation, `bcryptjs` password hashing, and automated welcome emails via Resend.
2. **Real-Time Market Explorer**: Display live spot prices and 24-hour percentage changes directly from Binance's public market data API, kept fresh with TanStack Query polling.
3. **Future Trading Views (Roadmap)**: Expand `/stocks` into per-pair trading views with candlestick charts (`/klines`) and order books (`/depth`).

---

## Architecture

The frontend communicates with **two distinct origins** using separate Axios clients so session cookies are never leaked to third-party APIs:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         Frontend (React + Bun)                          │
│                         http://localhost:3000                           │
│                                                                         │
│   Zustand (User state)  ◄──►  TanStack Query (Server state & polling)   │
│                                                                         │
│     ┌───────────────────────────┐   ┌───────────────────────────────┐   │
│     │  src/lib/api.ts           │   │  src/lib/binance.ts           │   │
│     │  withCredentials: true    │   │  No cookies / public only     │   │
│     └─────────────┬─────────────┘   └───────────────┬───────────────┘   │
└───────────────────┼─────────────────────────────────┼───────────────────┘
                    │ HttpOnly Cookie (JWT)           │ HTTPS (CORS: *)
                    ▼                                 ▼
┌───────────────────────────────────────┐   ┌─────────────────────────────┐
│       Backend (Bun + Express 5)       │   │   Binance Public Data API   │
│        http://localhost:4000          │   │ data-api.binance.vision/    │
│                                       │   │ api/v3                      │
│  • Zod env & request validation       │   │                             │
│  • bcryptjs password hashing          │   │  • GET /ticker/24hr         │
│  • JWT stored in HttpOnly cookie      │   │    (polled every 10s)       │
└───┬───────────────────────────────┬───┘   └─────────────────────────────┘
    │                               │
    ▼                               ▼
┌─────────────────────┐   ┌─────────────────────┐
│   MongoDB (Docker)  │   │     Resend API      │
│   localhost:27017   │   │   Welcome Emails    │
└─────────────────────┘   └─────────────────────┘
```

### Key Architectural Decisions

- **`HttpOnly` Cookie + JWT**: Instead of storing tokens in `localStorage`, the backend signs a 1-day JWT and sets it in an `HttpOnly`, `SameSite=Lax` cookie (`session`). Browser JavaScript cannot read the raw token, reducing XSS token-theft risk.
- **Separate Axios Clients**:
  - `Frontend/src/lib/api.ts` targets `http://localhost:4000/api` with `withCredentials: true` and normalizes backend error messages via a response interceptor.
  - `Frontend/src/lib/binance.ts` targets `https://data-api.binance.vision/api/v3` without credentials.
- **State Separation**:
  - **TanStack Query** manages async server state (`["session"]` via `useSession`, mutations via `useAuth`, and 10-second polling `["markets", symbols]` via `useMarkets`).
  - **Zustand** (`useAuthStore`) holds only the minimal shared `user` object (`id`, `username`, `email`).
- **Fail-Safe Startup & Emails**:
  - `Backend/src/lib/env.ts` validates all environment variables at startup using Zod (enforcing a 32+ character `JWT_SECRET`).
  - `Backend/src/lib/email.ts` falls back to terminal previews when `RESEND_API_KEY` is unset and never fails signup if email delivery fails.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Runtime** | Bun |
| **Backend** | Express 5, Mongoose, Zod, `bcryptjs`, `jsonwebtoken`, `cookie-parser`, `cors`, Resend |
| **Frontend** | React 19, React Router, TanStack Query, Zustand, Axios, Tailwind CSS v4 |
| **Database** | MongoDB 8 (via Docker Compose) |

---

## Project Structure

```text
bino/
├── docker-compose.yml              # Local MongoDB 8 container with persistent volume
├── Readme.md
├── Backend/
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts                # Express app, CORS, parsers, health & auth routes
│       ├── types.d.ts              # Extends Express Request with userId
│       ├── controllers/
│       │   └── auth.controllers.ts # signup, signin, me, logout handlers
│       ├── lib/
│       │   ├── db.ts               # Mongoose connection
│       │   ├── email.ts            # Resend welcome email + terminal preview fallback
│       │   └── env.ts              # Zod environment schema validation
│       ├── middlewares/
│       │   └── auth.middleware.ts  # requireUser JWT cookie verification
│       ├── models/
│       │   └── user.model.ts       # User schema (username, email, hidden password)
│       ├── routes/
│       │   └── auth.routes.ts      # /api/auth/* route definitions
│       └── utils/
│           ├── session.ts          # createSession & clearSession cookie helpers
│           └── validation.ts       # Zod signup & signin schemas
└── Frontend/
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── App.tsx                 # QueryClientProvider + BrowserRouter + routes
        ├── frontend.tsx            # React root mount
        ├── index.css               # Tailwind v4 & component utility styles
        ├── index.html
        ├── index.ts                # Bun fullstack dev server
        ├── components/
        │   ├── AuthFrom.tsx        # Shared Login / Signup form
        │   ├── MarketRow.tsx       # Formatted crypto pair row
        │   ├── Navbar.tsx          # Dynamic navigation & logout action
        │   ├── PageLayout.tsx      # Shared header + page shell
        │   └── ProtectedRoute.tsx  # Session guard with destination redirect memory
        ├── hooks/
        │   ├── useAuth.ts          # useSignup, useSignin, useLogout mutations
        │   ├── useMarket.ts        # useMarkets 10s polling query for Binance data
        │   └── useSession.ts       # useSession query restoring /api/auth/me
        ├── lib/
        │   ├── api.ts              # Backend Axios instance (withCredentials: true)
        │   ├── binance.ts          # Public Binance Data API Axios instance
        │   └── format.ts           # Pair & decimal precision formatters
        ├── pages/
        │   ├── Home.tsx
        │   ├── Login.tsx
        │   ├── Profile.tsx
        │   ├── Signup.tsx
        │   └── Stocks.tsx          # Live 10-pair spot markets table
        └── store/
            └── useAuthStore.ts     # Global user state
```

---

## API Endpoints & App Routes

### Backend Endpoints (`http://localhost:4000`)

| Method | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Health check (`{ ok: true }`) |
| `POST` | `/api/auth/signup` | Public | Validate input, hash password, create user, send welcome email, set `session` cookie |
| `POST` | `/api/auth/signin` | Public | Verify credentials and set `session` cookie |
| `GET` | `/api/auth/me` | Protected (`requireUser`) | Return current signed-in user |
| `POST` | `/api/auth/logout` | Public | Clear `session` cookie |

### Frontend Routes (`http://localhost:3000`)

| Path | Page | Access |
| --- | --- | --- |
| `/` | Home | Public |
| `/login` | Login | Public (redirects if signed in) |
| `/signup` | Signup | Public (redirects if signed in) |
| `/profile` | Profile | Protected (`ProtectedRoute`) |
| `/stocks` | Spot Markets | Protected (`ProtectedRoute`) |

---

## Getting Started

### 1. Start MongoDB with Docker

From the root `bino/` directory:

```bash
docker compose up -d
```

### 2. Configure Backend Environment

Create `Backend/.env`:

```env
PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017/bino
JWT_SECRET=replace-with-a-random-secret-at-least-32-characters
CLIENT_ORIGIN=http://localhost:3000
NODE_ENV=development
RESEND_API_KEY=
EMAIL_FROM=Exchange <onboarding@resend.dev>
```

Generate a strong `JWT_SECRET` with Bun:

```bash
bun -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3. Install Dependencies & Run

Start the **Backend** (port `4000`):

```bash
cd Backend
bun install
bun dev
```

Start the **Frontend** (port `3000`) in a second terminal:

```bash
cd Frontend
bun install
bun dev
```

Open `http://localhost:3000` in your browser.

### 4. Typechecking

```bash
cd Backend && bun check
cd Frontend && bun check
```

---

