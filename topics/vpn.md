---
slug: vpn
kind: topic
title: 'VPNs: IPsec, WireGuard and TLS tunnels'
summary: A virtual private network carries packets inside encrypted packets, so that a public network can be used like a private cable.
syllabus:
- net:network-security/secure-access
prerequisites:
- cryptography-basics
- ip-forwarding
sources:
- label: RFC 4301
  url: https://www.rfc-editor.org/rfc/rfc4301
- label: RFC 4303
  url: https://www.rfc-editor.org/rfc/rfc4303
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

A VPN puts complete packets into encrypted packets and sends them over the Internet. It connects sites with each other, or single devices with a company network. Common techniques are IPsec, WireGuard and tunnels over TLS.

## Intuition

You put a sealed letter into a second envelope that is addressed to your branch office. The post sees only the outer envelope. The branch office opens it and delivers the inner letter.

## Definitions and theorems

- **Site to site:** two gateways connect whole networks. The hosts notice nothing.
- **Remote access:** a program on the device connects to a gateway.
- **Tunnel mode:** the whole packet is encrypted and gets a new IP header. **Transport mode:** only the content is protected, and the header stays.
- **Split tunnel:** only company traffic goes through the VPN. **Full tunnel:** everything does.

| Property | IPsec | WireGuard | TLS VPN |
| --- | --- | --- | --- |
| Layer | 3 | 3 | tunnel over TLS |
| Transport | ESP (IP protocol 50), or UDP 4500 | UDP, usually 51820 | TCP or UDP 443 |
| Key exchange | IKEv2, UDP 500 | built in, fixed methods | TLS handshake |
| Strength | in every router and firewall | small and fast | passes most firewalls |
| Weakness | complex to set up | no choice of methods | often slower |

**IPsec parts:** **ESP** encrypts and protects against changes. **AH** protects only against changes and fails through NAT. **IKE** agrees on keys. A **security association** holds the keys for one direction.

### Industry and security view

- Watch the **MTU**. The extra headers make packets larger. Without a correction, small packets work and large ones get stuck.
- VPN gateways are reachable from everywhere and are attacked often. Update them quickly and require a second factor.
- A VPN gives access to a network, not trust. Limit what each user can reach (see zero trust).
- With a full tunnel, check that DNS questions also go through it. Otherwise names leak.
- A commercial VPN moves the trust from your provider to the VPN company. It does not make you anonymous.

## Formulas

```text
inner MTU = outer MTU - extra headers
WireGuard over IPv4 = 20 (IP) + 8 (UDP) + 32 (WireGuard) = 60 bytes
WireGuard over IPv6 = 40 + 8 + 32 = 80 bytes
tunnels for a full mesh of n sites = n × (n - 1) / 2
```

## Worked examples

**MTU.** The line has an MTU of 1500. WireGuard uses 1420 by default, which also fits with IPv6 outside: `1500 - 80 = 1420`. The largest TCP segment inside is then `1420 - 40 = 1380` bytes with IPv4.

**Number of tunnels.** 10 sites need 45 tunnels in a full mesh, but only 9 with a central hub.

```python
"""Computes tunnel sizes and chooses the peer the way WireGuard does."""
import ipaddress


def inner_mtu(outer_mtu, outer_ip_version):
    """Return the largest inner packet for a WireGuard tunnel."""
    return outer_mtu - {4: 20, 6: 40}[outer_ip_version] - 8 - 32


def choose_peer(peers, address):
    """Return the peer whose allowed networks contain the address most exactly, or None."""
    target = ipaddress.ip_address(address)
    matches = [(ipaddress.ip_network(network).prefixlen, name)
               for name, networks in peers.items() for network in networks if target in ipaddress.ip_network(network)]
    return max(matches)[1] if matches else None


assert (inner_mtu(1500, 4), inner_mtu(1500, 6)) == (1440, 1420)
peers = {"office": ["10.1.0.0/16"], "laboratory": ["10.1.9.0/24", "10.2.0.0/16"]}
assert [choose_peer(peers, a) for a in ("10.1.3.4", "10.1.9.4", "8.8.8.8")] == ["office", "laboratory", None]
assert [10 * 9 // 2, 10 - 1] == [45, 9]
```

## Shortcuts

- Tunnel mode: between gateways. Transport mode: between two hosts.
- ESP encrypts, AH does not.

## Traps

- "Private" in VPN does not automatically mean encrypted. MPLS VPNs separate customers without encrypting.
- IPsec needs one security association for **each direction**.
- TCP inside TCP reacts badly to loss, because both layers repeat data.
- Two sites with the same private address range cannot be connected directly.

## Revision sheet

- tunnel mode: new IP header; transport mode: old header
- ESP = protocol 50, AH = 51, IKE = UDP 500 and 4500
- WireGuard = UDP, 60 or 80 extra bytes, MTU 1420
- split tunnel and full tunnel
- full mesh n(n - 1)/2, hub n - 1
- mind MTU and DNS
- update gateways, second factor

## Connections

The methods come from [cryptography-basics](cryptography-basics.md). Limits for users are the topic of [zero-trust](zero-trust.md).

## Sources

RFC 4301 describes the IPsec architecture, and RFC 4303 ESP. The sizes are recomputed by the program above.
