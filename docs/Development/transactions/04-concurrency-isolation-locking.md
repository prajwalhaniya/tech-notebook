---
sidebar_position: 4
---

# Concurrency, Isolation, and Locking

The transaction on the previous page stops partial writes. It does not stop two requests that change the same row at the same time. This page shows that problem with a real test. Then it gives four fixes and compares them.

---

## The Problem, Measured

The test below creates an account with a balance of 1000. Then it sends 10 transfers of 800 at the same time. Only one transfer can succeed, because 2 × 800 is more than 1000.

```ts
const a = await createAccount(1_000);
const b = await createAccount(0);

const results = await Promise.allSettled(
  Array.from({ length: 10 }, () =>
    transferInTransaction({ fromAccountId: a.id, toAccountId: b.id, amount: 800 }),
  ),
);
```

This is the result with `transferInTransaction` from page 3, on PostgreSQL:

```text
succeeded: 10
from balance: 200
to balance:   800
```

All 10 requests returned success. The 10 clients think that 8000 moved. The balances show that only 800 moved. Nine of the ten transfers are lost. If each transfer also wrote a record to a `transfers` table, the records would not agree with the balances.

The `CHECK (balance >= 0)` constraint did not help. Each `UPDATE` wrote `200`, which is a valid value.

### Why the transaction did not stop it

The code does a **read-modify-write**:

1. `SELECT balance` → the code gets 1000.
2. JavaScript calculates `1000 - 800 = 200`.
3. `UPDATE ... SET balance = 200`.

A plain `SELECT` takes no lock in PostgreSQL. All 10 transactions read 1000 before any of them wrote. Each transaction then wrote `200`. The last write won. PostgreSQL saw no conflict, because each `UPDATE` set a fixed value.

This is the **lost update** problem. The isolation level decides whether PostgreSQL detects it.

---

## Isolation Levels in PostgreSQL

The isolation level tells PostgreSQL how much one transaction can see of the changes of other transactions.

| Level | What a transaction sees | Lost update in the test above |
|---|---|---|
| `READ UNCOMMITTED` | PostgreSQL treats it as `READ COMMITTED`. | Occurs |
| `READ COMMITTED` (default) | Each **statement** sees the data that was committed when the statement started. | Occurs |
| `REPEATABLE READ` | The whole **transaction** sees one snapshot from its first statement. | PostgreSQL stops it with error `40001` |
| `SERIALIZABLE` | Like `REPEATABLE READ`. PostgreSQL also detects all orders of reads and writes that cannot occur one after the other. | PostgreSQL stops it with error `40001` |

Two facts are important:

- **The default level does not protect read-modify-write code.** You must add a lock or an atomic update.
- **The stricter levels do not wait. They fail.** The application must catch error `40001` and run the whole transaction again.

The next sections show four fixes. Each fix gives the correct result in the same test.

---

## Fix 1: Atomic Conditional Update

Do not read the balance into JavaScript. Let PostgreSQL calculate the new balance and check the rule in the same statement.

```ts title="src/services/transfer-variants.ts"
export async function transferAtomicUpdate(input: SimpleTransfer): Promise<void> {
  await AppDataSource.transaction(async (manager) => {
    const debit = await manager
      .createQueryBuilder()
      .update(Account)
      .set({ balance: () => 'balance - :amount' })
      .where('id = :id AND balance >= :amount', { id: input.fromAccountId, amount: input.amount })
      .execute();

    if (debit.affected !== 1) {
      throw new InsufficientFundsError();
    }

    const credit = await manager
      .createQueryBuilder()
      .update(Account)
      .set({ balance: () => 'balance + :amount' })
      .where('id = :id', { id: input.toAccountId, amount: input.amount })
      .execute();

    if (credit.affected !== 1) {
      throw new NotFoundError('Destination account not found');
    }
  });
}
```

The SQL that TypeORM sends:

```sql
START TRANSACTION;
UPDATE "accounts" SET "balance" = "balance" - $1, "version" = "version" + 1
  WHERE "id" = $2 AND "balance" >= $1;
UPDATE "accounts" SET "balance" = "balance" + $1, "version" = "version" + 1
  WHERE "id" = $2;
COMMIT;
```

### How it works

