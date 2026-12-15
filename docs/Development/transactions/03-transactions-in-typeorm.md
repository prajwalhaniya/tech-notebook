---
sidebar_position: 3
---

# Transactions in TypeORM

TypeORM gives two APIs for transactions:

| API | Use it when |
|---|---|
| `dataSource.transaction(callback)` | Almost always. TypeORM starts, commits, rolls back, and releases for you. |
| `QueryRunner` | You need manual control. For example, you must decide to commit in the middle of a function. |

This page shows the problem first. Then it shows both APIs. Then it shows the mistakes that break a transaction with no error message.

---

## The Problem: A Transfer With No Transaction

```ts title="src/services/transfer-variants.ts"
export async function transferWithoutTransaction(input: SimpleTransfer): Promise<void> {
  const accounts = AppDataSource.getRepository(Account);

  const from = await accounts.findOneBy({ id: input.fromAccountId });
  const to = await accounts.findOneBy({ id: input.toAccountId });
  if (!from || !to) throw new NotFoundError('Account not found');
  if (from.balance < input.amount) throw new InsufficientFundsError();

  from.balance -= input.amount;
  await accounts.save(from); // commit 1

  to.balance += input.amount;
  await accounts.save(to); // commit 2
}
```

`AppDataSource.getRepository()` borrows a connection from the pool for each call. Each `save()` is a separate transaction. Each `save()` commits immediately.

These events can occur between commit 1 and commit 2:

- The process crashes or the container stops.
- The network connection to PostgreSQL closes.
- The second `save()` fails. For example, a constraint refuses the value.

After each of these events, the money is gone from the source account. The money never arrives in the destination account.

---

## API 1: `dataSource.transaction()`

```ts title="src/services/transfer-variants.ts"
export async function transferInTransaction(input: SimpleTransfer): Promise<void> {
  await AppDataSource.transaction(async (manager) => {
    const from = await manager.findOneBy(Account, { id: input.fromAccountId });
    const to = await manager.findOneBy(Account, { id: input.toAccountId });
    if (!from || !to) throw new NotFoundError('Account not found');
    if (from.balance < input.amount) throw new InsufficientFundsError();

    from.balance -= input.amount;
    to.balance += input.amount;

    await manager.save(from);
    await manager.save(to);
  });
}
```

### What TypeORM does

`AppDataSource.transaction()` does these steps:

1. It takes **one** connection from the pool. TypeORM calls this a `QueryRunner`.
2. It sends `START TRANSACTION` on that connection.
3. It calls your callback. It gives the callback a `manager`. The `manager` sends every query on the same connection.
4. If the callback returns, TypeORM sends `COMMIT`.
5. If the callback throws, TypeORM sends `ROLLBACK`. Then it throws the same error again to your code.
6. In all cases, it returns the connection to the pool.

With `DB_LOGGING=true`, the log shows this SQL:

```text
query: START TRANSACTION
query: SELECT ... FROM "accounts" "Account" WHERE "Account"."id" = $1 LIMIT 1   <- findOneBy(from)
query: SELECT ... FROM "accounts" "Account" WHERE "Account"."id" = $1 LIMIT 1   <- findOneBy(to)
query: SELECT ... FROM "accounts" "Account" WHERE ...                           <- save(from) reads the row
query: UPDATE "accounts" SET "balance" = $1, "version" = "version" + 1 WHERE "id" = $2 RETURNING "version"
query: SELECT ... FROM "accounts" "Account" WHERE ...                           <- save(to) reads the row
query: UPDATE "accounts" SET "balance" = $1, "version" = "version" + 1 WHERE "id" = $2 RETURNING "version"
query: COMMIT
```

### Line by line

- `AppDataSource.transaction(async (manager) => { ... })`: the callback must be `async` or return a promise. TypeORM waits for the promise before it commits.
- `manager.findOneBy(Account, ...)`: the entity class is the first argument. The `manager` is not bound to one entity, unlike a repository.
- `throw new InsufficientFundsError()`: this is the rollback. You do not call `ROLLBACK` yourself.
- `manager.save(from)`: `save()` first reads the row, then compares it, then sends `UPDATE` with only the changed columns. This adds one `SELECT`. Page 4 uses `manager.update()` to send only the `UPDATE`.

### Return a value from the transaction

The callback can return a value. `transaction()` returns the same value after the commit:

```ts
const transfer = await AppDataSource.transaction(async (manager) => {
  // ... writes ...
  return manager.save(manager.create(Transfer, { /* ... */ }));
});
// The transaction has committed here. `transfer` is safe to send to the client.
```

