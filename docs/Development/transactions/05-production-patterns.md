---
sidebar_position: 5
---

# Production Patterns

The previous pages make a transfer atomic and safe under concurrency. A production API has more problems:

- A client sends the same request two times.
- The service must tell other services that a transfer occurred.
- A slow request holds locks and blocks other requests.

This page solves these problems. At the end, it shows the complete transfer service.

---

## Rule 1: Keep Transactions Short

A transaction holds two resources until it ends:

1. **One connection from the pool.** The pool in this API has 10 connections.
2. **Row locks.** Every other request that needs the same rows must wait.

Thus a slow transaction blocks other requests. If 10 slow transactions are open, the pool is empty. Every other request waits, including requests that do not need a transaction.

### Do not call other services inside a transaction

```ts
// WRONG: a network call while the transaction holds locks
await AppDataSource.transaction(async (manager) => {
  const accounts = await lockAccountsInOrder(manager, [fromId, toId]);
  await fraudApi.check(fromId, amount);       // 2 seconds. Locks are held.
  await manager.update(Account, /* ... */);
  await emailService.send(/* ... */);         // If COMMIT fails, the email is already sent.
});
```

This code has three problems:

- The rows stay locked while the code waits for the network.
- If the fraud API is slow, the transaction becomes slow. The pool can become empty.
- The email goes out **before** `COMMIT`. If the commit fails, the customer gets an email about a transfer that did not occur.

```ts
// CORRECT: slow work before and after the transaction
await fraudApi.check(fromId, amount);          // before: no locks are held

const transfer = await AppDataSource.transaction(async (manager) => {
  // only database work here
});

// after: use the outbox pattern (below) for messages
```

### Set timeouts

Timeouts stop one bad request from blocking the database for a long time. The data source from page 2 sets two of them:

```ts
extra: {
  statement_timeout: 5_000,                     // stop a statement after 5 s
  idle_in_transaction_session_timeout: 10_000,  // close a session idle in a transaction for 10 s
},
```

The transfer service also sets a lock timeout at the start of each transaction:

```ts
await manager.query(`SET LOCAL lock_timeout = '2s'`);
```

| Timeout | What it stops | Error |
|---|---|---|
| `statement_timeout` | One SQL statement that runs too long. | `57014` (query canceled) |
| `lock_timeout` | A wait for a row lock that is too long. | `55P03` (lock not available) |
| `idle_in_transaction_session_timeout` | A transaction that is open but sends nothing. For example, Node.js stops at a `debugger` line, or code forgets to commit. | The connection closes. |

`SET LOCAL` changes the value only for the current transaction. After `COMMIT` or `ROLLBACK`, the connection goes back to the pool with the normal value. A plain `SET` changes the value for the connection. The next request that uses the connection then gets your value by accident.

---

## Rule 2: Make Writes Idempotent

### The problem

The client sends `POST /transfers`. The server commits the transfer. Then the network fails before the response arrives. The client does not know if the transfer occurred. The client sends the request again. The server makes a **second** transfer.

A transaction cannot prevent this. Both requests are correct, complete transactions.

### The solution: an idempotency key

1. The client makes a unique key for each **business action**, for example a UUID.
2. The client sends the key in the `Idempotency-Key` header.
3. The client uses the **same** key when it sends the request again.
4. The server stores the key in the `transfers` table. A unique index allows each key only one time.
5. If the key is already in the table, the server returns the stored transfer. It does not move money again.

### Why the key is inserted first

The service inserts the `transfers` row **before** it locks the accounts. This order gives a useful effect when two requests with the same key arrive at the same time:

```text
Request 1 (key K)                         Request 2 (key K)
---------------------------------------   ---------------------------------------
INSERT transfers (K)   -> OK
                                          INSERT transfers (K)   -> waits
                                          (PostgreSQL waits to see if Request 1
                                           commits or rolls back)
lock accounts, move money
COMMIT
                                          -> error 23505 unique_violation
                                          ROLLBACK
                                          catch 23505 -> SELECT transfer K
                                          return the transfer of Request 1
```

- Request 2 waits on the unique index, not on the accounts. It does no work that it must discard later.
- If Request 1 rolls back (for example, insufficient funds), Request 2's `INSERT` succeeds. Request 2 then tries the transfer itself. This is correct, because no transfer with key K exists.

### Handle the duplicate outside the transaction