- `set({ balance: () => 'balance - :amount' })`: a function in `set()` tells TypeORM to put raw SQL in the statement. The new value comes from the **current** row in the database, not from an old copy in JavaScript.
- `balance >= :amount` in the `WHERE`: the rule check and the write are in one statement.
- `debit.affected`: the number of rows that the `UPDATE` changed. `0` means that the balance was too low, or that the account does not exist.
- `throw` after a `0` result: this rolls back the transaction. Nothing changes.

Why concurrent requests are safe: an `UPDATE` takes a row lock. A second `UPDATE` on the same row waits. When the first transaction commits, PostgreSQL reads the row again and checks the `WHERE` again. The balance is now 200. `200 >= 800` is false. Thus the second `UPDATE` changes 0 rows.

Result in the test: **1 succeeded**, from = 200, to = 800.

### Limits

- The business rule must fit in a `WHERE` clause. A rule like "maximum 5 transfers per day" does not fit easily.
- `affected = 0` has two causes: low balance or no account. The code cannot tell which one occurred without one more query.
- Transfers in **both directions** can deadlock. Request 1 locks A then B. Request 2 locks B then A. Wrap the function in `withRetry` (see Fix 4), or update the rows in a fixed order.

---

## Fix 2: Pessimistic Lock (`SELECT ... FOR UPDATE`)

Lock the rows when you read them. Other transactions that want the same rows must wait until you commit or roll back.

```ts title="src/services/transfer-variants.ts"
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
    if (!account) throw new NotFoundError(`Account ${id} not found`);
    locked.set(id, account);
  }

  return locked;
}

export async function transferWithLock(input: SimpleTransfer): Promise<void> {
  await AppDataSource.transaction(async (manager) => {
    const accounts = await lockAccountsInOrder(manager, [input.fromAccountId, input.toAccountId]);
    const from = accounts.get(input.fromAccountId)!;
    const to = accounts.get(input.toAccountId)!;

    if (from.balance < input.amount) throw new InsufficientFundsError();

    await manager.update(Account, { id: from.id }, { balance: from.balance - input.amount });
    await manager.update(Account, { id: to.id }, { balance: to.balance + input.amount });
  });
}
```

The SQL that TypeORM sends:

```sql
START TRANSACTION;
SELECT ... FROM "accounts" "Account" WHERE (("Account"."id" = $1)) LIMIT 1 FOR UPDATE;
SELECT ... FROM "accounts" "Account" WHERE (("Account"."id" = $1)) LIMIT 1 FOR UPDATE;
UPDATE "accounts" SET "balance" = $1, "version" = "version" + 1 WHERE "id" = $2;
UPDATE "accounts" SET "balance" = $1, "version" = "version" + 1 WHERE "id" = $2;
COMMIT;
```

### How it works

- `lock: { mode: 'pessimistic_write' }` adds `FOR UPDATE` to the `SELECT`. PostgreSQL locks the row until the transaction ends.
- A second transaction that runs `SELECT ... FOR UPDATE` on the same row **waits**. When the first transaction commits, the second one reads the **new** balance (200). Then the check `200 < 800` throws `InsufficientFundsError`.
- After the lock, the read-modify-write is safe. No other transaction can change the row between the `SELECT` and the `UPDATE`.
- `manager.update()` sends only the `UPDATE`. `manager.save()` sends one more `SELECT` first, which is not necessary here.

:::caution
A lock works only inside a transaction. If you call `findOne` with `lock` on `AppDataSource.manager` (no transaction), TypeORM throws `PessimisticLockTransactionRequiredError`.
:::

Result in the test: **1 succeeded**, from = 200, to = 800.

### Why the lock order is important: deadlocks

Suppose that the code locks the source account first, then the destination account. Two transfers in opposite directions start at the same time:

```text
Request 1: A -> B                 Request 2: B -> A
-------------------------------   -------------------------------
lock A  (OK)
                                  lock B  (OK)
lock B  (waits for Request 2)
                                  lock A  (waits for Request 1)

Each request waits for the other. Neither can continue.
```

This is a **deadlock**. PostgreSQL finds it after `deadlock_timeout` (1 second by default). Then it stops one of the transactions with error `40P01`.

The fix is to always lock rows in the **same order** in all code paths. `[...ids].sort()` sorts the ids. Then both requests lock the smaller id first:

