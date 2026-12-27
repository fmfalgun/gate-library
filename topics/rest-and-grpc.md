---
slug: rest-and-grpc
kind: topic
title: 'REST and gRPC: designing network interfaces'
summary: REST uses plain HTTP and resources and suits public interfaces; gRPC uses binary messages over HTTP/2 and suits services among themselves.
syllabus:
- net:network-engineering/application-protocols
prerequisites:
- http
- http2-and-http3
status: learning
confidence: 1
tags:
- networks
show_on:
- portfolio
created: 2026-12-27
updated: 2026-12-27
---

## Summary

Programs talk to each other through interfaces (APIs). REST describes things with addresses and uses the HTTP methods. gRPC calls functions on another machine, with a fixed description and compact binary messages.

## Intuition

REST is a library with catalogue numbers: everybody can find and borrow things with the same few actions. gRPC is an internal phone line, where both sides have agreed exactly on what is said.

## Definitions and theorems

| Property | REST | gRPC | GraphQL |
| --- | --- | --- | --- |
| Format | mostly JSON | Protocol Buffers (binary) | JSON |
| Transport | any HTTP version | HTTP/2 | HTTP |
| Description | optional (OpenAPI) | required (`.proto`) | required (schema) |
| Streaming | limited | both directions | subscriptions |
| In the browser | directly | needs a proxy | directly |
| Best for | public interfaces | internal services | clients with changing needs |

**Rules for REST:** nouns in the address (`/orders/42`), actions through methods, no session in the server, clear status codes, and pages for long lists.

- **Idempotent:** doing it twice has the same effect as once. This allows safe repetition.
- **Idempotency key:** the client sends a unique number with a POST, so that a repeated payment is not made twice.

### Industry and security view

- Always set a time limit. Repeat with growing and random waiting times, and only idempotent calls.
- Add fields instead of changing them. Give versions for breaking changes.
- **Check for every object whether this user may see it.** Missing checks, such as `/orders/43` of another customer, are the most common serious API error.
- Return only needed fields, limit rate and size, and check input against the schema.
- Put sign-in tokens into the `Authorization` header, keep them short-lived, and never write them to logs.

## Formulas

```text
availability of a chain = product of all availabilities    (5 services with 99.9% = 99.5%)
waiting time before attempt k = random(0, min(limit, base × 2^k))
```

## Worked examples

Protocol Buffers write the field 1 with the value 150 in three bytes: `08 96 01`. JSON needs `{"a":150}`, that is 9 bytes. The first byte is field number 1 × 8 + type 0. The number uses 7 bits per byte, and the highest bit says "more follows".

```python
"""Protocol Buffers numbers, the gRPC message frame, and a safe repetition of a payment."""


def encode_number(value):
    """Return a number with 7 bits per byte, lowest part first."""
    encoded = bytearray()
    while value > 127:
        encoded.append(value & 127 | 128)
        value >>= 7
    return bytes(encoded + bytes([value]))


def encode_field(number, value):
    """Return a whole-number field of a Protocol Buffers message."""
    return encode_number(number << 3) + encode_number(value)


class Payments:
    """Carries out each payment once, even if the request arrives again."""

    def __init__(self):
        """Start without payments."""
        self.results, self.total = {}, 0

    def pay(self, idempotency_key, amount):
        """Return the receipt; a known key returns the old one."""
        if idempotency_key not in self.results:
            self.total += amount
            self.results[idempotency_key] = f"receipt {len(self.results) + 1}"
        return self.results[idempotency_key]


message = encode_field(1, 150)
assert message.hex() == "089601"
assert (b"\x00" + len(message).to_bytes(4, "big") + message).hex() == "0000000003089601"  # gRPC: flag and length first
payments = Payments()
assert payments.pay("k1", 500) == payments.pay("k1", 500) == "receipt 1" and payments.total == 500
assert round(0.999**5, 3) == 0.995
```

## Shortcuts

- Outside: REST. Inside and fast: gRPC.
- GET, PUT and DELETE may be repeated. POST needs a key.

## Traps

- JSON over HTTP alone is not yet REST.
- gRPC reports its status separately. HTTP 200 does not mean success.
- Never reuse the number of a deleted Protocol Buffers field.
- After a timeout, you do not know whether the call was carried out.

## Revision sheet

- REST: resources, methods, stateless
- gRPC: HTTP/2, Protocol Buffers, streaming
- idempotent calls can be repeated
- timeout, growing random waiting time
- check rights for each object
- chain availability = product

## Connections

Methods and status codes are described in [http](http.md).

## Sources

The encoding example is the well-known one from the Protocol Buffers documentation, and is computed above.
