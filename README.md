<div align="center">

# ✈️ Duo

### A Private, Real-Time Chat Built for Exactly Two People

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

**A simple, private, real-time chat for exactly two people, with an aviation theme.**

</div>

---

## 🎯 What Is This?

**Duo** is a two-person-only messenger: no sign-up, no groups, no public rooms — just the two accounts an admin creates from the command line. Messages travel over a WebSocket and persist in PostgreSQL, so the conversation survives refreshes, device switches and reconnects, with WhatsApp-style typing/online/last-seen indicators and an aviation-themed delivery ticker.

---

## 🚀 Key Features

- 🔐 **Two accounts only** — each person has a username and password created by the admin from the CLI; there is no sign-up, so nobody else can join
- ⚡ **Real-time** — messages arrive instantly over a WebSocket and are saved in PostgreSQL, so the chat survives a refresh, another device, or a reconnect
- 👁️ **Hidden until Reveal** — bubbles show dots until you tap **Reveal** (or **Reveal all**); they hide again after 20 seconds, on **Hide all**, or when you switch away from the app
- ↩️ **Reply** — swipe a message right (finger or mouse) or tap ↩; the reply quotes the original, and tapping the quote jumps to it
- 🧹 **Clear chat (just for you)** — wipes your own view only; your partner keeps the full history and new messages keep arriving for both
- 🟢 **Typing, online & last seen** — *typing…*, *online*, or *last seen today at 3:45 PM*, WhatsApp-style
- 🕐 **India time** — every timestamp is shown in IST on a 12-hour clock
- 🗑️ **Delete for both** — deleting a message you sent removes it for both people
- 🚪 **Session-only sign-in** — closing the tab or browser signs you out; a normal refresh keeps you signed in
- ✈️ **Delivery ticks** — ⏱ sending → ✈ sent (saved on the server) → 🛰 delivered (reached the other device)
- 😀 **Emoji picker, light/dark mode, mobile-first layout**

---

## 🔒 Privacy Model

