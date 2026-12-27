---
slug: tcp-connections
kind: topic
title: 'TCP: header, handshake and closing'
summary: TCP turns unreliable packets into a reliable, ordered stream of bytes, using sequence numbers and a three-way handshake.
syllabus:
- cs:computer-networks/tcp-flow-control-and-congestion-control-socket-api
prerequisites:
- udp
- sliding-window-protocols
sources:
- label: RFC 9293
  url: https://www.rfc-editor.org/rfc/rfc9293
- label: RFC 4987
  url: https://www.rfc-editor.org/rfc/rfc4987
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

TCP connects two processes with a reliable stream in both directions. Both sides first agree on their starting sequence numbers (three-way handshake). Every byte is numbered and acknowledged. Each direction is closed separately.

## Intuition

A phone call begins like this: "Can you hear me?" "Yes, can you hear me?" "Yes." After these three sentences, both sides know that both directions work. Two sentences would not be enough.

## Definitions and theorems

| Header field | Bits | Meaning |
| --- | --- | --- |
| Ports | 16 + 16 | sender and receiver process |
| Sequence number | 32 | number of the first data byte in the segment |
| Acknowledgement number | 32 | number of the **next byte expected** |
| Header length | 4 | in units of 4 bytes; 20 to 60 bytes |
| Flags | 8 | SYN, ACK, FIN, RST, PSH, URG, ECE, CWR |
| Window | 16 | free space at the receiver |
| Checksum, urgent pointer | 16 + 16 | the checksum covers header, data and pseudo-header |

**Opening:**

1. Client: SYN, seq = x
2. Server: SYN + ACK, seq = y, ack = x + 1
3. Client: ACK, seq = x + 1, ack = y + 1

**Closing:** each side sends FIN and gets an ACK, so usually four segments. The side that closes first stays in **TIME_WAIT** for twice the maximum segment lifetime. This catches a lost last ACK and old segments.

- SYN and FIN each use up **one** sequence number. A pure ACK uses none.
- **RST** ends a connection at once, for example when nobody listens on the port.
- **Repetition:** after a timeout, or after three duplicate acknowledgements.
- A connection is identified by four values: both addresses and both ports. So one server port can serve many clients.

### Industry and security view

- **SYN flood:** many SYNs without the third step fill the server's table of half-open connections. **SYN cookies** store the state in the sequence number of the answer, so no memory is needed. A larger queue and filters help too.
- **Session hijacking:** whoever guesses the sequence numbers can insert data. Random starting numbers make this hard, and TLS makes it useless.
- **Port scanning** reads the answers: SYN + ACK means open, RST closed, and silence filtered.
- `ss -tan` lists connections and their states. Many in CLOSE_WAIT mean that the local program forgets to close its sockets.

## Formulas

```text
ack number      = sequence number + data bytes (+ 1 for SYN or FIN)
estimated RTT   = (1 - α) × old estimate + α × sample              α = 1/8
deviation       = (1 - β) × old deviation + β × |sample - estimate|  β = 1/4
timeout         = estimated RTT + 4 × deviation
wrap-around time = 2^32 bytes / speed in bytes per second
```

## Worked examples

**Numbers.** The client starts with 1000 and the server with 5000. The client sends 300 bytes after the handshake. They have the sequence numbers 1001 to 1300, and the server answers with ack = 1301.

**Timeout.** Estimate 100 ms, deviation 10 ms, new sample 140 ms. The new deviation is `0.75 × 10 + 0.25 × 40 = 17.5`, and the new estimate is `0.875 × 100 + 0.125 × 140 = 105`. The timeout is `105 + 70 = 175` ms.

**Wrap-around.** At 1 Gbps, 2³² bytes last `4294967296 × 8 / 10⁹ = 34.4` seconds. Fast connections therefore add time stamps.

```python
"""Checks the timeout calculation and follows sequence numbers through a connection."""


def next_timeout(estimate, deviation, sample):
    """Return (estimate, deviation, timeout) after a new RTT sample, all in milliseconds."""
    deviation = 0.75 * deviation + 0.25 * abs(sample - estimate)
    estimate = 0.875 * estimate + 0.125 * sample
    return estimate, deviation, estimate + 4 * deviation


def expected_ack(sequence, data_bytes, flags=()):
    """Return the acknowledgement number that confirms a segment."""
    return (sequence + data_bytes + len({"SYN", "FIN"} & set(flags))) % 2**32


assert next_timeout(100, 10, 140) == (105, 17.5, 175)
assert expected_ack(1000, 0, ["SYN"]) == 1001
assert expected_ack(1001, 300) == 1301
assert expected_ack(2**32 - 1, 1) == 0  # numbers start again at 0
assert round(2**32 * 8 / 1e9, 1) == 34.4
```

## Shortcuts

- The acknowledgement number always names the byte that is **missing next**.
- Compute the deviation first with the old estimate, then the estimate.

## Traps

- Sequence numbers count bytes, not segments.
- The third step of the handshake may already carry data. The first normally does not.
- TIME_WAIT is on the side that closes **first**.
- After a repetition, the sample is ambiguous and is not used (Karn's rule).
- TCP does not keep message borders: two sends can arrive in one receive.

## Revision sheet

- header 20 to 60 bytes
- SYN; SYN + ACK; ACK
- FIN, ACK, FIN, ACK; TIME_WAIT = 2 × MSL
- SYN and FIN count as one byte each
- ack = next expected byte
- timeout = estimate + 4 × deviation
- α = 1/8, β = 1/4
- three duplicate ACKs mean fast retransmit
- connection = 4 values: two addresses, two ports

## Connections

How fast TCP may send is explained in [tcp-congestion-control](tcp-congestion-control.md). The programming side is [socket-programming](socket-programming.md).

## Sources

RFC 9293 defines TCP, and RFC 4987 describes SYN floods and their defences.
