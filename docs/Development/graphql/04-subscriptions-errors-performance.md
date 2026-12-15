---
sidebar_position: 4
---

# Subscriptions, Errors, and Performance

The bookstore API from the [previous page](./03-getting-started-with-yoga.md) works, but it has three gaps you hit quickly in a real app: clients cannot be told when a book is added, any thrown error is handled the same way, and listing 100 books with their authors runs 101 lookups. This page fixes each one.

---

## Subscriptions with PubSub

A subscription keeps a connection open and pushes an event every time something happens on the server. Yoga sends subscription events over **Server-Sent Events (SSE)** by default, so plain HTTP is enough: no WebSocket server, and it passes through most proxies and load balancers.

Yoga includes a small in-process event bus, `createPubSub`:

```js
import { createPubSub, createSchema, createYoga } from 'graphql-yoga';

const pubSub = createPubSub();

const typeDefs = /* GraphQL */ `
  # ...existing types...

  type Subscription {
    bookAdded: Book!
  }
`;

const resolvers = {
  // ...existing resolvers...

  Mutation: {
    addBook: (_parent, { input }, { db }) => {
      const book = { id: `b${db.books.length + 1}`, ...input };
      db.books.push(book);
      pubSub.publish('book:added', book); // notify subscribers
      return book;
    },
  },

  Subscription: {
    bookAdded: {
      subscribe: () => pubSub.subscribe('book:added'),
      resolve: (book) => book, // shape each event into the field's value
    },
  },
};
```

A subscription resolver is an object, not a function. `subscribe` returns an async iterator of events, and `resolve` maps each event to the field's value.

Run this in one GraphiQL tab:

```graphql
subscription {
  bookAdded {
    title
    author { name }
  }
}
```

Run the `addBook` mutation in another tab, and the first tab receives the new book. Nested fields such as `author` resolve normally for every event.

From the command line you can watch the raw SSE stream:

```bash
curl -N -H 'Accept: text/event-stream' \
  'http://localhost:4000/graphql?query=subscription%7BbookAdded%7Btitle%7D%7D'
```

### Filtering events

To send only some events to a subscriber, add an argument and filter the iterator with `pipe` and `filter`:

```js
import { createPubSub, filter, pipe } from 'graphql-yoga';

// SDL: bookAdded(genre: Genre): Book!
Subscription: {
  bookAdded: {
    subscribe: (_parent, { genre }) =>
      pipe(
        pubSub.subscribe('book:added'),
        filter((book) => !genre || book.genre === genre),
      ),
    resolve: (book) => book,
  },
},
```

### Scaling past one server

`createPubSub()` keeps events in memory, so a mutation handled by server A never reaches a subscriber connected to server B. When you run more than one instance, pass a Redis-backed event target:

```bash
npm install @graphql-yoga/redis-event-target ioredis
```

```js
import { createRedisEventTarget } from '@graphql-yoga/redis-event-target';
import { Redis } from 'ioredis';

const pubSub = createPubSub({
  eventTarget: createRedisEventTarget({
    publishClient: new Redis(),
    subscribeClient: new Redis(),
  }),
});
```

The resolvers do not change.

---

## Error Handling

