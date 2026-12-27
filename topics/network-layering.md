---
slug: network-layering
kind: topic
title: 'Network layering: OSI and TCP/IP'
summary: Layers split networking into small jobs with clear interfaces; each one adds its own header and talks to the same layer on the other side.
syllabus:
- cs:computer-networks/principles-of-layering
sources:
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

A network is built in layers. Each layer offers a service to the layer above and uses only the layer below. The OSI model has 7 layers and is used for teaching. The TCP/IP model has 4 or 5 and is what the Internet runs.

## Intuition

Think of a letter. You write the text, put it into an envelope with an address, and the post office puts the envelope into a sack for a certain truck. The truck driver never reads the letter. In the same way, a router reads the IP header but does not need to understand the web page inside.

## Definitions and theorems

| OSI layer | Job | Unit | Address | Examples |
| --- | --- | --- | --- | --- |
| 7 Application | meaning for programs | message | name, URL | HTTP, DNS, SMTP |
| 6 Presentation | format, encryption, compression | message | none | character sets, TLS (roughly) |
| 5 Session | dialogue between programs | message | none | RPC sessions |
| 4 Transport | process to process | segment (TCP), datagram (UDP) | port | TCP, UDP |
| 3 Network | host to host over many networks | packet | IP address | IP, ICMP, routing |
| 2 Data link | node to node over one link | frame | MAC address | Ethernet, Wi-Fi |
| 1 Physical | bits as signals | bit | none | cables, radio, fibre |

- **TCP/IP model:** Application (OSI 5 to 7), Transport, Internet, Link (OSI 1 and 2).
- **Encapsulation:** each layer puts its header in front of the data it receives from above. The data link layer usually adds a trailer too.
- **Service** is what a layer offers upwards, **interface** is how it is called, and **protocol** is the set of rules between equal layers on two machines.
- **End-to-end principle:** put functions such as reliability into the end systems, unless the network can do them better.

### Which device works where

| Device | Highest layer it reads |
| --- | --- |
| Repeater, hub | 1 |
| Bridge, switch | 2 |
| Router | 3 |
| Classic firewall | 4 |
| Proxy, application gateway | 7 |

### Security view

Every layer has its own attacks and defences, so protection is needed in several places (defence in depth).

| Layer | Typical attack | Typical defence |
| --- | --- | --- |
| 7 | injection, phishing | input checks, application firewall |
| 4 | SYN flood, port scan | SYN cookies, firewall |
| 3 | IP spoofing | source address filtering, IPsec |
| 2 | ARP spoofing, MAC flooding | dynamic ARP inspection, port security |
| 1 | cable tapping, jamming | physical access control, encryption above |

## Formulas

With message size `M` and total header size `H`:

```text
efficiency = M / (M + H)
```

With `n` layers that each add `h` bytes, the share of headers is `nh / (M + nh)`.

## Worked examples

**Overhead.** A 1000-byte message is sent over TCP (20 bytes), IP (20) and Ethernet (14 header + 4 trailer). The frame has `1000 + 20 + 20 + 18 = 1058` bytes, so the efficiency is `1000/1058 = 94.5%`. For a 1-byte message it is only `1/59 = 1.7%`, before Ethernet's padding to 64 bytes makes it even worse.

**Which header changes on the way?** On a path host, router, router, host, the frame header is replaced on every link (3 times). The IP addresses stay the same (without NAT), and only fields such as TTL change. The TCP header is not touched.

### Encapsulation in code

```python
"""Wraps a message in simplified headers and unwraps it again."""
import struct


def add_udp_header(message, source_port, target_port):
    """Return message with an 8-byte UDP header (checksum 0 means unused in IPv4)."""
    return struct.pack("!HHHH", source_port, target_port, 8 + len(message), 0) + message


def read_udp_header(datagram):
    """Return (source port, target port, message) of a UDP datagram."""
    source_port, target_port, length, _ = struct.unpack("!HHHH", datagram[:8])
    return source_port, target_port, datagram[8:length]


datagram = add_udp_header(b"hello", 50000, 53)
assert datagram[:4].hex() == "c3500035"  # network byte order: the high byte first
assert read_udp_header(datagram + b"\x00\x00") == (50000, 53, b"hello")  # padding is ignored
```

## Shortcuts

- From top to bottom: "All People Seem To Need Data Processing".
- Port means layer 4, IP address layer 3, MAC address layer 2.
- Host to host is the network layer. Process to process is the transport layer. Hop to hop is the data link layer.

## Traps

- A router works on layers 1 to 3, not only on layer 3.
- TLS does not fit the OSI model exactly: it runs above TCP and below HTTP.
- ARP links layers 2 and 3. ICMP travels inside IP but belongs to the network layer.
- Error control exists in the data link layer (one link) and in the transport layer (end to end). One does not replace the other.

## Revision sheet

- OSI: Physical, Data link, Network, Transport, Session, Presentation, Application
- TCP/IP: Link, Internet, Transport, Application
- units: bit, frame, packet, segment, message
- addresses: MAC (hop), IP (host), port (process)
- switch = layer 2, router = layer 3
- MAC addresses change on every hop, IP addresses do not (without NAT)
- efficiency = data / (data + headers)

## Connections

The cost of headers and hops is calculated in [network-performance-metrics](network-performance-metrics.md).

## Sources

RFC 1122 describes the layers of Internet hosts.
