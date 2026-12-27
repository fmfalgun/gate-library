---
slug: medium-access-control
kind: topic
title: 'Medium access control: ALOHA, CSMA/CD and CSMA/CA'
summary: 'Rules that decide who may send on a shared medium: by chance (ALOHA, CSMA), by turns (polling, token) or by fixed shares (TDMA, FDMA).'
syllabus:
- cs:computer-networks/data-link-layer-error-detection-medium-access-control-ethernet
prerequisites:
- network-performance-metrics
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

When several stations share one medium, two that send at once destroy each other's frames. Medium access control (MAC) prevents this or limits the damage. ALOHA sends without listening, CSMA listens first, CSMA/CD also stops on a collision, and CSMA/CA tries to avoid collisions on radio.

## Intuition

It is a conversation in a dark room. ALOHA: talk whenever you like. CSMA: wait until nobody is talking. Collision detection: stop as soon as you notice that somebody else started too, then wait for a random time.

## Definitions and theorems

| Family | Examples | Good when |
| --- | --- | --- |
| Fixed shares | TDMA, FDMA, CDMA | every station sends all the time |
| By chance | ALOHA, CSMA, CSMA/CD, CSMA/CA | traffic is light and bursty |
| By turns | polling, token passing | load is high and delay must be limited |

- **Pure ALOHA:** send at any time. The vulnerable time is `2Tt`.
- **Slotted ALOHA:** send only at the start of a slot. The vulnerable time is `Tt`.
- **1-persistent CSMA:** when the medium becomes free, send at once. **Non-persistent:** wait a random time and look again. **p-persistent:** send with probability `p` in each slot.
- **CSMA/CD** (old Ethernet): keep listening while sending. A frame must last at least `2Tp`, so that the sender is still sending when the news of a collision arrives.
- **Binary exponential backoff:** after collision number `n`, wait `k` slots with `k` chosen from `0` to `2^(min(n,10)) - 1`. Give up after 16 attempts.
- **CSMA/CA** (Wi-Fi): a radio cannot hear collisions while it sends. So it waits a random time first and expects an acknowledgement for each frame.
- **Hidden station:** A and C cannot hear each other, but both reach B. **RTS/CTS** solves this: B announces to everybody who may send.

### Industry and security view

- Modern Ethernet with switches is **full duplex**. Each cable has only two ends, so there are no collisions and CSMA/CD is not used.
- Wi-Fi 6 adds OFDMA, where the access point hands out small shares of the channel.
- A shared medium lets every station listen to all frames, so encryption (WPA3) is essential on radio.
- **Jamming** or stations that ignore the waiting rules deny service to others. Defences are spectrum monitoring, changing the channel and cables for important systems.

## Formulas

With `G` attempts per frame time on average:

```text
S_pure = G e^(-2G) ≤ 1 / (2e) = 18.4%
S_slotted = G e^(-G) ≤ 1 / e = 36.8%
```

```text
CSMA/CD: L_min = 2 Tp R
η ≈ 1 / (1 + 6.44a)
a = Tp / Tt
```

With `n` stations that each send in a slot with probability `p`, one succeeds with probability `n p (1-p)^(n-1)`. This is largest for `p = 1/n`.

## Worked examples

**Minimum frame.** A CSMA/CD network has 2500 m of cable, 10 Mbps and a signal speed of `2 × 10⁸` m/s. `Tp = 12.5` µs, so `L_min = 2 × 12.5 µ s × 10` Mbps `= 250` bits. Real Ethernet uses 512 bits (64 bytes), because repeaters add delay.

**Slotted ALOHA.** 1000 attempts per second and slots of 1 ms give `G = 1`. `S = e⁻¹ = 0.368`, so about 368 frames per second succeed.

**Backoff.** A and B collide for the first time. Each picks 0 or 1. They collide again with probability `2/4 = 0.5`. After a second collision each picks from 0 to 3, so the probability falls to `4/16 = 0.25`.

```python
"""Checks the ALOHA formula by simulation, plus the minimum frame and the backoff example."""
import random
from math import exp


def slotted_aloha_throughput(stations, chance, slots, seed=1):
    """Return the share of slots in which exactly one station sends."""
    generator = random.Random(seed)
    successes = sum(sum(generator.random() < chance for _ in range(stations)) == 1 for _ in range(slots))
    return successes / slots


def smallest_frame_bits(metres, rate, speed=2e8):
    """Return the shortest frame that still allows collision detection."""
    return 2 * metres / speed * rate


def chance_of_equal_backoff(collisions):
    """Return the probability that two stations choose the same waiting time."""
    return 1 / 2 ** min(collisions, 10)


assert abs(slotted_aloha_throughput(50, 1 / 50, 20_000) - exp(-1)) < 0.02
assert round(smallest_frame_bits(2500, 10e6)) == 250
assert [chance_of_equal_backoff(n) for n in (1, 2, 3)] == [0.5, 0.25, 0.125]
```

## Shortcuts

- Pure ALOHA is best at `G = 0.5`, slotted ALOHA at `G = 1`.
- Slotted is exactly twice as good as pure at the maximum.
- Ten times the bandwidth needs a frame ten times as long, or a cable one tenth as long.

## Traps

- `G` counts all attempts, including repeated ones. `S` counts only successes.
- Collision detection needs the **round trip** `2Tp`, not `Tp`.
- The maximum of pure ALOHA is 18.4%, not 36.8%.
- CSMA/CD does not use acknowledgements, while CSMA/CA does.
- In CSMA/CD exercises, the backoff range starts at 0.

## Revision sheet

- pure ALOHA: S = G e^(-2G), max 18.4% at G = 0.5
- slotted ALOHA: S = G e^(-G), max 36.8% at G = 1
- CSMA/CD: Tt >= 2 Tp, so L >= 2 Tp R
- CSMA/CD efficiency is about 1/(1 + 6.44a)
- backoff: k from 0 to 2^n - 1, n at most 10, 16 attempts
- Ethernet minimum frame: 64 bytes
- CSMA/CA: random wait, acknowledgement, optional RTS/CTS
- n stations: best p = 1/n

## Connections

The delays `Tt` and `Tp` are defined in [network-performance-metrics](network-performance-metrics.md).

## Sources

The ALOHA result is checked by the simulation above.
