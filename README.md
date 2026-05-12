# 🔐 Auth Engine

*A Next.js 15 + T3 Stack authentication engine built from scratch — because every app deserves a solid auth foundation.*

---

## What Is This?

This is a **complete authentication engine** built on top of the T3 Stack. It's not just another starter template — it's a thoughtfully put-together auth system that handles real-world concerns like role-based access, social logins, session management, and protected API routes.

Whether you're building a side project or a production app, this gives you a **rock-solid starting point** so you can focus on building features your users actually care about.

---

## Features

- **🔑 NextAuth.js v5 (beta)** — Modern, flexible authentication with a clean API
- **👤 Google & GitHub OAuth** — Social login out of the box
- **🛡️ Role-Based Access Control** — Users get a `role` field (`admin` | `user`) baked right into the session
- **🔒 Protected tRPC Procedures** — `protectedProcedure` ensures only authenticated users hit your sensitive endpoints
- **🐘 PostgreSQL + Drizzle ORM** — Type-safe database layer with migrations
- **⚡ tRPC** — End-to-end typesafe APIs (no more writing client-side fetch wrappers)
- **🎨 shadcn/ui + Tailwind CSS** — Clean, modern UI components
- **⚙️ T3 Config** — Environment validation with `@t3-oss/env-nextjs` so you never ship without required env vars

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | [Next.js 15](https://nextjs.org) (App Router) |
| Auth | [NextAuth.js 5.0.0-beta.25](https://next-auth.js.org) |
| Auth Adapter | `@auth/drizzle-adapter` |
| Database | PostgreSQL via [Drizzle ORM](https://orm.drizzle.team) |
| API Layer | [tRPC v11](https://trpc.io) |
| Styling | [Tailwind CSS 4](https://tailwindcss.com) + [shadcn/ui](https://ui.shadcn.com) |
| Validation | [Zod](https://zod.dev) |
| Env Validation | `@t3-oss/env-nextjs` |
| Data Fetching | `@tanstack/react-query` |

---

## Quick Start

### 1. Clone & Install

```bash
git clone <your-repo-url>
cd auth-engine
npm install
```

### 2. Set Up Environment

Copy the example env and fill in your secrets:

```bash
cp .env.example .env
```

Edit `.env` and add your credentials:

```env
DATABASE_URL="postgresql://postgres:yourpassword@localhost:5432/auth-engine"
AUTH_SECRET="your-secret-key-here"

# Google OAuth
AUTH_GOOGLE_ID="your-google-client-id"
AUTH_GOOGLE_SECRET="your-google-client-secret"

# GitHub OAuth
AUTH_GITUB_ID="your-github-client-id"
AUTH_GITHUB_SECRET="your-github-client-secret"
```

> 💡 **Need OAuth credentials?**
> - Google: [Google Cloud Console](https://console.cloud.google.com/apis/credentials)
> - GitHub: [GitHub Developer Settings](https://github.com/settings/developers)

### 3. Set Up the Database

**Option A — Docker (Recommended):**

```bash
chmod +x start-database.sh
./start-database.sh
```

This spins up a PostgreSQL container automatically. It'll even generate a secure password for you if you're still using the default.

**Option B — Manual PostgreSQL:**

Create a database named `auth-engine` (or whatever your `.env` says), then run:

```bash
npx drizzle-kit push
```

### 4. Run the Dev Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — you should see the app running. Hit **Sign in** to authenticate via Google or GitHub.

---

## Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts   ← NextAuth route handler
│   │   └── trpc/[trpc]/route.ts          ← tRPC API endpoint
│   ├── _components/
│   │   └── post.tsx                       ← Reusable post component (client)
│   ├── layout.tsx                         ← Root layout with TRPC provider
│   └── page.tsx                           ← Home page with auth state
├── server/
│   ├── api/
│   │   ├── root.ts                        ← tRPC app router (registers all routers)
│   │   └── routers/
│   │       └── post.ts                    ← tRPC router with public + protected procedures
│   ├── auth/
│   │   ├── config.ts                      ← NextAuth config (providers, adapter, callbacks)
│   │   ├── index.ts                       ← Re-exports auth, handlers, signIn, signOut
│   │   └── login-button.tsx               ← Google sign-in button component
│   └── db/
│       ├── index.ts                       ← Drizzle DB client with connection pooling
│       └── schema/
│           ├── auth.ts                    ← Users, accounts, sessions, verification_tokens tables
│           └── schema.ts                  ← Re-exports auth schema
├── env.js                                 ← Environment variable validation (T3)
├── lib/
│   └── utils.ts                           ← cn() helper (clsx + tailwind-merge)
└── trpc/
    ├── query-client.ts                    ← Shared tRPC query client config
    ├── react.tsx                          ← TRPCReactProvider + tRPC React hooks
    └── server.ts                          ← Server-side tRPC helpers (RSC hydration)
```

---

## What Changed for Auth (The Story)

Here's a rundown of everything that was built and configured to get authentication working end-to-end:

### 1. **NextAuth.js Configuration** (`src/server/auth/config.ts`)

This is the heart of the auth system. We configured NextAuth v5 with:

- **Drizzle Adapter** — Replaces the default Prisma adapter. It connects NextAuth directly to our PostgreSQL database through Drizzle ORM, mapping to four tables: `users`, `accounts`, `sessions`, and `verificationTokens`.
- **Google & GitHub Providers** — OAuth-based social login. Users can sign in with their Google or GitHub accounts — no password to remember.
- **Session Callback** — Enhanced the default session with a custom `role` field (`admin` | `user`), plus the user's `id`. This means anywhere in the app you can check `session.user.role` for access control.
- **Module Augmentation** — Extended NextAuth's TypeScript types so the compiler knows about our custom `role` field on both `User` and `Session`. No more `any` hacks.

### 2. **Auth Entry Point** (`src/server/auth/index.ts`)

A tiny but important file. It initializes NextAuth with the config (using `uncachedAuth` to avoid stale sessions in dev), then exports `auth`, `handlers`, `signIn`, and `signOut` — all the primitives the rest of the app needs.

### 3. **Auth Route Handler** (`src/app/api/auth/[...nextauth]/route.ts`)

Next.js 15 App Router requires API routes to be file-based. This file simply re-exports the NextAuth handlers as named exports for `GET` and `POST`, so NextAuth's OAuth flow works properly under `/api/auth/*`.

### 4. **Database Schema** (`src/server/db/schema/auth.ts`)

Four tables were defined using Drizzle ORM's `pgTableCreator`:

| Table | Purpose |
|-------|---------|
| `users` | Stores user info — email, name, image, and the custom `role` column |
| `accounts` | Links external OAuth providers (Google/GitHub) to local users |
| `sessions` | Manages persistent login sessions with token + expiry |
| `verification_tokens` | Handles email verification and magic links |

All tables are prefixed with `auth-engine_` to keep them namespaced and clean.

### 5. **Custom `role` Field**

This is a key customization. The `users` table has a `role` column that defaults to `"user"`. We extended NextAuth's `User` and `Session` interfaces via module augmentation so TypeScript understands `role` everywhere — in the database, in the session, in callbacks. Admins can be set manually in the database or through a future admin panel.

### 6. **Protected tRPC Procedures** (`src/server/api/routers/post.ts`)

tRPC was configured with two procedure types:

- **`publicProcedure`** — Anyone can call these (like fetching public data).
- **`protectedProcedure`** — These **automatically check** that the caller is authenticated. If no session exists, it throws a `TRPCError` with code `UNAUTHORIZED`. The `getSecretMessage` query demonstrates this — only logged-in users see the secret.

### 7. **Environment Validation** (`src/env.js`)

Using `@t3-oss/env-nextjs`, all auth-related environment variables are validated at startup:
- `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET`
- `AUTH_GITHUB_ID` / `AUTH_GITHUB_SECRET`
- `AUTH_SECRET` (session encryption key)
- `DATABASE_URL`

If anything's missing, the app won't start — which is exactly what you want. No silent failures.

### 8. **Login Button Component** (`src/server/auth/login-button.tsx`)

A client-side React component using `next-auth/react`'s `signIn` function. Renders a styled button (via shadcn/ui) that triggers the Google OAuth flow and redirects to `/dashboard` on success.

### 9. **Page-Level Auth Integration** (`src/app/page.tsx`)

The home page calls `auth()` server-side to check the session. Based on the result, it conditionally renders:
- A greeting with the user's name
- A sign-in or sign-out link
- The `LatestPost` component (only visible when authenticated)

### 10. **tRPC Integration with Auth** (`src/server/api/trpc.ts`)

The tRPC context was wired up to call `auth()` on every request, making session data available in all procedures. The `protectedProcedure` middleware then uses this context to enforce authentication before allowing access.

---

## Scripts

| Command | What It Does |
|---------|-------------|
| `npm run dev` | Start dev server with HMR via Turbopack |
| `npm run build` | Build for production |
| `npm run start` | Run production server |
| `npm run db:push` | Push schema to the database (Drizzle) |
| `npm run db:migrate` | Run pending migrations |
| `npm run db:generate` | Generate migration files from schema |
| `npm run db:studio` | Open Drizzle Studio (visual DB explorer) |
| `npm run check` | Lint + TypeScript type-check |

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `AUTH_SECRET` | ✅ | Session encryption key (run `npx auth secret`) |
| `AUTH_GOOGLE_ID` 
| `AUTH_GOOGLE_SECRET` 
| `AUTH_GITHUB_ID`
| `AUTH_GITHUB_SECRET` | 
| `NODE_ENV` | | `development` / `test` / `production` |

---

## Getting Help

- **T3 Docs**: [create.t3.gg](https://create.t3.gg)
- **NextAuth Docs**: [next-auth.js.org](https://next-auth.js.org)
- **Drizzle Docs**: [orm.drizzle.team](https://orm.drizzle.team)
- **tRPC Docs**: [trpc.io](https://trpc.io)

---

## License

MIT# Auth-Engine