The value is available only after `COMMIT` is complete. Thus the client never receives data that a rollback can remove.

### Set the isolation level

The first argument can be an isolation level:

```ts
await AppDataSource.transaction('SERIALIZABLE', async (manager) => {
  // ...
});
```

TypeORM then sends `START TRANSACTION` and `SET TRANSACTION ISOLATION LEVEL SERIALIZABLE`. Page 4 explains the isolation levels.

### Use repositories inside the transaction

You can get a repository from the transaction `manager`:

```ts
await AppDataSource.transaction(async (manager) => {
  const accounts = manager.getRepository(Account);
  const from = await accounts.findOneBy({ id: input.fromAccountId });
  // ...
});
```

`manager.getRepository()` gives a repository that uses the transaction connection. `AppDataSource.getRepository()` does not. The next section explains why this difference is important.

---

## API 2: `QueryRunner`

A `QueryRunner` is one database connection that you control. You start, commit, roll back, and release it yourself.

```ts title="src/services/transfer-variants.ts"
export async function transferWithQueryRunner(input: SimpleTransfer): Promise<void> {
  const queryRunner = AppDataSource.createQueryRunner();
  await queryRunner.connect();
  await queryRunner.startTransaction();

  try {
    const manager = queryRunner.manager;

    const from = await manager.findOneBy(Account, { id: input.fromAccountId });
    const to = await manager.findOneBy(Account, { id: input.toAccountId });
    if (!from || !to) throw new NotFoundError('Account not found');
    if (from.balance < input.amount) throw new InsufficientFundsError();

    from.balance -= input.amount;
    to.balance += input.amount;
    await manager.save(from);
    await manager.save(to);

    await queryRunner.commitTransaction();
  } catch (err) {
    await queryRunner.rollbackTransaction();
    throw err;
  } finally {
    await queryRunner.release();
  }
}
```

### Line by line

| Line | What it does |
|---|---|
| `createQueryRunner()` | Makes a `QueryRunner` object. It does not take a connection yet. |
| `connect()` | Takes one connection from the pool. |
| `startTransaction()` | Sends `START TRANSACTION`. It can take an isolation level, for example `startTransaction('SERIALIZABLE')`. |
| `queryRunner.manager` | An `EntityManager` that sends all queries on this connection. |
| `commitTransaction()` | Sends `COMMIT`. |
| `catch` → `rollbackTransaction()` | Sends `ROLLBACK`. Then `throw err` gives the error to the caller. |
| `finally` → `release()` | Returns the connection to the pool. This line runs after a success and after a failure. |

:::caution
Always call `release()` in a `finally` block. If you do not, the connection does not go back to the pool. After 10 such errors (the pool size), every new request waits for a connection. The API then stops responding.
:::

:::caution
Do not forget `throw err` in the `catch` block. If you remove it, the caller thinks that the transfer succeeded.
:::

### When to use `QueryRunner`

`dataSource.transaction()` is a small wrapper around `QueryRunner`. It contains the same `try` / `catch` / `finally`. Use `QueryRunner` directly only when the callback shape does not fit. Examples:

- You must run code **after** `COMMIT` but **before** you release the connection.
- You must commit in one branch of the code and roll back in another branch with no error.
- You write a test helper that opens a transaction in `beforeEach` and rolls it back in `afterEach`.

---

## Nested Transactions and Savepoints

You can call `manager.transaction()` inside a transaction. TypeORM does not start a new transaction. It sends `SAVEPOINT` instead:

```ts
await AppDataSource.transaction(async (manager) => {
  await manager.update(Account, { id }, { balance: 70 });

  try {
    await manager.transaction(async (inner) => {
      await inner.update(Account, { id }, { balance: 10 });
      throw new Error('inner fails');
    });
  } catch {
    // Only the inner block is undone. The outer transaction continues.
  }
});
// The balance is 70.
```

The SQL log shows the savepoint:

```text
query: START TRANSACTION
query: UPDATE "accounts" SET "balance" = $1 ...        -- 70
query: SAVEPOINT typeorm_1
query: UPDATE "accounts" SET "balance" = $1 ...        -- 10
query: ROLLBACK TO SAVEPOINT typeorm_1
query: COMMIT
```

Use a savepoint when one part of the work is optional. For example, a transfer can try to give a reward. If the reward step fails, the transfer still commits.

---

## Mistakes That Break a Transaction

Each mistake below gives **no error**. The code runs. The data is wrong.

### Mistake 1: Using the global repository inside the callback

