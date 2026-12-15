---
sidebar_position: 1
---

# Introduction to GraphQL

A mobile app's profile screen needs a user's name, their last three orders, and the product name for each order. With a typical REST API that is three or more round trips: `GET /users/42`, `GET /users/42/orders?limit=3`, then `GET /products/:id` for every order. Each response also carries fields the screen never shows.

With GraphQL the client sends one request that describes exactly the shape it wants:

```graphql
query ProfileScreen {
  user(id: "42") {
    name
    orders(last: 3) {
      id
      total
      product {
        name
      }
    }
  }
}
```

The response mirrors that shape, field for field:

```json
{
  "data": {
    "user": {
      "name": "Asha",
      "orders": [
        { "id": "o1", "total": 499, "product": { "name": "Keyboard" } },
        { "id": "o2", "total": 129, "product": { "name": "Mouse pad" } },
        { "id": "o3", "total": 899, "product": { "name": "Monitor arm" } }
      ]
    }
  }
}
```

---

## What GraphQL Is

GraphQL is a **query language for APIs** plus a **runtime** that executes those queries against your data. It was built at Facebook in 2012 and open-sourced in 2015. It is a specification, not a database or a framework: you still store data in Postgres, call other services over HTTP, and so on. GraphQL sits in front of those sources and gives clients one typed entry point.

Three ideas carry the whole model:

1. **A schema** declares every type and field the API exposes. It is the contract between client and server.
2. **Resolvers** are functions that produce the value for each field.
3. **One endpoint** (usually `POST /graphql`) accepts every operation. The query body, not the URL, decides what runs.

---

## The Three Operation Types

| Operation | Purpose | REST analogy |
|---|---|---|
| `query` | Read data | `GET` |
| `mutation` | Write data and return the result | `POST` / `PUT` / `PATCH` / `DELETE` |
| `subscription` | Receive a stream of events over a long-lived connection | WebSocket / Server-Sent Events |

```graphql
mutation {
  addBook(input: { title: "Dune", authorId: "a1" }) {
    id
    title
  }
}

subscription {
  bookAdded {
    id
    title
  }
}
```

---

## GraphQL vs REST

| Concern | REST | GraphQL |
|---|---|---|
| Endpoints | One per resource (`/users`, `/orders`) | One (`/graphql`) |
| Response shape | Server decides | Client decides |
| Over-fetching | Common: the endpoint returns all fields | Avoided: only requested fields come back |
| Under-fetching | Common: extra calls for related data | Avoided: nested fields in one request |
| Typing | Optional (OpenAPI) | Built-in and required (schema) |
| HTTP caching | Easy: `GET` + URL is the cache key | Harder: most requests are `POST` to one URL |
| Error signalling | HTTP status codes | Usually `200` with an `errors` array in the body |
| Versioning | `/v1`, `/v2` | Add fields, deprecate old ones with `@deprecated` |

### When GraphQL fits

- Several clients (web, iOS, Android) need different slices of the same data.
- Screens combine data from multiple backend services, and you want one gateway to stitch them.
- The frontend team iterates fast and should not wait for a new endpoint for every screen change.

### When REST is the better choice

- Simple CRUD services with one consumer.
- Public APIs that rely heavily on CDN/HTTP caching.
- File uploads and downloads as the main workload.
- Service-to-service calls where gRPC's performance matters more than query flexibility (see [REST vs gRPC](../04_rest_vs_grpc.md)).

---

## Why graphql-yoga

The rest of this section uses [graphql-yoga](https://the-guild.dev/graphql/yoga-server) (v6), a GraphQL server from The Guild. It is a good choice for learning and for production because:

- It runs on any JavaScript runtime that supports the Fetch API: Node.js, Bun, Deno, Cloudflare Workers, AWS Lambda.
- It ships GraphiQL (an in-browser query IDE) at `/graphql` with no extra setup.
- Subscriptions work out of the box over Server-Sent Events, so you do not need a separate WebSocket server.
- It masks unexpected errors by default, so a database stack trace never leaks to a client.
- It is built on the Envelop plugin system, so caching, auth, and tracing are plugins rather than custom middleware.

Next: [Schema and Types](./02-schema-and-types.md).
