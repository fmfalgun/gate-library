---
slug: io-multiplexing
kind: topic
title: Serving many connections at once
summary: A server can use one thread per client or one thread for all with an event loop; the second needs far less memory.
syllabus:
- net:network-engineering/modern-transport
prerequisites:
- socket-programming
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

Most connections wait most of the time. A thread per connection is simple, but wastes memory. With I/O multiplexing, one thread asks the system: "Which of my 10,000 sockets has something to do?"

## Intuition

One waiter per table is comfortable, but expensive. One waiter who watches all tables and goes where somebody raises a hand serves a whole restaurant.

## Definitions and theorems

| Model | Good for | Weakness |
| --- | --- | --- |
| Process per client | strong separation | heavy |
| Thread per client | simple code, hundreds of clients | memory, switching |
| Thread pool | limited resources | long tasks block places |
| Event loop | tens of thousands of clients | one slow function blocks all |
| Light threads (Go, Java) | simple code and many clients | needs support by the language |

- **select, poll:** pass the whole list each time, cost O(n). **epoll** (Linux) and **kqueue** (BSD, macOS) report only the active sockets.
- **Level-triggered:** reports as long as data is there. **Edge-triggered:** reports only new arrivals, so read until nothing is left.
- **io_uring:** requests and results pass through shared memory, with fewer system calls.
- **Non-blocking:** the call returns at once, possibly with the message "nothing there yet".

### Industry and security view

- nginx, Redis and Node.js use event loops. Several processes, often one per core, use all processors.
- The limit of open files is a common surprise. Check it with `ulimit -n`.
- **Back pressure:** if a client reads slowly, stop reading for it. Otherwise buffers grow until memory is full.
- Limit connections, time and buffer size per client, against slow attacks.

## Formulas

```text
memory for threads ≈ clients × stack in use
Little's law : requests in the system = rate × time in the system
```

## Worked examples

A service gets 2,000 requests per second, and each takes 50 ms. By Little's law, `2000 × 0.05 = 100` requests are in the system at the same time. A pool with 100 threads would be exactly at its limit.

```python
"""One thread serves several clients with an event loop."""
import selectors
import socket


def serve_once(selector, server, expected):
    """Answer until the expected number of messages has been handled; return that number."""
    handled = 0
    while handled < expected:
        ready = selector.select(timeout=5)
        if not ready:
            raise TimeoutError("nothing happened")
        for key, _ in ready:
            if key.fileobj is server:
                connection, _ = server.accept()
                connection.setblocking(False)
                selector.register(connection, selectors.EVENT_READ)
            elif data := key.fileobj.recv(1024):
                key.fileobj.sendall(data.upper())  # short answers fit into the buffer
                handled += 1
    return handled


with selectors.DefaultSelector() as selector, socket.create_server(("127.0.0.1", 0)) as server:
    server.setblocking(False)
    selector.register(server, selectors.EVENT_READ)
    clients = [socket.create_connection(server.getsockname(), timeout=5) for _ in range(3)]
    for number, client in enumerate(clients):
        client.sendall(f"client {number}".encode())
    assert serve_once(selector, server, expected=3) == 3
    assert [client.recv(1024) for client in clients] == [b"CLIENT 0", b"CLIENT 1", b"CLIENT 2"]
    accepted = [key.fileobj for key in selector.get_map().values() if key.fileobj is not server]
    for connection in clients + accepted:
        connection.close()
assert 2000 * 0.05 == 100
```

## Shortcuts

- Much waiting: event loop. Much computing: processes or threads, one per core.

## Traps

- An event loop does not make calculations faster.
- "Ready to read" can also mean "closed": `recv` then returns 0 bytes.
- With edge-triggered epoll, data stays unread if you read only once.

## Revision sheet

- select and poll O(n), epoll and kqueue report active ones
- level-triggered and edge-triggered
- never block in the event loop
- back pressure
- Little's law: L = λ × W

## Connections

The basics are in [socket-programming](socket-programming.md).

## Sources

The server above was run on the local machine.
