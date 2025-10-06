# Housewives Tracker MVP

MVP that tracks cast profiles, social links (as URLs only), headlines via RSS, and events.

## Stack
- Next.js (App Router)
- Postgres + Prisma
- Deployed on Vercel + Supabase (or any Postgres)
- RSS parsing for headlines, optional ICS import for events

## Setup

1) Clone and install
```bash
pnpm i # or npm i / yarn
```
2) Create a Postgres DB (Supabase recommended). Copy `.env.example` to `.env.local` and set `DATABASE_URL` and `ADMIN_TOKEN`.

3) Generate client and migrate
```bash
npx prisma generate
npx prisma migrate dev --name init
```

4) Seed sample data
```bash
npm run seed
```

5) Dev
```bash
npm run dev
```

## Admin writes

POST endpoints require `Authorization: Bearer $ADMIN_TOKEN`.

- `POST /api/cast` body: `{ "slug": "bethenny-frankel", "name":"Bethenny Frankel" }`
- `POST /api/social-links` body: `{ "castId":"...", "network":"x", "url":"https://x.com/..." }`
- `POST /api/events` body includes `title`, `startsAt`, optional `venue` and `castIds`.
- `POST /api/events/import-ics` body: raw ICS text.

## Notes
- Social posts are links only. Embeds load on click.
- Headlines pull from Google News RSS for MVP. Replace with a licensed source for production.
- No auth/UI for edits in MVP. Use API with token or add a simple admin UI later.
