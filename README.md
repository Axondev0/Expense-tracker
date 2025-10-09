# Expense Tracker

A web application to track personal expenses and incomes, manage budgets, categorize transactions, and visualize spending over time.

> This README is a complete template you can adapt to your stack. It includes setup, environment variables, database schema, APIs, testing, deployment, and roadmap. Replace placeholders to match your implementation.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Local Development](#local-development)
  - [Prerequisites](#prerequisites)
  - [Environment Variables](#environment-variables)
  - [Quickstart](#quickstart)
- [Database](#database)
  - [Schema Overview](#schema-overview)
  - [Migrations & Seeding](#migrations--seeding)
- [API](#api)
  - [Auth](#auth)
  - [Transactions](#transactions)
  - [Categories](#categories)
  - [Accounts](#accounts)
  - [Budgets](#budgets)
  - [Reports](#reports)
- [Validation](#validation)
- [Security](#security)
- [Testing](#testing)
- [Tooling](#tooling)
- [Deployment](#deployment)
- [Import/Export](#importexport)
- [Screenshots](#screenshots)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Features

- Track expenses and incomes with categories and accounts
- Configurable budgets per category and time period (monthly/weekly)
- Recurring transactions (rent, subscriptions) with reminders
- Attach receipts/files to transactions
- Search, filter, and tag transactions
- Multi-currency support with base currency reporting (optional)
- Import from CSV/OFX; export to CSV
- Charts and insights: spending by category, trends, cash flow
- Authentication (email/password or OAuth) and role-based access (optional)
- Accessible, responsive UI (keyboard navigation, dark mode)

## Tech Stack

Use this as a suggested baseline; swap components as needed.

- Backend: Node.js + TypeScript, Express or Next.js API routes (alternatively: Python/FastAPI, Go, or Rails)
- Database: PostgreSQL (alternatively: MySQL, SQLite for local dev)
- ORM: Prisma (alternatively: TypeORM, Sequelize, SQLAlchemy)
- Frontend: React or Next.js
- Auth: JWT or NextAuth/OAuth (optional)
- Validation: Zod or JSON Schema (AJV)
- Testing: Jest + Testing Library; Playwright for e2e
- DevOps: Docker, docker-compose

## Architecture

High-level modules:

- `auth`: registration, login, session/JWT
- `transactions`: CRUD, attachments, recurring, search/filter
- `categories`: CRUD, color/icon metadata
- `accounts`: cash, bank, credit, balances
- `budgets`: per-category and period budgets, burn rate
- `reports`: aggregations and charts

Suggested folder structure (adjust to your framework):

```
app/                  # frontend pages/components (Next.js) or src/client
src/                  # server application code
  modules/
    auth/
    transactions/
    categories/
    accounts/
    budgets/
    reports/
  lib/
  routes/
  db/
prisma/               # schema.prisma & migrations (if using Prisma)
tests/                # unit/integration tests
e2e/                  # end-to-end tests
public/               # static assets
```

## Local Development

### Prerequisites

- Node.js 18+ (LTS recommended) and npm/pnpm/yarn
- PostgreSQL 14+ (local or Docker)
- Docker & docker-compose (optional, recommended)

### Environment Variables

Create a `.env` at the project root. Replace values as needed.

```
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/expense_tracker?schema=public"

# Auth
JWT_SECRET="replace-with-strong-random-secret"
TOKEN_EXPIRES_IN_DAYS=7

# App
APP_BASE_URL="http://localhost:3000"
NODE_ENV=development

# File storage (if saving receipts to disk)
STORAGE_DRIVER=local
STORAGE_DIR="./storage"

# Optional S3-compatible storage
S3_ENDPOINT=
S3_BUCKET=
S3_ACCESS_KEY_ID=
S3_SECRET_ACCESS_KEY=
S3_REGION=
```

### Quickstart

Using Docker for PostgreSQL:

```bash
docker run --name expense-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=expense_tracker -p 5432:5432 -d postgres:14
```

Install dependencies and start the dev server (Node.js example):

```bash
# If using npm
npm install
npm run dev

# If using pnpm
pnpm install
pnpm dev
```

If using Prisma:

```bash
npx prisma migrate dev
npx prisma db seed   # optional
```

Open the app at `http://localhost:3000`.

## Database

### Schema Overview

Tables (suggested):

```
users(id, email, password_hash, name, base_currency, created_at, updated_at)
accounts(id, user_id, name, type, currency, balance, created_at, updated_at)
categories(id, user_id, name, type, color, icon, created_at, updated_at)
transactions(
  id, user_id, account_id, category_id, amount_cents, currency,
  type, occurred_at, description, notes, tags_json, created_at, updated_at
)
attachments(id, user_id, transaction_id, file_url, mime_type, created_at)
budgets(id, user_id, period, period_start, period_end, base_currency)
budget_allocations(id, budget_id, category_id, limit_cents)
recurring_rules(id, user_id, template_json, cadence, next_occurrence, active)
```

Notes:

- `type` in `transactions`: `expense | income | transfer`
- Store money as integers in minor units (`amount_cents`) to avoid float errors
- `tags_json` is a JSON array of strings

### Migrations & Seeding

- With Prisma: manage via `prisma migrate dev` and seeding in `prisma/seed.ts`
- Provide sample categories (e.g., Food, Transport, Rent) and demo data

## API

Base URL: `http://localhost:3000/api`

### Auth

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

Example:

```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"Passw0rd!","name":"Alex"}'
```

### Transactions

```http
GET    /api/transactions?from=2025-01-01&to=2025-01-31&categoryId=...
POST   /api/transactions
GET    /api/transactions/:id
PATCH  /api/transactions/:id
DELETE /api/transactions/:id
```

Create:

```bash
curl -X POST http://localhost:3000/api/transactions \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "accountId":"acc_123",
    "categoryId":"cat_123",
    "amount":-1599,
    "currency":"USD",
    "occurredAt":"2025-01-15T12:34:00Z",
    "description":"Groceries",
    "tags":["food","supermarket"]
  }'
```

### Categories

```http
GET    /api/categories
POST   /api/categories
PATCH  /api/categories/:id
DELETE /api/categories/:id
```

### Accounts

```http
GET    /api/accounts
POST   /api/accounts
PATCH  /api/accounts/:id
DELETE /api/accounts/:id
```

### Budgets

```http
GET    /api/budgets?period=2025-01
POST   /api/budgets
GET    /api/budgets/:id
PATCH  /api/budgets/:id
```

### Reports

```http
GET /api/reports/spending?from=2025-01-01&to=2025-01-31&groupBy=category
GET /api/reports/cashflow?from=2025-01-01&to=2025-12-31
```

Response example (spending by category):

```json
[
  { "categoryId": "cat_food", "categoryName": "Food", "totalCents": 45321 },
  { "categoryId": "cat_rent", "categoryName": "Rent", "totalCents": 80000 }
]
```

## Validation

Transaction schema (Zod example):

```ts
import { z } from "zod";

export const transactionSchema = z.object({
  accountId: z.string().min(1),
  categoryId: z.string().min(1),
  amount: z.number().int(), // minor units (e.g., cents)
  currency: z.string().length(3),
  occurredAt: z.string().datetime(),
  description: z.string().max(280).optional(),
  tags: z.array(z.string()).optional()
});
```

## Security

- Hash passwords with bcrypt/argon2; never store plaintext
- Use HTTPS in production; secure cookies if session-based
- Validate and sanitize all inputs (AJV/Zod)
- Enforce authorization checks on every resource (user scoping by `user_id`)
- Rate-limit authentication and mutation endpoints
- Store secrets only in environment variables or a secret manager

## Testing

Recommended:

- Unit tests for services and validators (Jest)
- Integration tests hitting a test database (spun up via Docker)
- E2E tests for critical flows (Playwright/Cypress)

Example commands:

```bash
npm run test
npm run test:watch
npm run test:e2e
```

## Tooling

- Linting: ESLint (`npm run lint`)
- Formatting: Prettier (`npm run format`)
- Commit hooks: Husky + lint-staged (optional)

## Deployment

Dockerfile (sketch):

```Dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:20-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY --from=build /app/package*.json ./
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

docker-compose (app + Postgres):

```yaml
version: "3.9"
services:
  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: expense_tracker
    ports:
      - "5432:5432"
    volumes:
      - db-data:/var/lib/postgresql/data

  app:
    build: .
    environment:
      DATABASE_URL: postgresql://postgres:postgres@db:5432/expense_tracker
      JWT_SECRET: change-me
      NODE_ENV: production
    ports:
      - "3000:3000"
    depends_on:
      - db

volumes:
  db-data:
```

## Import/Export

CSV import format (example):

```
date,amount,currency,category,account,description,tags
2025-01-15,-15.99,USD,Food,Checking,Groceries,food;supermarket
2025-01-27,-800.00,USD,Rent,Checking,January rent,
```

## Screenshots

Add UI screenshots here: `docs/screenshots/`.

## Roadmap

- [ ] Shared budgets for households
- [ ] Bank sync integrations (Plaid, SaltEdge)
- [ ] Envelope budgeting
- [ ] Advanced recurring rules and reminders
- [ ] Mobile app

## Contributing

Contributions are welcome! Please open an issue to discuss changes. For PRs:

- Keep changes scoped and tested
- Follow code style and lint rules
- Update documentation as needed

## License

This project is licensed under the MIT License. See `LICENSE` for details.

