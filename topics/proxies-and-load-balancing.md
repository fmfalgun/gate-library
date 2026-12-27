---
slug: proxies-and-load-balancing
kind: topic
title: Proxies, load balancers and CDNs
summary: Machines between client and server spread the load, hide failures, store copies near the users and end TLS connections.
syllabus:
- net:network-engineering/delivery-infrastructure
prerequisites:
- http
- dns
- tls-and-certificates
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

A reverse proxy stands in front of servers and accepts all requests. A load balancer spreads them over several servers and leaves out broken ones. A content delivery network (CDN) stores copies in many cities near the users.

## Intuition

The host of a restaurant leads guests to a free table (load balancer) and answers simple questions alone (cache). A chain with a branch in each town (CDN) saves everybody the long way.

## Definitions and theorems

- **Forward proxy:** acts for clients, for example in a company. **Reverse proxy:** acts for servers.
- **Layer 4 balancer:** chooses by address and port, fast. **Layer 7 balancer:** reads HTTP and can decide by path or cookie.

| Method | Idea | Good when |
| --- | --- | --- |
| Round robin | one after another | requests are similar |
| Weighted | stronger servers get more | machines differ |
| Fewest connections | the least busy one | durations differ |
| Hash of the client or key | always the same server | caches, sessions |

- **Consistent hashing:** if one of n servers fails, only about 1/n of the keys move.
- **Health check:** regular test. A server that fails several times gets no more requests.
- **Cache control:** `Cache-Control: max-age=3600`, `no-store`, `private`.

### Industry and security view

- Two balancers with a shared address avoid a single point of failure.
- **Draining:** give a server no new requests, wait for the running ones, and only then update it.
- The server sees the address of the proxy. The real one is in `X-Forwarded-For`. **Trust this header only from your own proxy**, because clients can send it too.
- **Cache poisoning and leaks:** personal pages must never land in a shared cache. Set `private` or `no-store`.
- **Server-side request forgery:** a proxy that fetches any address can reach internal services. Allow only listed destinations.
- Keep sessions out of the servers, for example in a database. Then every server can answer every request.

## Formulas

```text
availability of n independent servers = 1 - (1 - A)^n
average time = h × t(cache) + (1 - h) × t(origin)
load per server after one of n fails = n / (n - 1) × load before
```

## Worked examples

Two independent servers with 99% each give `1 - 0.01² = 99.99%`, if the balancer itself does not fail. With a hit rate of 95%, 10 ms from the cache and 200 ms from the origin, the average is `9.5 + 10 = 19.5` ms. If one of 4 servers fails, the others get a third more load.

```python
"""Consistent hashing: few keys move when a server disappears."""
import bisect
import hashlib


def position(text):
    """Return the place of a text on the ring."""
    return int.from_bytes(hashlib.sha256(text.encode()).digest()[:8], "big")


class HashRing:
    """Places each server at many points of a ring; a key belongs to the next point."""

    def __init__(self, servers, points=200):
        """Compute the sorted points of all servers."""
        self.ring = sorted((position(f"{server}#{number}"), server) for server in servers for number in range(points))
        self.places = [place for place, _ in self.ring]

    def server_for(self, key):
        """Return the server that is responsible for a key."""
        return self.ring[bisect.bisect(self.places, position(key)) % len(self.ring)][1]


keys = [f"user{number}" for number in range(5000)]
four, three = HashRing("ABCD"), HashRing("ABC")
moved = [key for key in keys if four.server_for(key) != three.server_for(key)]
assert all(four.server_for(key) == "D" for key in moved)  # only the keys of the lost server move
assert 0.15 < len(moved) / len(keys) < 0.35
simple = sum(position(key) % 4 != position(key) % 3 for key in keys) / len(keys)
assert simple > 0.7  # a plain "hash modulo n" moves most keys
assert round(1 - 0.01**2, 4) == 0.9999 and round(0.95 * 10 + 0.05 * 200, 1) == 19.5
```

## Shortcuts

- Forward proxy hides clients. Reverse proxy hides servers.
- Always plan for one server fewer: n + 1.

## Traps

- The formula for availability holds only for **independent** failures. A common database or power line breaks this.
- Fixed assignment of clients to servers (sticky sessions) makes failures and updates harder.
- DNS alone balances badly, because old answers stay in caches.
- After TLS ends at the proxy, the way to the server may be unencrypted. Encrypt it as well.

## Revision sheet

- layer 4: address and port; layer 7: content
- round robin, weights, fewest connections, hash
- consistent hashing: 1/n moves
- health checks and draining
- X-Forwarded-For only from the own proxy
- cache: private, no-store
- 1 - (1 - A)^n

## Connections

Caching rules belong to [http](http.md). CDNs also help against [denial-of-service](denial-of-service.md).

## Sources

The numbers and the share of moved keys are computed above.
