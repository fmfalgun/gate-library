---
slug: distance-vector-routing
kind: topic
title: Distance vector routing and RIP
summary: Every router tells its neighbours its distances to all networks, and each one takes the best offer (Bellman-Ford).
syllabus:
- cs:computer-networks/distance-vector-and-link-state-routing
prerequisites:
- ip-forwarding
sources:
- label: RFC 2453
  url: https://www.rfc-editor.org/rfc/rfc2453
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

In distance vector routing, a router knows only its neighbours and what they report. It regularly sends its table to them. Each router then chooses, for every destination, the neighbour with the smallest total cost. RIP works this way.

## Intuition

You ask your neighbours how far it is to the airport. One says 5 km, another 9 km. You add the way to each neighbour and take the smaller sum. You trust them without having a map yourself.

## Definitions and theorems

**Bellman-Ford equation:** the cost from x to y is the minimum over all neighbours v of cost(x, v) + cost from v to y.

- **Good news travels fast:** a better path spreads by one hop per exchange.
- **Bad news travels slowly:** after a failure, routers can count upwards step by step, because each believes that the other still has a path. This is the **count-to-infinity** problem.

| Remedy | Idea |
| --- | --- |
| Small infinity | RIP treats 16 hops as unreachable |
| Split horizon | do not report a route back to the neighbour it came from |
| Poison reverse | report it back with the cost infinity |
| Triggered update | report changes at once |
| Hold-down timer | ignore worse news about a failed route for some time |

**RIP:** cost is the number of hops, at most 15. Tables are sent every 30 seconds over UDP port 520. A route without news for 180 seconds is invalid.

### Industry and security view

- RIP is found only in small or old networks. EIGRP is a modern relative, and BGP extends the idea with whole paths, which prevents loops.
- An attacker who can send false updates can attract or black-hole traffic. Use authentication for routing messages, and passive interfaces towards users.

## Formulas

```text
D(x, y) = min over neighbours v of ( c(x, v) + D(v, y) )
exchanges until all routers agree ≤ number of routers - 1   (without failures)
```

## Worked examples

Links: A-B 2, B-C 3, A-C 7, C-D 1.

| Destination | A at the start | After 1 exchange | After 2 exchanges |
| --- | --- | --- | --- |
| B | 2 | 2 | 2 |
| C | 7 | 5 via B | 5 via B |
| D | unknown | 8 via C | 6 via B |

**Count to infinity.** A - B - C with cost 1 each. The link B-C fails. B hears from A "C is 2 away" and sets 3. A then sets 4, B sets 5, and so on until infinity (16 in RIP). With split horizon, A would not have offered B this route.

```python
"""Distance vector routing: exchanges until the tables are stable, and count to infinity."""
INFINITY = 16


def exchange(links, tables):
    """Return new tables after every router has heard its neighbours once."""
    return {router: {target: 0 if target == router else min([INFINITY] + [
        cost + tables[neighbour][target] for neighbour, cost in links[router].items()]) for target in tables}
        for router in tables}


def both_ways(edges):
    """Return {router: {neighbour: cost}} for undirected edges."""
    links = {name: {} for edge in edges for name in edge[:2]}
    for first, second, cost in edges:
        links[first][second] = links[second][first] = cost
    return links


links = both_ways([("A", "B", 2), ("B", "C", 3), ("A", "C", 7), ("C", "D", 1)])
start = {router: {target: 0 if router == target else links[router].get(target, INFINITY) for target in links} for router in links}
first = exchange(links, start)
second = exchange(links, first)
assert (first["A"]["C"], first["A"]["D"], second["A"]["D"]) == (5, 8, 6)
assert exchange(links, second) == second  # stable

line = {"A": {"B": 1}, "B": {"A": 1}, "C": {}}  # the link B-C has just failed
tables = {"A": {"A": 0, "B": 1, "C": 2}, "B": {"A": 1, "B": 0, "C": 1}, "C": {"A": 2, "B": 1, "C": 0}}
rounds = 0
while tables["A"]["C"] < INFINITY or tables["B"]["C"] < INFINITY:
    tables, rounds = exchange(line, tables), rounds + 1
assert rounds == 15  # the false route survives for many exchanges
```

## Shortcuts

- New entry = cost to the neighbour + the neighbour's entry. Take the minimum of each row.
- Use the **old** tables of all neighbours within one round.

## Traps

- If the current next hop reports a **worse** cost, you must accept it. Only offers from other neighbours can be ignored.
- Split horizon prevents loops between two routers, but not always between three or more.
- RIP counts hops and ignores the bandwidth.
- RIP uses UDP, OSPF runs directly on IP (protocol 89), and BGP uses TCP port 179.

## Revision sheet

- D(x, y) = min(c(x, v) + D(v, y))
- knows neighbours only, sends the whole table to neighbours
- slow after failures: count to infinity
- split horizon, poison reverse, triggered updates
- RIP: hops, max 15, every 30 s, UDP 520
- algorithm: Bellman-Ford

## Connections

The alternative with a complete map is [link-state-routing](link-state-routing.md). The result fills the table used in [ip-forwarding](ip-forwarding.md).

## Sources

RFC 2453 defines RIP version 2.
