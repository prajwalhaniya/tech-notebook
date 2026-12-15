---
sidebar_position: 2
---

# Schema and Types

Every GraphQL API starts with a schema written in **SDL** (Schema Definition Language). The schema is the single source of truth: the server rejects any query that asks for a field the schema does not declare, before a single resolver runs.

---

## Scalar Types

Scalars are the leaves of every query. GraphQL has five built-in scalars:

| Scalar | Example value |
|---|---|
| `Int` | `42` (signed 32-bit) |
| `Float` | `3.14` |
| `String` | `"hello"` |
| `Boolean` | `true` |
| `ID` | `"a1"` — serialized as a string, used as a unique key |

You can declare custom scalars such as `scalar DateTime`. The [graphql-scalars](https://the-guild.dev/graphql/scalars) package provides ready-made ones (`DateTime`, `EmailAddress`, `URL`) with validation built in.

---

## Object Types

An object type groups named fields. A field can return a scalar, another object type, or a list.

```graphql
type Author {
  id: ID!
  name: String!
  books: [Book!]!
}

type Book {
  id: ID!
  title: String!
  publishedYear: Int
  author: Author!
}
```

`Author.books` and `Book.author` point at each other. That cycle is normal: the client decides how deep to go.

---

## Nullability

Fields are **nullable by default**. Add `!` to make a field non-null.

| Declaration | Field can be `null`? | List items can be `null`? |
|---|---|---|
| `[Book]` | yes | yes |
| `[Book]!` | no | yes |
| `[Book!]` | yes | no |
| `[Book!]!` | no | no |

A non-null field that resolves to `null` is an error, and the `null` bubbles up to the nearest nullable parent. If `Book.title: String!` fails for one book in a list of `[Book!]!`, the whole list becomes `null` — and if the list itself is non-null, its parent becomes `null` too. Make a field non-null only when you can guarantee a value; otherwise one failed lookup can wipe out an entire response.

---

## The Root Types: Query, Mutation, Subscription

Three special object types are the entry points for operations:

```graphql
type Query {
  books: [Book!]!
  book(id: ID!): Book        # nullable: the book may not exist
  authors: [Author!]!
}

type Mutation {
  addBook(input: AddBookInput!): Book!
  deleteBook(id: ID!): Boolean!
}

type Subscription {
  bookAdded: Book!
}
```

Fields on these types take **arguments** in parentheses, the same way any field can.

---

## Input Types

Arguments cannot use object types. Use `input` types for structured arguments, which is the common pattern for mutations:

```graphql
input AddBookInput {
  title: String!
  authorId: ID!
  publishedYear: Int
}
```

One input object per mutation (instead of five loose arguments) lets you add optional fields later without breaking existing clients.

---

## Enums

An enum restricts a field to a fixed set of values. The server validates them on the way in and on the way out.

```graphql
enum Genre {
  FICTION
  NON_FICTION
  SCIENCE
}

type Book {
  id: ID!
  title: String!
  genre: Genre!
}
```

---

## Interfaces and Unions

An **interface** declares fields that several types share:

```graphql
interface Node {
  id: ID!
}

type Book implements Node {
  id: ID!
  title: String!
}

type Author implements Node {
  id: ID!
  name: String!
}
```

A **union** says "one of these types", with no shared fields required. It suits search results:

```graphql
union SearchResult = Book | Author

type Query {
  search(term: String!): [SearchResult!]!
}
```

Clients pick fields per concrete type with **inline fragments**:

```graphql
query {
  search(term: "dune") {
    __typename
    ... on Book { title }
    ... on Author { name }
  }
}
```

---

## Query Syntax Clients Use

**Variables** keep values out of the query string, so one query document can be reused and cached:

```graphql
query GetBook($id: ID!) {
  book(id: $id) {
    title
  }
}
```

```json
{ "id": "b1" }
```

**Aliases** let you request the same field twice with different arguments:

```graphql
query {
  dune: book(id: "b1") { title }
  emma: book(id: "b2") { title }
}
```

**Fragments** reuse a selection of fields:

```graphql
fragment BookFields on Book {
  id
  title
  author { name }
}

query {
  books { ...BookFields }
}
```

---

## Deprecation Instead of Versioning

Instead of shipping `/v2`, mark a field as deprecated and add its replacement. GraphiQL and code generators warn clients that still use it.

```graphql
type Book {
  title: String!
  name: String @deprecated(reason: "Use `title` instead.")
}
```

Once your metrics show no client requests `name`, remove it.

Next: [Getting Started with graphql-yoga](./03-getting-started-with-yoga.md).
