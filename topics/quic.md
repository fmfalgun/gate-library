---
slug: quic
kind: topic
title: 'QUIC: a modern transport over UDP'
summary: QUIC puts reliability, encryption and independent streams on top of UDP and saves round trips.
syllabus:
- net:network-engineering/modern-transport
prerequisites:
- tcp-connections
- tls-and-certificates
- udp
sources:
- label: RFC 9000
  url: https://www.rfc-editor.org/rfc/rfc9000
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

QUIC is a transport protocol in the application, built on UDP. It combines the TCP and TLS handshakes in one round trip. It has several independent streams, and a connection survives a change of network. HTTP/3 uses it.

## Intuition

TCP is a single-lane road: one broken-down car stops everybody behind it. QUIC has several lanes. A car that breaks down blocks only its own lane.

## Definitions and theorems

| Property | TCP + TLS 1.3 | QUIC |
| --- | --- | --- |
| Handshake | 2 RTT | 1 RTT, 0 when resuming |
| Encryption | only the content | also most of the header |
| Loss | blocks all streams | blocks only the affected stream |
| Identified by | addresses and ports | connection ID |
| Change from Wi-Fi to mobile | connection breaks | connection continues |
| Runs in | operating system | mostly the application |

- **Streams** have their own order and flow control. Packets contain parts of several streams.
- Packet numbers are never used twice. This makes RTT measurements clear.
- Congestion control is similar to TCP and can be exchanged easily.

### Industry and security view

- Allow **UDP 443**. Otherwise browsers fall back to HTTP/2 over TCP.
- Some networks slow down or block UDP, so always offer TCP as well.
- Listening devices see little of QUIC. Monitoring must move to the end points or to a proxy.
- **Against amplification:** before the client's address is confirmed, the server may send at most three times as much as it received.
- 0-RTT data can be repeated by an attacker. Allow it only for harmless requests.
- QUIC often needs more processor time per byte than TCP.

## Formulas

```text
first answer : TCP + TLS 1.3 = 3 RTT, QUIC = 2 RTT, QUIC with 0-RTT = 1 RTT
```

## Worked examples

With an RTT of 80 ms, the first answer needs 240 ms over TCP and TLS 1.3, 160 ms over QUIC and 80 ms with 0-RTT.

**Blocking.** Three streams send alternately, and packet 2 is lost. With TCP, everything after it waits. With QUIC, only stream B waits.

```python
"""Compares what an application can read after one lost packet."""


def readable_with_tcp(packets, lost):
    """Return the packets before the first gap: one common order for all streams."""
    return [stream for number, stream in enumerate(packets, start=1) if number < min(lost)]


def readable_with_quic(packets, lost):
    """Return all packets except those behind a gap in the same stream."""
    blocked, readable = set(), []
    for number, stream in enumerate(packets, start=1):
        if number in lost:
            blocked.add(stream)
        elif stream not in blocked:
            readable.append(stream)
    return readable


packets = list("ABCABC")
assert readable_with_tcp(packets, {2}) == ["A"]
assert readable_with_quic(packets, {2}) == ["A", "C", "A", "C"]
assert [round_trips * 80 for round_trips in (3, 2, 1)] == [240, 160, 80]
```

## Shortcuts

- QUIC = UDP + TLS 1.3 + streams + congestion control.

## Traps

- QUIC is reliable, although UDP is not.
- Within one stream, order still blocks.
- QUIC does not remove the time for DNS.

## Revision sheet

- over UDP, usually port 443
- 1 RTT, 0-RTT when resuming
- independent streams
- connection ID survives a new address
- always encrypted
- at most 3 times the data before the address is confirmed

## Connections

HTTP/3 builds on it, see [http2-and-http3](http2-and-http3.md).

## Sources

RFC 9000 defines QUIC version 1.
