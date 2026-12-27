---
slug: ip-fragmentation
kind: topic
title: IPv4 header and fragmentation
summary: A router splits an IPv4 packet that is too large for the next link; the final host puts the pieces together with identification, offset and the more-fragments flag.
syllabus:
- cs:computer-networks/ipv4-fragmentation-cidr-notation-network-address-translation
prerequisites:
- network-layering
sources:
- label: RFC 791
  url: https://www.rfc-editor.org/rfc/rfc791
- label: RFC 1191
  url: https://www.rfc-editor.org/rfc/rfc1191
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

Every link has a largest packet size, the MTU. If an IPv4 packet is larger, a router can split it into fragments. Each fragment is a packet with its own header. Only the destination host puts them together again.

## Intuition

A large cupboard does not fit through a narrow door. You take it apart, number the pieces, carry them separately and build the cupboard again in the room. If one piece gets lost, the whole cupboard is useless.

## Definitions and theorems

| Header field | Bits | Meaning |
| --- | --- | --- |
| Version | 4 | 4 |
| Header length (IHL) | 4 | in units of 4 bytes; 5 to 15, so 20 to 60 bytes |
| Type of service | 8 | priority and congestion marks |
| Total length | 16 | header and data, at most 65,535 bytes |
| Identification | 16 | equal in all fragments of one packet |
| Flags | 3 | reserved, DF (don't fragment), MF (more fragments) |
| Fragment offset | 13 | position of the data, in units of 8 bytes |
| Time to live | 8 | decreased by every router; at 0 the packet is dropped |
| Protocol | 8 | 1 ICMP, 6 TCP, 17 UDP |
| Header checksum | 16 | header only, recomputed by every router |
| Source, destination | 32 + 32 | addresses |

- All fragments except the last carry a multiple of 8 data bytes and have MF = 1. The last one has MF = 0.
- Fragments can be split again on the way.
- **Path MTU discovery:** send with DF = 1. A router that cannot pass the packet drops it and answers with the ICMP message "fragmentation needed".
- **IPv6:** routers never fragment. Only the sender may.

### Industry and security view

- Fragmentation is avoided today: one lost fragment destroys the whole packet, and it costs work.
- If a firewall blocks all ICMP, path MTU discovery fails. Small packets work and large ones disappear (a "black hole"). The usual repair is to lower the maximum segment size of TCP.
- Attackers use overlapping or tiny fragments to hide content from filters. Firewalls therefore put packets together before they check them, and drop overlapping fragments.
- Many unfinished fragments can fill the memory of a host. Systems limit their number and time.

## Formulas

```text
data per fragment  = 8 × floor((MTU - header) / 8)
fragments          = ceil(data / data per fragment)
offset field       = first data byte / 8
position of the last byte = offset × 8 + total length - header length - 1
```

## Worked examples

A packet of 4000 bytes (20 header, 3980 data) meets a link with an MTU of 1500 bytes. Each fragment can carry `8 × floor(1480 / 8) = 1480` bytes.

| Fragment | Total length | Offset | MF |
| --- | --- | --- | --- |
| 1 | 1500 | 0 | 1 |
| 2 | 1500 | 185 | 1 |
| 3 | 1040 | 370 | 0 |

```python
"""Splits an IPv4 packet into fragments and checks the table above."""


def fragment(total_length, mtu, header=20):
    """Return (total length, offset field, more-fragments flag) for every fragment."""
    data = total_length - header
    if total_length <= mtu:
        return [(total_length, 0, 0)]
    size = (mtu - header) // 8 * 8  # offsets count in units of 8 bytes
    return [(min(size, data - start) + header, start // 8, int(start + size < data)) for start in range(0, data, size)]


assert fragment(4000, 1500) == [(1500, 0, 1), (1500, 185, 1), (1040, 370, 0)]
assert fragment(1500, 1500) == [(1500, 0, 0)]
assert fragment(1000, 576)[0] == (572, 0, 1)  # 556 is no multiple of 8, so only 552 data bytes fit
```

## Shortcuts

- MTU 1500 gives steps of 185 in the offset field.
- Offset not 0 and MF = 0: last fragment. Offset 0 and MF = 1: first fragment. Both 0: not fragmented.

## Traps

- Subtract the header from the packet **and** from the MTU.
- The offset is divided by 8, and the header length by 4.
- Fragments are joined at the destination, not at the next router.
- Each fragment has its own header, so the total number of bytes sent grows.

## Revision sheet

- header 20 to 60 bytes; IHL × 4
- offset × 8 = first byte
- MF = 1 on all except the last
- identification is equal for all fragments
- data per fragment is a multiple of 8, except in the last
- DF = 1 and too large: dropped, ICMP message
- lost fragment: whole packet lost
- IPv6 routers do not fragment

## Connections

The checksum of the header is computed as in [error-detection](error-detection.md).

## Sources

RFC 791 defines the header and fragmentation, and RFC 1191 path MTU discovery.
