---
sidebar_position: 2
---

# Project Setup

This page builds the base of the bank API. It has no transfer logic yet. The next pages add the transfer logic step by step.

---

## Folder Structure

```text
bank-api/
├── package.json
├── tsconfig.json
└── src/
    ├── server.ts              # starts the HTTP server
    ├── app.ts                 # Express app and error handler
    ├── data-source.ts         # TypeORM connection to PostgreSQL
    ├── entities/
    │   ├── transformers.ts    # bigint <-> number conversion
    │   ├── Account.ts
    │   ├── Transfer.ts
    │   └── OutboxEvent.ts
    ├── lib/
    │   ├── errors.ts          # error classes with HTTP status
    │   ├── pg-errors.ts       # PostgreSQL error codes
    │   ├── validate.ts        # input checks
    │   └── with-retry.ts      # retry helper (page 4)
    ├── routes/
    │   ├── accounts.ts
    │   └── transfers.ts
    ├── services/
    │   └── transfer.service.ts
    └── tests/
        └── transfer.test.ts
```

The structure has three layers:

- **Routes** read the HTTP request and validate the input. Routes do not know about SQL.
- **Services** contain the business rules and own the transaction.
- **Entities** describe the tables.

The service layer owns the transaction because a transaction is a business decision. It answers this question: "Which writes must succeed together?"

---

## Step 1: Start PostgreSQL

If you have Docker, start a container:

```bash
docker run --name bank-pg \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=bank \
  -p 5432:5432 \
  -d postgres:17
```

If you have a local PostgreSQL server, create a database:

```bash
createdb bank
```

---

## Step 2: Install the Packages

```bash
mkdir bank-api && cd bank-api
npm init -y
npm install express@5 typeorm pg reflect-metadata
npm install -D typescript @types/express @types/node
```

| Package | Why the project needs it |
|---|---|
| `express@5` | The HTTP server. Version 5 sends errors from `async` handlers to the error middleware. Version 4 does not. |
| `typeorm` | The ORM. It gives the transaction API that this section uses. |
| `pg` | The PostgreSQL driver. TypeORM uses it to send SQL. |
| `reflect-metadata` | TypeORM decorators use it to read property types. |
| `typescript` | Compiles the `.ts` files to `.js` files. |

Add the scripts to `package.json`:

```bash
npm pkg set scripts.build="tsc"
npm pkg set scripts.start="node dist/server.js"
npm pkg set scripts.test="node --test --test-concurrency=1 'dist/tests/**/*.test.js'"
```

---

## Step 3: Configure TypeScript

```json title="tsconfig.json"
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "strictPropertyInitialization": false,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

These options are important for TypeORM:

- `experimentalDecorators` lets the compiler accept `@Entity()` and `@Column()`.
- `emitDecoratorMetadata` writes the type of each property into the output. TypeORM reads this data.
- `strictPropertyInitialization: false` stops errors on entity properties. TypeORM sets these properties, not a constructor.

:::caution
Tools such as `tsx` and `esbuild` do not write decorator metadata. Without this metadata, TypeORM cannot find the type of a column. This section compiles with `tsc`, which writes the metadata. If you use `tsx`, give an explicit `type` to every column decorator.
:::

---

## Step 4: Store Money as Integers

Never store money as a floating-point number. In JavaScript, `0.1 + 0.2` is `0.30000000000000004`. A bank cannot lose fractions of a paisa.

Store money in the smallest unit. For Indian rupees, the smallest unit is the paisa. ₹250.75 is stored as `25075`.

The PostgreSQL column type is `bigint`. The `pg` driver returns `bigint` as a **string**, not a number. The reason is that a JavaScript number is exact only up to 2^53 − 1. A transformer converts the string to a number:

```ts title="src/entities/transformers.ts"
import { ValueTransformer } from 'typeorm';

