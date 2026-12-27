---
slug: network-performance-metrics
kind: topic
title: Delay, throughput and bandwidth-delay product
summary: Total delay is transmission, propagation, processing and queueing delay; throughput is limited by the slowest link and by the window.
syllabus:
- cs:computer-networks/basics-of-switching-circuit-packet-and-virtual-circuit-and-performance-metrics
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

Four delays add up on every hop: processing, queueing, transmission and propagation. Bandwidth is the rate at which a link accepts bits. Throughput is what really arrives per second. The bandwidth-delay product tells how much data is on its way.

## Intuition

Picture a motorway with a toll station. The time to get all cars of a convoy through the toll station is the **transmission delay**: more lanes help. The time to drive to the next town is the **propagation delay**: more lanes do not help, only a shorter road does.

## Definitions and theorems

- **Transmission delay** `Tt = L/R`: time to push all `L` bits onto a link of rate `R`.
- **Propagation delay** `Tp = D/v`: time for one bit to travel the distance `D` at speed `v` (about `2 × 10⁸` m/s in cable and fibre).
- **Queueing delay:** waiting for earlier packets. It grows quickly when the load comes close to the capacity.
- **Processing delay:** checking and looking up, usually microseconds.
- **Round-trip time (RTT):** time until an answer can be back, at least `2Tp`.
- **Jitter:** variation of the delay. It matters for calls and games.
- **Bandwidth-delay product (BDP):** `R × RTT`, the bits that fit "into the pipe" before the first answer.

### Industry and security view

- For small web requests the RTT dominates, not the bandwidth. That is why companies place servers near the users (CDN) and avoid extra round trips.
- **Bufferbloat:** very large queues in routers cause seconds of delay without any loss. Active queue management, such as CoDel, keeps queues short.
- Tools: `ping` for RTT, `traceroute` for the path, `iperf3` for throughput, `mtr` for loss per hop.
- Security teams record normal traffic levels. A sudden rise can mean denial of service, and unusual outgoing volume can mean stolen data.

## Formulas

```text
T_hop = T_proc + T_queue + L / R + D / v
```

```text
a = Tp / Tt
BDP = R × RTT
```

```text
throughput ≤ min(R_slowest-link, window / RTT)
```

Traffic intensity is `ρ = λ L / R`. In the simple M/M/1 queue model, the average time in the system is `1 / (µ - λ)`.

## Worked examples

**Delays.** A 1500-byte packet goes over 2000 km of fibre at 100 Mbps. `Tt = 12000 / 10⁸ = 0.12` ms and `Tp = 2 × 10⁶ / 2 × 10⁸ = 10` ms. A faster link would hardly help.

**Window limit.** With a 64 KB window (65,536 bytes) and an RTT of 100 ms, at most `65536 × 8 / 0.1 = 5.24` Mbps are possible, even on a 1 Gbps link. This is why TCP has window scaling.

**Pipe size.** 1 Gbps with an RTT of 100 ms holds `10⁹ × 0.1 = 10⁸` bits, that is 12.5 MB.

```python
"""Computes the numbers of the worked examples."""


def hop_delay(bits, rate, metres, speed=2e8):
    """Return transmission plus propagation delay in seconds."""
    return bits / rate + metres / speed


def largest_throughput(link_rates, window_bytes, round_trip):
    """Return the limit in bits per second set by the slowest link or by the window."""
    return min(min(link_rates), window_bytes * 8 / round_trip)


assert round(hop_delay(1500 * 8, 100e6, 2_000_000) * 1000, 2) == 10.12
assert round(largest_throughput([1e9, 1e10], 65536, 0.1) / 1e6, 2) == 5.24
assert 1e9 * 0.1 / 8 == 12.5e6
```

## Shortcuts

- 1 bit at 1 Mbps takes 1 µs, at 1 Gbps 1 ns.
- Cable: 200 m per microsecond, or 5 µs per kilometre.
- Bits divided by Mbps gives microseconds.

## Traps

- Rates use powers of ten (1 Mbps = `10⁶` bit/s), while memory sizes often use powers of two (1 KB = 1024 bytes). Follow the question's wording.
- Bytes and bits: multiply by 8.
- Transmission delay does not depend on the distance, and propagation delay does not depend on the packet size.
- Some books define the BDP with the one-way delay. Read the question carefully.

## Revision sheet

- Tt = L/R, Tp = D/v
- total = processing + queueing + Tt + Tp, for each hop
- RTT >= 2 * Tp
- a = Tp/Tt
- BDP = rate * RTT
- throughput <= window / RTT and <= slowest link
- speed in cable is about 2 * 10^8 m/s
- load close to 100% means very long queues

## Connections

Delays over several hops are combined in [switching-techniques](switching-techniques.md), and the ratio `a` decides the efficiency in [sliding-window-protocols](sliding-window-protocols.md).

## Sources

The numbers of the examples are recomputed by the program above.
