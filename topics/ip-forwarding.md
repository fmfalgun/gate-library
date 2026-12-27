---
slug: ip-forwarding
kind: topic
title: IP forwarding and longest prefix match
summary: A router looks up the destination address and uses the matching route with the longest prefix.
syllabus:
- cs:computer-networks/ipv4-fragmentation-cidr-notation-network-address-translation
prerequisites:
- ipv4-subnetting
sources:
- label: RFC 1812
  url: https://www.rfc-editor.org/rfc/rfc1812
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

**Forwarding** is what a router does with each packet: look up the destination, lower the TTL and send the packet to the next hop. **Routing** is how the table for it is built. If several entries match, the most specific one, with the longest prefix, wins.

## Intuition

A letter sorter has the rules "India: box 1", "Delhi: box 2" and "Delhi, Karol Bagh: box 3". A letter to Karol Bagh matches all three. The most exact rule is used.

## Definitions and theorems

A routing table entry has a prefix, a next hop and an interface. The **default route** 0.0.0.0/0 matches everything and is used last.

**Steps of a router:**

1. Check the header checksum and the version.
2. Lower the TTL by 1. At 0, drop the packet and send the ICMP message "time exceeded".
3. Find the longest matching prefix. Without a match, send "destination unreachable".
4. Fragment if necessary and allowed.
5. Compute the new checksum, find the MAC address of the next hop and send the frame.

**Steps of a host:** if the destination is in its own subnet, send directly. Otherwise send to the default gateway.

### Industry and security view

- Fast routers use special memory (TCAM), which compares all prefixes at once. Software routers use a trie.
- `ip route get 8.8.8.8` shows which route Linux chooses.
- A more specific route wins everywhere. If somebody wrongly announces a /24 out of your /16, traffic moves to them. This is **prefix hijacking**, and signed route origins (RPKI) reduce it.
- VPN programs use the same rule: they add 0.0.0.0/1 and 128.0.0.0/1, which together beat the default route.
- Reverse path filtering drops packets whose source address would not be reached through the interface they came from. This stops many false source addresses.

## Formulas

```text
match(route, address) : (address AND mask of the route) = prefix of the route
chosen route          = the matching route with the largest prefix length
```

## Worked examples

| Prefix | Next hop |
| --- | --- |
| 0.0.0.0/0 | A |
| 172.16.0.0/16 | B |
| 172.16.32.0/20 | C |
| 172.16.40.0/22 | D |

- 172.16.43.7: /22 covers 172.16.40.0 to 172.16.43.255, so **D**.
- 172.16.44.1: not in the /22, but the /20 covers .32.0 to .47.255, so **C**.
- 172.16.99.9: only the /16 and the default match, so **B**.
- 8.8.8.8: only the default matches, so **A**.

```python
"""Longest prefix match with a binary trie."""
import ipaddress


class RoutingTable:
    """Stores routes in a trie with one level per bit of the prefix."""

    def __init__(self):
        """Create an empty table."""
        self.root = {}

    def add(self, prefix, next_hop):
        """Insert a route such as 10.0.0.0/8."""
        network = ipaddress.ip_network(prefix)
        node = self.root
        for bit in f"{int(network.network_address):032b}"[:network.prefixlen]:
            node = node.setdefault(bit, {})
        node["hop"] = next_hop

    def find(self, address):
        """Return the next hop of the longest matching prefix, or None."""
        node, best = self.root, self.root.get("hop")
        for bit in f"{int(ipaddress.ip_address(address)):032b}":
            node = node.get(bit)
            if node is None:
                break
            best = node.get("hop", best)
        return best


table = RoutingTable()
for prefix, hop in {"0.0.0.0/0": "A", "172.16.0.0/16": "B", "172.16.32.0/20": "C", "172.16.40.0/22": "D"}.items():
    table.add(prefix, hop)
addresses = ["172.16.43.7", "172.16.44.1", "172.16.99.9", "8.8.8.8"]
assert [table.find(address) for address in addresses] == ["D", "C", "B", "A"]
```

## Shortcuts

- Write the range of each prefix first. Then test from the longest prefix to the shortest and stop at the first match.
- /20 means steps of 16 in the third byte, /22 steps of 4.

## Traps

- The order of the entries in the table does not matter.
- The longest prefix wins even if its path is worse.
- Compare only the bits of the prefix, not the whole byte.
- A router changes TTL and checksum, but not the source and destination addresses.

## Revision sheet

- forwarding = per packet; routing = building the table
- longest matching prefix wins
- default route = 0.0.0.0/0
- TTL - 1 at every router; 0 means drop and ICMP message
- host: same subnet means direct, otherwise the gateway
- TCAM in hardware, trie in software

## Connections

Prefixes are explained in [ipv4-subnetting](ipv4-subnetting.md). Tables are filled by [distance-vector-routing](distance-vector-routing.md) and [link-state-routing](link-state-routing.md).

## Sources

RFC 1812 lists the requirements for IPv4 routers.