// PostgreSQL "bigint" is 64-bit. The pg driver returns it as a string
// because a JavaScript number is exact only up to 2^53 - 1.
// Amounts in this API stay far below that limit, so a number is safe.
export const bigintToNumber: ValueTransformer = {
  to: (value: number) => value,
  from: (value: string | null) => (value === null ? null : Number(value)),
};
```

How the transformer works:

- `to` runs when TypeORM **writes** to the database. The value goes to the driver with no change.
- `from` runs when TypeORM **reads** from the database. It changes `"25075"` to `25075`.
- 2^53 paise is about ₹90 trillion. A single account cannot hold that much, so `Number()` is safe here.

---

## Step 5: Define the Entities

### Account

```ts title="src/entities/Account.ts"
import {
  Check,
  Column,
  CreateDateColumn,
  Entity,
  PrimaryGeneratedColumn,
  VersionColumn,
} from 'typeorm';
import { bigintToNumber } from './transformers';

@Entity('accounts')
@Check('chk_accounts_balance_not_negative', '"balance" >= 0')
export class Account {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ type: 'varchar', length: 100 })
  owner: string;

  // Money is stored in the smallest unit (paise), never as a float.
  @Column({ type: 'bigint', default: 0, transformer: bigintToNumber })
  balance: number;

  @VersionColumn()
  version: number;

  @CreateDateColumn({ type: 'timestamptz' })
  createdAt: Date;
}
```

Line by line:

- `@Entity('accounts')` maps the class to the `accounts` table.
- `@Check(...)` adds a `CHECK` constraint to the table. PostgreSQL refuses any write that makes the balance negative. This is the last line of defense. If the application code has a bug, the database still stops the bad write.
- `@PrimaryGeneratedColumn('uuid')` makes PostgreSQL create a UUID for each new row.
- `@VersionColumn()` adds a number that TypeORM increases on each update. Page 4 uses this column for optimistic locking.
- `@CreateDateColumn` sets the time when the row is created.

:::note
The `CHECK` constraint does not replace the balance check in the code. The code gives a clear error message ("Insufficient funds") and HTTP status `422`. The constraint gives only a generic database error. Use both.
:::

### Transfer

Each transfer is a permanent record. It is also the place where the idempotency key is stored. Page 5 explains idempotency.

```ts title="src/entities/Transfer.ts"
import { Column, CreateDateColumn, Entity, Index, PrimaryGeneratedColumn } from 'typeorm';
import { bigintToNumber } from './transformers';

@Entity('transfers')
export class Transfer {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Index('uq_transfers_idempotency_key', { unique: true })
  @Column({ type: 'varchar', length: 64 })
  idempotencyKey: string;

  @Column({ type: 'uuid' })
  fromAccountId: string;

  @Column({ type: 'uuid' })
  toAccountId: string;

  @Column({ type: 'bigint', transformer: bigintToNumber })
  amount: number;

  @CreateDateColumn({ type: 'timestamptz' })
  createdAt: Date;
}
```

- `@Index('uq_transfers_idempotency_key', { unique: true })` creates a unique index with a **fixed name**. The service code looks for this name in errors. If you let TypeORM create the name, the name is a random hash. A random name is difficult to match in code.

### OutboxEvent

This table holds events that other services must receive. Page 5 explains the outbox pattern.

```ts title="src/entities/OutboxEvent.ts"
import { Column, CreateDateColumn, Entity, Index, PrimaryGeneratedColumn } from 'typeorm';

@Entity('outbox_events')
@Index('ix_outbox_unpublished', ['createdAt'], { where: '"publishedAt" IS NULL' })
export class OutboxEvent {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ type: 'varchar', length: 100 })
  type: string;

  @Column({ type: 'jsonb' })
  payload: Record<string, unknown>;

  @CreateDateColumn({ type: 'timestamptz' })
  createdAt: Date;

  @Column({ type: 'timestamptz', nullable: true })
  publishedAt: Date | null;
}
```

- The `where` option makes a **partial index**. The index contains only rows that are not published. The publisher reads only these rows, so the index stays small.

---

## Step 6: Connect to PostgreSQL

```ts title="src/data-source.ts"
import 'reflect-metadata';
import { DataSource } from 'typeorm';
import { Account } from './entities/Account';
import { OutboxEvent } from './entities/OutboxEvent';
import { Transfer } from './entities/Transfer';