```ts
// WRONG
await AppDataSource.transaction(async (manager) => {
  const from = await manager.findOneBy(Account, { id: fromId });
  from!.balance -= amount;
  await AppDataSource.getRepository(Account).save(from!); // not in the transaction
  // ...
});
```

`AppDataSource.getRepository()` takes a **different** connection from the pool. That connection has no open transaction. Thus the `save()` commits immediately. A later rollback cannot undo it.

This mistake has a second effect. Each request now needs two connections at the same time. Suppose 10 requests start together and the pool has 10 connections. Each request holds one connection and waits for a second connection. No connection becomes free. The API stops. This is a **pool deadlock**.

**Rule:** inside the callback, use only the `manager` argument. Give the `manager` to every function that must be part of the transaction:

```ts
// CORRECT
async function debit(manager: EntityManager, accountId: string, amount: number) {
  await manager.decrement(Account, { id: accountId }, 'balance', amount);
}

await AppDataSource.transaction(async (manager) => {
  await debit(manager, fromId, amount);
  await credit(manager, toId, amount);
});
```

### Mistake 2: Catching an error and not throwing it again

```ts
// WRONG
await AppDataSource.transaction(async (manager) => {
  await manager.update(Account, { id }, { balance: 50 });
  try {
    await manager.update(Account, { id }, { balance: -1 }); // CHECK constraint fails
  } catch (err) {
    console.log('ignored', err);
  }
  return 'done';
});
```

This is the result on PostgreSQL:

```text
query: START TRANSACTION
query: UPDATE "accounts" SET "balance" = $1 ...  -- 50
query: UPDATE "accounts" SET "balance" = $1 ...  -- -1
query failed: ... violates check constraint "chk_accounts_balance_not_negative"
query: COMMIT
(transaction resolved: "done")
(balance is still 100, not 50)
```

After a statement fails, PostgreSQL marks the transaction as **aborted**. It refuses all later statements. When TypeORM sends `COMMIT`, PostgreSQL does a `ROLLBACK` and gives no error. Thus `transaction()` returns success, but **no write was saved**. The `50` is lost with no error message.

If the error comes from JavaScript (not from PostgreSQL), the effect is the opposite. The writes before the error commit. This gives a partial transfer.

**Rule:** if you catch an error inside the callback, throw it again. If a step can fail and the transaction must continue, put the step in a nested `manager.transaction()` (a savepoint).

### Mistake 3: Not using `await`

```ts
// WRONG
await AppDataSource.transaction(async (manager) => {
  await manager.update(Account, { id: fromId }, { balance: newFromBalance });
  manager.update(Account, { id: toId }, { balance: newToBalance }); // no await
});
```

The callback returns before the second `UPDATE` is complete. TypeORM sends `COMMIT` and releases the connection. The second `UPDATE` then runs outside the transaction, on a connection that another request can now use. Or it fails because the connection is released.

**Rule:** use `await` on every query in the callback. Turn on the ESLint rule `@typescript-eslint/no-floating-promises`. It finds this mistake.

### Mistake 4: Using `Promise.all` to make queries faster

```ts
// No benefit
await AppDataSource.transaction(async (manager) => {
  await Promise.all([
    manager.update(Account, { id: fromId }, { balance: a }),
    manager.update(Account, { id: toId }, { balance: b }),
  ]);
});
```

A transaction uses one connection. One PostgreSQL connection runs one statement at a time. The `pg` driver puts the queries in a queue. Thus `Promise.all` makes nothing faster. It also makes the order of statements less clear. The order is important for locks (see page 4).

**Rule:** inside a transaction, run queries one after the other with `await`.

---

## Add the Route

The route reads the request and calls the service. The route does not know about the transaction.

```ts title="src/routes/transfers.ts (first version)"
import { Router } from 'express';
import { ValidationError } from '../lib/errors';
import { isUuid } from '../lib/validate';
import { transferInTransaction } from '../services/transfer-variants';

export const transfersRouter = Router();

transfersRouter.post('/transfers', async (req, res) => {
  const { fromAccountId, toAccountId, amount } = req.body ?? {};

  if (!isUuid(fromAccountId) || !isUuid(toAccountId)) {
    throw new ValidationError('fromAccountId and toAccountId must be UUIDs');
  }
  if (!Number.isSafeInteger(amount) || amount <= 0) {
    throw new ValidationError('amount must be a positive integer (in paise)');
  }

  await transferInTransaction({ fromAccountId, toAccountId, amount });
  res.status(204).end();
});
```

This version solves partial writes. It does **not** solve concurrent requests. The next page shows the problem with a test and gives four fixes.
