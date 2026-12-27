---
slug: bgp
kind: topic
title: 'BGP: routing between networks of the Internet'
summary: BGP connects independent networks; it announces whole paths and chooses by policy first and by path length second.
syllabus:
- net:network-engineering/internet-routing
prerequisites:
- distance-vector-routing
- tcp-connections
sources:
- label: RFC 4271
  url: https://www.rfc-editor.org/rfc/rfc4271
- label: RFC 6811
  url: https://www.rfc-editor.org/rfc/rfc6811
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

The Internet consists of many independent networks, called autonomous systems (AS). The Border Gateway Protocol (BGP) lets them tell each other which addresses they can reach and through which networks. Business rules matter more than the shortest path.

## Intuition

Airlines sell connections with partners. "I can bring you to Tokyo via Delhi and Bangkok." You choose first by contracts and price, and only then by the number of stops.

## Definitions and theorems

- **AS:** a network under one administration with its own number.
- **eBGP** runs between different AS, and **iBGP** inside one.
- **Path vector:** each announcement contains the list of AS numbers. If your own number is already in it, reject it. This prevents loops.
- BGP uses **TCP port 179** and sends only changes.

**Choice, simplified:**

1. highest local preference (own policy)
2. shortest AS path
3. lowest origin type, then lowest MED
4. eBGP before iBGP
5. nearest exit (lowest internal cost)

| Relation | Who pays | What is announced |
| --- | --- | --- |
| Customer to provider | customer | customer routes to everybody |
| Peering | nobody | own and customer routes only |

### Industry and security view

- Companies use BGP to connect to two providers. Cloud connections and large data centres use it too.
- Lengthening your own path (prepending) makes a line less attractive for incoming traffic.
- **Hijack:** somebody announces foreign addresses. The more specific prefix wins everywhere. **Leak:** routes are passed on by mistake.
- **Defences:** RPKI checks whether an AS may announce a prefix, along with prefix filters, limits on the number of routes, and monitoring of your own prefixes.
- A wrong BGP change can cut off a whole company, including its tools for repair. Keep a separate way in.

## Formulas

```text
iBGP full mesh of n routers = n × (n - 1) / 2 sessions   (route reflectors avoid this)
RPKI result : valid, invalid or not found
```

## Worked examples

AS 100 hears the prefix 203.0.113.0/24 from two neighbours: path `200 300 400` with local preference 200, and path `500 400` with preference 100. It takes the **longer** path, because the preference is compared first.

```python
"""Chooses a BGP route and checks its origin."""
import ipaddress


def best_route(own_as, routes):
    """Return the best route without loops; a route is (local preference, AS path)."""
    usable = [route for route in routes if own_as not in route[1]]
    return max(usable, key=lambda route: (route[0], -len(route[1])), default=None)


def origin_state(prefix, origin, permissions):
    """Return the RPKI state; permissions holds (prefix, longest allowed length, AS number)."""
    network = ipaddress.ip_network(prefix)
    covering = [entry for entry in permissions if network.subnet_of(ipaddress.ip_network(entry[0]))]
    if not covering:
        return "not found"
    return "valid" if any(origin == number and network.prefixlen <= longest for _, longest, number in covering) else "invalid"


assert best_route(100, [(200, [200, 300, 400]), (100, [500, 400])]) == (200, [200, 300, 400])
assert best_route(100, [(100, [200, 300, 400]), (100, [500, 400])]) == (100, [500, 400])
assert best_route(100, [(900, [200, 100, 400])]) is None  # the own number shows a loop
permissions = [("203.0.112.0/22", 23, 400)]
assert origin_state("203.0.112.0/23", 400, permissions) == "valid"
assert origin_state("203.0.113.0/24", 400, permissions) == "invalid"  # too specific
assert origin_state("198.51.100.0/24", 400, permissions) == "not found"
```

## Shortcuts

- Inside a network: OSPF or IS-IS. Between networks: BGP.
- Preference first, then path length.

## Traps

- BGP does not look for the fastest path.
- The longest prefix is decided **before** all BGP rules, during forwarding.
- RPKI checks only the origin, not the whole path.

## Revision sheet

- AS, eBGP, iBGP
- path vector, own number = loop
- TCP 179
- local preference, AS path, MED
- hijack and leak
- RPKI: valid, invalid, not found

## Connections

Compare with [distance-vector-routing](distance-vector-routing.md). The more specific prefix wins because of [ip-forwarding](ip-forwarding.md).

## Sources

RFC 4271 defines BGP version 4, and RFC 6811 the origin check with RPKI.