After error `23505`, the transaction is aborted. The code must read the existing transfer in a **new** query, outside the failed transaction:

```ts
try {
  return await withRetry(() =>
    AppDataSource.transaction('READ COMMITTED', (manager) => runTransfer(manager, input)),
  );
} catch (err) {
  const driverError = pgError(err);
  if (
    driverError?.code === PG.UNIQUE_VIOLATION &&
    driverError.constraint === 'uq_transfers_idempotency_key'
  ) {
    return findExistingTransfer(input.idempotencyKey);
  }
  throw err;
}
```

- `driverError.constraint` contains the name of the index that failed. The code checks the name. Another unique index can fail for a different reason. That error must not return an old transfer.
- `withRetry` does not retry `23505`. The error goes directly to the `catch`.

:::note
A production API must also compare the request body. If a client sends key K with a **different** amount, the API must return `422`. To do this, store a hash of the request body with the key. This page does not show that step, to keep the example short.
:::

---

## Rule 3: Publish Events With the Outbox Pattern

### The problem: two systems, no shared transaction

After a transfer, other services must know about it. Examples are a notification service and an analytics service. Usually, a message broker carries the event (Kafka, RabbitMQ, SQS).

PostgreSQL and the broker are two different systems. One transaction cannot include both:

| Order | Failure | Result |
|---|---|---|
| Commit, then publish | The process crashes after `COMMIT`. | The transfer exists. No event is sent. |
| Publish, then commit | `COMMIT` fails. | The event is sent. The transfer does not exist. |

### The solution: write the event to a table

Write the event to an `outbox_events` table **in the same transaction** as the transfer. A database transaction can include both writes:

```ts
await manager.insert(OutboxEvent, {
  type: 'transfer.completed',
  payload: { transferId: transfer.id, ...input },
});
```

Now the transfer and the event are atomic. Both rows exist, or neither exists.

A separate worker reads unpublished events and sends them to the broker:

```ts title="src/services/outbox-publisher.ts"
import { IsNull } from 'typeorm';
import { AppDataSource } from '../data-source';
import { OutboxEvent } from '../entities/OutboxEvent';

export type Publish = (event: OutboxEvent) => Promise<void>;

export async function publishOutboxBatch(publish: Publish, batchSize = 50): Promise<number> {
  return AppDataSource.transaction(async (manager) => {
    const events = await manager.find(OutboxEvent, {
      where: { publishedAt: IsNull() },
      order: { createdAt: 'ASC' },
      take: batchSize,
      lock: { mode: 'pessimistic_write', onLocked: 'skip_locked' },
    });

    for (const event of events) {
      await publish(event);
      await manager.update(OutboxEvent, { id: event.id }, { publishedAt: new Date() });
    }

    return events.length;
  });
}
```

### How the publisher works

- `where: { publishedAt: IsNull() }` selects events that are not sent. The partial index from page 2 makes this query fast.
- `lock: { mode: 'pessimistic_write', onLocked: 'skip_locked' }` adds `FOR UPDATE SKIP LOCKED`. If you run 3 copies of the worker, each copy gets **different** events. No copy waits for another copy.
- `publish(event)` sends the event. If it throws, the transaction rolls back. `publishedAt` stays `NULL`. The next run sends the event again.
- Run this function on a timer, for example every 500 ms.

This publisher breaks Rule 1. It calls the broker while it holds row locks. Here this is acceptable. The locked rows are outbox rows, and only the workers use them. `SKIP LOCKED` stops the workers from waiting for each other. Keep `batchSize` small.

:::caution
The outbox gives **at-least-once** delivery. If the worker crashes after `publish()` and before `COMMIT`, it sends the same event again. Each consumer must ignore events with an `id` that it already processed.
:::

---

## The Complete Transfer Service

This service uses all the patterns in this section.

