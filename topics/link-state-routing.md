---
slug: link-state-routing
kind: topic
title: Link state routing and OSPF
summary: Every router learns the whole map by flooding and computes the shortest paths itself with Dijkstra's algorithm.
syllabus:
- cs:computer-networks/distance-vector-and-link-state-routing
prerequisites:
- ip-forwarding
sources:
- label: RFC 2328
  url: https://www.rfc-editor.org/rfc/rfc2328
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

In link state routing, each router describes its own links and floods this description to all others. So every router has the same map. It runs Dijkstra's algorithm on it and gets the shortest path to every destination. OSPF and IS-IS work this way.

## Intuition

Everybody draws the streets in front of their own house and copies the drawing for the whole town. Then everybody has the full map and plans the best route alone.

## Definitions and theorems

1. **Hello:** find neighbours and notice when they disappear.
2. **Link state advertisement (LSA):** list the own links with their costs.
3. **Flooding:** pass each new LSA on to all other neighbours. Sequence number and age stop old copies.
4. **Dijkstra:** compute the shortest path tree.

| Property | Distance vector | Link state |
| --- | --- | --- |
| Knows | neighbours and their distances | the whole map |
| Sends | its whole table to neighbours | its own links to everybody |
| Algorithm | Bellman-Ford | Dijkstra |
| After a failure | slow, count to infinity | fast |
| Memory and computing | little | more |
| Examples | RIP | OSPF, IS-IS |

**OSPF:** runs directly on IP with protocol number 89. Its cost is usually a reference bandwidth divided by the link bandwidth. Large networks are divided into **areas** around the backbone area 0. On a shared network, a **designated router** reduces the number of neighbour relations.

### Industry and security view

- OSPF is the usual routing protocol inside companies. Providers and data centres often use IS-IS or BGP.
- `show ip ospf neighbor` is the first command when a route is missing. Wrong timers, areas or MTU values are frequent causes.
- A false router could announce attractive links. Use message authentication, and make interfaces towards users passive.

## Formulas

```text
OSPF cost = reference bandwidth / link bandwidth, at least 1   (default reference 100 Mbps)
flooding  : n routers and e links need about n × e messages
Dijkstra  : O(n²) with a simple list, O(e log n) with a heap
```

## Worked examples

Links: A-B 2, A-C 5, B-C 1, B-D 7, C-D 2. Dijkstra from A:

| Step | Finished | B | C | D |
| --- | --- | --- | --- | --- |
| 1 | A | 2 via A | 5 via A | unknown |
| 2 | A, B | 2 | 3 via B | 9 via B |
| 3 | A, B, C | 2 | 3 | 5 via C |
| 4 | all | 2 | 3 | 5 |

The path to D is A, B, C, D. In A's forwarding table, all destinations have the next hop B.

```python
"""Dijkstra's algorithm that also returns the first hop, as a router needs it."""
import heapq


def routes_from(start, links):
    """Return {target: (cost, first hop)} for all reachable routers."""
    found, waiting = {}, [(0, start, start)]
    while waiting:
        cost, router, first_hop = heapq.heappop(waiting)
        if router in found:
            continue
        found[router] = (cost, first_hop)
        for neighbour, link_cost in links[router].items():
            heapq.heappush(waiting, (cost + link_cost, neighbour, neighbour if router == start else first_hop))
    return found


links = {"A": {"B": 2, "C": 5}, "B": {"A": 2, "C": 1, "D": 7}, "C": {"A": 5, "B": 1, "D": 2}, "D": {"B": 7, "C": 2}}
assert routes_from("A", links) == {"A": (0, "A"), "B": (2, "B"), "C": (3, "B"), "D": (5, "B")}
del links["A"]["B"], links["B"]["A"]  # after a failure, each router simply computes again
assert routes_from("A", links)["D"] == (7, "C")
```

## Shortcuts

- In each step, finish the unfinished router with the smallest cost. Then update only its neighbours.
- A forwarding table needs just the **first** hop of each path.

## Traps

- An LSA contains only the router's own links, not its routing table.
- LSAs go to all routers, while distance vectors go to neighbours only.
- Dijkstra needs costs that are not negative.
- With the default reference bandwidth, 100 Mbps and 10 Gbps both cost 1. Raise the reference value on all routers.

## Revision sheet

- hello, LSA, flooding, Dijkstra
- every router has the same map
- sequence number and age control the flooding
- OSPF: IP protocol 89, areas, backbone area 0, designated router
- faster after failures than distance vector, but needs more memory
- cost = reference / bandwidth

## Connections

Compare with [distance-vector-routing](distance-vector-routing.md). The result is used in [ip-forwarding](ip-forwarding.md).

## Sources

RFC 2328 defines OSPF version 2.
