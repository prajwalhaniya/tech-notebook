---
sidebar_position: 4
---

# Streaming and Production

The unary calls from the [previous page](./03-getting-started-nodejs.md) are one request and one response. This page adds the three streaming RPC types, then covers what a gRPC service needs before production: interceptors, health checks, reflection, TLS, and load balancing.

---

## Streams in Node.js

In `@grpc/grpc-js`, a streaming call is a Node.js stream:

- Reading: listen for `data`, `end`, and `error` events.
- Writing: call `write(message)` for each message, then `end()` when you are done.

Each RPC type only changes which side reads and which side writes.

---

## Server Streaming

The client sends one request; the server sends back many messages. Use it for large result sets, so the client can process the first rows before the last are read from the database, or for a feed of updates.

```protobuf
rpc ListBooks(ListBooksRequest) returns (stream Book);
```

Server: write each message, then `end()`. There is no callback.

```js
ListBooks(call) {
  const { genre } = call.request;
  for (const book of books.values()) {
    if (call.cancelled) return; // stop if the client went away
    if (genre === 'GENRE_UNSPECIFIED' || book.genre === genre) call.write(book);
  }
  call.end();
},
```

Client: the method returns a readable stream.

```js
const stream = client.ListBooks({ genre: 'GENRE_FICTION' });

stream.on('data', (book) => console.log('book:', book.title));
stream.on('end', () => console.log('list done'));
stream.on('error', (err) => console.error(err.code, err.details));
```

Because the call is a standard readable stream, `for await` also works:

```js
for await (const book of client.ListBooks({ genre: 'GENRE_FICTION' })) {
  console.log(book.title);
}
```

---

## Client Streaming

The client sends many messages; the server replies once after the client finishes. Use it for uploads and batch writes.

```protobuf
rpc BulkCreateBooks(stream CreateBookRequest) returns (BulkCreateBooksResponse);
```

Server: read until `end`, then call `callback` once.

```js
BulkCreateBooks(call, callback) {
  const ids = [];
  call.on('data', (req) => ids.push(saveBook(req).id));
  call.on('end', () => callback(null, { created_count: ids.length, ids }));
  call.on('error', () => {}); // client cancelled; nothing to send
},
```

Client: pass the callback when starting the call, then write and end.

```js
const upload = client.BulkCreateBooks((err, res) => {
  if (err) return console.error(err.details);
  console.log('bulk created', res.created_count);
});

upload.write({ title: 'Book A', author: 'X', genre: 'GENRE_FICTION' });
upload.write({ title: 'Book B', author: 'Y', genre: 'GENRE_SCIENCE' });
upload.end();
```

---

## Bidirectional Streaming

Both sides send many messages, and the two directions are independent: the server does not have to wait for the client to finish, and neither side has to alternate. Use it for chat, collaborative editing, or game state.

```protobuf
rpc Chat(stream ChatMessage) returns (stream ChatMessage);
```

Server: read and write on the same `call`.

```js
Chat(call) {
  call.on('data', (msg) => call.write({ user: 'server', text: `echo: ${msg.text}` }));
  call.on('end', () => call.end());
},
```

Client:

```js
const chat = client.Chat();

chat.on('data', (msg) => console.log(`${msg.user}: ${msg.text}`));
chat.on('end', () => console.log('chat closed'));

chat.write({ user: 'asha', text: 'hello' });
chat.write({ user: 'asha', text: 'how are you?' });
chat.end();
```

Output, with the other streams from this page running at the same time:

```
book: Dune
server: echo: hello
book: Emma
list done
server: echo: how are you?
bulk created 2
chat closed
```

The lines interleave because all three calls share one HTTP/2 connection and run concurrently. That is HTTP/2 multiplexing at work.

### Streaming pitfalls

- **Backpressure:** `call.write()` returns `false` when the send buffer is full. For large streams, wait for the `drain` event before writing more, or the process buffers everything in memory. See [Handling Backpressure](../05_handling_backpressure.md).
- **Long-lived streams and load balancers:** a stream stays pinned to one server for its whole life. Proxies with idle timeouts (often 60 s) cut quiet streams. Send periodic heartbeat messages or configure keepalive pings.
- **Deadlines still apply.** A deadline on a stream limits the whole stream, not each message. For a stream meant to stay open for hours, use a long deadline plus keepalive rather than none.