```ts title="src/services/transfer.service.ts"
import { EntityManager } from 'typeorm';
import { AppDataSource } from '../data-source';
import { Account } from '../entities/Account';
import { OutboxEvent } from '../entities/OutboxEvent';
import { Transfer } from '../entities/Transfer';
import { InsufficientFundsError, NotFoundError, ValidationError } from '../lib/errors';
import { PG, pgError } from '../lib/pg-errors';
import { withRetry } from '../lib/with-retry';

export interface TransferInput {
  idempotencyKey: string;
  fromAccountId: string;
  toAccountId: string;
  amount: number;
}

export async function transferMoney(input: TransferInput): Promise<Transfer> {
  if (input.fromAccountId === input.toAccountId) {
    throw new ValidationError('Source and destination accounts must be different');
  }

  try {
    return await withRetry(() =>
      AppDataSource.transaction('READ COMMITTED', (manager) => runTransfer(manager, input)),
    );
  } catch (err) {
    const driverError = pgError(err);
    if (
      driverError?.code === PG.UNIQUE_VIOLATION &&
      driverError.constraint === 'uq_transfers_idempotency_key'
    ) {
      return findExistingTransfer(input.idempotencyKey);
    }
    throw err;
  }
}

async function runTransfer(manager: EntityManager, input: TransferInput): Promise<Transfer> {
  await manager.query(`SET LOCAL lock_timeout = '2s'`);

  // 1. Claim the idempotency key first.
  const transfer = await manager.save(
    manager.create(Transfer, {
      idempotencyKey: input.idempotencyKey,
      fromAccountId: input.fromAccountId,
      toAccountId: input.toAccountId,
      amount: input.amount,
    }),
  );

  // 2. Lock both accounts in a fixed order.
  const accounts = await lockAccountsInOrder(manager, [input.fromAccountId, input.toAccountId]);
  const from = accounts.get(input.fromAccountId)!;
  const to = accounts.get(input.toAccountId)!;

  // 3. Check the business rule on locked rows.
  if (from.balance < input.amount) {
    throw new InsufficientFundsError();
  }

  // 4. Move the money.
  await manager.update(Account, { id: from.id }, { balance: from.balance - input.amount });
  await manager.update(Account, { id: to.id }, { balance: to.balance + input.amount });

  // 5. Record the event in the same transaction.
  await manager.insert(OutboxEvent, {
    type: 'transfer.completed',
    payload: { transferId: transfer.id, ...input },
  });

  return transfer;
}

async function lockAccountsInOrder(
  manager: EntityManager,
  ids: string[],
): Promise<Map<string, Account>> {
  const locked = new Map<string, Account>();

  for (const id of [...ids].sort()) {
    const account = await manager.findOne(Account, {
      where: { id },
      lock: { mode: 'pessimistic_write' },
    });
    if (!account) {
      throw new NotFoundError(`Account ${id} not found`);
    }
    locked.set(id, account);
  }

  return locked;
}

async function findExistingTransfer(idempotencyKey: string): Promise<Transfer> {
  const existing = await AppDataSource.getRepository(Transfer).findOneBy({ idempotencyKey });
  if (!existing) {
    throw new Error(`Transfer with key ${idempotencyKey} is missing after a unique violation`);
  }
  return existing;
}
```

### How the parts fit together

**`transferMoney`** is the public function. It owns the transaction boundary.

- It checks `from !== to` before it opens a transaction. A check that needs no database must not hold a connection.
- `withRetry(...)` is the outer layer. It runs the **whole** transaction again after a deadlock (`40P01`) or a serialization failure (`40001`).
- `'READ COMMITTED'` is the PostgreSQL default. The code writes it to show that this choice is intentional. The row locks give the safety, not the isolation level.
- The `catch` handles a duplicate key, as explained in Rule 2.

**`runTransfer`** is the transaction body. It receives the `manager` and uses only the `manager`.

| Step | Code | Why |
|---|---|---|
| 0 | `SET LOCAL lock_timeout` | No request waits for a lock for more than 2 seconds. |
| 1 | `manager.save(manager.create(Transfer, ...))` | Claims the idempotency key. A duplicate request waits here or fails here. `save()` returns the row with its new `id`. |
| 2 | `lockAccountsInOrder` | Locks both rows with `FOR UPDATE`, smaller id first. No deadlock between transfers. |
| 3 | `from.balance < input.amount` | The rows are locked. Thus this check sees the final, current balance. |
| 4 | Two `manager.update()` calls | Writes the new balances. The lock makes read-modify-write safe. |
| 5 | `manager.insert(OutboxEvent, ...)` | The event commits together with the transfer. |
| — | `return transfer` | `AppDataSource.transaction()` commits, then gives this value to `transferMoney`. |

**Each `throw` in `runTransfer` is a rollback.** If step 3 throws `InsufficientFundsError`, PostgreSQL discards the `transfers` row from step 1. The idempotency key is free again. The client can then add money to the account and send the same request again.

