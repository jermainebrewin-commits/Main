# Fintech Dashboard

Personal finance dashboard: Next.js 14 (App Router), Prisma, SQLite.

## Run locally

Requires Node.js 18.17 or later.

```bash
npm install
cp .env.example .env        # DATABASE_URL="file:./dev.db"
npx prisma migrate deploy   # create the SQLite database from prisma/migrations
npm run db:seed             # load sample data (Sep 2025 – Feb 2026)
npm run dev                 # http://localhost:3000
```

`npm run db:reset` wipes the database, re-applies migrations and re-seeds.

After changing `prisma/schema.prisma`, run `npm run db:migrate -- --name <change>` to create a new migration.

## Layout

- `prisma/schema.prisma`: Category, Asset, Transaction models
- `prisma/seed.ts`: sample data
- `lib/fiscal.ts`: fiscal month helpers (20th to 19th, UTC)
- `actions/analytics.ts`: server actions for category aggregates and KPIs
- `app/`: pages (dashboard UI not built yet)