---

## Interceptors: Middleware for gRPC

Interceptors run around every call, the gRPC version of Express middleware. Use them for authentication, logging, metrics, and tracing, so handlers contain only business logic.

### Server interceptor

This one rejects calls without a valid token and logs the result of every call:

```js
const authInterceptor = (methodDescriptor, call) =>
  new grpc.ServerInterceptingCall(call, {
    start(next) {
      next({
        onReceiveMetadata(metadata, mdNext) {
          const token = metadata.get('authorization')[0];
          if (token !== `Bearer ${process.env.API_TOKEN}`) {
            call.sendStatus({ code: grpc.status.UNAUTHENTICATED, details: 'Missing or invalid token' });
            return; // stop: the handler never runs
          }
          mdNext(metadata);
        },
      });
    },
    sendStatus(status, next) {
      console.log(`${methodDescriptor.path} -> ${grpc.status[status.code]}`);
      next(status);
    },
  });

const server = new grpc.Server({ interceptors: [authInterceptor] });
```

### Client interceptor

This one attaches a token to every outgoing call, so call sites do not build `Metadata` by hand:

```js
const withAuth = (options, nextCall) =>
  new grpc.InterceptingCall(nextCall(options), {
    start(metadata, listener, next) {
      metadata.set('authorization', `Bearer ${process.env.API_TOKEN}`);
      next(metadata, listener);
    },
  });

const client = new proto.BookService('localhost:50051', grpc.credentials.createInsecure(), {
  interceptors: [withAuth],
});
```

---

## Health Checks

Kubernetes, Envoy, and other load balancers need to know whether an instance can take traffic. gRPC defines a standard health service, `grpc.health.v1.Health`, so every tool can check every server the same way.

```bash
npm install grpc-health-check
```

```js
import { HealthImplementation } from 'grpc-health-check';

const health = new HealthImplementation({
  '': 'SERVING',                          // the server as a whole
  'bookstore.v1.BookService': 'SERVING',  // one specific service
});
health.addToServer(server);

// Later, for example when the database connection drops:
health.setStatus('bookstore.v1.BookService', 'NOT_SERVING');
```

Kubernetes can probe it directly (built-in gRPC probes are on by default since 1.24 and stable since 1.27):

```yaml
readinessProbe:
  grpc:
    port: 50051
```

Set the status to `NOT_SERVING` at the start of shutdown so the load balancer stops sending new calls, then call `server.tryShutdown()` to let in-flight calls finish. See [Health Checks and Graceful Shutdown](../reliability-patterns/05-health-checks-shutdown.md).

---

## Reflection and Debugging with grpcurl

