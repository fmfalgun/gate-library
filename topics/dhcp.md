---
slug: dhcp
kind: topic
title: 'DHCP: automatic addresses'
summary: DHCP gives a new host its address, mask, gateway and DNS server in four messages, for a limited time.
syllabus:
- net:network-engineering/ip-services
prerequisites:
- udp
- ipv4-subnetting
sources:
- label: RFC 2131
  url: https://www.rfc-editor.org/rfc/rfc2131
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

The Dynamic Host Configuration Protocol (DHCP) configures hosts automatically. A client without an address asks by broadcast. The server lends it an address for a certain time.

## Intuition

At the hotel desk you get a room number, the breakfast times and the Wi-Fi name. The room is yours only until check-out, unless you extend.

## Definitions and theorems

**DORA:**

1. **Discover:** client asks everybody, "Is there a server?"
2. **Offer:** server offers an address.
3. **Request:** client asks for one offer, again as a broadcast, so that other servers know.
4. **Acknowledge:** server confirms.

- Ports: server UDP 67, client UDP 68.
- **Renewal:** after 50% of the time (T1) at the same server, after 87.5% (T2) at any server.
- **Relay agent:** a router passes requests on to a server in another subnet.
- **Reservation:** a fixed address for a certain MAC address.
- Without an answer, many hosts choose an address from 169.254.0.0/16.

### Industry and security view

- Choose short times for guest networks and longer ones for offices. A full address pool is a common fault.
- **False DHCP server:** a home router plugged in by mistake, or an attacker, gives out wrong gateways. **DHCP snooping** allows offers only from known ports.
- **Starvation:** invented MAC addresses use up all addresses. Port security limits this.
- DHCP logs show who had which address and when. Keep them for investigations.

## Formulas

```text
T1 = 0.5 × lease time,  T2 = 0.875 × lease time
addresses needed ≈ new devices per hour × lease time in hours   (devices that leave without a release)
```

## Worked examples

A lease of 8 days is renewed after 4 days and, if the server is silent, by any server after 7 days. In a café, 60 new devices per hour with a lease of 24 hours would need 1440 addresses. With 1 hour, about 60 are enough.

```python
"""A small DHCP server with expiring leases."""


class DhcpServer:
    """Lends addresses from a pool; times are in seconds."""

    def __init__(self, addresses, lease_seconds):
        """Store the pool and start without leases."""
        self.addresses, self.lease_seconds, self.leases = addresses, lease_seconds, {}

    def request(self, client, now):
        """Return the address for a client, or None if the pool is used up."""
        self.leases = {ip: (user, end) for ip, (user, end) in self.leases.items() if end > now or user == client}
        current = next((ip for ip, (user, _) in self.leases.items() if user == client), None)
        address = current or next((ip for ip in self.addresses if ip not in self.leases), None)
        if address:
            self.leases[address] = (client, now + self.lease_seconds)
        return address


server = DhcpServer(["10.0.0.10", "10.0.0.11"], lease_seconds=100)
assert [server.request(name, 0) for name in ("a", "b", "c")] == ["10.0.0.10", "10.0.0.11", None]
assert server.request("a", 50) == "10.0.0.10"  # a renewal keeps the address
assert server.request("c", 120) == "10.0.0.11"  # the lease of b has ended
assert (8 * 0.5, 8 * 0.875, 60 * 24) == (4, 7, 1440)
```

## Shortcuts

- DORA: Discover, Offer, Request, Acknowledge.
- Address 169.254.x.x = DHCP has failed.

## Traps

- The client's first message has the source address 0.0.0.0.
- A renewal needs only Request and Acknowledge.
- Broadcasts do not cross routers. Without a relay, every subnet needs a server.

## Revision sheet

- UDP 67 server, 68 client
- DORA
- T1 = 50%, T2 = 87.5%
- relay agent for other subnets
- DHCP snooping against false servers

## Connections

False servers are covered in [spoofing-and-mitm](spoofing-and-mitm.md).

## Sources

RFC 2131 defines DHCP for IPv4.