export const AppDataSource = new DataSource({
  type: 'postgres',
  url: process.env.DATABASE_URL ?? 'postgres://postgres:postgres@localhost:5432/bank',
  entities: [Account, Transfer, OutboxEvent],
  synchronize: process.env.NODE_ENV !== 'production',
  logging: process.env.DB_LOGGING === 'true' ? ['query', 'error'] : ['error'],
  extra: {
    max: 10,
    statement_timeout: 5_000,
    idle_in_transaction_session_timeout: 10_000,
  },
});
```

What each option does:

| Option | Effect |
|---|---|
| `import 'reflect-metadata'` | Must be the first import. The decorators need it before any entity loads. |
| `url` | The connection string. Read it from an environment variable. |
| `entities` | The list of entity classes. TypeORM maps only these classes. |
| `synchronize` | Creates and changes tables to match the entities on start-up. |
| `logging` | Set `DB_LOGGING=true` to see each SQL statement. This includes `START TRANSACTION`, `COMMIT`, and `ROLLBACK`. |
| `extra.max` | The size of the connection pool. Each open transaction holds one connection from this pool. |
| `extra.statement_timeout` | PostgreSQL stops any statement that runs longer than 5 seconds. |
| `extra.idle_in_transaction_session_timeout` | PostgreSQL closes a session that is in an open transaction but sends no statement for 10 seconds. This releases locks that a stuck request holds. |

TypeORM gives the `extra` object directly to the `pg` connection pool.

:::caution
Do not use `synchronize: true` in production. It can drop columns and data when an entity changes. Use migrations in production. See the [TypeORM page](../../Database/typeorm.md) for migrations.
:::

:::tip
Set `DB_LOGGING=true` while you read this section. You can then see the real `START TRANSACTION`, `SELECT ... FOR UPDATE`, and `COMMIT` statements that TypeORM sends.
:::

---

## Step 7: Define Errors

Each error class carries its HTTP status. The error handler then needs no `switch` statement for each error type.

```ts title="src/lib/errors.ts"
export class AppError extends Error {
  constructor(
    public readonly status: number,
    message: string,
  ) {
    super(message);
    this.name = new.target.name;
  }
}

export class ValidationError extends AppError {
  constructor(message: string) {
    super(400, message);
  }
}

export class NotFoundError extends AppError {
  constructor(message: string) {
    super(404, message);
  }
}

export class InsufficientFundsError extends AppError {
  constructor() {
    super(422, 'Insufficient funds');
  }
}
```

- `new.target.name` gives the name of the subclass, for example `InsufficientFundsError`. Logs then show the real error type.

These errors have an important second job. **When a service throws an error inside a transaction, TypeORM rolls back the transaction.** Thus `throw new InsufficientFundsError()` both stops the request and discards all writes.

PostgreSQL also has its own error codes. TypeORM wraps driver errors in a `QueryFailedError`. The original `pg` error is in the `driverError` property:

```ts title="src/lib/pg-errors.ts"
import { QueryFailedError } from 'typeorm';

export const PG = {
  UNIQUE_VIOLATION: '23505',
  SERIALIZATION_FAILURE: '40001',
  DEADLOCK_DETECTED: '40P01',
  LOCK_NOT_AVAILABLE: '55P03',
} as const;

type PgDriverError = Error & { code?: string; constraint?: string };

export function pgError(err: unknown): PgDriverError | undefined {
  if (err instanceof QueryFailedError) {
    return err.driverError as PgDriverError;
  }
  return undefined;
}
```

| Code | Name | When it occurs |
|---|---|---|
| `23505` | `unique_violation` | An `INSERT` uses a value that a unique index already has. |
| `40001` | `serialization_failure` | PostgreSQL cannot run two transactions as if one came after the other. |
| `40P01` | `deadlock_detected` | Two transactions wait for each other's locks. |
| `55P03` | `lock_not_available` | A lock wait is longer than `lock_timeout`. |

The codes `40001` and `40P01` mean "retry the whole transaction". Page 4 uses them.

---

## Step 8: Build the Express App

```ts title="src/lib/validate.ts"
const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;

