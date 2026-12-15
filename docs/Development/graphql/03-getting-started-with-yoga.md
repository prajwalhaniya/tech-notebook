---
sidebar_position: 3
---

# Getting Started with graphql-yoga

This page builds a small bookstore API: list books, fetch one book, look up its author, and add new books. Everything runs in one file on plain Node.js.

---

## Project Setup

```bash
mkdir bookstore-graphql && cd bookstore-graphql
npm init -y
npm pkg set type=module
npm install graphql graphql-yoga
```

`graphql` is the reference implementation of the spec (parser, validator, executor). `graphql-yoga` wraps it in an HTTP server. Both are required.

---

## Hello World

```js title="server.js"
import { createServer } from 'node:http';
import { createSchema, createYoga } from 'graphql-yoga';

const yoga = createYoga({
  schema: createSchema({
    typeDefs: /* GraphQL */ `
      type Query {
        hello(name: String): String!
      }
    `,
    resolvers: {
      Query: {
        hello: (_parent, args) => `Hello, ${args.name ?? 'world'}!`,
      },
    },
  }),
});

const server = createServer(yoga);

server.listen(4000, () => {
  console.log('GraphQL server on http://localhost:4000/graphql');
});
```

```bash
node server.js
```

Open `http://localhost:4000/graphql` in a browser. Yoga serves **GraphiQL** there: type a query on the left, run it, and see the result on the right. The same URL accepts API requests:

```bash
curl -X POST http://localhost:4000/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ hello(name: \"Asha\") }"}'
# {"data":{"hello":"Hello, Asha!"}}
```

Three pieces are doing the work:

- `createSchema` combines `typeDefs` (the SDL) and `resolvers` (the functions) into an executable schema.
- `createYoga` turns the schema into a request handler with the Fetch API signature `(Request) => Response`.
- `createServer(yoga)` works because the yoga instance is also a Node.js request listener.

---

## How Resolvers Work

Every resolver receives four arguments:

```js
fieldName: (parent, args, context, info) => value
```

| Argument | What it holds |
|---|---|
| `parent` | The value the parent field's resolver returned. For root fields (`Query.*`) it is usually `undefined`. |
| `args` | The field's arguments, already validated against the schema. |
| `context` | An object shared by every resolver in one request: the database client, the logged-in user, loaders. |
| `info` | The AST and schema details for the current field. Rarely needed. |

A resolver can return a plain value or a `Promise`. If a field has no resolver, GraphQL uses the **default resolver**, which returns `parent[fieldName]`. That is why you only write resolvers for fields that need logic.

Execution walks the query top-down. For this query:

```graphql
{ book(id: "b1") { title author { name } } }
```

1. `Query.book` runs and returns `{ id: 'b1', title: 'Dune', authorId: 'a1' }`.
2. `Book.title` has no resolver, so the default returns `parent.title`.
3. `Book.author` runs with that book as `parent` and looks up `parent.authorId`.
4. `Author.name` uses the default resolver on the author object.

---

## The Bookstore API

```js title="server.js"
import { createServer } from 'node:http';
import { createSchema, createYoga } from 'graphql-yoga';
import { GraphQLError } from 'graphql';

// In-memory "database"
const db = {
  authors: [
    { id: 'a1', name: 'Frank Herbert' },
    { id: 'a2', name: 'Jane Austen' },
  ],
  books: [
    { id: 'b1', title: 'Dune', authorId: 'a1', genre: 'FICTION' },
    { id: 'b2', title: 'Emma', authorId: 'a2', genre: 'FICTION' },
  ],
};

const typeDefs = /* GraphQL */ `
  enum Genre {
    FICTION
    NON_FICTION
    SCIENCE
  }

  type Author {
    id: ID!
    name: String!
    books: [Book!]!
  }

  type Book {
    id: ID!
    title: String!
    genre: Genre!
    author: Author!
  }

  input AddBookInput {
    title: String!
    authorId: ID!
    genre: Genre = FICTION
  }

  type Query {
    books(genre: Genre): [Book!]!
    book(id: ID!): Book
    authors: [Author!]!
  }

  type Mutation {
    addBook(input: AddBookInput!): Book!
  }
