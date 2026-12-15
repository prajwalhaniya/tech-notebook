---
sidebar_position: 6
---

# Testing Transactions

A transaction bug does not show in a normal test. One request at a time always gives the correct result. The bugs on page 4 occur only when many requests run **at the same time**. Thus the tests on this page send concurrent requests and then check the totals.

---

## Test Against Real PostgreSQL

Do not test transaction code with mocks or with SQLite.

- A mock does not lock rows. A test with a mock passes even when the code has a lost update.
- SQLite locks the whole database file, not rows. It has no `FOR UPDATE` and no `SKIP LOCKED`. Its isolation rules are different from PostgreSQL.

Use a real PostgreSQL database that is only for tests:

```bash
createdb bank_test
# or, with Docker:
docker run --name bank-pg-test -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=bank_test -p 5433:5432 -d postgres:17
```

:::caution
Never run these tests against a database that has real data. Each test deletes all rows with `TRUNCATE`.
:::

---

## The Test File

The tests use the test runner that is part of Node.js (`node:test`). No extra package is necessary.

```ts title="src/tests/transfer.test.ts"
import assert from 'node:assert/strict';
import { randomUUID } from 'node:crypto';
import { after, before, beforeEach, describe, it } from 'node:test';
import { AppDataSource } from '../data-source';
import { Account } from '../entities/Account';
import { OutboxEvent } from '../entities/OutboxEvent';
import { Transfer } from '../entities/Transfer';
import { InsufficientFundsError } from '../lib/errors';
import { transferMoney } from '../services/transfer.service';

async function createAccount(balance: number): Promise<Account> {
  return AppDataSource.getRepository(Account).save({ owner: 'test', balance });
}

async function balanceOf(id: string): Promise<number> {
  const account = await AppDataSource.getRepository(Account).findOneByOrFail({ id });
  return account.balance;
}

describe('transferMoney', () => {
  before(async () => {
    await AppDataSource.initialize();
  });

  beforeEach(async () => {
    await AppDataSource.query('TRUNCATE accounts, transfers, outbox_events');
  });

  after(async () => {
    await AppDataSource.destroy();
  });

  it('moves money and writes one outbox event', async () => {
    const a = await createAccount(1_000);
    const b = await createAccount(0);

    await transferMoney({ idempotencyKey: randomUUID(), fromAccountId: a.id, toAccountId: b.id, amount: 300 });

    assert.equal(await balanceOf(a.id), 700);
    assert.equal(await balanceOf(b.id), 300);
    assert.equal(await AppDataSource.getRepository(OutboxEvent).count(), 1);
  });

  it('rolls back every write when the balance is too low', async () => {
    const a = await createAccount(100);
    const b = await createAccount(0);

    await assert.rejects(
      transferMoney({ idempotencyKey: randomUUID(), fromAccountId: a.id, toAccountId: b.id, amount: 500 }),
      InsufficientFundsError,
    );

    assert.equal(await balanceOf(a.id), 100);
    assert.equal(await balanceOf(b.id), 0);
    assert.equal(await AppDataSource.getRepository(Transfer).count(), 0);
    assert.equal(await AppDataSource.getRepository(OutboxEvent).count(), 0);
  });

  it('never overdraws under concurrent requests', async () => {
    const a = await createAccount(1_000);
    const b = await createAccount(0);

    const results = await Promise.allSettled(
      Array.from({ length: 20 }, () =>
        transferMoney({ idempotencyKey: randomUUID(), fromAccountId: a.id, toAccountId: b.id, amount: 100 }),
      ),
    );

    const succeeded = results.filter((r) => r.status === 'fulfilled').length;
    assert.equal(succeeded, 10);
    assert.equal(await balanceOf(a.id), 0);
    assert.equal(await balanceOf(b.id), 1_000);
  });

  it('does not deadlock when transfers run in both directions', async () => {
    const a = await createAccount(10_000);
    const b = await createAccount(10_000);

    await Promise.all(
      Array.from({ length: 20 }, (_, i) =>
        transferMoney({
          idempotencyKey: randomUUID(),
          fromAccountId: i % 2 === 0 ? a.id : b.id,
          toAccountId: i % 2 === 0 ? b.id : a.id,
          amount: 10,
        }),
      ),
    );

    assert.equal((await balanceOf(a.id)) + (await balanceOf(b.id)), 20_000);
  });

  it('applies a repeated request only once', async () => {
    const a = await createAccount(1_000);
    const b = await createAccount(0);
    const key = randomUUID();
    const input = { idempotencyKey: key, fromAccountId: a.id, toAccountId: b.id, amount: 100 };

    const [first, second, third] = await Promise.all([
      transferMoney(input),
      transferMoney(input),
      transferMoney(input),
    ]);

    assert.equal(first.id, second.id);
    assert.equal(first.id, third.id);
    assert.equal(await balanceOf(a.id), 900);
    assert.equal(await AppDataSource.getRepository(Transfer).count(), 1);
  });
});
```

