---
sidebar_position: 1
---

# Introduction to gRPC

An order service has to check stock before it confirms an order, so it calls the inventory service. With REST you agree on a URL, write a JSON body by hand, parse the response, and hope both teams spelled `quantity` the same way. With gRPC both teams share one file:

```protobuf
service InventoryService {
  rpc CheckStock(CheckStockRequest) returns (CheckStockResponse);
}

message CheckStockRequest {
  string sku = 1;
  int32 quantity = 2;
}

message CheckStockResponse {
  bool available = 1;
  int32 in_stock = 2;
}
```

From that file each side gets generated code, and the order service calls the remote service like a local function:

```js
const { available } = await inventory.checkStock({ sku: 'KB-104', quantity: 3 });
```

A typo in a field name fails at load or compile time, not in production.

---

## What gRPC Is

gRPC is an open-source **remote procedure call (RPC) framework**. Google built it from its internal system Stubby and released it in 2015. It is now a CNCF project. The name is a recursive acronym: "gRPC Remote Procedure Calls".

It combines three things:

1. **Protocol Buffers (protobuf)**: the language you use to define services and messages, and the compact binary format messages are sent in.
2. **HTTP/2**: the transport. A single TCP connection carries many calls at once, and either side can stream messages.
3. **Generated code**: client stubs and server interfaces for each language, built from the `.proto` file. Official support covers Go, Java, C++, Python, Node.js, C#, Ruby, Kotlin, Dart, PHP, and others.

Because the `.proto` file is the contract, a Go service and a Node.js service can call each other without either team reading the other's code.

---

## How a Call Works

```
 Client                                                   Server
┌──────────────────┐                               ┌──────────────────┐
│ app code         │                               │ handler          │
│  checkStock(req) │                               │  CheckStock(req) │
│        │         │                               │        ▲         │
│  generated stub  │                               │ generated server │
│  (serialize)     │                               │  (deserialize)   │
│        │         │    HTTP/2 POST                │        │         │
│        └─────────┼── /inventory.v1.InventoryService/CheckStock ──►┘  │
│                  │    content-type: application/grpc               │
│                  │    body: protobuf bytes                         │
│                  │ ◄── response bytes + grpc-status trailer ───────│
└──────────────────┘                               └──────────────────┘
```

Every call is an HTTP/2 `POST` to `/<package>.<Service>/<Method>`. The result status (`OK`, `NOT_FOUND`, and so on) travels in an HTTP/2 **trailer** called `grpc-status`, sent after the response body. Trailers are one reason browsers cannot call gRPC directly (see [gRPC in the Browser](./04-streaming-and-production.md#grpc-in-the-browser)).

---

## The Four RPC Types

| Type | Client sends | Server sends | Example |
|---|---|---|---|
| Unary | 1 message | 1 message | `GetBook(id)` → book |
| Server streaming | 1 message | many messages | `ListBooks(genre)` → stream of books |
| Client streaming | many messages | 1 message | Upload rows → "created 500" |
| Bidirectional streaming | many messages | many messages | Chat, live multiplayer state |

```protobuf
service BookService {
  rpc GetBook(GetBookRequest) returns (Book);                               // unary
  rpc ListBooks(ListBooksRequest) returns (stream Book);                    // server streaming
  rpc BulkCreateBooks(stream CreateBookRequest) returns (BulkCreateBooksResponse); // client streaming
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);                // bidirectional
}
```

The `stream` keyword is the only difference in the contract. Each type is built step by step on the next pages.

---

## Where gRPC Fits

gRPC is strongest for **internal service-to-service calls**: payloads are smaller than JSON, connections are reused, contracts are enforced, and streaming is built in. It is weaker for public APIs and browsers, where REST's plain JSON, `curl`-friendliness, and HTTP caching matter more.

For a full side-by-side comparison (performance, error handling, versioning, tooling), see [REST vs gRPC](../04_rest_vs_grpc.md).

---

## Examples in This Section

The pages that follow use Node.js with the two official packages:

- [`@grpc/grpc-js`](https://www.npmjs.com/package/@grpc/grpc-js): the gRPC client and server, written in pure JavaScript.
- [`@grpc/proto-loader`](https://www.npmjs.com/package/@grpc/proto-loader): loads `.proto` files at runtime, so there is no code-generation step while you learn.

The concepts (protobuf, status codes, deadlines, metadata, interceptors) are the same in every language.

Next: [Protocol Buffers](./02-protocol-buffers.md).
