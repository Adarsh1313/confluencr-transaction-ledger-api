# Decisions

The choices behind the ledger, one line each. The full table with alternatives is in [docs/decisions.md](docs/decisions.md); open assumptions are in [ASSUMPTIONS.md](ASSUMPTIONS.md).

## Correctness

- **Lock the account row (`SELECT … FOR UPDATE`) over serializable transactions with retries**, because a second request simply waits, then sees the new balance. `CHECK (balance >= 0)` is the safety net.
- **Duplicates return `409` with the original transaction over a silent `200`**, because the client can see exactly what was recorded. Backed by `UNIQUE (account_id, reference_id)`.
- **Only a successful transaction claims a `reference_id`**, because a refused payment never happened and should be retryable.
- **A database trigger blocks UPDATE and DELETE on transactions, on top of having no such routes**, because the database should enforce it, not convention.
- **Transfers lock both accounts in ID order**, because opposite transfers can then never deadlock. One database transaction holds the transfer, the debit and the credit.

## Data

- **Integer paise over decimals or floats**, because whole numbers never drift (floats give `0.1 + 0.2 = 0.30000000000000004`).
- **INR only, no currency field**, because multi-currency needs exchange rates and mixing rules.
- **A stored `balance` updated in the same database transaction over summing on every read**, because reads are instant, and a test proves it equals the sum of the ledger.
- **Each transaction stores `balance_after`**, so history reads like a bank statement at no cost.
- **Rejected debits go to a separate `transaction_attempts` table**, because the ledger should hold only money that moved. Malformed requests aren't logged there.
- **`created_at` uses `clock_timestamp()`**, so a request that waited for a lock gets the time it actually wrote.
- **Prefixed IDs (`acc_`, `txn_`, `trf_`, `att_`) over UUIDs or counters**, because they are readable in logs and don't reveal how many accounts exist.
- **A dedicated `ledger` schema over `public`**, so the tables are reachable only through this API.

## API

- **Fastify + Zod over Express**, because one schema per route gives validation, types and the interactive docs.
- **Plain SQL with `pg` over an ORM**, because every query and lock stays visible.
- **REST, nested and versioned (`/api/v1`) over GraphQL or RPC**, because resources map cleanly to URLs and `v1` leaves room to change.
- **Page and limit pagination (max 100) over cursors**, because it's simple and fine at this scale.
- **One error shape (`code`, `message`, `details`)**, so programs read the code and people read the message.

## Testing

- **Integration tests on a real Postgres in a throwaway `ledger_test` schema over mocks**, because only a real database proves locks and constraints work.
- **A `verify` script that walks the live API** so the whole behaviour can be checked in one command.
