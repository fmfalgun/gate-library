---
slug: network-devices
kind: topic
title: Hubs, switches, routers and other devices
summary: Devices differ by the highest layer they understand, and so by which domains they separate.
syllabus:
- net:network-engineering/physical-media-and-devices
prerequisites:
- network-layering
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

A hub repeats signals, a switch forwards frames by MAC address, and a router forwards packets by IP address. Firewalls and proxies look even deeper. The important question is which traffic each device keeps apart.

## Intuition

A hub shouts every message through the whole building. A switch brings it to the right desk. A router carries it to another building.

## Definitions and theorems

| Device | Layer | Collision domains | Broadcast domains |
| --- | --- | --- | --- |
| Hub, repeater | 1 | one for all ports | one |
| Bridge, switch | 2 | one per port | one (per VLAN) |
| Router | 3 | one per port | one per port |

- **Collision domain:** stations whose signals can collide. **Broadcast domain:** stations that receive each other's broadcasts.
- **Access point:** connects Wi-Fi with cable, on layer 2.
- **Layer 3 switch:** a switch that also routes between VLANs in hardware.
- **Home router:** router, switch, access point, NAT, DHCP server and firewall in one box.
- **Gateway:** general word for a device at the border, often the default router.

### Industry and security view

- Typical design: access, distribution and core in offices, and **leaf and spine** in data centres, where every path has the same length.
- Plan important devices twice, with separate power and lines.
- Management interfaces belong in their own network, never on the Internet. Change default passwords and install updates.
- Back up configurations automatically and compare them. Unexpected changes are a warning sign.

## Formulas

```text
collision domains = switch ports in use + router ports in use   (hubs add none)
broadcast domains = router interfaces (without VLANs)
```

## Worked examples

A router connects two networks. On one side is a switch with 4 hosts, on the other a hub with 3 hosts.

- Broadcast domains: 2.
- Collision domains: 4 hosts + 1 link from switch to router + 1 for the whole hub side = 6.

```python
"""Counts collision and broadcast domains of a router with one device on each interface."""


def count_domains(sides):
    """Return (collision, broadcast) domains; sides holds (device, number of hosts) pairs."""
    collision = sum(hosts + 1 if device == "switch" else 1 for device, hosts in sides)  # + 1 for the link to the router
    return collision, len(sides)


assert count_domains([("switch", 4), ("hub", 3)]) == (6, 2)
assert count_domains([("switch", 10), ("switch", 20), ("switch", 5)]) == (38, 3)
```

## Shortcuts

- Switches separate collisions. Routers separate broadcasts too.

## Traps

- A switch does not limit broadcasts without VLANs.
- Do not forget the link between switch and router.
- A device of layer 3 also understands layers 1 and 2.

## Revision sheet

- hub 1, switch 2, router 3, proxy 7
- hub: 1 collision domain; switch: 1 per port
- router: 1 broadcast domain per interface
- VLAN = own broadcast domain
- full-duplex links have no collisions

## Connections

How a switch learns is shown in [switching-vlan-stp](switching-vlan-stp.md), and how a router decides in [ip-forwarding](ip-forwarding.md).

## Sources

The counts follow from the definitions and are checked above.