export function isUuid(value: unknown): value is string {
  return typeof value === 'string' && UUID.test(value);
}
```

```ts title="src/routes/accounts.ts"
import { Router } from 'express';
import { AppDataSource } from '../data-source';
import { Account } from '../entities/Account';
import { NotFoundError, ValidationError } from '../lib/errors';
import { isUuid } from '../lib/validate';

export const accountsRouter = Router();

accountsRouter.post('/accounts', async (req, res) => {
  const { owner, balance = 0 } = req.body ?? {};
  if (typeof owner !== 'string' || owner.length === 0) {
    throw new ValidationError('owner is required');
  }
  if (!Number.isSafeInteger(balance) || balance < 0) {
    throw new ValidationError('balance must be a non-negative integer (in paise)');
  }

  const account = await AppDataSource.getRepository(Account).save({ owner, balance });
  res.status(201).json(account);
});

accountsRouter.get('/accounts/:id', async (req, res) => {
  if (!isUuid(req.params.id)) throw new NotFoundError('Account not found');

  const account = await AppDataSource.getRepository(Account).findOneBy({ id: req.params.id });
  if (!account) throw new NotFoundError('Account not found');
  res.json(account);
});
```

- These handlers need no explicit transaction. Each one does a single write or a single read. PostgreSQL makes a single statement atomic.
- The `isUuid` check stops a bad id before it reaches PostgreSQL. Without it, PostgreSQL returns error `22P02` and the API returns `500`.
- The handlers use `throw`, not `next(err)`. Express 5 catches errors from `async` handlers.

```ts title="src/app.ts"
import express, { ErrorRequestHandler } from 'express';
import { AppError } from './lib/errors';
import { PG, pgError } from './lib/pg-errors';
import { accountsRouter } from './routes/accounts';
import { transfersRouter } from './routes/transfers';

export const app = express();

app.use(express.json());
app.use(accountsRouter);
app.use(transfersRouter);

const errorHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  if (err instanceof AppError) {
    res.status(err.status).json({ error: err.message });
    return;
  }

  const code = pgError(err)?.code;
  if (code === PG.SERIALIZATION_FAILURE || code === PG.DEADLOCK_DETECTED || code === PG.LOCK_NOT_AVAILABLE) {
    res.status(503).set('Retry-After', '1').json({ error: 'Database is busy. Try again.' });
    return;
  }

  console.error(err);
  res.status(500).json({ error: 'Internal server error' });
};

app.use(errorHandler);
```

The error handler has three branches:

1. **`AppError`**: a known business error. The API sends its status and message.
2. **Concurrency errors**: the service already retried, and all attempts failed. The API sends `503` with a `Retry-After` header. The client can safely try again later.
3. **Other errors**: an unknown error. The API logs it and sends `500`. The message does not go to the client, because it can contain SQL or table names.

```ts title="src/server.ts"
import { app } from './app';
import { AppDataSource } from './data-source';

async function main() {
  await AppDataSource.initialize();

  const port = Number(process.env.PORT ?? 3000);
  const server = app.listen(port, () => {
    console.log(`Bank API on http://localhost:${port}`);
  });

  const shutdown = () => {
    server.close(async () => {
      await AppDataSource.destroy();
      process.exit(0);
    });
  };
  process.on('SIGINT', shutdown);
  process.on('SIGTERM', shutdown);
}

main().catch((err) => {
  console.error('Startup failed', err);
  process.exit(1);
});
```

- `AppDataSource.initialize()` opens the connection pool. The server starts to listen only after the database is ready.
- `server.close()` stops new requests. It waits for requests that are in progress to finish. Thus open transactions can commit before the pool closes.

---

## Step 9: Run It

`app.ts` imports `transfersRouter`. The [next page](./03-transactions-in-typeorm.md) creates this file. To run the app before you read the next page, remove the `transfersRouter` lines from `app.ts`.

```bash
npm run build
DATABASE_URL=postgres://postgres:postgres@localhost:5432/bank npm start
```

```bash
curl -X POST localhost:3000/accounts \
  -H 'Content-Type: application/json' \
  -d '{"owner":"Asha","balance":100000}'
# {"owner":"Asha","balance":100000,"id":"c027e776-...","version":1,"createdAt":"..."}
```

The base is ready. The next page adds the transfer and its transaction.
