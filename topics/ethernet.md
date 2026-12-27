---
slug: ethernet
kind: topic
title: Ethernet frames and MAC addresses
summary: Ethernet carries packets over a local network in frames of 64 to 1518 bytes, addressed with 48-bit MAC addresses.
syllabus:
- cs:computer-networks/data-link-layer-error-detection-medium-access-control-ethernet
prerequisites:
- error-detection
- medium-access-control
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

Ethernet is the usual technology of wired local networks. It puts packets into frames with a source and a destination MAC address, and a CRC-32 at the end. It is connectionless and unreliable: damaged frames are dropped without a message.

## Intuition

A frame is an envelope for one short trip. It carries the packet to the next device on the same local network. There it is thrown away, and a new envelope is made for the next trip.

## Definitions and theorems

| Field | Bytes | Meaning |
| --- | --- | --- |
| Preamble and start delimiter | 7 + 1 | lets the receiver synchronise; not counted in the frame size |
| Destination MAC | 6 | receiver on this network |
| Source MAC | 6 | sender on this network |
| Type or length | 2 | 1536 or more is a type, such as 0x0800 for IPv4; up to 1500 is a length |
| Data and padding | 46 to 1500 | the packet, filled up to at least 46 bytes |
| Frame check sequence | 4 | CRC-32 |

- **Smallest frame:** 64 bytes. **Largest frame:** 1518 bytes, or 1522 with a VLAN tag. The maximum transmission unit (MTU) is 1500 bytes.
- **MAC address:** 48 bits, written like `3c:52:82:0a:1b:2c`. The first 3 bytes usually name the manufacturer.
- **Lowest bit of the first byte:** 0 for one receiver (unicast), 1 for a group (multicast). All 48 bits set means everybody (broadcast).
- **Second-lowest bit of the first byte:** 1 for a locally chosen address, as in virtual machines or phones with random addresses.

### Framing: where does a frame start and end?

- **Character count:** the length stands at the front. One damaged length destroys the synchronisation.
- **Byte stuffing:** a flag byte marks the ends. An escape byte goes before each flag or escape in the data.
- **Bit stuffing** (HDLC): the flag is 01111110. After five 1s in the data, the sender inserts a 0, and the receiver removes it.

### Industry and security view

- Switches learn which MAC address is behind which port, so frames go only where they belong.
- **MAC addresses are easy to change**, so a filter on MAC addresses alone is weak protection.
- **MAC flooding** fills the table of a switch with invented addresses, and the switch then sends frames to all ports. Defence: port security with a limit per port, and 802.1X.
- Useful commands: `ip link`, `ip neigh`, `ethtool eth0`.

## Formulas

```text
frame efficiency       = data / (data + 18)
efficiency on the wire = data / (data + 18 + 8 + 12)    (preamble 8 bytes, gap between frames 12 bytes)
padding                = max(0, 46 - packet size)
```

## Worked examples

**Padding.** An IP packet of 28 bytes needs `46 - 28 = 18` bytes of padding. The frame has the smallest size of 64 bytes.

**Best case.** A full frame carries 1500 bytes in `1500 + 38 = 1538` bytes on the wire, which is 97.5%.

**Bit stuffing.** The data 011111101111110 becomes 01111101011111010, because a 0 is inserted after each group of five 1s.

```python
"""Bit stuffing, padding and the special bits of MAC addresses."""


def stuff_bits(bits):
    """Insert a 0 after every five consecutive 1s."""
    return bits.replace("11111", "111110")


def remove_stuffing(bits):
    """Undo stuff_bits."""
    return bits.replace("111110", "11111")


def frame_size(packet_bytes):
    """Return the size of an Ethernet frame without preamble."""
    return max(packet_bytes, 46) + 18


def address_kind(address):
    """Return broadcast, multicast or unicast for a MAC address."""
    if address.lower() == "ff:ff:ff:ff:ff:ff":
        return "broadcast"
    return "multicast" if int(address[:2], 16) & 1 else "unicast"


data = "011111101111110"
assert stuff_bits(data) == "01111101011111010"
assert remove_stuffing(stuff_bits(data)) == data
assert [frame_size(n) for n in (28, 46, 1500)] == [64, 64, 1518]
assert [address_kind(a) for a in ("3c:52:82:0a:1b:2c", "01:00:5e:00:00:01", "ff:ff:ff:ff:ff:ff")] == ["unicast", "multicast", "broadcast"]
```

## Shortcuts

- 64 = 46 + 18 and 1518 = 1500 + 18.
- Multicast if the second hexadecimal digit of the address is odd.

## Traps

- The preamble is not part of the 64 or 1518 bytes.
- The minimum refers to the frame. The smallest data field is 46 bytes.
- A stuffed 0 is inserted after five 1s even if the next data bit is 0 anyway.
- Ethernet has no acknowledgements. TCP repeats lost data.

## Revision sheet

- header 14 bytes, trailer 4 bytes
- frame 64 to 1518 bytes, data 46 to 1500 bytes
- MAC address 48 bits, IPv4 32 bits, IPv6 128 bits
- broadcast = ff:ff:ff:ff:ff:ff
- type 0x0800 IPv4, 0x0806 ARP, 0x86DD IPv6, 0x8100 VLAN tag
- bit stuffing: a 0 after five 1s; flag 01111110
- unreliable and connectionless

## Connections

The minimum frame size follows from collision detection in [medium-access-control](medium-access-control.md). The check sequence is the CRC of [error-detection](error-detection.md).

## Sources

The sizes are recomputed by the program above.
