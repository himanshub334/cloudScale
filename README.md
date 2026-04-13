# CloudScale — Production Microservices Dashboard

Full-stack, production-ready rewrite of the CloudScale dashboard.  
**Next.js 15 · TypeScript · Prisma ORM · PostgreSQL · Real JWT Auth · Vercel**

---

## Architecture

```
cloudscale/
├── prisma/
│   ├── schema.prisma         # PostgreSQL schema (Users, Tasks, Notifications, PipelineRuns)
│   └── seed.ts               # Seed script — hashes passwords, inserts demo data
├── src/
│   ├── app/
│   │   ├── layout.tsx        # Root layout with AuthProvider
│   │   ├── page.tsx          # Root → redirects to /login or renders DashboardShell
│   │   ├── globals.css       # All CSS (design tokens, components, responsive)
│   │   ├── login/
│   │   │   ├── page.tsx      # Server component (redirects if already authed)
│   │   │   └── LoginClient.tsx
│   │   └── api/
│   │       ├── auth/
│   │       │   ├── login/    # POST — bcrypt verify → sign JWT → set httpOnly cookie
│   │       │   ├── logout/   # POST — clear cookie
│   │       │   └── me/       # GET  — validate cookie/Bearer → return user
│   │       ├── tasks/
│   │       │   ├── route.ts  # GET (filter/search) · POST (create)
│   │       │   └── [id]/     # PATCH (update/cycle) · DELETE
│   │       ├── users/
│   │       │   ├── route.ts  # GET · POST (admin only)
│   │       │   └── [id]/     # PATCH (toggle status) · DELETE (admin only)
│   │       ├── notifications/
│   │       │   ├── route.ts  # GET · PATCH (mark all read)
│   │       │   └── [id]/     # PATCH (mark read) · DELETE
│   │       ├── pipeline/     # GET (history) · POST (save run)
│   │       └── metrics/      # GET (generated sparkline data)
│   ├── components/
│   │   ├── DashboardShell.tsx  # Main client shell — data fetching, state, handlers
│   │   ├── Charts.tsx          # Sparkline + Donut SVG components
│   │   └── tabs/
│   │       ├── Dashboard.tsx
│   │       ├── Tasks.tsx
│   │       ├── Users.tsx
│   │       ├── Metrics.tsx
│   │       ├── Pipeline.tsx
│   │       ├── Notifications.tsx
│   │       └── Profile.tsx
│   ├── hooks/
│   │   └── useAuth.tsx         # Auth context — login/logout/session
│   ├── lib/
│   │   ├── prisma.ts           # Singleton Prisma client (serverless-safe)
│   │   ├── auth.ts             # JWT sign/verify via jose (Edge-compatible)
│   │   ├── api.ts              # Response helpers (ok/err/handleError)
│   │   └── client.ts           # Typed API client for all endpoints
│   ├── middleware.ts            # Auth guard — redirects unauthenticated requests
│   └── types/index.ts          # Shared TypeScript types
├── vercel.json                 # Vercel deploy config
├── .env.example
└── package.json
```

---

## What Changed vs. Original

| Concern         | Original (prototype)                        | Production version                                  |
|-----------------|---------------------------------------------|-----------------------------------------------------|
| **Auth**        | `btoa()` fake JWT, passwords in source      | Real `HS256` JWT via `jose`, bcrypt hashing          |
| **Cookies**     | `localStorage` / in-memory                 | `httpOnly; Secure; SameSite=Lax` cookie             |
| **Database**    | Hardcoded JS arrays                         | PostgreSQL via Prisma ORM                           |
| **API**         | None — all state in components              | Full REST API with Zod validation, role guards       |
| **Middleware**  | None                                        | Edge middleware — auth guard on every route         |
| **Types**       | Loose JS                                    | Strict TypeScript throughout                        |
| **Error handling**| Silent failures                           | Zod validation, structured error responses, toasts  |
| **Pipeline runs**| In-memory (lost on refresh)               | Persisted to PostgreSQL after each run              |
| **Notifications**| In-memory                                | Persistent DB, read state survives refresh          |

---

## Local Development

### 1. Clone & Install

