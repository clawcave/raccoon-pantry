# Raccoon Pantry

A playful “use-what-you-have” recipe remixer: users add pantry ingredients (plus dietary tags), and the app generates quick recipe prompts by combining ingredients into themed templates (tacos, stir-fry, soup, snack board) with adjustable constraints like time, difficulty, and “weirdness.” It includes a weekly leftover plan view, a favorites board, and a shopping “missing items” list that’s computed from chosen prompts—all saved in localStorage with clean component boundaries (Pantry Manager, Prompt Generator, Plan Board, Favorites, Settings).

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
