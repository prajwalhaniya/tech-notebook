---
sidebar_position: 1
---

# Introduction to Transactions

This section shows how to use database transactions in a real Node.js API. The stack is Express, TypeORM, and PostgreSQL. The example is a small bank API that moves money between two accounts.

The text uses ASD-STE100 (Simplified Technical English) rules. Sentences are short. Each sentence gives one fact or one instruction.

For the database theory (ACID, WAL, MVCC), read [Transactions & ACID](../../Database/Transactions%20&%20ACID.md). This section is about the application code.

---

## What a Transaction Is

A transaction is a group of SQL statements. The database applies all of the statements, or it applies none of them. There is no state between these two results.

A transaction has three commands:

| Command | What it does |
|---|---|
| `BEGIN` | Starts the transaction. |
| `COMMIT` | Makes all changes permanent. Other connections can now see them. |
| `ROLLBACK` | Discards all changes since `BEGIN`. |

```sql
BEGIN;
UPDATE accounts SET balance = balance - 500 WHERE id = 'A';
UPDATE accounts SET balance = balance + 500 WHERE id = 'B';
COMMIT;
```

If the second `UPDATE` fails, the application sends `ROLLBACK`. The first `UPDATE` is then discarded. Account A keeps its money.

---

## Why the Application Must Control Transactions

PostgreSQL runs each statement in its own transaction by default. This mode is "autocommit". A single statement is always atomic. A business operation is usually more than one statement.

A money transfer has two writes. If the process stops between the two writes, the data is incorrect:

```text
Time  Action                         accounts table
----  -----------------------------  ---------------------
t0    start                          A = 1000, B = 0
t1    UPDATE A SET balance = 500     A = 500,  B = 0   <- committed
t2    process crashes                A = 500,  B = 0   <- 500 is lost
```

The database cannot know that the two writes belong together. Only the application knows this. Thus the application must open the transaction, send the statements, and then commit or roll back.

---

## The Two Problems Transactions Solve

### Problem 1: Partial writes

A crash, a network error, or a thrown exception can stop the code between two writes. A transaction makes the group atomic. The [TypeORM page](./03-transactions-in-typeorm.md) solves this problem.

### Problem 2: Concurrent requests

Two requests can read the same row at the same time. Each request then writes a value that it calculated from old data. One write overwrites the other. This error is a "lost update".

```text
Request 1                        Request 2
---------------------------      ---------------------------
read A.balance  -> 1000
                                 read A.balance  -> 1000
1000 >= 800, OK
                                 1000 >= 800, OK
write A.balance = 200
                                 write A.balance = 200
COMMIT                           COMMIT

Result: two transfers of 800 left the account. The balance shows 200.
```

A transaction alone does **not** stop this problem. In PostgreSQL's default isolation level, both transactions in the diagram commit with no error. You must also use a lock, an atomic update, or a stricter isolation level. The [concurrency page](./04-concurrency-isolation-locking.md) solves this problem.

---

## What This Section Builds

The example API has these endpoints:

| Endpoint | What it does |
|---|---|
| `POST /accounts` | Creates an account with an opening balance. |
| `GET /accounts/:id` | Returns one account. |
| `POST /transfers` | Moves money from one account to another. |

The `POST /transfers` endpoint does these steps in one transaction:

1. Record the transfer with its idempotency key.
2. Lock the two account rows.
3. Make sure that the source account has enough money.
4. Decrease the source balance and increase the destination balance.
5. Write an event row for other services (the outbox pattern).

All code in this section was compiled and tested against PostgreSQL. The tests send many concurrent transfers. The tests make sure that no account goes below zero and that no money is lost.

### Versions used

| Package | Version |
|---|---|
| Node.js | 24 |
| express | 5.x |
| typeorm | 1.x |
| pg | 8.x |
| typescript | 7.x |
| PostgreSQL | 14 or later |

---

## Pages in This Section

1. **Introduction** (this page)
2. [Project Setup](./02-project-setup.md): entities, data source, and the Express app.
3. [Transactions in TypeORM](./03-transactions-in-typeorm.md): the callback API, the QueryRunner API, and common mistakes.
4. [Concurrency, Isolation, and Locking](./04-concurrency-isolation-locking.md): lost updates, four fixes, deadlocks, and retries.
5. [Production Patterns](./05-production-patterns.md): idempotency, the outbox pattern, timeouts, and the final service.
6. [Testing Transactions](./06-testing-transactions.md): tests that prove the code is correct under concurrency.