You cannot `curl` a gRPC server: the body is binary and the result is in a trailer. [grpcurl](https://github.com/fullstorydev/grpcurl) fills that role. It needs either the `.proto` file or **server reflection**, a service that lets clients ask the server for its schema.

```bash
npm install @grpc/reflection
```

```js
import { ReflectionService } from '@grpc/reflection';

const reflection = new ReflectionService(packageDefinition); // from protoLoader.loadSync
reflection.addToServer(server);
```

```bash
brew install grpcurl

# List services and describe a method
grpcurl -plaintext localhost:50051 list
grpcurl -plaintext localhost:50051 describe bookstore.v1.BookService

# Call a method; JSON in, JSON out
grpcurl -plaintext -d '{"id": "b1"}' localhost:50051 bookstore.v1.BookService/GetBook

# Without reflection, point it at the .proto file instead
grpcurl -plaintext -import-path ./proto -proto bookstore.proto \
  -d '{"id": "b1"}' localhost:50051 bookstore.v1.BookService/GetBook
```

GUI clients such as Postman, Insomnia, and grpcui use reflection the same way. Reflection exposes your full API schema, so enable it only on internal networks or behind auth.

---

## TLS and Authentication

`createInsecure()` sends everything, including auth tokens, in plaintext. In production use TLS:

```js
import { readFileSync } from 'node:fs';

// Server
const serverCreds = grpc.ServerCredentials.createSsl(
  null, // CA used to verify client certificates (null = don't require them)
  [{ cert_chain: readFileSync('server.crt'), private_key: readFileSync('server.key') }],
);
server.bindAsync('0.0.0.0:50051', serverCreds, callback);

// Client
const clientCreds = grpc.credentials.createSsl(readFileSync('ca.crt'));
const client = new proto.BookService('books.internal:50051', clientCreds);
```

Common ways to authenticate callers:

| Approach | How it works | Good for |
|---|---|---|
| Bearer token in metadata | Client sends a JWT or API key in `authorization`; a server interceptor checks it | End users, external callers |
| Mutual TLS (mTLS) | Both sides present certificates; the server knows the caller from its cert | Service-to-service |
| Service mesh | Istio or Linkerd sidecars handle mTLS automatically | Many services in Kubernetes |

`grpc.credentials.combineChannelCredentials(tlsCreds, callCreds)` adds a token to every call over a TLS channel. See [Authentication](../security/01-authentication.md) for the broader picture.

---

## Load Balancing

gRPC keeps one long-lived HTTP/2 connection per client and sends every call over it. A standard **L4 (TCP) load balancer**, such as a Kubernetes `ClusterIP` Service, balances connections, not calls. So every call from a client lands on the same pod, and new pods get no traffic until clients reconnect.

Two fixes:

| Approach | How | Trade-off |
|---|---|---|
| Client-side load balancing | Client resolves all backend IPs (DNS, headless Service) and spreads calls with `round_robin` | No extra hop; clients must handle discovery |
| L7 proxy | Envoy, Linkerd, Istio, or an L7 cloud load balancer balances each call | Extra hop; central config |

Client-side round-robin in grpc-js, against a Kubernetes headless Service that returns every pod's IP:

```js
const client = new proto.BookService(
  'dns:///books-headless.default.svc.cluster.local:50051',
  grpc.credentials.createInsecure(),
  { 'grpc.service_config': JSON.stringify({ loadBalancingConfig: [{ round_robin: {} }] }) },
);
```

---

## Retries

grpc-js can retry failed calls automatically through the service config. Retry only idempotent methods (reads, or writes with an idempotency key) and only on `UNAVAILABLE`:

```js
const serviceConfig = {
  methodConfig: [
    {
      name: [{ service: 'bookstore.v1.BookService', method: 'GetBook' }],
      timeout: '2s',
      retryPolicy: {
        maxAttempts: 3,
        initialBackoff: '0.1s',
        maxBackoff: '1s',
        backoffMultiplier: 2,
        retryableStatusCodes: ['UNAVAILABLE'],
      },
    },
  ],
};

const client = new proto.BookService(target, creds, {
  'grpc.service_config': JSON.stringify(serviceConfig),
});
```

---

## gRPC in the Browser

Browsers cannot read HTTP/2 trailers or control HTTP/2 framing from JavaScript, so they cannot speak native gRPC. The options:

- **gRPC-Web** with an Envoy proxy that translates between browser requests and gRPC. Supports unary and server streaming only.
- **[Connect](https://connectrpc.com)** from Buf: a protocol that works from browsers over HTTP/1.1 or HTTP/2 and is compatible with gRPC servers. `@connectrpc/connect-node` can serve gRPC, gRPC-Web, and Connect from the same Node.js handlers.
- A **REST/JSON gateway** in front, such as `grpc-gateway` (Go) or Envoy's gRPC-JSON transcoder, mapping HTTP routes to RPCs.

---

## Summary

- Pick the RPC type by data flow: unary for request/response, server streaming for large results and feeds, client streaming for uploads, bidirectional for real-time conversations.
- Set a deadline on every call and pass it on to downstream calls with `parent`; gRPC has none by default.
- Return precise status codes. Retry policies and proxies act on them, and only `UNAVAILABLE` is safe to retry blindly.
- Put auth, logging, and metrics in interceptors, and register the standard health service.
- An L4 load balancer sends all of one client's calls to one backend. Use client-side `round_robin` or an L7 proxy.