**`findExistingTransfer`** runs outside the transaction. It uses `AppDataSource.getRepository()`. This is correct here, because the failed transaction is already closed.

---

## The Final Route

```ts title="src/routes/transfers.ts"
import { Router } from 'express';
import { ValidationError } from '../lib/errors';
import { isUuid } from '../lib/validate';
import { transferMoney, TransferInput } from '../services/transfer.service';

export const transfersRouter = Router();

transfersRouter.post('/transfers', async (req, res) => {
  const input = parseTransferInput(req.header('Idempotency-Key'), req.body);
  const transfer = await transferMoney(input);
  res.status(201).json(transfer);
});

function parseTransferInput(idempotencyKey: string | undefined, body: unknown): TransferInput {
  if (!idempotencyKey || idempotencyKey.length > 64) {
    throw new ValidationError('Idempotency-Key header is required (max 64 characters)');
  }

  const { fromAccountId, toAccountId, amount } = (body ?? {}) as Record<string, unknown>;

  if (!isUuid(fromAccountId)) {
    throw new ValidationError('fromAccountId must be a UUID');
  }
  if (!isUuid(toAccountId)) {
    throw new ValidationError('toAccountId must be a UUID');
  }
  if (!Number.isSafeInteger(amount) || (amount as number) <= 0) {
    throw new ValidationError('amount must be a positive integer (in paise)');
  }

  return { idempotencyKey, fromAccountId, toAccountId, amount: amount as number };
}
```

- The route validates all input **before** the service opens a transaction.
- `Number.isSafeInteger(amount)` refuses `12.5`, `"100"`, `NaN`, and values above 2^53 − 1.
- The `Idempotency-Key` limit (64) is the same as the column length. A longer key would fail in PostgreSQL with a less clear error.

---

## Try It

```bash
# Create two accounts. Save the ids.
curl -s -X POST localhost:3000/accounts -H 'Content-Type: application/json' \
  -d '{"owner":"Asha","balance":100000}'
curl -s -X POST localhost:3000/accounts -H 'Content-Type: application/json' \
  -d '{"owner":"Ravi"}'

# Send the same transfer two times with the same key.
curl -s -X POST localhost:3000/transfers \
  -H 'Content-Type: application/json' -H 'Idempotency-Key: key-1' \
  -d '{"fromAccountId":"<ASHA_ID>","toAccountId":"<RAVI_ID>","amount":25000}'
curl -s -X POST localhost:3000/transfers \
  -H 'Content-Type: application/json' -H 'Idempotency-Key: key-1' \
  -d '{"fromAccountId":"<ASHA_ID>","toAccountId":"<RAVI_ID>","amount":25000}'
```

The real output from a test run:

```text
{"id":"8f39590d-...","idempotencyKey":"key-1","amount":25000,...}   201
{"id":"8f39590d-...","idempotencyKey":"key-1","amount":25000,...}   201   <- same id, no new transfer
{"id":"a4b30dee-...","idempotencyKey":"key-2","amount":25000,...}   201   <- new key, new transfer
{"error":"Insufficient funds"}                                      422
{"error":"Idempotency-Key header is required (max 64 characters)"}  400

GET /accounts/<ASHA_ID>
{"owner":"Asha","balance":50000,"version":3,...}
```

Asha started with 100000. Two real transfers of 25000 left 50000. The repeated `key-1` request did not move money again.

---

## Checklist

Use this list when you review code that writes to the database.

- [ ] Every group of writes that must succeed together is in **one** transaction.
- [ ] Inside the callback, all queries use the `manager` argument. No query uses `AppDataSource` or a global repository.
- [ ] Every query in the callback has `await`.
- [ ] No `catch` inside the callback hides an error.
- [ ] Every read-modify-write uses a lock, an atomic `UPDATE`, a version check, or `SERIALIZABLE`.
- [ ] Code that locks more than one row locks them in a fixed order.
- [ ] Code that uses `SERIALIZABLE` or `REPEATABLE READ` retries the **whole** transaction on `40001`.
- [ ] No HTTP call, email, or broker publish is inside a transaction. Use the outbox pattern.
- [ ] Each `POST` that moves money or creates a resource accepts an idempotency key.
- [ ] The pool has `statement_timeout` and `idle_in_transaction_session_timeout`.
- [ ] Money is stored as an integer in the smallest unit.
- [ ] A database constraint (`CHECK`, `UNIQUE`, foreign key) protects each important rule, in addition to the code.
