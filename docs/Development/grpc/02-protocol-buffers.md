---
sidebar_position: 2
---

# Protocol Buffers

Protocol Buffers (protobuf) is how gRPC describes data. A `.proto` file declares services and messages. A compiler (`protoc`) or a runtime loader turns it into code, and messages travel as compact binary instead of JSON.

The JSON object `{"id": 150, "title": "Dune"}` is 28 bytes. The same protobuf message is 9 bytes, because field names are never sent. Each field is identified by a small number instead.

---

## A Complete `.proto` File

This is the file used throughout this section:

```protobuf title="proto/bookstore.proto"
syntax = "proto3";

package bookstore.v1;

import "google/protobuf/timestamp.proto";

service BookService {
  rpc GetBook(GetBookRequest) returns (Book);
  rpc CreateBook(CreateBookRequest) returns (Book);
  rpc ListBooks(ListBooksRequest) returns (stream Book);
  rpc BulkCreateBooks(stream CreateBookRequest) returns (BulkCreateBooksResponse);
  rpc Chat(stream ChatMessage) returns (stream ChatMessage);
}

enum Genre {
  GENRE_UNSPECIFIED = 0;
  GENRE_FICTION = 1;
  GENRE_NON_FICTION = 2;
  GENRE_SCIENCE = 3;
}

message Book {
  string id = 1;
  string title = 2;
  string author = 3;
  Genre genre = 4;
  google.protobuf.Timestamp created_at = 5;
}

message GetBookRequest {
  string id = 1;
}

message CreateBookRequest {
  string title = 1;
  string author = 2;
  Genre genre = 3;
}

message ListBooksRequest {
  Genre genre = 1; // GENRE_UNSPECIFIED means "all genres"
}

message BulkCreateBooksResponse {
  int32 created_count = 1;
  repeated string ids = 2;
}

message ChatMessage {
  string user = 1;
  string text = 2;
}
```

Line by line:

- `syntax = "proto3";` selects the current version of the language. Always set it.
- `package bookstore.v1;` namespaces every name in the file. The version suffix lets you ship `bookstore.v2` alongside v1 later.
- `import` pulls in other `.proto` files, here one of Google's **well-known types**.
- `service` lists the RPC methods. `message` defines a data structure. `enum` defines a fixed set of values.

---

## Field Numbers Are the Contract

In `string title = 2;`, the `= 2` is not a default value. It is the **field number**, and it is what goes over the wire. The name `title` exists only in your code.

That has three consequences:

- **Never change a field's number** once the schema is in use. Old clients would read the bytes as a different field.
- **Never reuse a deleted field's number.** Mark it `reserved` so nobody can add it back by accident.
- Numbers 1–15 take one byte to encode; 16–2047 take two. Give the fields you send most often the low numbers.

```protobuf
message Book {
  reserved 6, 9;            // numbers of deleted fields
  reserved "isbn_old";      // names of deleted fields
  string id = 1;
  // ...
}
```

---

## Scalar Types

| Proto type | JavaScript value | Notes |
|---|---|---|
| `string` | `string` | UTF-8 text |
| `bytes` | `Buffer` | Raw binary data |
| `bool` | `boolean` | |
| `int32`, `int64` | `number`, `string`* | Inefficient for negative numbers |
| `sint32`, `sint64` | `number`, `string`* | Use when values are often negative |
| `uint32`, `uint64` | `number`, `string`* | Non-negative only |
| `fixed32`, `fixed64` | `number`, `string`* | Always 4 / 8 bytes; faster for large values |
| `float`, `double` | `number` | |

\* JavaScript numbers lose precision above 2⁵³, so the loader options on the next page return 64-bit integers as strings.

---

## Default Values and Presence

In proto3, every field has a default: `0` for numbers, `""` for strings, `false` for booleans, the first value for enums, and an empty list for `repeated`. **Defaults are not sent on the wire**, so the receiver cannot tell "the client set `quantity` to 0" from "the client did not set `quantity`".

When that difference matters, mark the field `optional`. Generated code then gets a way to check whether it was set:

```protobuf
message UpdateBookRequest {
  string id = 1;
  optional string title = 2;   // unset = "don't change the title"
}
```

The same rule explains why every enum should start with an `_UNSPECIFIED = 0` value. If `GENRE_FICTION` were 0, a client that forgot to set the genre would silently create a fiction book.

---

## Composite Fields

**`repeated`** is a list:

```protobuf
repeated string tags = 6;
```

**`map`** is a key-value dictionary. Keys must be strings or integers:

```protobuf
map<string, int32> stock_by_warehouse = 7;
```

**Nested messages** keep related types together:

```protobuf
message Order {
  message LineItem {
    string sku = 1;
    int32 quantity = 2;
  }
  repeated LineItem items = 1;
}
```

**`oneof`** means at most one of the fields is set. Setting one clears the others:

```protobuf
message PaymentMethod {
  oneof method {
    string card_token = 1;
    string upi_id = 2;
    string wallet_id = 3;
  }
}
```

---

## Well-Known Types

Google ships common messages so you do not redefine them in every project:

| Type | Use it for |
|---|---|
| `google.protobuf.Timestamp` | A point in time (`seconds` + `nanos` since the Unix epoch) |
| `google.protobuf.Duration` | A length of time |
| `google.protobuf.Empty` | Methods that take or return nothing |
| `google.protobuf.FieldMask` | Partial updates: which fields to change |
| `google.protobuf.StringValue`, `Int32Value`, … | Nullable scalars (older alternative to `optional`) |
| `google.protobuf.Struct` | Arbitrary JSON-like data |

---

## Evolving a Schema Safely

Protobuf is designed so that old and new code can talk to each other. A server running the new schema can serve an old client, and the reverse, as long as you follow these rules:

| Change | Safe? | Why |
|---|---|---|
| Add a new field with a new number | Yes | Old code skips unknown field numbers |
| Delete a field and `reserved` its number | Yes | Old senders' values are ignored |
| Rename a field | Yes on the wire | Only the number is sent. Breaks JSON mapping and generated code that uses the name |
| Add a new RPC method | Yes | Old clients never call it |
| Add a value to an enum | Mostly | Old code sees an unknown number; handle it |
| Change a field's number | **No** | Old code reads it as a different field |
| Change a field's type (for example `int32` → `string`) | **No** | Bytes are decoded wrongly |
| Reuse a deleted field number | **No** | Old data is decoded as the new field |

For changes that break these rules, create a new package (`bookstore.v2`) and run both versions until clients migrate.

---

## Style Conventions

Following the [protobuf style guide](https://protobuf.dev/programming-guides/style/) keeps generated code idiomatic in every language:

- Files: `lower_snake_case.proto`
- Messages, services, enums, RPCs: `PascalCase`
- Fields: `lower_snake_case` (`created_at`)
- Enum values: `UPPER_SNAKE_CASE`, prefixed with the enum name (`GENRE_FICTION`)
- One `Request` and one `Response` message per RPC, even if they start with one field. Adding a field later is then non-breaking.

[Buf](https://buf.build) enforces these rules with `buf lint` and catches breaking changes in CI with `buf breaking`.

Next: [Getting Started with gRPC in Node.js](./03-getting-started-nodejs.md).
