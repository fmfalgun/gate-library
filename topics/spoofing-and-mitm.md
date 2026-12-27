---
slug: spoofing-and-mitm
kind: topic
title: Spoofing and man-in-the-middle attacks
summary: Many old protocols believe every sender; an attacker who fakes an identity can move into the middle of a conversation.
syllabus:
- net:network-security/attacks-and-defences
prerequisites:
- ethernet
- tls-and-certificates
sources:
- label: RFC 826
  url: https://www.rfc-editor.org/rfc/rfc826
- label: RFC 2827
  url: https://www.rfc-editor.org/rfc/rfc2827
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

**Spoofing** means faking a sender, such as a MAC address, an IP address or a DNS answer. In a **man-in-the-middle** attack, the traffic of two sides runs through the attacker, who can read or change it. Proven identities and encryption are the real solution.

## Intuition

Somebody puts a false letter box in front of your door. The postman delivers there, and the attacker reads each letter before pushing it through your door. You notice nothing, unless the letters are sealed.

## Definitions and theorems

| Faked | How the trust is abused | Defence |
| --- | --- | --- |
| ARP | anybody may claim "this IP address is mine" | dynamic ARP inspection, separate VLANs |
| DHCP | a false server hands out a false gateway | DHCP snooping |
| IP source | routers normally check only the destination | source filters at the edge (BCP 38) |
| DNS answer | the first matching answer wins | DNSSEC, random ports, DNS over TLS |
| Wi-Fi name | anybody may use the same name | WPA3 or 802.1X with a server certificate |
| BGP route | neighbours believe announcements | route filters, RPKI |
| Email sender | SMTP does not check the name | SPF, DKIM, DMARC |

- **Why does TCP resist faked IP addresses?** The answers go to the real address, so the attacker never sees the sequence number.
- **Passive** attacks only read. **Active** ones change, delay or insert.

### Industry and security view

- **End-to-end encryption with checked certificates** makes most positions in the middle useless, whatever happens on lower layers.
- Switch on the protections of your switches: DHCP snooping, dynamic ARP inspection, port security. They are often available, but not active.
- Signs: one MAC address for several IP addresses, a changed MAC address of the gateway, sudden certificate warnings, a second network with the same name.
- Commands: `ip neigh` shows the ARP table, and `arp-scan` or `arpwatch` report changes.
- **Take certificate warnings seriously.** They are often the only visible sign.
- For servers, compare the SSH fingerprint at the first connection through another channel.

## Formulas

```text
chance to guess a DNS answer = 1 / (question numbers × ports) = 1 / (2^16 × about 2^16)
false certificate accepted only if : a trusted authority issued it, or the checks are switched off
```

## Worked examples

**ARP table before and after an attack.**

| IP address | MAC before | MAC after |
| --- | --- | --- |
| 192.168.1.1 (gateway) | aa:aa:aa:00:00:01 | cc:cc:cc:00:00:66 |
| 192.168.1.66 | cc:cc:cc:00:00:66 | cc:cc:cc:00:00:66 |

The gateway suddenly has the same MAC address as host .66. All traffic to the Internet now passes that host.

```python
"""Finds signs of ARP spoofing by comparing two snapshots of the ARP table."""
from collections import defaultdict


def arp_warnings(before, after):
    """Return warnings about changed addresses and about one MAC address for several IP addresses."""
    warnings = [f"{ip} changed from {before[ip]} to {mac}" for ip, mac in after.items() if before.get(ip, mac) != mac]
    addresses = defaultdict(list)
    for ip, mac in after.items():
        addresses[mac].append(ip)
    warnings += [f"{mac} is used by {', '.join(sorted(ips))}" for mac, ips in addresses.items() if len(ips) > 1]
    return warnings


normal = {"192.168.1.1": "aa:aa:aa:00:00:01", "192.168.1.66": "cc:cc:cc:00:00:66"}
attacked = {"192.168.1.1": "cc:cc:cc:00:00:66", "192.168.1.66": "cc:cc:cc:00:00:66"}
assert arp_warnings(normal, normal) == []
assert arp_warnings(normal, attacked) == [
    "192.168.1.1 changed from aa:aa:aa:00:00:01 to cc:cc:cc:00:00:66",
    "cc:cc:cc:00:00:66 is used by 192.168.1.1, 192.168.1.66",
]
```

## Shortcuts

- ARP spoofing works only inside one local network. DNS and BGP attacks work over distance.
- Ask of each protocol: "How does the receiver know who sent this?"

## Traps

- One MAC address with several IP addresses can be normal, for example for a router or a host with virtual addresses.
- Encryption without a check of the identity does not stop a man in the middle.
- A switch instead of a hub does not prevent listening, since ARP spoofing goes around it.
- HTTPS protects the content, but not the information which server you contact.

## Revision sheet

- spoofing = faked sender; MITM = attacker in the path
- ARP: no authentication; defence is dynamic ARP inspection
- DHCP snooping against false servers
- BCP 38: filter false source addresses
- DNSSEC signs answers
- SPF, DKIM, DMARC for email
- TLS with certificate checks is the strongest protection
- TCP resists blind IP spoofing through random sequence numbers

## Connections

The protection by certificates is explained in [tls-and-certificates](tls-and-certificates.md), and the addresses in [ethernet](ethernet.md).

## Sources

RFC 826 defines ARP, and RFC 2827 (BCP 38) the filtering of false source addresses.
