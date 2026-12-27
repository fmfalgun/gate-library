---
slug: network-address-translation
kind: topic
title: Network address translation (NAT)
summary: A NAT router replaces private addresses and ports by its public address, so that many hosts share one public IPv4 address.
syllabus:
- cs:computer-networks/ipv4-fragmentation-cidr-notation-network-address-translation
prerequisites:
- ipv4-subnetting
sources:
- label: RFC 1918
  url: https://www.rfc-editor.org/rfc/rfc1918
- label: RFC 3022
  url: https://www.rfc-editor.org/rfc/rfc3022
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

Private addresses are not valid on the Internet. A NAT router replaces the private source address and port of outgoing packets by its public address and a free port. It remembers this pair, so that it can send the answers to the right host.

## Intuition

An office has one public phone number and many internal extensions. The operator notes who made which call, and connects the reply to the right desk. A stranger who calls without a known extension gets no further.

## Definitions and theorems

- **Static NAT:** one private address always maps to one public address.
- **Dynamic NAT:** addresses are taken from a pool of public addresses.
- **PAT or NAT overload:** many hosts share one public address and are told apart by port. This is what home routers do.
- **Source NAT** changes the sender, for outgoing connections. **Destination NAT** or **port forwarding** changes the receiver, to make an internal server reachable.
- NAT must also correct the IP and TCP or UDP checksums.
- **Carrier-grade NAT:** the provider translates once more. Its customers use 100.64.0.0/10.

### Industry and security view

- NAT saves addresses, but breaks the idea that every host can be reached directly. Calls and games need helpers such as STUN, TURN and "hole punching".
- **NAT is not a firewall.** It blocks unexpected incoming connections only as a side effect, and does nothing against malware that connects outwards.
- Logs must contain the port and the exact time. Otherwise nobody can tell which host used the public address.
- Every port forwarding rule exposes a service. Programs can open ports by themselves through UPnP, so switch it off if you don't need it.
- On Linux, `nft list ruleset` shows the rules and `conntrack -L` the current connections.

## Formulas

```text
connections per public address and target (address, port, protocol) ≤ about 2^16 ports
IPv4 addresses = 2^32 ≈ 4.3 thousand million
```

## Worked examples

Host 192.168.1.5 opens a connection from port 50000 to the web server 93.184.215.14, port 443. The router has the public address 203.0.113.7.

| Where | Source | Destination |
| --- | --- | --- |
| inside, going out | 192.168.1.5:50000 | 93.184.215.14:443 |
| outside, going out | 203.0.113.7:40001 | 93.184.215.14:443 |
| outside, coming back | 93.184.215.14:443 | 203.0.113.7:40001 |
| inside, coming back | 93.184.215.14:443 | 192.168.1.5:50000 |

```python
"""A small NAT router that translates ports."""
from itertools import count


class NatRouter:
    """Maps private (address, port) pairs to ports of one public address."""

    def __init__(self, public_address):
        """Start with an empty table and hand out ports from 40001."""
        self.public_address = public_address
        self.outside_port, self.inside_host = {}, {}
        self.free_ports = count(40001)

    def send_out(self, source):
        """Return the public (address, port) for an outgoing packet."""
        if source not in self.outside_port:
            port = next(self.free_ports)
            self.outside_port[source], self.inside_host[port] = port, source
        return self.public_address, self.outside_port[source]

    def receive(self, port):
        """Return the inside host for an answer, or None if nobody asked."""
        return self.inside_host.get(port)


router = NatRouter("203.0.113.7")
assert router.send_out(("192.168.1.5", 50000)) == ("203.0.113.7", 40001)
assert router.send_out(("192.168.1.6", 50000)) == ("203.0.113.7", 40002)  # same port, other host
assert router.receive(40001) == ("192.168.1.5", 50000)
assert router.receive(45000) is None  # unexpected packets are dropped
```

## Shortcuts

- Outgoing: the source changes. Incoming: the destination changes.
- The address of the server on the Internet never changes.

## Traps

- PAT changes ports, so it reaches into the transport layer, although a router normally works on layer 3.
- Two hosts may use the same source port. Only the public port must differ.
- IPsec with an authentication header (AH) fails through NAT, because AH protects the addresses.
- IPv6 usually needs no NAT, but it still needs a firewall.

## Revision sheet

- private ranges: 10/8, 172.16/12, 192.168/16
- PAT: many hosts, one address, different ports
- outgoing: replace the source; incoming: replace the destination
- port forwarding: destination NAT with a fixed entry
- checksums must be recomputed
- NAT is not a firewall

## Connections

Private ranges are part of [ipv4-subnetting](ipv4-subnetting.md).

## Sources

RFC 1918 defines private addresses, and RFC 3022 traditional NAT. The addresses 203.0.113.0/24 are reserved for examples.
