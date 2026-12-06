# Transaction Ledger API

*A small money ledger where a balance is never wrong, even when requests collide, repeat or fail halfway.*

> Twenty payments land on one account in the same instant. The balance only covers ten.
> The phone times out and retries, and nobody wants to be charged twice.

This is a backend API for accounts, credits, debits, balances, history and transfers between accounts. It is built so that money can't be spent twice, counted twice or quietly changed.

![Twenty simultaneous debits queue on one account row: ten are recorded, ten are refused, the balance ends at zero](docs/assets/request-flow.svg)

## Why I built it

A ledger looks easy until two requests arrive together. Both read "balance: 100", both spend 100, and now the bank owes money it doesn't have.

I wanted to see every way that can go wrong and close each one in the database, not just in the code. So the rules live where they can't be skipped: a row lock, a uniqueness rule, a check that the balance never drops below zero.

The hardest part wasn't adding features. It was proving the guarantees hold, so the tests fire the nasty cases at a real Postgres.

## What it does

- **Never overdraws.** Concurrent debits on one account take turns. A debit bigger than the balance is refused and the balance stays put.
- **Safe to retry.** Every transaction carries your own `reference_id`. Send it twice and it is recorded once; the second answer is the original.
- **Permanent history.** No edit or delete routes, and the database itself rejects any change to a recorded transaction.
- **All-or-nothing transfers.** The debit, the credit and the transfer record commit together, or none of them do.
- **Refusals are kept apart.** A rejected debit never touches the ledger. It goes to a separate attempts log you can read.

Try it. Amounts are whole numbers in paise, so `15050` is ₹150.50:

```bash
curl -X POST localhost:3020/api/v1/accounts/acc_4fK2pQ9xTb1LmZ7cR3sV/transactions \
  -H 'content-type: application/json' \
  -d '{"type": "debit", "amount": 99999, "reference_id": "rent-nov"}'
```

```json
{ "error": { "code": "INSUFFICIENT_BALANCE", "message": "…", "details": { … } } }
```

## How it's built

Node.js, TypeScript, Fastify, Zod and PostgreSQL, tested with Vitest.

- **Plain SQL, no ORM.** Every query and every lock is visible, so every line can be explained.
- **The database is the last line of defence.** `CHECK (balance >= 0)`, `UNIQUE (account_id, reference_id)` and an immutability trigger back up the application code.
- **Integer paise, never decimals.** Whole numbers don't drift.
- **Tests on a real Postgres.** 84 tests, including 20 parallel debits, a retry storm, opposite transfers and a transfer that fails halfway.

Why each choice: [DECISIONS.md](DECISIONS.md). Open assumptions: [ASSUMPTIONS.md](ASSUMPTIONS.md).

## Run it yourself

Needs Node.js 18+ and Docker (or any Postgres connection string in `.env`).

```bash
docker compose up -d
npm install
cp .env.example .env
npm run dev
```

The API runs at http://localhost:3020 and creates its tables on first start. Open http://localhost:3020/docs to try every endpoint in the browser. With the server running, `npm run verify` walks the whole API and prints a pass or fail per check, and `npm test` runs the test suite.

<details>
<summary><b>Endpoints, settings and project layout</b></summary>

### Endpoints

| Method | Path | What it does |
|---|---|---|
| `POST` | `/api/v1/accounts` | Create an account (balance starts at 0) |
| `GET` | `/api/v1/accounts/:id/balance` | Current balance |
| `POST` | `/api/v1/accounts/:id/transactions` | Credit or debit |
| `GET` | `/api/v1/accounts/:id/transactions` | History: `?type=credit\|debit&page=&limit=` |
| `GET` | `/api/v1/accounts/:id/attempts` | Rejected debits (audit log) |
| `POST` | `/api/v1/transfers` | Move money between two accounts |
| `GET` | `/api/v1/transfers/:id` | One transfer |

Every request and response, and every error code: [docs/API.md](docs/API.md). Every error has one shape: `{ "error": { "code", "message", "details" } }`.

### Settings

| Variable | Default | |
|---|---|---|
| `DATABASE_URL` | (required) | Postgres connection string |
| `PORT` | `3020` | HTTP port |
| `DB_SCHEMA` | `ledger` | Postgres schema the tables live in |
| `LOG_LEVEL` | `info` | `silent`, `info`, `debug`, … |

### Layout

```
migrations/          tables, constraints, indexes, immutability trigger
scripts/verify.ts    end-to-end check against a running server
src/
  server.ts, app.ts  start-up (applies migrations) and app wiring
  db.ts              pool and the "run inside a database transaction" helper
  errors.ts          the single error shape
  schemas.ts         shared validation rules
  modules/           accounts, transactions, attempts, transfers: routes, validation, SQL
test/                API-level tests against a real database
```

</details>

## Where it's going

- A small web front end for creating accounts and watching history.
- A hosted deployment on AWS.

---

Built to answer one question: can a ledger stay correct when everything goes wrong at once?