---

## What Each Test Proves

### Set-up and clean-up

- `before` opens the connection pool one time for the file.
- `beforeEach` runs `TRUNCATE` on all three tables. Each test starts with empty tables. No test depends on data from another test.
- `after` closes the pool. Without it, the open connections stop Node.js from exiting.

:::note
A common pattern opens a transaction before each test and rolls it back after the test. That pattern does not work here. The code under test opens its own transactions. The concurrency tests also need many connections at the same time. `TRUNCATE` is simple and correct for this case.
:::

### Test 1: the normal case

This test checks the basic result: the money moved, and one outbox event exists.

### Test 2: rollback

The transfer fails at step 3 (balance check). Steps 1 to 5 are in one transaction. Thus the test checks **all** tables:

- The balances did not change.
- The `transfers` row from step 1 is gone.
- No outbox event exists.

If someone moves the `Transfer` insert outside the transaction, this test fails.

### Test 3: no overdraft under concurrency

- 20 requests of 100 start at the same time. The account has 1000.
- `Promise.allSettled` waits for all 20 requests. It does not stop at the first error, unlike `Promise.all`.
- Exactly 10 must succeed. The balance must be exactly 0.

Replace `transferMoney` with `transferInTransaction` from page 3 and run this test. It fails. That is the lost update.

### Test 4: no deadlock

- 20 transfers start at the same time. Half go A → B. Half go B → A.
- This is the deadlock situation from page 4. If the code locks the source first instead of the smaller id first, deadlocks can occur. PostgreSQL needs about 1 second (`deadlock_timeout`) to find each one. The test then becomes slow, or a request fails after all retry attempts.
- The test also checks that the sum of the two balances is still 20 000. No money is created or lost.

### Test 5: idempotency under concurrency

- Three requests with the **same** key start at the same time.
- All three must return the same transfer `id`.
- The balance must decrease only one time.
- Only one `transfers` row must exist.

This test exercises the "insert the key first" path from page 5. Two of the three requests wait on the unique index, get error `23505`, and then return the existing transfer.

---

## Run the Tests

```bash
npm run build
DATABASE_URL=postgres://postgres:postgres@localhost:5432/bank_test npm test
```

The `test` script is `node --test --test-concurrency=1 'dist/tests/**/*.test.js'`.

- `--test-concurrency=1` runs one test **file** at a time. All files use the same database. Two files that run `TRUNCATE` at the same time would delete each other's data.
- Tests inside one file always run one after the other. The concurrency is inside each test, from `Promise.all`.

Output from a real run:

```text
▶ transferMoney
  ✔ moves money and writes one outbox event (53ms)
  ✔ rolls back every write when the balance is too low (21ms)
  ✔ never overdraws under concurrent requests (80ms)
  ✔ does not deadlock when transfers run in both directions (51ms)
  ✔ applies a repeated request only once (19ms)
✔ transferMoney (488ms)
ℹ pass 5
ℹ fail 0
```

The log also shows two lines like this:

```text
query failed: INSERT INTO "transfers"(...) VALUES (...)
error: duplicate key value violates unique constraint "uq_transfers_idempotency_key"
```

These lines are expected. They come from test 5. TypeORM logs each failed query. The service catches the error and returns the existing transfer.

---

## Compare All Four Fixes

The same race test was run against each variant from pages 3 and 4. The account had 1000. 10 requests of 800 started at the same time. The correct result is: 1 success, source = 200, destination = 800.

| Variant | Succeeded | Source | Destination | Correct? |
|---|---|---|---|---|
| `transferInTransaction` (page 3) | 10 | 200 | 800 | No. 9 lost updates. |
| `transferWithQueryRunner` (page 3) | 10 | 200 | 800 | No. 9 lost updates. |
| `transferAtomicUpdate` (Fix 1) | 1 | 200 | 800 | Yes |
| `transferWithLock` (Fix 2) | 1 | 200 | 800 | Yes |
| `transferOptimistic` (Fix 3) | 1 | 200 | 800 | Yes |
| `transferSerializable` (Fix 4) | 1 | 200 | 800 | Yes |

The balances look the same in every row. Only the number of successful requests is different. This is why a concurrency test must count the successes. A test that checks only the final balance does not find the bug.
