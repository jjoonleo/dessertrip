# dessertrip

Operations dashboard for managing members, activities, participation history, and
activity statistics.

## Why This Project Matters

This project shows a complete product workflow rather than only a UI demo:
administrators can authenticate, manage members, build activities, review details,
track participation, and inspect member statistics from one dashboard.

## Features

- Admin login flow with server-side auth helpers
- Member management with archive-aware participation tracking
- Regular and flash activity types
- Activity builder with grouping support
- Activity detail and edit pages
- Participation history per member
- Dashboard and stats views
- Light/dark theme and locale infrastructure
- MongoDB-backed persistence
- Local seed scripts for admin and preview data
- Backup/restore verification scripts

## Tech Stack

- Next.js
- React
- TypeScript
- MongoDB and Mongoose
- Zustand
- Zod
- Vitest and Testing Library
- Docker Compose for local MongoDB

## Local Development

```bash
npm install
cp .env.example .env
npm run db:up
npm run seed:admin
npm run dev
```

The app runs on `127.0.0.1` by default.

## Useful Commands

```bash
npm run typecheck
npm test
npm run build
npm run db:logs
npm run verify:restored-backup
```

## Project Structure

- `app/` - Next.js routes and server actions
- `components/dashboard/` - dashboard screens
- `lib/models/` - MongoDB models
- `lib/services/` - business operations
- `lib/stores/` - client-side state stores
- `tests/` - behavior and component tests
- `scripts/` - seed and backup verification helpers

## Portfolio Highlight

The strongest part of this project is the combination of operational UX, domain
logic, and test coverage. It is a good portfolio example for full-stack product
engineering.