```bash
git clone <your-repo>
cd cloudscale
npm install
```

### 2. Set up Database

Use any PostgreSQL provider. For free options:
- [Neon](https://neon.tech) — serverless Postgres, has free tier
- [Supabase](https://supabase.com) — free tier with 500MB
- [Railway](https://railway.app) — simple, cheap

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Fill in:

```env
DATABASE_URL="postgresql://user:pass@host:5432/cloudscale?sslmode=require&pgbouncer=true"
DIRECT_URL="postgresql://user:pass@host:5432/cloudscale?sslmode=require"
JWT_SECRET="your-min-32-char-secret-here"
```

> **Neon tip:** Neon gives you both a pooled URL (use for `DATABASE_URL`) and a direct URL (use for `DIRECT_URL`).

### 3. Migrate & Seed

```bash
npm run db:push     # push schema to DB (dev)
npm run db:seed     # seed demo users + data
```

### 4. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

**Demo credentials:**

| Email                    | Password   | Role      |
|--------------------------|------------|-----------|
| admin@cloudscale.io      | admin123   | admin     |
| priya@cloudscale.io      | priya123   | engineer  |
| liam@cloudscale.io       | liam123    | engineer  |
| sofia@cloudscale.io      | sofia123   | viewer    |

---

## Deploy to Vercel

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "feat: production CloudScale dashboard"
git remote add origin https://github.com/yourname/cloudscale.git
git push -u origin main
```

### 2. Import on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import your GitHub repo
3. Framework preset: **Next.js** (auto-detected)

### 3. Add Environment Variables

In Vercel Dashboard → Settings → Environment Variables:

```
DATABASE_URL      = postgresql://...    (pooled, with pgbouncer=true)
DIRECT_URL        = postgresql://...    (direct, no pgbouncer)
JWT_SECRET        = <run: openssl rand -base64 64>
```

### 4. Deploy

Click **Deploy**. The `vercel.json` build command runs:
```
prisma generate && prisma migrate deploy && next build
```

### 5. Seed Production DB

After first deploy:

```bash
# One-time — set DATABASE_URL to your production DB first
npx prisma migrate deploy
DATABASE_URL="your-prod-url" npm run db:seed
```

---

## API Reference

All endpoints require authentication via cookie (set on login) or `Authorization: Bearer <token>`.

| Method | Path                          | Role        | Description                  |
|--------|-------------------------------|-------------|------------------------------|
| POST   | /api/auth/login               | public      | Login, sets httpOnly cookie  |
| POST   | /api/auth/logout              | any         | Clear session cookie         |
| GET    | /api/auth/me                  | any         | Get current user from session|
| GET    | /api/tasks                    | any         | List tasks (filter/search)   |
| POST   | /api/tasks                    | engineer+   | Create task                  |
| PATCH  | /api/tasks/:id                | engineer+   | Update task / cycle status   |
| DELETE | /api/tasks/:id                | engineer+   | Delete task (own or admin)   |
| GET    | /api/users                    | any         | List users                   |
| POST   | /api/users                    | admin       | Create user                  |
| PATCH  | /api/users/:id                | admin       | Update user / toggle status  |
| DELETE | /api/users/:id                | admin       | Delete user                  |
| GET    | /api/notifications            | any         | List notifications           |
| PATCH  | /api/notifications?markAllRead=true | any  | Mark all as read             |
| PATCH  | /api/notifications/:id        | any         | Mark single as read          |
| DELETE | /api/notifications/:id        | any         | Delete notification          |
| GET    | /api/pipeline                 | any         | Get pipeline run history     |
| POST   | /api/pipeline                 | engineer+   | Save pipeline run to DB      |
| GET    | /api/metrics                  | any         | Get service metrics data     |

---

## Security Notes

- Passwords are hashed with **bcrypt** (cost factor 12) — never stored plain
- JWTs are signed with **HS256** — upgrade to RS256 + key rotation for enterprise
- Session cookie is **httpOnly** — XSS cannot steal it
- **Middleware** blocks every unauthenticated page/API request at the Edge
- Role guards on every mutating API route
- Zod validates all incoming request bodies