Messages are protected by your login, by server-side access checks (only the two members can read the conversation), and by HTTPS once deployed. They are **not end-to-end encrypted** — whoever runs the server or has the database can read them. *(An end-to-end encrypted version was built in Phase 4 and removed at the owners' request to keep the app simple; its code is kept in `archive/phase4-e2ee.zip`.)*

---

## 🛠️ Tech Stack

**Backend:** FastAPI (Python 3.12) · PostgreSQL · SQLAlchemy + Alembic · Argon2id · WebSocket
**Frontend:** React · Vite · TypeScript · Tailwind CSS
**Infra:** Docker Compose · Render

---

## 📁 Project Layout

```
.
├── docker-compose.yml       # local PostgreSQL 16 (loopback only) + duo_test database
├── .env.example             # POSTGRES_* for docker compose
├── archive/phase4-e2ee.zip  # removed end-to-end encryption code (for reference)
├── docs/websocket-protocol.md  # messaging HTTP + WebSocket protocol
├── backend/
│   ├── .venv/                 # Python 3.12 virtual environment (not committed)
│   ├── .env.example
│   ├── requirements.txt / requirements-dev.txt
│   ├── alembic.ini, alembic/versions/
│   ├── app/
│   │   ├── main.py        # app factory, middleware (hosts, CORS, origin check, security headers)
│   │   ├── config.py      # env-based settings
│   │   ├── db.py, models.py  # users, sessions, conversations, members, messages
│   │   ├── security.py    # Argon2id, session tokens, CSRF HMAC
│   │   ├── rate_limit.py  # sliding-window limiters (login failures, message sends)
│   │   ├── users.py, cli.py  # account provisioning (CLI only, max 2 users)
│   │   ├── auth/           # login, logout, session checks
│   │   └── messaging/      # HTTP routes, WebSocket endpoint, service, connection manager
│   └── tests/              # pytest, runs against duo_test
└── frontend/                # React + Vite + TypeScript + Tailwind
    └── src/
        ├── api/            # fetch client, auth + messaging calls
        ├── messaging/      # protocol types, ChatSocket, useConversation
        ├── components/chat/  # header, message list, bubble (swipe-to-reply), composer, emoji picker
        └── screens/        # LoginScreen, ChatScreen
```

---

## ⚙️ First-Time Setup

Requires **Docker Desktop**, **Python 3.12** and **Node 20+**.

```bash
# 1. Secrets (use long random values; keep the two files' DB passwords in sync)
cp .env.example .env
cp backend/.env.example backend/.env
python -c "import secrets; print(secrets.token_urlsafe(48))"  # → SECRET_KEY in backend/.env

# 2. Database
docker compose up -d --wait

# 3. Backend virtual environment (always use backend/.venv)
cd backend
py -3.12 -m venv .venv                                        # macOS/Linux: python3.12 -m venv .venv
.venv/Scripts/python -m pip install -r requirements-dev.txt    # macOS/Linux: .venv/bin/python
.venv/Scripts/python -m alembic upgrade head

# 4. Create the two accounts (password prompt is hidden; minimum length = MIN_PASSWORD_LENGTH, default 12)
.venv/Scripts/python -m app.cli create-user --username mayur --display-name Mayur
.venv/Scripts/python -m app.cli create-user --username friend --display-name Friend

# 5. Frontend
cd ../frontend && npm install
```

### Run

```bash
# terminal 1: API on 127.0.0.1:8000
cd backend && .venv/Scripts/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --ws-max-size 65536 --reload

# terminal 2: UI on http://localhost:5173 (proxies /api to the backend)
cd frontend && npm run dev
```

### Trying It With Two People On One Computer

Cookies are per host, so `localhost` and `127.0.0.1` behave like two separate browsers:

1. In `backend/.env` set `ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173` and restart the API.
2. Window A: `http://localhost:5173` → sign in as the first account.
3. Window B: `http://127.0.0.1:5173` (or a private window / another browser) → sign in as the second account.
4. Chat: messages appear instantly on the other side. Reply, delete, and Clear chat as described above.

On phones on the same Wi-Fi, also add `http://<PC-IP>:5173` to `ALLOWED_ORIGINS` and the IP to `ALLOWED_HOSTS`. *(Safari on iPhone needs HTTPS for the login cookie; that comes with deployment in Phase 6.)*

---

## 🧪 Tests

```bash
cd backend && .venv/Scripts/python -m pytest   # uses TEST_DATABASE_URL (duo_test), wiped per test
cd frontend && npm run build                   # type-check + production build
```

## 🗄️ Migrations

```bash
cd backend
.venv/Scripts/python -m alembic upgrade head
.venv/Scripts/python -m alembic revision --autogenerate -m "describe change"
.venv/Scripts/python -m alembic check          # fails if models and migrations disagree
```

## 👤 Account Administration

```bash
python -m app.cli list-users
python -m app.cli set-password --username mayur     # also signs mayur out everywhere
python -m app.cli revoke-sessions --username mayur
python -m app.cli deactivate-user --username mayur
python -m app.cli activate-user --username mayur
python -m app.cli purge-sessions                    # delete expired/revoked session rows
```

---

## 📡 API

| Method | Path | Auth | Notes |
|---|---|---|---|
| GET | `/api/health` | – | `{"status":"ok"}` or 503 |
| POST | `/api/auth/login` | – | `{username, password}` → session cookie + `{user, csrfToken, expiresAt}`; generic 401; 429 when rate-limited |
| GET | `/api/auth/me` | cookie | current user, or 401 |
| POST | `/api/auth/logout` | cookie + CSRF | ends the session and its live connections |
| GET | `/api/conversations` | cookie | the single shared conversation |
| GET | `/api/conversations/{id}/messages` | cookie | history (before / after cursors, limit ≤ 100), minus anything you cleared |
| GET | `/api/conversations/{id}/deletions?since=` | cookie | deletions missed while offline |
| POST | `/api/conversations/{id}/clear` | cookie + CSRF | clear chat for you only |
| DELETE | `/api/messages/{id}` | cookie + CSRF | delete your own message for both of you |
| WS | `/api/ws/chat` | cookie + allowed Origin | live messages, replies, delivery receipts, deletions |

Full protocol: [`docs/websocket-protocol.md`](./docs/websocket-protocol.md).

---

## 🛡️ Security Notes

- **Passwords:** Argon2id; unknown usernames take the same time as wrong passwords; generic errors.
- **Sessions:** random 256-bit token in an `HttpOnly`, `SameSite=Strict` cookie (`Secure` + `__Host-` in production); only its hash is stored; 12h lifetime, 60min idle timeout; logout and password changes end sessions immediately.
- **CSRF and origins:** CSRF token on every state-changing request; requests and WebSockets must come from an allowed origin; trusted hosts only.
- **Rate limits:** login failures per username/IP and messages per user. These are in memory, so the API runs as a single process (more workers would need e.g. Redis).
- **Messages:** sender always taken from the session; replies must point to a live message in the same conversation; 4000-character limit; deleting wipes the text; message text is never logged.
- **Headers:** no-store caching, nosniff, no framing, no-referrer, noindex.

---

## 📋 Status

| Phase | Scope | Status |
|---|---|---|
| 1–3 | UI, accounts and sessions, real-time messaging | ✅ |
| 4 | End-to-end encryption | Built, then removed by request (archived) |
| Simplification | Login straight to chat, reply, clear chat, aviation theme | ✅ |
| 5 | Auto-hide/sign-out on inactivity, retention policy | Planned |
| 6 | Security testing, Docker Compose + Caddy HTTPS deployment | Planned |