A GraphQL response can contain both `data` and `errors`. A failure in one field nulls that field (and bubbles up through non-null parents, as described in [Schema and Types](./02-schema-and-types.md#nullability)) while the rest of the query still returns data.

### Expected errors: throw `GraphQLError`

Use `GraphQLError` for errors the client should see and act on. Put a machine-readable code in `extensions` so clients do not have to parse message strings:

```js
import { GraphQLError } from 'graphql';

throw new GraphQLError('Book not found', {
  extensions: { code: 'NOT_FOUND' },
});
```

### Unexpected errors: masked by default

Any other thrown error (a `TypeError`, a failed database query) is replaced before it reaches the client:

```js
book: () => {
  throw new Error('connect ECONNREFUSED 10.0.3.7:5432');
},
```

```json
{
  "errors": [
    {
      "message": "Unexpected error.",
      "path": ["book"],
      "extensions": { "code": "INTERNAL_SERVER_ERROR" }
    }
  ],
  "data": { "book": null }
}
```

The original error and stack trace are logged on the server. This keeps internal hostnames, SQL, and file paths out of responses. During local development you can see the real message by setting `NODE_ENV=development`, or change the behaviour with the `maskedErrors` option on `createYoga`.

### Errors as data

For validation failures the client is expected to display (an email already taken, a password too short), some teams model the error in the schema instead of throwing:

```graphql
type AddBookSuccess { book: Book! }
type ValidationError { field: String!, message: String! }

union AddBookResult = AddBookSuccess | ValidationError

type Mutation {
  addBook(input: AddBookInput!): AddBookResult!
}
```

The client must then handle each case explicitly with `... on ValidationError`, and code generators produce typed branches for it. A reasonable rule: throw `GraphQLError` for problems the user cannot fix (not found, forbidden), and return errors as data for problems they can fix (bad input).

Union fields need a `__resolveType` resolver so GraphQL knows which concrete type was returned:

```js
AddBookResult: {
  __resolveType: (obj) => (obj.book ? 'AddBookSuccess' : 'ValidationError'),
},
```

---

## The N+1 Problem and DataLoader

Point the `Book.author` resolver at a real database and run:

```graphql
{ books { title author { name } } }
```

`Query.books` makes 1 query. `Book.author` then runs once per book, so 100 books means 100 more `SELECT * FROM authors WHERE id = ?` queries — **N+1 queries** in total, even though most books share a handful of authors.

[DataLoader](https://github.com/graphql/dataloader) fixes this by batching. Every `load(id)` call made during the same tick of the event loop is collected, and your batch function runs once with all the IDs:

```bash
npm install dataloader
```

```js
import DataLoader from 'dataloader';

function createLoaders(db) {
  return {
    authorById: new DataLoader(async (ids) => {
      // One query for every author requested in this tick
      const rows = await db.query('SELECT * FROM authors WHERE id = ANY($1)', [ids]);
      const byId = new Map(rows.map((a) => [a.id, a]));
      // Must return results in the same order as `ids`
      return ids.map((id) => byId.get(id) ?? null);
    }),
  };
}

const yoga = createYoga({
  schema,
  context: () => ({ db, loaders: createLoaders(db) }), // new loaders per request
});

const resolvers = {
  Book: {
    author: (book, _args, { loaders }) => loaders.authorById.load(book.authorId),
  },
};
```

The 101 queries become 2. DataLoader also caches by key, so two books by the same author trigger one lookup.

Two rules to keep it correct:

- **Create loaders per request**, inside the context function. A module-level loader caches across users, which serves stale data and can leak one user's data to another.
- **Return results in the same order and length as the input keys.** Return `null` (or an `Error`) for a missing key rather than skipping it.

---

## Protecting the Server from Expensive Queries

Clients choose the query shape, so a client can also choose a very expensive one. With the `Author.books` ↔ `Book.author` cycle, this is a valid query:

```graphql
{ authors { books { author { books { author { books { title } } } } } } }
```

Common defenses, from cheapest to most thorough:

| Defense | What it does | How in yoga |
|---|---|---|
| Depth limit | Reject queries nested deeper than N levels | `@escape.tech/graphql-armor` → `maxDepth` |
| Pagination limits | Cap `first`/`limit` arguments (for example, at 100) | Validate in the resolver or with a directive |
| Cost analysis | Assign a cost to each field and reject queries over a budget | `@escape.tech/graphql-armor` → `costLimit` |
| Persisted operations | Only accept queries registered at build time | `@graphql-yoga/plugin-persisted-operations` |
| Disable introspection | Hide the schema from anonymous clients in production | `@graphql-yoga/plugin-disable-introspection` |

```bash
npm install @escape.tech/graphql-armor
```

```js
import { EnvelopArmorPlugin } from '@escape.tech/graphql-armor';

const yoga = createYoga({
  schema,
  plugins: [
    EnvelopArmorPlugin({
      maxDepth: { n: 6 },
      costLimit: { maxCost: 5000 },
    }),
  ],
});
```

Persisted operations give the strongest guarantee for first-party apps: if your web and mobile clients are the only consumers, the server can refuse every query it has not seen before.

---

## Writing a Plugin

Yoga plugins hook into the request lifecycle. This one logs the operation name and duration of every request:

```js
const useTiming = () => ({
  onExecute({ args }) {
    const start = performance.now();
    const name = args.operationName ?? 'anonymous';
    return {
      onExecuteDone() {
        console.log(`${name} took ${(performance.now() - start).toFixed(1)}ms`);
      },
    };
  },
});

const yoga = createYoga({ schema, plugins: [useTiming()] });
```

Other hooks include `onRequest`, `onParse`, `onValidate`, and `onResponse`. Most production features — response caching (`@graphql-yoga/plugin-response-cache`), OpenTelemetry tracing, JWT auth — are published plugins built on these same hooks.

---

## Summary

- Push events with `createPubSub` and a `subscribe`/`resolve` pair. Switch to a Redis event target once you run more than one instance.
- Throw `GraphQLError` with an `extensions.code` for errors clients should act on. Let yoga mask the rest.
- Wrap every per-ID lookup in a per-request DataLoader before it reaches production; N+1 queries are the most common GraphQL performance bug.
- Cap depth and cost, or lock the API to persisted operations, before exposing it to clients you do not control.
