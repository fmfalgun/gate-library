---
slug: packet-capture
kind: topic
title: Packet capture and troubleshooting
summary: Capture tools show what is really on the wire; a fixed order from the lowest layer upwards finds most faults quickly.
syllabus:
- net:network-engineering/packet-capture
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

With tcpdump and Wireshark, you see the real packets. Most problems are found faster with a plan: check the link, then addresses, routes, names, ports and finally the application.

## Intuition

A doctor does not start with surgery. They first check pulse and temperature. In a network, the pulse is the link and the temperature is a ping.

## Definitions and theorems

| Step | Question | Command |
| --- | --- | --- |
| 1 | Is the link up? | `ip link`, `ethtool eth0` |
| 2 | Is there an address? | `ip addr` |
| 3 | Is the gateway reachable? | `ip neigh`, `ping` |
| 4 | Is there a route? | `ip route get 8.8.8.8`, `traceroute` |
| 5 | Does the name work? | `dig example.com` |
| 6 | Is the port open? | `ss -tulpn`, `nc -vz host 443` |
| 7 | Does the program answer? | `curl -v`, logs |

- **Capture filter** (before recording): `tcpdump -i eth0 -n 'tcp port 443 and host 10.0.0.5'`
- **Display filter** (in Wireshark): `tcp.analysis.retransmission`, `dns.flags.rcode != 0`, `http.response.code >= 500`
- **Mirror port:** a switch copies the traffic of other ports to the capture machine.

### Industry and security view

- Read the pattern: SYN repeated without an answer means filtered or wrong route. RST means that nobody listens. Many repeated segments mean loss.
- Small packets work and large ones do not: think of the MTU.
- **Captures contain passwords, cookies and personal data.** Record only what you need, with permission, store it encrypted and delete it later.
- Flow records (NetFlow, IPFIX) keep only who talked to whom and how much. They are smaller and protect privacy better.

## Formulas

```text
size of a capture ≈ rate / 8 × time       (1 Gbps for 60 s = 7.5 GB)
start of the TCP header = 14 + 4 × IHL    (Ethernet without a VLAN tag)
```

## Worked examples

The bytes `45 00 00 28 00 01 00 00 40 06` start an IPv4 header: version 4, header length 5 × 4 = 20 bytes, total length 40, TTL 64 and protocol 6 (TCP).

```python
"""Reads the most important fields of an IPv4 packet with TCP."""
import ipaddress
import struct

FLAG_NAMES = ["FIN", "SYN", "RST", "PSH", "ACK"]


def describe(packet):
    """Return a one-line summary of an IPv4 packet that carries TCP."""
    header_length = (packet[0] & 0x0F) * 4
    source, target = (ipaddress.ip_address(packet[start:start + 4]) for start in (12, 16))
    source_port, target_port = struct.unpack("!HH", packet[header_length:header_length + 4])
    flags = [name for bit, name in enumerate(FLAG_NAMES) if packet[header_length + 13] >> bit & 1]
    return f"{source}:{source_port} > {target}:{target_port} {'+'.join(flags)} ttl {packet[8]}"


packet = bytes.fromhex("45000028000100004006" "0000" "0a000005" "c0000201" "c35001bb" "00000001" "00000000" "5002ffff" "00000000")
assert len(packet) == struct.unpack("!H", packet[2:4])[0] == 40
assert describe(packet) == "10.0.0.5:50000 > 192.0.2.1:443 SYN ttl 64"
```

## Shortcuts

- Work from the bottom up, or start in the middle with a ping and then go up or down.
- Change only one thing at a time.

## Traps

- A failed ping does not prove a failure, because ICMP may be blocked.
- Checksums of outgoing packets often look wrong, because the network card computes them later.
- On a switch port you see only your own traffic and broadcasts.

## Revision sheet

- link, address, gateway, route, name, port, program
- tcpdump = capture, Wireshark = analysis
- SYN without answer: filtered; RST: closed
- large packets fail: MTU
- captures are sensitive data

## Connections

The fields are explained in [ip-fragmentation](ip-fragmentation.md) and [tcp-connections](tcp-connections.md).

## Sources

The packet is taken apart by the program above.