```text
Request 1: A -> B                 Request 2: B -> A
-------------------------------   -------------------------------
lock A  (OK)
                                  lock A  (waits for Request 1)
lock B  (OK)
update, COMMIT  -> releases A, B
                                  lock A  (OK)
                                  lock B  (OK)
                                  update, COMMIT
```

Request 2 waits a short time. No deadlock occurs. The test on page 6 sends 20 transfers in both directions at the same time to prove this.

:::note
The code locks the rows one at a time in a loop. It does not use one `SELECT ... WHERE id IN (...) ORDER BY id FOR UPDATE`. The loop makes the lock order clear and easy to read. In PostgreSQL, the `IN` version also locks in `ORDER BY` order in most query plans, but the loop does not depend on the query plan.
:::

### TypeORM lock modes

| `mode` | PostgreSQL SQL | Use it for |
|---|---|---|
| `pessimistic_write` | `FOR UPDATE` | You will change or delete the row. |
| `for_no_key_update` | `FOR NO KEY UPDATE` | You will change the row but not its key. It does not block inserts into tables that have a foreign key to this row. |
| `pessimistic_read` | `FOR SHARE` | The row must not change, but you will not change it. Other readers can also take this lock. |
| `for_key_share` | `FOR KEY SHARE` | The weakest lock. It stops only key changes and deletes. |

The option `onLocked` changes what occurs when a row is already locked:

| `onLocked` | SQL | Effect |
|---|---|---|
| (not set) | | Wait for the lock. |
| `'nowait'` | `NOWAIT` | Fail immediately with error `55P03`. |
| `'skip_locked'` | `SKIP LOCKED` | Skip the locked rows. Return only free rows. Page 5 uses this for a job queue. |

---

## Fix 3: Optimistic Lock (Version Column)

Do not lock when you read. When you write, make sure that the row did not change since you read it. If it changed, try again.

The `Account` entity has a `@VersionColumn()`. TypeORM increases `version` by 1 on each update.

```ts title="src/services/transfer-variants.ts"
export class StaleDataError extends Error {}

async function updateBalanceIfUnchanged(manager: EntityManager, account: Account, newBalance: number) {
  const result = await manager
    .createQueryBuilder()
    .update(Account)
    .set({ balance: newBalance })
    .where('id = :id AND version = :version', { id: account.id, version: account.version })
    .execute();

  if (result.affected !== 1) {
    throw new StaleDataError(`Account ${account.id} changed after it was read`);
  }
}

export async function transferOptimistic(input: SimpleTransfer, maxAttempts = 5): Promise<void> {
  for (let attempt = 1; ; attempt++) {
    try {
      await AppDataSource.transaction(async (manager) => {
        const from = await manager.findOneBy(Account, { id: input.fromAccountId });
        const to = await manager.findOneBy(Account, { id: input.toAccountId });
        if (!from || !to) throw new NotFoundError('Account not found');
        if (from.balance < input.amount) throw new InsufficientFundsError();

        await updateBalanceIfUnchanged(manager, from, from.balance - input.amount);
        await updateBalanceIfUnchanged(manager, to, to.balance + input.amount);
      });
      return;
    } catch (err) {
      if (!(err instanceof StaleDataError) || attempt >= maxAttempts) throw err;
    }
  }
}
```

### How it works

1. The code reads the account. For example, it gets `balance = 1000, version = 4`.
2. The code sends `UPDATE ... SET balance = 200, version = version + 1 WHERE id = $1 AND version = 4`.
3. If another transaction changed the row first, the version is now 5. The `WHERE` matches 0 rows.
4. `affected !== 1` throws `StaleDataError`. The transaction rolls back.
5. The `for` loop starts a **new** transaction. The new transaction reads the new balance.

TypeORM adds `"version" = "version" + 1` to the `UPDATE` automatically. You do not set it.

Result in the test: **1 succeeded**, from = 200, to = 800.

:::caution
`manager.save()` with a `@VersionColumn` does **not** do this check. It increases the version, but it does not add `AND version = ...` to the `WHERE`. You must write the version check yourself, as in `updateBalanceIfUnchanged`.
:::

### When to use it

Optimistic locks are good when conflicts are rare. An example is a user who edits their own profile. No transaction waits for a lock. When many requests change the same row, most attempts fail and retry. Then a pessimistic lock is faster.

