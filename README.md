# QEVANO

A responsive clothing store website with product listing, shopping bag, checkout and newsletter signup.

## Tech stack
- Next.js, React and TypeScript
- PostgreSQL with Drizzle ORM

## Run locally
```bash
npm install
npm run dev
```
Open http://localhost:3000

## Database (for orders and newsletter)
1. Create a PostgreSQL database.
2. Copy `.env.example` to `.env` and add your `DATABASE_URL`.
3. Create the tables:
```bash
npm run db:push
```

## Add your own photos
Put images in `public/images/` and update the paths in `src/lib/catalog.ts`.
