# Hadra (هدرة)

**Hadra** is a browser-based chat application for one-to-one and group conversations. It lets people exchange messages in real time while keeping delivery status, unread activity, and conversation history synchronized.

The name comes from the Algerian Darija word for “talk.”

**Live demo:** [Try Hadra](https://real-time-chat-app-xi-liart.vercel.app/)

**Demo account:** `text@example.com`  
**Password:** `testtest`

> This demo account is public. Please don’t use it for personal or sensitive information.

![Hadra chat interface showing a conversation, message status, and conversation list](chat.png)

## Features

- Register, sign in, search for people, and start private or group conversations.
- Send messages with online presence, typing indicators, delivery and read status, and unread counts.
- Edit or delete your own messages.
- Load older messages as you scroll through a conversation.
- Reconnect after a dropped connection and synchronize missed messages without duplicating them.
- Share image or document attachments when Cloudinary is configured.

## Authentication and authorization

- Users register and sign in to access Hadra.
- Short-lived access tokens and refresh tokens in HTTP-only cookies maintain sessions.
- Refresh tokens are stored so sessions can be revoked on logout.
- Conversation membership is checked before users can read messages or join live chat rooms.
- Users can edit or delete only their own messages.

## Architecture

Hadra separates regular application requests from live communication:

```text
Browser
  ├── React client ── REST API ── PostgreSQL
  │         └──────── Socket.IO ── Realtime server
  │                                    └── Redis
  └── Signed attachment upload ── Cloudinary
```

- **REST API:** Handles application requests and persisted data.
- **Socket.IO:** Delivers live messages, presence, typing activity, and receipt updates.
- **PostgreSQL:** Stores users, conversations, memberships, messages, and read receipts.
- **Redis:** Tracks presence and distributes Socket.IO events between server instances.
- **Cloudinary:** Stores attachments uploaded directly by the browser using signed upload details.

## Tech stack

| Area | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Client state | Zustand, TanStack Query |
| Backend | Node.js, Express, Socket.IO |
| Validation | Zod |
| Database and ORM | PostgreSQL, Prisma |
| Realtime coordination | Redis |
| Attachments | Cloudinary |
| Testing | Vitest |

## Engineering decisions

### Cursor-based message history

Older messages are loaded using a cursor rather than an offset. New messages can arrive while someone is viewing a conversation; cursor pagination keeps the next history request anchored to the correct point instead of shifting with the changing list.

### Idempotent message delivery

The client creates a message UUID before sending. If the connection drops after the server saves a message but before the client receives confirmation, the client can retry with the same ID. The server upserts by that ID, and the client merges by ID, preventing duplicate messages while reconciling optimistic UI state with the server response.

### Soft deletion

Deleted messages are marked rather than removed from the database. This preserves conversation ordering and keeps related records, such as read receipts, consistent.

### Authorization at realtime boundaries

Conversation membership is checked before a user reads messages or joins a live chat room. This applies access control to realtime operations as well as regular application requests.

### Revocable refresh sessions

Access tokens are short-lived, and refresh tokens are stored in PostgreSQL. Persisting refresh tokens makes it possible to revoke a session when a user logs out, rather than relying only on a token that remains valid until expiry.

### Clear division of client data responsibilities

Zustand manages client-side application state, while TanStack Query manages server data. This separates interactive UI state from data fetched and synchronized with the API.

### Direct, signed attachment uploads

The API provides signed upload details so the browser can upload files directly to Cloudinary. This avoids routing file contents through the API server while keeping the signing secret on the server.

## API and realtime interface

Hadra uses two communication styles for different jobs:

| Interface | Responsibility |
|---|---|
| REST API | Application requests and persisted data |
| Socket.IO | Live messages, presence, typing indicators, and delivery/read updates |

Inputs are validated with Zod. Access to conversations is checked against membership before protected conversation data or realtime rooms are accessed.

## Run locally

### Prerequisites

- Node.js **22.12+** or **20.19+**
- PostgreSQL
- Redis

Create an empty PostgreSQL database before starting the API.

### 1. Clone the repository

```bash
git clone https://github.com/mayaalla/Real-Time-ChatApp.git
cd Real-Time-ChatApp
```

### 2. Configure the backend environment

Provide the following values to the backend. For local PostgreSQL, `DATABASE_URL` and `DIRECT_URL` can use the same connection string. Some hosted providers supply separate pooled and direct database URLs.

```dotenv
PORT=4000
DATABASE_URL=postgresql://USER:PASSWORD@localhost:5432/hadra
DIRECT_URL=postgresql://USER:PASSWORD@localhost:5432/hadra
REDIS_URL=redis://localhost:6379
CORS_ORIGIN=http://localhost:5173
JWT_ACCESS_SECRET=
JWT_REFRESH_SECRET=
```

Use two different random JWT secrets of at least 32 characters. Generate local secrets with:

```bash
openssl rand -hex 32
```

To enable attachments, also provide `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`.

Never commit real credentials or expose secrets in frontend variables.

### 3. Start the API

Run these commands from the backend project:

```bash
npm ci
npm run db:generate
npm run db:deploy
npm run dev
```

The API runs on port `4000` by default.

### 4. Start the frontend

In a second terminal, run these commands from the frontend project:

```bash
npm ci
cp .env.example .env
npm run dev
```

The frontend runs on [http://localhost:5173](http://localhost:5173). Its example configuration points the REST API and Socket.IO client to `http://localhost:4000`.

Register two accounts in separate browser sessions to try a conversation.

## Run with Docker

Docker Compose runs the frontend and API in containers. PostgreSQL and Redis are not started locally; the API connects to an external Neon database and Upstash Redis.

Provide the API with:

- `DATABASE_URL` using Neon’s pooled connection URL
- `DIRECT_URL` using Neon’s direct connection URL
- Separate `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` values
- `REDIS_URL` using Upstash’s `rediss://` TCP URL

Build and start the application from the project root:

```bash
docker compose build
docker compose up -d
docker compose ps
```

Open [http://localhost:5173](http://localhost:5173). The frontend is served through Nginx, and the API is available at [http://localhost:4000](http://localhost:4000). The API health check is available at `/api/health`.

View service logs with:

```bash
docker compose logs -f backend
```

Stop the application with:

```bash
docker compose down
```

Migrations are not run automatically when the API starts. Apply pending Prisma migrations explicitly before starting the application:

```bash
docker compose --profile tools run --rm migrate
```

> This migration command changes the Neon database schema. For a frontend and API deployed on different hosts, set `VITE_API_URL` and `VITE_SOCKET_URL` to the browser-accessible API origin, and set `CORS_ORIGIN` to the frontend origin. Rebuild the frontend image after changing its Vite variables: those values are embedded at build time. Container-only hostnames such as `http://backend:4000` are not accessible from a user’s browser.

## Tests and validation

Run the backend tests and type check from the backend project:

```bash
npx vitest run
npm run typecheck
```

Build the frontend from the frontend project:

```bash
npm run build
```

The backend test suite covers conversation access, message edits and deletion, receipts, typing, and client message-cache behavior. The project validation reported for this version is **32 passing tests**, a successful backend type check, and a successful frontend build.

## Contact

[ mayaalla on GitHub ](https://github.com/mayaalla)
