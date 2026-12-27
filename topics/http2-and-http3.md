---
slug: http2-and-http3
kind: topic
title: HTTP/2 and HTTP/3
summary: Both keep the meaning of HTTP but send many requests over one connection at the same time; HTTP/3 uses QUIC instead of TCP.
syllabus:
- net:network-engineering/application-protocols
prerequisites:
- http
- quic
sources:
- label: RFC 9113
  url: https://www.rfc-editor.org/rfc/rfc9113
- label: RFC 9114
  url: https://www.rfc-editor.org/rfc/rfc9114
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

HTTP/1.1 handles one request after another on each connection. HTTP/2 divides messages into frames and mixes many streams on one TCP connection. HTTP/3 does the same over QUIC, so that a lost packet does not stop all streams.

## Intuition

HTTP/1.1 is one checkout where each customer must finish first. HTTP/2 lets the cashier scan items of many customers in turn. HTTP/3 gives everybody their own belt as well.

## Definitions and theorems

| Property | HTTP/1.1 | HTTP/2 | HTTP/3 |
| --- | --- | --- | --- |
| Format | text | binary frames | binary frames |
| Transport | TCP | TCP | QUIC (UDP) |
| Parallel requests | several connections | streams | streams |
| Header compression | none | HPACK | QPACK |
| Blocking by a lost packet | per connection | all streams | only one stream |

- **Frame in HTTP/2:** 9-byte header with length (24 bits), type, flags and stream number (31 bits).
- Streams opened by the client have odd numbers.
- Methods, status codes and headers mean the same as before.
- The client learns about HTTP/3 through the header `Alt-Svc` or a DNS record of type HTTPS.

### Industry and security view

- Tricks for HTTP/1.1, such as splitting files over several domains or combining all images, are no longer useful and can even be harmful.
- Often the CDN speaks HTTP/3 to the browser, and HTTP/1.1 or HTTP/2 to the server.
- **Rapid reset (2023):** clients open streams and cancel them at once, which causes much work. Defences are updates and limits for cancelled streams.
- Translating between versions can allow request smuggling. Check lengths strictly.
- `curl -sI --http2 https://example.com` shows the version in the first line.

## Formulas

```text
page with n small objects, new connection, TLS 1.3 :
  HTTP/1.1, one connection = 3 + n RTT
  HTTP/2                   = 3 + 1 RTT
  HTTP/3                   = 2 + 1 RTT
```

## Worked examples

30 small objects and an RTT of 50 ms: HTTP/1.1 with one connection needs 33 RTT = 1650 ms. HTTP/2 needs 4 RTT = 200 ms and HTTP/3 3 RTT = 150 ms.

```python
"""Reads the header of an HTTP/2 frame and compares page times."""

FRAME_TYPES = {0: "DATA", 1: "HEADERS", 3: "RST_STREAM", 4: "SETTINGS", 6: "PING", 7: "GOAWAY", 8: "WINDOW_UPDATE"}


def read_frame_header(data):
    """Return (length, type name, flags, stream number)."""
    length, stream = int.from_bytes(data[:3], "big"), int.from_bytes(data[5:9], "big") & 0x7FFFFFFF
    return length, FRAME_TYPES.get(data[3], "UNKNOWN"), data[4], stream


def page_round_trips(version, objects):
    """Return the round trips for a page over one new connection."""
    return {"1.1": 3 + objects, "2": 4, "3": 3}[version]


assert read_frame_header(bytes.fromhex("000010" "01" "05" "00000003")) == (16, "HEADERS", 5, 3)
assert [page_round_trips(version, 30) * 50 for version in ("1.1", "2", "3")] == [1650, 200, 150]
```

## Shortcuts

- 2 = streams over TCP. 3 = streams over QUIC.

## Traps

- HTTP/2 solves blocking in HTTP, but not in TCP.
- Browsers use HTTP/2 only with TLS.
- With much packet loss, HTTP/2 can be slower than several HTTP/1.1 connections.

## Revision sheet

- frames, streams, one connection
- HPACK and QPACK
- frame header 9 bytes
- client streams are odd
- HTTP/3 = QUIC, UDP 443
- meaning of HTTP unchanged

## Connections

The basics are in [http](http.md), and the transport in [quic](quic.md).

## Sources

RFC 9113 defines HTTP/2, and RFC 9114 HTTP/3.
