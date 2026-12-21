# @cloudflare-expo-ota/worker

Cloudflare Worker that serves OTA (Over-The-Air) updates for Expo applications. Built with Hono, D1 (SQLite), and R2 storage.

## Getting Started

### 1. Create Local D1 Database

For local development, Wrangler automatically creates a local SQLite database. Initialize the schema:

```bash
# From monorepo root
bun run db:generate
npx wrangler d1 migrations apply expo-ota-updates --local
```

### 2. Start dev Server

```bash
bun run --filter worker dev
```

The worker will be available at `http://localhost:8787`

## Deploy to Cloudflare

Run `bun run deploy` from the repository root to build the Worker with Vite and deploy it with Wrangler.
For a Cloudflare Git build, set the root directory to `apps/worker` and use `bun run deploy` as the deploy command.
