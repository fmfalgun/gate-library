---
slug: sliding-window-protocols
kind: topic
title: Stop-and-wait, Go-Back-N and selective repeat
summary: A sender may have up to a window of unacknowledged frames on the way; the window size decides both the efficiency and the sequence numbers needed.
syllabus:
- cs:computer-networks/tcp-flow-control-and-congestion-control-socket-api
prerequisites:
- network-performance-metrics
- error-detection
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

Automatic repeat request (ARQ) makes an unreliable link reliable with sequence numbers, acknowledgements and timers. Stop-and-wait sends one frame at a time. Go-Back-N and selective repeat send several frames before the first acknowledgement returns.

## Intuition

Stop-and-wait is like sending one parcel and waiting for the receipt before you pack the next one. On a long road that wastes nearly all the time. A window lets you send more parcels while the first receipt is still on its way.

## Definitions and theorems

| Property | Stop-and-wait | Go-Back-N | Selective repeat |
| --- | --- | --- | --- |
| Sender window | 1 | `N` | `N` |
| Receiver window | 1 | 1 | `N` |
| Sequence numbers needed | 2 | `N + 1` | `2N` |
| Largest window with `m` bits | 1 | `2^m - 1` | `2^(m-1)` |
| Acknowledgement | single | cumulative | individual |
| After a loss | repeat the frame | repeat the lost frame and all after it | repeat only the lost frame |
| Buffer at the receiver | none | none | yes |

- **Cumulative acknowledgement:** "everything before number `n` has arrived".
- **Piggybacking:** the acknowledgement travels inside a data frame of the other direction.
- **Why `2N` for selective repeat?** If all acknowledgements are lost, the old window is repeated. Its numbers must not overlap with the new window, or old frames would be taken for new ones.

### Industry and security view

- TCP is a mixture: cumulative acknowledgements like Go-Back-N, a buffer at the receiver, and selective acknowledgements (SACK) as an option.
- Predictable sequence numbers let attackers insert false data into a connection. TCP therefore starts at a random number.
- An attacker who sends acknowledgements for data that has not arrived yet can make a server send too fast.

## Formulas

With `a = Tp / Tt` and no errors:

```text
η_stop-and-wait = 1 / (1 + 2a)
η_window = min(1, N / (1 + 2a))
```

With frame loss probability `p`, stop-and-wait gives `(1-p) / (1+2a)`. For a large enough window, selective repeat gives `1 - p` and Go-Back-N `(1-p) / (1 - p + Np)`.

Window needed for full use of the link: `N ≥ 1 + 2a`. Bits for the sequence number: `ceil(log2(N+1))` for Go-Back-N and `ceil(log2(2N))` for selective repeat.

## Worked examples

A link has 1 Mbps and 4.5 ms propagation delay. Frames have 1000 bits, and acknowledgements are negligible.

- `Tt = 1` ms, so `a = 4.5` and `1 + 2a = 10`.
- Stop-and-wait uses `1/10 = 10%` of the link.
- A window of 7 uses 70%. A window of 10 or more uses 100%.
- For `N = 10`, Go-Back-N needs 11 numbers (4 bits) and selective repeat needs 20 (5 bits).

**Repeated frames.** 10 frames are sent with window 4, and every 5th transmission is lost. Go-Back-N transmits: 1, 2, 3, 4, **5**, 6, 7, 8, 5, **6**, 7, 8, 9, 6, **7**, 8, 9, 10, 7, **8**, 9, 10, 8, 9, **10**, 10. That is 26 transmissions. The program below confirms it.

```python
"""Counts transmissions of Go-Back-N and selective repeat when every k-th transmission is lost."""
from collections import deque
from math import ceil, log2


def go_back_n_transmissions(frames, window, lost_every):
    """Return the number of transmissions; a lost frame makes the sender repeat it and all later ones."""
    sent, base, following = 0, 1, 1
    first_lost = None
    while base <= frames:
        while following < base + window and following <= frames:
            sent += 1
            if sent % lost_every == 0 and first_lost is None:
                first_lost = following
            following += 1
            if first_lost is None or base < first_lost:
                base += 1  # the oldest frame is acknowledged and the window slides
        if first_lost is not None:
            following, first_lost = first_lost, None
    return sent


def selective_repeat_transmissions(frames, lost_every):
    """Return the number of transmissions when only lost frames are repeated."""
    waiting, sent = deque(range(frames)), 0
    while waiting:
        frame = waiting.popleft()
        sent += 1
        if sent % lost_every == 0:
            waiting.append(frame)
    return sent


def utilisation(window, transmission, propagation):
    """Return the share of the time in which the link carries data."""
    return min(1, window / (1 + 2 * propagation / transmission))


assert go_back_n_transmissions(10, 4, 5) == 26
assert selective_repeat_transmissions(10, 5) == 12
assert [round(utilisation(n, 1, 4.5), 2) for n in (1, 7, 10, 20)] == [0.1, 0.7, 1, 1]
assert (ceil(log2(10 + 1)), ceil(log2(2 * 10))) == (4, 5)
```

## Shortcuts

- "Window for maximum use" means `1 + 2a`, rounded up.
- Throughput = utilisation × bandwidth.
- With `m` bits: Go-Back-N `2^m - 1`, selective repeat half of `2^m`.

## Traps

- If the acknowledgement has a real size, add its transmission time: cycle `= Tt + 2Tp + T_ack`.
- In Go-Back-N the receiver throws away frames that arrive out of order, even if they are undamaged.
- Sequence number **bits** and the **count** of sequence numbers are different things.
- Round the number of bits up, never down.

## Revision sheet

- a = Tp/Tt
- stop-and-wait = 1/(1 + 2a); window = N/(1 + 2a), at most 1
- GBN: receiver window 1, numbers >= N + 1, cumulative acknowledgements
- SR: receiver window N, numbers >= 2N, individual acknowledgements
- m bits: GBN 2^m - 1, SR 2^(m-1)
- general rule: sender window + receiver window <= count of sequence numbers
- window for 100%: N >= 1 + 2a

## Connections

The ratio `a` comes from [network-performance-metrics](network-performance-metrics.md). Lost frames are recognised with [error-detection](error-detection.md).

## Sources

The transmission counts are checked by the simulation above.