---

## Fix 4: `SERIALIZABLE` and Retry

Keep the simple read-modify-write code. Tell PostgreSQL to detect every conflict. When PostgreSQL detects a conflict, run the transaction again.

First, write a retry helper:

```ts title="src/lib/with-retry.ts"
import { PG, pgError } from './pg-errors';

const RETRYABLE_CODES = new Set<string>([PG.SERIALIZATION_FAILURE, PG.DEADLOCK_DETECTED]);

export interface RetryOptions {
  attempts?: number;
  baseDelayMs?: number;
}

export async function withRetry<T>(
  work: () => Promise<T>,
  { attempts = 3, baseDelayMs = 20 }: RetryOptions = {},
): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    try {
      return await work();
    } catch (err) {
      const code = pgError(err)?.code;
      const canRetry = code !== undefined && RETRYABLE_CODES.has(code);

      if (!canRetry || attempt >= attempts) {
        throw err;
      }

      const delayMs = baseDelayMs * 2 ** (attempt - 1) + Math.random() * baseDelayMs;
      await new Promise((resolve) => setTimeout(resolve, delayMs));
    }
  }
}
```

### How the helper works

- `work` is a function that starts a **complete** transaction. Each call makes a new transaction.
- It retries only errors `40001` and `40P01`. PostgreSQL guarantees that these errors leave no change. A retry is safe.
- It does not retry other errors. A retry cannot fix `InsufficientFundsError` or a constraint error.
- The delay doubles after each attempt: about 20 ms, 40 ms, 80 ms. `Math.random()` adds "jitter". Without jitter, all failed requests retry at the same time and conflict again.
- After the last attempt, it throws the error. The error handler on page 2 then sends `503`.

Then use the helper with `SERIALIZABLE`:

```ts title="src/services/transfer-variants.ts"
export async function transferSerializable(input: SimpleTransfer): Promise<void> {
  await withRetry(
    () =>
      AppDataSource.transaction('SERIALIZABLE', async (manager) => {
        const from = await manager.findOneBy(Account, { id: input.fromAccountId });
        const to = await manager.findOneBy(Account, { id: input.toAccountId });
        if (!from || !to) throw new NotFoundError('Account not found');
        if (from.balance < input.amount) throw new InsufficientFundsError();

        await manager.update(Account, { id: from.id }, { balance: from.balance - input.amount });
        await manager.update(Account, { id: to.id }, { balance: to.balance + input.amount });
      }),
    { attempts: 10 },
  );
}
```

In the test, the log shows many failures:

```text
query failed: UPDATE "accounts" SET "balance" = $1 ... WHERE "id" = $2
error: could not serialize access due to concurrent update
```

`withRetry` caught each `40001` and ran the transaction again. In the new attempt, the transaction read 200. Then it threw `InsufficientFundsError`.

Result in the test: **1 succeeded**, from = 200, to = 800.

:::caution
Put the retry **around** the transaction. Never put it inside the callback. After error `40001`, the transaction is aborted. PostgreSQL refuses all statements in it until `ROLLBACK`.
:::

:::caution
Every step inside a retried transaction can run more than one time. Do not send an email, call a payment API, or publish a message inside it. Page 5 shows how to do these actions safely.
:::

---

## Which Fix to Use

| Fix | Waits or fails? | Code change | Good for |
|---|---|---|---|
| 1. Atomic update | Waits (short) | Small. The rule moves into SQL. | Counters, stock levels, simple balance rules. |
| 2. Pessimistic lock | Waits | Small. Add `lock`. Sort ids. | Rows that many requests change at the same time. Rules that need the full row. |
| 3. Optimistic lock | Fails, then retries | Medium. Version check and retry loop. | Rows that seldom have conflicts. Long user edits. |
| 4. `SERIALIZABLE` | Fails, then retries | Small. Retry wrapper. | Complex rules over many rows, where you cannot list all rows to lock. |

This section uses **Fix 2** for the final transfer service. A transfer always touches exactly two known rows. Many transfers can touch the same popular account. A pessimistic lock makes those requests wait in a queue. Retries do not add load.

The final service also uses `withRetry` from Fix 4. A deadlock can still occur if another part of the code locks accounts in a different order. The retry is a safety net for that case.
