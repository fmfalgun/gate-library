---
slug: ipv6
kind: topic
title: 'IPv6: addresses, header and transition'
summary: IPv6 has 128-bit addresses and a simple fixed header; hosts can configure themselves, and routers never fragment.
syllabus:
- net:network-engineering/ip-services
prerequisites:
- ipv4-subnetting
- icmp
sources:
- label: RFC 8200
  url: https://www.rfc-editor.org/rfc/rfc8200
- label: RFC 4291
  url: https://www.rfc-editor.org/rfc/rfc4291
- label: RFC 4862
  url: https://www.rfc-editor.org/rfc/rfc4862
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

IPv4 has too few addresses. IPv6 has 128 bits, enough for every device. Its header is simpler, broadcasts are gone, and hosts can form their own addresses. Both versions run side by side today (dual stack).

## Intuition

A town has run out of phone numbers. Instead of sharing numbers through an operator (NAT), it introduces much longer numbers. For some time every house has both.

## Definitions and theorems

| Property | IPv4 | IPv6 |
| --- | --- | --- |
| Address | 32 bits | 128 bits |
| Header | 20 to 60 bytes | always 40 bytes, plus extension headers |
| Header checksum | yes | no |
| Fragmentation | routers and sender | sender only |
| Broadcast | yes | no, multicast instead |
| Address lookup | ARP | neighbour discovery (ICMPv6) |
| Smallest MTU | 68 bytes | 1280 bytes |

**Writing:** leave out leading zeros in each block, and replace **one** run of zero blocks by `::`.

| Range | Use |
| --- | --- |
| 2000::/3 | public addresses |
| fe80::/10 | link-local, on every interface |
| fc00::/7 | private (unique local) |
| ff00::/8 | multicast |
| ::1 | loopback |

- **SLAAC:** the router announces the prefix, and the host adds its own 64 bits.
- **Transition:** dual stack, tunnels, or translation (NAT64 with DNS64).

### Industry and security view

- A subnet normally has /64, a site often /48 or /56. Count subnets, not hosts.
- **IPv6 is active on most systems, even if nobody planned it.** Firewalls and monitoring must cover it too.
- False router advertisements can attract traffic. **RA guard** on switches blocks them.
- Privacy addresses change regularly, so that a device cannot be tracked by its host part.
- Without NAT, every host may be directly reachable. A stateful firewall is needed.

## Formulas

```text
addresses in a /64 = 2^64
/64 subnets in a /48 = 2^(64 - 48) = 65536
EUI-64 : insert ff:fe in the middle of the MAC address and invert the second-lowest bit of the first byte
```

## Worked examples

`2001:0db8:0000:0000:0000:ff00:0042:8329` becomes `2001:db8::ff00:42:8329`. The MAC address 00:1a:2b:3c:4d:5e gives the link-local address `fe80::21a:2bff:fe3c:4d5e`.

```python
"""Short forms, subnets and addresses built from a MAC address."""
import ipaddress


def link_local_from_mac(mac):
    """Return the link-local address with the EUI-64 method."""
    octets = [int(part, 16) for part in mac.split(":")]
    octets[0] ^= 2  # invert the bit for "locally chosen"
    host_part = bytes(octets[:3]) + b"\xff\xfe" + bytes(octets[3:])
    return str(ipaddress.IPv6Address(bytes.fromhex("fe80000000000000") + host_part))


assert str(ipaddress.ip_address("2001:0db8:0000:0000:0000:ff00:0042:8329")) == "2001:db8::ff00:42:8329"
assert link_local_from_mac("00:1a:2b:3c:4d:5e") == "fe80::21a:2bff:fe3c:4d5e"
site = ipaddress.ip_network("2001:db8:abcd::/48")
assert 2 ** (64 - site.prefixlen) == 65536
assert str(next(site.subnets(new_prefix=64))) == "2001:db8:abcd::/64"
```

## Shortcuts

- Each hexadecimal digit = 4 bits, each block = 16 bits.
- fe80 = only on this link.

## Traps

- `::` may appear only once, or the address would be unclear.
- In a web address, IPv6 needs brackets: `http://[2001:db8::1]/`.
- TTL is called hop limit in IPv6.
- Without a header checksum, the UDP checksum becomes mandatory.

## Revision sheet

- 128 bits, header 40 bytes
- no broadcast, no router fragmentation, no header checksum
- /64 per subnet, SLAAC
- fe80::/10, fc00::/7, ff00::/8, 2000::/3
- neighbour discovery instead of ARP
- dual stack, NAT64
- smallest MTU 1280

## Connections

Compare with [ipv4-subnetting](ipv4-subnetting.md) and [ip-fragmentation](ip-fragmentation.md).

## Sources

RFC 8200 defines IPv6, RFC 4291 the addresses, and RFC 4862 automatic configuration. The prefix 2001:db8::/32 is reserved for examples.
