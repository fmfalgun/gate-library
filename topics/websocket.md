---
slug: websocket
kind: topic
title: WebSocket and other ways to push data
summary: WebSocket turns an HTTP connection into a lasting two-way channel, so that the server can send without being asked.
syllabus:
- net:network-engineering/application-protocols
prerequisites:
- http
sources:
- label: RFC 6455
  url: https://www.rfc-editor.org/rfc/rfc6455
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

In HTTP, only the client can start. For chats, prices or games, the server must be able to send by itself. WebSocket begins as an HTTP request and then becomes a channel in which both sides send messages at any time.

## Intuition

HTTP is writing letters: one question, one answer. WebSocket is a phone line that stays open.

## Definitions and theorems

| Method | Direction | Suited for |
| --- | --- | --- |
| Polling | client asks regularly | rare updates |
| Long polling | server keeps the request open | old environments |
| Server-sent events | server to client over HTTP | news, progress |
| WebSocket | both | chat, games, common editing |

**Opening:** the client sends `Upgrade: websocket` and a random `Sec-WebSocket-Key`. The server answers with status **101** and a value computed from this key.

- Messages travel in small frames with a header of 2 to 14 bytes.
- Frames from the client are **masked** with a random value, so that old proxies are not confused.
- **Ping and pong** keep the connection alive and show whether it still works.
- Addresses: `ws://`, or `wss://` with TLS.

### Industry and security view

- Always use `wss://`.
- Browsers do not apply the same-origin rule to WebSockets. **Check the `Origin` header**, or other websites can use the session of your user.
- Check rights for every message, not only when opening. Limit size and rate.
- A load balancer must pass on the upgrade and allow long idle times.
- After a restart, all clients come back at once. Let them wait for a random and growing time.

## Formulas

```text
answer value = Base64( SHA-1( key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11" ) )
frame header = 2 bytes + 0, 2 or 8 (length) + 4 (mask, client only)
```

## Worked examples

The example of RFC 6455 has the key `dGhlIHNhbXBsZSBub25jZQ==` and the answer `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`. The masked frame for "Hello" is `81 85 37 fa 21 3d 7f 9f 4d 51 58`.

```python
"""Computes the handshake answer and reads a masked frame, both with the examples of RFC 6455."""
import base64
import hashlib

FIXED_TEXT = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"


def accept_value(key):
    """Return the value for the header Sec-WebSocket-Accept."""
    return base64.b64encode(hashlib.sha1((key + FIXED_TEXT).encode()).digest()).decode()


def read_short_frame(frame):
    """Return the text of a masked frame with fewer than 126 bytes."""
    length = frame[1] & 0x7F
    if not frame[1] & 0x80 or length > 125:
        raise ValueError("expected a short masked frame")
    mask, content = frame[2:6], frame[6:6 + length]
    return bytes(byte ^ mask[index % 4] for index, byte in enumerate(content)).decode()


assert accept_value("dGhlIHNhbXBsZSBub25jZQ==") == "s3pPLMBiTxaQ9kYGzzhZRbK+xOo="
assert read_short_frame(bytes.fromhex("818537fa213d7f9f4d5158")) == "Hello"
```

## Shortcuts

- Only server to client: server-sent events are simpler.
- Status 101 = the protocol is changed.

## Traps

- Masking is no encryption.
- The handshake value proves only that the server speaks WebSocket, not who it is.
- A silent connection can be dead. Without ping, nobody notices.

## Revision sheet

- starts as HTTP, status 101
- two-way, messages in frames
- client frames masked
- ws = 80, wss = 443
- check Origin, rights and size
- alternatives: polling, server-sent events

## Connections

It starts with a request as described in [http](http.md).

## Sources

RFC 6455 defines WebSocket and contains both examples.
