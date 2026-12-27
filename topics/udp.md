---
slug: udp
kind: topic
title: UDP and the difference from TCP
summary: 'UDP adds only ports and a checksum to IP: no connection, no order and no repetition, but also no waiting.'
syllabus:
- cs:computer-networks/tcp-flow-control-and-congestion-control-socket-api
prerequisites:
- network-layering
sources:
- label: RFC 768
  url: https://www.rfc-editor.org/rfc/rfc768
- label: RFC 1122
  url: https://www.rfc-editor.org/rfc/rfc1122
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

The User Datagram Protocol sends single messages from one process to another. It has an 8-byte header, no connection and no guarantee. Programs that need speed more than completeness use it, or build their own rules on top.

## Intuition

UDP is a postcard: write it, send it, done. TCP is a phone call: dial, make sure that the other side hears you, talk in order, and say goodbye.

## Definitions and theorems

| Header field | Bytes |
| --- | --- |
| Source port | 2 |
| Destination port | 2 |
| Length (header and data) | 2 |
| Checksum | 2 |

| Property | UDP | TCP |
| --- | --- | --- |
| Connection | none | three-way handshake |
| Header | 8 bytes | 20 to 60 bytes |
| Unit | separate messages | stream of bytes |
| Order and repetition | no | yes |
| Flow and congestion control | no | yes |
| Broadcast and multicast | possible | impossible |
| Used by | DNS, DHCP, calls, games, QUIC | web, email, SSH, file transfer |

- **Multiplexing:** ports tell the processes of a host apart. Ports 0 to 1023 are well known, 1024 to 49151 registered, and the rest temporary.
- The checksum also covers a **pseudo-header** with both IP addresses. It is optional in IPv4 and required in IPv6.

### Industry and security view

- The source address of a UDP packet is easy to fake, because there is no handshake.
- **Amplification attack:** small questions with the false address of a victim cause large answers to it. DNS, NTP and memcached servers were misused in this way. Defences: do not offer such services to the whole Internet, limit the answer rate, and filter false source addresses at the provider.
- A well-behaved UDP program limits its own sending rate.

## Formulas

```text
UDP length = 8 + data bytes
largest data in IPv4 = 65535 - 20 - 8 = 65507 bytes
```

## Worked examples

A 512-byte DNS answer over Ethernet: 512 + 8 (UDP) + 20 (IP) + 18 (Ethernet) = 558 bytes, an efficiency of 91.8%.

```python
"""Shows that UDP keeps message borders and needs no connection."""
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as receiver, socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sender:
    receiver.bind(("127.0.0.1", 0))  # port 0: the system chooses a free port
    receiver.settimeout(5)
    for message in (b"first", b"second"):
        sender.sendto(message, receiver.getsockname())
    received = [receiver.recvfrom(2048)[0] for _ in range(2)]
assert received == [b"first", b"second"]  # two messages, never glued together
assert round(512 / (512 + 8 + 20 + 18) * 100, 1) == 91.8
```

## Shortcuts

- One question and one short answer: UDP. Large or important data: TCP.
- Smallest value of the length field: 8.

## Traps

- UDP does have a checksum. It detects errors, but does not repair them.
- "Unreliable" means "no guarantee", not "usually lost".
- The order can change on the way, even though it rarely does on one machine.
- DNS uses TCP as well, for long answers and zone transfers.

## Revision sheet

- header 8 bytes: two ports, length, checksum
- connectionless, message based
- pseudo-header in the checksum
- max data 65507 bytes in IPv4
- DNS 53, DHCP 67 and 68, NTP 123, SNMP 161
- supports broadcast and multicast

## Connections

The reliable alternative is described in [tcp-connections](tcp-connections.md).

## Sources

RFC 768 defines UDP, and RFC 1122 the duties of hosts.
