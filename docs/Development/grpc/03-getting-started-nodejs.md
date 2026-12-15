---
sidebar_position: 3
---

# Getting Started with gRPC in Node.js

This page builds the unary methods of the bookstore service from [Protocol Buffers](./02-protocol-buffers.md): `GetBook` and `CreateBook`. It covers loading the `.proto` file, writing a server and a client, returning errors with status codes, and setting deadlines.

---

## Project Setup

```bash
mkdir bookstore-grpc && cd bookstore-grpc
npm init -y
npm pkg set type=module
npm install @grpc/grpc-js @grpc/proto-loader
mkdir proto
```

Save the `bookstore.proto` file from the previous page as `proto/bookstore.proto`.

```
bookstore-grpc/
  proto/
    bookstore.proto
  loader.js
  server.js
  client.js
```

---

## Loading the `.proto` File

Both the server and the client load the same file, so put that in one module:

```js title="loader.js"
import grpc from '@grpc/grpc-js';
import protoLoader from '@grpc/proto-loader';

const packageDefinition = protoLoader.loadSync(
  new URL('./proto/bookstore.proto', import.meta.url).pathname,
  {
    keepCase: true, // keep snake_case field names (created_at, not createdAt)
    longs: String,  // int64 -> string, so large numbers don't lose precision
    enums: String,  // enums as names ('GENRE_FICTION'), not numbers
    defaults: true, // include fields set to their default value
    oneofs: true,   // add a property naming which oneof field is set
  },
);

export const proto = grpc.loadPackageDefinition(packageDefinition).bookstore.v1;
export { grpc };
```

`proto.BookService` is now a client constructor, and `proto.BookService.service` is the service definition the server needs. The path `bookstore.v1` comes from the `package` line in the `.proto` file.

This is **dynamic loading**: the file is parsed at startup. The alternative, static code generation, is covered at the end of this page.

---

## The Server

```js title="server.js"
import { randomUUID } from 'node:crypto';
import { grpc, proto } from './loader.js';

// In-memory "database"
const books = new Map();

function toTimestamp(date) {
  const ms = date.getTime();
  return { seconds: String(Math.floor(ms / 1000)), nanos: (ms % 1000) * 1e6 };
}

function saveBook({ title, author, genre }) {
  const book = { id: randomUUID(), title, author, genre, created_at: toTimestamp(new Date()) };
  books.set(book.id, book);
  return book;
}

saveBook({ title: 'Dune', author: 'Frank Herbert', genre: 'GENRE_FICTION' });
saveBook({ title: 'Cosmos', author: 'Carl Sagan', genre: 'GENRE_SCIENCE' });

const handlers = {
  // Unary handlers receive (call, callback)
  GetBook(call, callback) {
    const book = books.get(call.request.id);
    if (!book) {
      return callback({
        code: grpc.status.NOT_FOUND,
        details: `Book ${call.request.id} not found`,
      });
    }
    callback(null, book);
  },

  CreateBook(call, callback) {
    const { title, author } = call.request;
    if (!title || !author) {
      return callback({
        code: grpc.status.INVALID_ARGUMENT,
        details: 'title and author are required',
      });
    }
    callback(null, saveBook(call.request));
  },
};

const server = new grpc.Server();
server.addService(proto.BookService.service, handlers);

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), (err, port) => {
  if (err) throw err;
  console.log(`gRPC server listening on ${port}`);
});
```

A unary handler gets two arguments:

| Argument | What it holds |
|---|---|
| `call.request` | The decoded request message, as a plain object |
| `call.metadata` | Request headers (see [Metadata](#metadata-headers-for-rpcs)) |
| `call.cancelled` | `true` if the client cancelled or its deadline passed |
| `callback(err, response)` | Send the response, or an error object with a `code` and `details` |

The handler keys must match the RPC names in the `.proto` file exactly (`GetBook`, not `getBook`). `addService` throws at startup if a method is missing, and an unimplemented method returns `UNIMPLEMENTED` to callers.

`createInsecure()` means plaintext without TLS. It is fine on localhost; production setups are covered in [TLS](./04-streaming-and-production.md#tls-and-authentication).

---

## The Client

```js title="client.js"
import { grpc, proto } from './loader.js';

const client = new proto.BookService('localhost:50051', grpc.credentials.createInsecure());

const deadline = () => new Date(Date.now() + 2000); // 2 seconds from now

client.CreateBook(
  { title: 'Foundation', author: 'Isaac Asimov', genre: 'GENRE_SCIENCE' },
  { deadline: deadline() },
  (err, book) => {
    if (err) return console.error(err.code, err.details);
    console.log('created', book.id, book.title);

    client.GetBook({ id: book.id }, { deadline: deadline() }, (err, found) => {
      if (err) return console.error(err.code, err.details);
      console.log('fetched', found.title, found.genre, found.created_at);
    });
  },
);

client.GetBook({ id: 'missing' }, (err) => {
  console.log('error code:', err.code, grpc.status[err.code], '-', err.details);
});
```

```bash
node server.js     # terminal 1
node client.js     # terminal 2
```

```
error code: 5 NOT_FOUND - Book missing not found
created f07cc0e4-4697-48d0-815a-4618b3b403e5 Foundation
fetched Foundation GENRE_SCIENCE { seconds: '1797316675', nanos: 735000000 }
```

The client constructor opens one HTTP/2 connection and reuses it for every call. Create one client per target service and share it; do not create a client per request.

### Using async/await

`@grpc/grpc-js` uses callbacks. Wrap unary methods with `promisify`, and `bind` them so `this` still points at the client:

```js
import { promisify } from 'node:util';

const getBook = promisify(client.GetBook).bind(client);

try {
  const book = await getBook({ id: 'b1' });
} catch (err) {
  if (err.code === grpc.status.NOT_FOUND) {
    // handle missing book
  }
}
```

---

## Status Codes

gRPC does not use HTTP status codes for results. Every call ends with one of 17 gRPC status codes. These are the ones you use most:

| Code | Name | Use when | HTTP equivalent |
|---|---|---|---|
| 0 | `OK` | Success | 200 |
| 3 | `INVALID_ARGUMENT` | The request is malformed, whatever the server's state | 400 |
| 5 | `NOT_FOUND` | The requested entity does not exist | 404 |
| 6 | `ALREADY_EXISTS` | The entity a client tried to create already exists | 409 |
| 7 | `PERMISSION_DENIED` | The caller is known but not allowed | 403 |
| 16 | `UNAUTHENTICATED` | The caller has no valid credentials | 401 |
| 9 | `FAILED_PRECONDITION` | The system is not in the right state (for example, deleting a non-empty folder) | 400 |
| 8 | `RESOURCE_EXHAUSTED` | Rate limit or quota hit | 429 |
| 4 | `DEADLINE_EXCEEDED` | The deadline passed before the call finished | 504 |
| 14 | `UNAVAILABLE` | The server is temporarily unreachable. **Safe to retry** | 503 |
| 12 | `UNIMPLEMENTED` | The server does not implement this method | 501 |
| 13 | `INTERNAL` | A bug or unexpected failure on the server | 500 |

Pick codes carefully because clients and proxies act on them. Retry policies usually retry only `UNAVAILABLE`, so returning `INTERNAL` for a temporary database outage means nothing retries, and returning `UNAVAILABLE` for a bug means every client retries a request that will never succeed.

If a handler throws instead of calling `callback` with an error, grpc-js returns `UNKNOWN` with the details `"Unknown error"`. The client learns nothing about what went wrong. Catch errors and map them to a real code.

---

## Deadlines

A **deadline** is the absolute time by which the client needs an answer. When it passes, the client gets `DEADLINE_EXCEEDED` and the server sees `call.cancelled` become `true`.

```js
client.GetBook({ id: 'b1' }, { deadline: new Date(Date.now() + 500) }, callback);
```

gRPC calls have **no deadline by default**: a call to a hung server waits forever, holding memory and a connection slot. Set a deadline on every call.

Deadlines also propagate. If an API gateway gives a request 2 seconds and has already spent 300 ms, the call it makes to the next service should get the remaining 1.7 s, not a fresh 2 s. Pass the incoming call to the outgoing one with `parent` and grpc-js carries the deadline over:

```js
// Inside a server handler that calls another gRPC service
inventoryClient.CheckStock(req, { parent: call }, callback);
```

On the server, check `call.cancelled` before slow work so you do not compute a response nobody will receive:

```js
async GetBook(call, callback) {
  const book = await expensiveLookup(call.request.id);
  if (call.cancelled) return; // client already gave up
  callback(null, book);
}
```

See [Timeouts and Retries](../reliability-patterns/02-timeouts-retries.md) for choosing deadline values.

---

## Metadata: Headers for RPCs

**Metadata** is key-value data sent alongside a call, the gRPC version of HTTP headers. Use it for things that are about the call rather than the business data: auth tokens, request IDs, tenant IDs.

Client side, pass a `Metadata` object before the options:

```js
const md = new grpc.Metadata();
md.set('authorization', 'Bearer secret-token');
md.set('x-request-id', 'req-123');

client.GetBook({ id: 'b1' }, md, { deadline: deadline() }, callback);
```

Server side, read it from `call.metadata`. Keys are always lowercase, and `get` returns an array because a key can repeat:

```js
GetBook(call, callback) {
  const requestId = call.metadata.get('x-request-id')[0];
  // ...
}
```

Servers can also send metadata back as **trailers**, after the response, by passing them as the third argument to `callback`:

```js
const trailer = new grpc.Metadata();
trailer.set('x-served-by', 'node-1');
callback(null, book, trailer);
```

The client reads them from the `status` event of the returned call object:

```js
client.GetBook({ id: 'b1' }, callback).on('status', (status) => {
  console.log(status.metadata.get('x-served-by')); // [ 'node-1' ]
});
```

Keys ending in `-bin` hold binary values (`Buffer`). Keys starting with `grpc-` are reserved.

---

## Static Code Generation

Dynamic loading is quick to start with, but your editor knows nothing about message shapes. For TypeScript projects, generate types instead.

[Buf](https://buf.build) with the `ts-proto` plugin is a common setup:

```yaml title="buf.gen.yaml"
version: v2
plugins:
  - local: protoc-gen-ts_proto
    out: src/generated
    opt:
      - outputServices=grpc-js
      - esModuleInterop=true
```

```bash
npm install --save-dev @bufbuild/buf ts-proto
npx buf generate proto
```

The output includes typed `BookServiceClient` and `BookServiceServer` interfaces. Calling `client.getBook({ idd: 'b1' })` is now a compile error instead of a request with an empty ID. In other languages `protoc` plugins do the same job (`protoc-gen-go-grpc` for Go, `grpcio-tools` for Python).

Next: [Streaming and Production](./04-streaming-and-production.md).
