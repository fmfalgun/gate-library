---
slug: http
kind: topic
title: 'HTTP: requests, responses and connections'
summary: HTTP is a stateless request-response protocol; persistent connections save round trips, and cookies add memory.
syllabus:
- cs:computer-networks/dns-and-http
prerequisites:
- tcp-connections
- dns
sources:
- label: RFC 9110
  url: https://www.rfc-editor.org/rfc/rfc9110
- label: RFC 9112
  url: https://www.rfc-editor.org/rfc/rfc9112
- label: RFC 6265
  url: https://www.rfc-editor.org/rfc/rfc6265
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

With HTTP, a client sends a request with a method and a path, and the server answers with a status code and content. Each request stands alone. Cookies carry the memory from one request to the next. Reusing connections saves much time.

## Intuition

A counter where the clerk forgets every customer at once. You get a number (cookie) and show it each time, so that the clerk can find your file again.

## Definitions and theorems

| Method | Meaning | Safe | Repeatable without further effect |
| --- | --- | --- | --- |
| GET | read | yes | yes |
| HEAD | headers only | yes | yes |
| POST | send data, create | no | no |
| PUT | replace | no | yes |
| PATCH | change partly | no | not guaranteed |
| DELETE | delete | no | yes |

| Status | Class | Examples |
| --- | --- | --- |
| 2xx | success | 200 OK, 201 Created, 204 No Content |
| 3xx | go elsewhere | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | mistake of the client | 400 Bad Request, 401 not signed in, 403 not allowed, 404 Not Found, 429 Too Many Requests |
| 5xx | mistake of the server | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout |

- **Non-persistent (HTTP/1.0):** a new TCP connection for every object.
- **Persistent (HTTP/1.1):** many objects over one connection.
- **Pipelining:** several requests without waiting. Answers must keep their order, so a slow one blocks the rest (head-of-line blocking).
- **Conditional GET:** `If-None-Match` or `If-Modified-Since`. The answer 304 saves the content.
- `Host` tells the server which of its websites is meant, and is required in HTTP/1.1.

### Industry and security view

- **HTTPS** is HTTP inside TLS on port 443. Send the header `Strict-Transport-Security`, so that browsers never use plain HTTP.
- Cookies for sign-in need `Secure` (only HTTPS), `HttpOnly` (hidden from scripts) and `SameSite` (against requests from other sites).
- **Cross-site scripting** and **injection** come from content that is not checked. Escape output, use prepared statements, and set a `Content-Security-Policy`.
- **Request smuggling:** a proxy and a server disagree about where a request ends, because it has both `Content-Length` and `Transfer-Encoding`. Refuse such requests.
- Never put secrets into the address, because addresses appear in logs.
- Tools: `curl -v https://example.com`, and the network tab of the browser.

## Formulas

For a page with `n` small objects in addition to the HTML file, ignoring transmission times:

```text
non-persistent, one after another = 2 × RTT × (n + 1)
persistent without pipelining     = 2 × RTT + n × RTT
persistent with pipelining        = 2 × RTT + 1 × RTT
non-persistent, k parallel        = 2 × RTT + ceil(n / k) × 2 × RTT
```

## Worked examples

A page has 10 small images, and the RTT is 50 ms.

- non-persistent: `2 × 11 = 22` RTT = 1100 ms
- 5 parallel connections: `2 + 2 × 2 = 6` RTT = 300 ms
- persistent: `2 + 10 = 12` RTT = 600 ms
- with pipelining: `3` RTT = 150 ms

```python
"""Computes the page times and exchanges a real request with a local server."""
from http.client import HTTPConnection
from http.server import BaseHTTPRequestHandler, HTTPServer
from math import ceil
from threading import Thread


def page_round_trips(objects, persistent, parallel=1, pipelining=False):
    """Return the number of round trips for a page with some further objects."""
    if not persistent:
        return 2 + ceil(objects / parallel) * 2
    return 2 + (1 if pipelining else objects)


class NoteHandler(BaseHTTPRequestHandler):
    """Serves one text and supports conditional requests."""

    protocol_version = "HTTP/1.1"  # keeps the connection open

    def do_GET(self):
        """Answer 304 if the client already has this version, otherwise 200 or 404."""
        found = self.path == "/note"
        unchanged = found and self.headers["If-None-Match"] == '"v1"'
        content = b"hello" if found and not unchanged else b""
        self.send_response(304 if unchanged else 200 if found else 404)
        self.send_header("ETag", '"v1"')
        self.send_header("Content-Length", str(len(content)))
        self.end_headers()
        self.wfile.write(content)

    def log_message(self, *arguments):
        """Stay silent."""


assert [page_round_trips(10, False), page_round_trips(10, False, 5), page_round_trips(10, True)] == [22, 6, 12]
assert page_round_trips(10, True, pipelining=True) == 3

server = HTTPServer(("127.0.0.1", 0), NoteHandler)
Thread(target=server.serve_forever, daemon=True).start()
client = HTTPConnection("127.0.0.1", server.server_port, timeout=5)
results = []
for path, headers in (("/note", {}), ("/note", {"If-None-Match": '"v1"'}), ("/other", {})):
    client.request("GET", path, headers=headers)  # all three use one connection
    response = client.getresponse()
    results.append((response.status, response.read()))
client.close()
server.shutdown()
server.server_close()
assert results == [(200, b"hello"), (304, b""), (404, b"")]
```

## Shortcuts

- A new connection costs one RTT for TCP and one for the request and answer.
- 4xx: you made the mistake. 5xx: the server did.

## Traps

- Do not forget the HTML file itself: `n` objects mean `n + 1` requests.
- 401 means "who are you?", and 403 "I know you, but no".
- "Stateless" does not forbid cookies. They are the way around it.
- HTTPS adds one more round trip with TLS 1.3, and two with TLS 1.2.
- If objects have a real size, add their transmission time.

## Revision sheet

- HTTP 80, HTTPS 443, over TCP
- HTTP/1.0: new connection for each object = 2 RTT each
- HTTP/1.1: persistent, Host header
- GET, HEAD, PUT, DELETE can be repeated safely, POST cannot
- 200, 301, 304, 400, 401, 403, 404, 500, 502, 503
- cookies: Secure, HttpOnly, SameSite
- conditional GET gives 304

## Connections

HTTP needs [dns](dns.md) to find the server and [tcp-connections](tcp-connections.md) to talk to it.

## Sources

RFC 9110 defines the meaning of HTTP, RFC 9112 HTTP/1.1, and RFC 6265 cookies.
