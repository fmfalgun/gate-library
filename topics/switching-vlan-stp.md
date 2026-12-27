---
slug: switching-vlan-stp
kind: topic
title: Switches, VLANs and spanning tree
summary: A switch learns addresses by watching senders; VLANs split it into separate networks, and spanning tree removes loops.
syllabus:
- net:network-engineering/switching-and-wireless
prerequisites:
- ethernet
- network-devices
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

A switch learns which MAC address is behind which port and forwards frames only there. VLANs divide one switch into several logical ones. The spanning tree protocol (STP) switches off redundant links, because frames would otherwise circle for ever.

## Intuition

A new postman does not know who lives where. He notes each sender's door. Letters to unknown people he offers at every door, until he has learned them all.

## Definitions and theorems

- **Learn:** store the source address and port, usually for 300 seconds.
- **Forward:** known destination, only to its port. **Flood:** unknown destination or broadcast, to all other ports. **Filter:** same port, drop.
- **VLAN:** own broadcast domain. The 802.1Q tag has 4 bytes, with 12 bits for the number: 1 to 4094 are usable.
- **Access port:** one VLAN, no tag. **Trunk port:** several VLANs with tags.
- Traffic between VLANs needs a router or layer 3 switch.

**Spanning tree:**

1. The switch with the smallest ID (priority, then MAC address) becomes the **root bridge**.
2. Each other switch chooses its **root port**, the cheapest way to the root.
3. Each link gets one **designated port**. All remaining ports are blocked.

RSTP reacts in about a second or less, while classic STP needs 30 to 50 seconds.

### Industry and security view

- Set the root bridge yourself through its priority, or an old switch may win.
- **BPDU guard** closes a user port when a switch is connected there. This stops loops and attacks on the spanning tree.
- **VLAN hopping:** misuse of automatic trunks or double tags. Fix user ports as access ports, and use an unused native VLAN.
- A **broadcast storm** shows itself by full links and blinking lights everywhere. Look for a loop first.
- Data centres prefer routed networks with VXLAN, where all links are used.

## Formulas

```text
links needed for a tree of n switches = n - 1
blocked links = links - (n - 1)
```

## Worked examples

Three switches with the priorities 32768, 4096 and 32768 form a triangle. The one with 4096 becomes the root. Of 3 links, `3 - 2 = 1` is blocked.

```python
"""A learning switch with VLANs."""


class Switch:
    """Learns addresses per VLAN and returns the ports for each frame."""

    def __init__(self, vlan_of_port):
        """Store the VLAN of each access port and start with an empty table."""
        self.vlan_of_port, self.table = vlan_of_port, {}

    def receive(self, port, source, target):
        """Learn the sender and return the sorted ports that get the frame."""
        vlan = self.vlan_of_port[port]
        self.table[vlan, source] = port
        known = self.table.get((vlan, target))
        if known is not None:
            return [] if known == port else [known]
        return sorted(other for other, other_vlan in self.vlan_of_port.items() if other_vlan == vlan and other != port)


switch = Switch({1: 10, 2: 10, 3: 10, 4: 20})
assert switch.receive(1, "A", "B") == [2, 3]  # unknown: flood inside VLAN 10 only
assert switch.receive(2, "B", "A") == [1]  # A was learned
assert switch.receive(1, "A", "B") == [2]
assert switch.receive(4, "D", "A") == []  # VLAN 20 has no other port and does not know A
```

## Shortcuts

- Learn from the **source**, forward by the **destination**.
- Smallest bridge ID wins.

## Traps

- Ethernet has no TTL, so loops never end by themselves.
- VLAN = layer 2, subnet = layer 3. Usually one belongs to the other, but they are not the same.
- A blocked port still listens for spanning tree messages.

## Revision sheet

- learn, forward, flood, filter
- 802.1Q: 4 bytes, 12-bit VLAN number
- access port without tag, trunk with tag
- root bridge = smallest ID
- blocked links = links - (n - 1)
- BPDU guard, fixed access ports

## Connections

Frames are described in [ethernet](ethernet.md), and zones in [zero-trust](zero-trust.md).

## Sources

The standards are IEEE 802.1Q (VLAN, spanning tree). The switch behaviour is checked above.