`;

const resolvers = {
  Query: {
    books: (_parent, { genre }, { db }) =>
      genre ? db.books.filter((b) => b.genre === genre) : db.books,
    book: (_parent, { id }, { db }) => db.books.find((b) => b.id === id),
    authors: (_parent, _args, { db }) => db.authors,
  },

  Mutation: {
    addBook: (_parent, { input }, { db }) => {
      const author = db.authors.find((a) => a.id === input.authorId);
      if (!author) {
        throw new GraphQLError(`Author ${input.authorId} not found`, {
          extensions: { code: 'NOT_FOUND' },
        });
      }
      const book = { id: `b${db.books.length + 1}`, ...input };
      db.books.push(book);
      return book;
    },
  },

  // Field resolvers: turn foreign keys into objects
  Book: {
    author: (book, _args, { db }) => db.authors.find((a) => a.id === book.authorId),
  },
  Author: {
    books: (author, _args, { db }) => db.books.filter((b) => b.authorId === author.id),
  },
};

const yoga = createYoga({
  schema: createSchema({ typeDefs, resolvers }),
  // Runs once per request; the return value becomes `context`
  context: ({ request }) => ({
    db,
    userAgent: request.headers.get('user-agent'),
  }),
});

createServer(yoga).listen(4000, () => {
  console.log('GraphQL server on http://localhost:4000/graphql');
});
```

### Try it

Nested read across the `Book → Author → Book` relationship:

```graphql
query {
  books(genre: FICTION) {
    title
    author {
      name
      books { title }
    }
  }
}
```

A mutation with variables:

```graphql
mutation AddBook($input: AddBookInput!) {
  addBook(input: $input) {
    id
    title
    author { name }
  }
}
```

```json
{ "input": { "title": "Children of Dune", "authorId": "a1" } }
```

An invalid author ID returns a partial-failure response with HTTP 200:

```json
{
  "errors": [
    {
      "message": "Author a9 not found",
      "path": ["addBook"],
      "extensions": { "code": "NOT_FOUND" }
    }
  ],
  "data": null
}
```

---

## Context: Per-Request State

The `context` function runs once per HTTP request. Put anything that depends on the request there, for example the authenticated user:

```js
const yoga = createYoga({
  schema,
  context: async ({ request }) => {
    const token = request.headers.get('authorization')?.replace('Bearer ', '');
    const user = token ? await verifyToken(token) : null;
    return { db, user };
  },
});
```

Then check it in any resolver:

```js
Mutation: {
  addBook: (_parent, { input }, { db, user }) => {
    if (!user) {
      throw new GraphQLError('Not authenticated', {
        extensions: { code: 'UNAUTHENTICATED', http: { status: 401 } },
      });
    }
    // ...
  },
},
```

Setting `extensions.http.status` tells yoga which HTTP status to send. Without it, GraphQL errors return `200`.

Create fresh objects (such as DataLoaders, covered next) inside the context function. Objects defined at module level, like `db` above, are shared across all requests.

---

## Organizing a Larger Schema

One file stops scaling around a few hundred lines. A common layout is one folder per domain, each exporting its own `typeDefs` and `resolvers`:

```
src/
  modules/
    book/
      book.graphql
      book.resolvers.js
    author/
      author.graphql
      author.resolvers.js
  schema.js
  server.js
```

`createSchema` accepts arrays for both, so `schema.js` only combines them:

```js title="src/schema.js"
import { readFileSync } from 'node:fs';
import { createSchema } from 'graphql-yoga';
import { bookResolvers } from './modules/book/book.resolvers.js';
import { authorResolvers } from './modules/author/author.resolvers.js';

const load = (path) => readFileSync(new URL(path, import.meta.url), 'utf8');

export const schema = createSchema({
  typeDefs: [load('./modules/book/book.graphql'), load('./modules/author/author.graphql')],
  resolvers: [bookResolvers, authorResolvers],
});
```

To add fields to `Query` from more than one file, use `extend type Query { ... }` in every file after the first.

Next: [Subscriptions, Errors, and Performance](./04-subscriptions-errors-performance.md).
