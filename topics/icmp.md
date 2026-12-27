---
slug: icmp
kind: topic
title: ICMP, ping and traceroute
summary: ICMP carries error messages and tests for IP; ping measures reachability, and traceroute finds the path with rising TTL values.
syllabus:
- net:network-engineering/ip-services
prerequisites:
- ip-forwarding
- ip-fragmentation
sources:
- label: RFC 792
  url: https://www.rfc-editor.org/rfc/rfc792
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

IP itself reports nothing when a packet is lost. The Internet Control Message Protocol (ICMP) sends such reports back to the sender. The tools ping and traceroute are built on it.

## Intuition

ICMP is the return slip of the post: "Address unknown", "Parcel too large", "Returned after too many stations".

## Definitions and theorems

| Type | Meaning | Used for |
| --- | --- | --- |
| 0 | echo reply | ping |
| 3 | destination unreachable (code 0 network, 1 host, 3 port, 4 fragmentation needed) | errors, path MTU |
| 5 | redirect | better router |
| 8 | echo request | ping |
| 11 | time exceeded | traceroute |

- An error message contains the IP header and at least the first 8 data bytes of the packet that caused it. So the sender finds the right program.
- No ICMP error is sent about an ICMP **error**, or about broadcasts. Otherwise storms could arise.
- **traceroute:** send packets with TTL 1, 2, 3 and so on. Each router where the TTL ends reports itself.

### Industry and security view

- Do not block all ICMP. "Fragmentation needed" and "time exceeded" are important, and IPv6 does not work without ICMPv6.
- Limit the rate of ICMP, ignore redirects on servers, and do not answer pings to broadcast addresses.
- Data can be hidden in echo packets (ICMP tunnel). Unusually large or frequent pings are suspicious.
- `mtr example.com` combines ping and traceroute. Loss at a middle router that does not continue to the end is harmless, because routers answer ICMP with low priority.

## Formulas

```text
IP packet of a ping = 20 (IP) + 8 (ICMP) + data
largest ping data for an MTU of 1500 = 1500 - 28 = 1472 bytes
```

## Worked examples

`ping -M do -s 1472 host` works, and 1473 fails: the path MTU is 1500. If the limit is 1392 instead, the path MTU is `1392 + 28 = 1420`, a typical sign of a VPN.

```python
"""Builds an echo request with a correct checksum and simulates traceroute."""
import struct


def checksum(data):
    """Return the Internet checksum."""
    total = sum(struct.unpack(f"!{len(data) // 2}H", data))
    while total > 0xFFFF:
        total = (total & 0xFFFF) + (total >> 16)
    return ~total & 0xFFFF


def echo_request(identifier, sequence, data):
    """Return an ICMP echo request; data must have an even length."""
    empty = struct.pack("!BBHHH", 8, 0, 0, identifier, sequence)
    return empty[:2] + struct.pack("!H", checksum(empty + data)) + empty[4:] + data


def traceroute(path, max_hops=30):
    """Return the answer for each TTL until the destination, the last element of path, answers."""
    return [(ttl, path[ttl - 1], "echo reply" if ttl == len(path) else "time exceeded")
            for ttl in range(1, min(len(path), max_hops) + 1)]


assert checksum(echo_request(7, 1, b"abcdefgh")) == 0  # a correct message always gives 0
assert traceroute(["10.0.0.1", "203.0.113.1", "8.8.8.8"])[-1] == (3, "8.8.8.8", "echo reply")
assert 1500 - 28 == 1472 and 1392 + 28 == 1420
```

## Shortcuts

- 8 out, 0 back. 3 unreachable. 11 TTL ended.

## Traps

- ICMP travels in IP (protocol 1), without ports.
- Traceroute on Linux uses UDP by default, on Windows ICMP.
- The way back can be different from the way there. The times shown include both.

## Revision sheet

- type 0, 3, 5, 8, 11
- code 3/4: fragmentation needed
- no errors about ICMP errors
- traceroute = rising TTL
- ping data 1472 for MTU 1500
- do not block it completely

## Connections

Path MTU discovery is part of [ip-fragmentation](ip-fragmentation.md).

## Sources

RFC 792 defines ICMP.
