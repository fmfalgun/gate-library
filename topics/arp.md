---
slug: arp
kind: topic
title: 'ARP: finding the MAC address for an IP address'
summary: ARP asks everybody in the local network "who has this IP address?" and stores the answer in a table.
syllabus:
- net:network-engineering/switching-and-wireless
prerequisites:
- ethernet
- ipv4-subnetting
sources:
- label: RFC 826
  url: https://www.rfc-editor.org/rfc/rfc826
- label: RFC 5227
  url: https://www.rfc-editor.org/rfc/rfc5227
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

IP works with IP addresses, but Ethernet needs MAC addresses. The Address Resolution Protocol (ARP) connects them. A host sends a question as a broadcast, and the host with this address answers directly.

## Intuition

In a waiting room, somebody calls: "Who is Mrs Rao?" Everybody hears it, and only Mrs Rao answers. Next time you go to her directly.

## Definitions and theorems

- **Request:** broadcast to ff:ff:ff:ff:ff:ff. **Reply:** unicast.
- **Cache:** entries expire after a short time, often within minutes.
- **Which address is asked for?** In the same subnet the one of the destination, otherwise the one of the **default gateway**.
- **Gratuitous ARP:** an unrequested announcement of the own address, for example after a failover.
- **Address conflict detection:** ask for the own address first. If somebody answers, it is taken.
- **Proxy ARP:** a router answers for hosts in another network.
- IPv6 uses neighbour discovery with ICMPv6 instead.

### Industry and security view

- Clusters move a shared address with gratuitous ARP. If the connection hangs after a failover, look at old ARP entries.
- ARP has no proof of identity. The attack and its defences are described under spoofing.
- `ip neigh` shows the table. `FAILED` means that nobody answered: wrong VLAN, wrong mask or host switched off.

## Formulas

```text
ARP message for IPv4 over Ethernet = 28 bytes  (frame with padding: 64 bytes)
MAC address to use = destination, if (own IP AND mask) = (destination AND mask), otherwise gateway
```

## Worked examples

Host 192.168.1.10/24 sends to 192.168.1.20: it asks for .20. It sends to 8.8.8.8: it asks for the gateway 192.168.1.1. The frame then has the MAC address of the gateway, but the packet still has the IP address 8.8.8.8.

```python
"""Decides whom to ask, and builds an ARP request."""
import ipaddress
import struct


def next_hop(interface, gateway, target):
    """Return the IP address whose MAC address is needed."""
    network = ipaddress.ip_interface(interface).network
    return target if ipaddress.ip_address(target) in network else gateway


def arp_request(sender_mac, sender_ip, target_ip):
    """Return the 28 bytes of a request: Ethernet, IPv4, sizes 6 and 4, operation 1."""
    return (struct.pack("!HHBBH", 1, 0x0800, 6, 4, 1) + bytes.fromhex(sender_mac.replace(":", ""))
            + ipaddress.ip_address(sender_ip).packed + bytes(6) + ipaddress.ip_address(target_ip).packed)


assert next_hop("192.168.1.10/24", "192.168.1.1", "192.168.1.20") == "192.168.1.20"
assert next_hop("192.168.1.10/24", "192.168.1.1", "8.8.8.8") == "192.168.1.1"
assert len(arp_request("3c:52:82:0a:1b:2c", "192.168.1.10", "192.168.1.20")) == 28
```

## Shortcuts

- Request to everybody, reply to one.
- Other network: always ask for the gateway.

## Traps

- ARP never crosses a router.
- On a path over k routers, up to k + 1 ARP exchanges happen, one per link.
- ARP finds MAC from IP. DNS finds IP from a name.

## Revision sheet

- IP to MAC, only in the local network
- request broadcast, reply unicast
- 28 bytes, type 0x0806
- remote destination: MAC of the gateway
- gratuitous ARP: announce yourself
- IPv6: neighbour discovery

## Connections

Attacks are described in [spoofing-and-mitm](spoofing-and-mitm.md).

## Sources

RFC 826 defines ARP, and RFC 5227 address conflict detection.
