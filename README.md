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

This implementation uses a desktop/web GUI with Python and Flet.

- Language: Python 3.10+
- GUI: Flet (Flutter UI framework for Python)
- Storage: Local JSON file (`expenses.json`)
- Packaging: `requirements.txt`
- Optional: Docker to run in a container

## Architecture

High-level components in this app:

- `main.py`: Flet app with UI, state, and persistence
- `expenses.json`: local data store (auto-created)
- `requirements.txt`: Python dependencies

Suggested future structure as the app grows:

```
src/
  ui/           # Flet views and widgets
  services/     # storage, import/export, currency utils
  models/       # dataclasses / pydantic models
  state/        # app state management
main.py
```

## Local Development

### Prerequisites

- Python 3.10+
- pip (or pipx)
- Optional: Docker

### Environment Variables

None required. Data is stored in `expenses.json` next to `main.py`.

### Quickstart

Create and activate a virtual environment, install dependencies, then run the app:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
python main.py
```

Flet opens a local window; you can also run in web mode with:

```bash
flet run main.py -d
```

## Data

- Data persists to `expenses.json` as UTF-8 JSON
- Each record: `{ title, amount, category, date: YYYY-MM-DD }`
- Corrupt entries are skipped on load; file is re-written on each change

## Usage

- Add an expense by entering Title, Amount (> 0), Category, and picking a Date
- Filter by month using the dropdown
- View category distribution via the pie chart and bars
- Delete an expense with the trash icon on each card

## Validation

- Amount must be a positive number
- All fields are required to add an expense

## Security

- Hash passwords with bcrypt/argon2; never store plaintext
- Use HTTPS in production; secure cookies if session-based
- Validate and sanitize all inputs (AJV/Zod)
- Enforce authorization checks on every resource (user scoping by `user_id`)
- Rate-limit authentication and mutation endpoints
- Store secrets only in environment variables or a secret manager

## Testing

Example unit test harness (suggestion): `pytest` + `ruff` for linting

## Tooling

- Linting: ESLint (`npm run lint`)
- Formatting: Prettier (`npm run format`)
- Commit hooks: Husky + lint-staged (optional)

## Deployment

Build a minimal image to run the Flet app in web mode:

```Dockerfile
FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8550
CMD ["python", "-m", "flet", "run", "main.py", "-d", "--port", "8550", "--host", "0.0.0.0"]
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

