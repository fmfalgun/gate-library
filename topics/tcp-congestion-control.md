---
slug: tcp-congestion-control
kind: topic
title: TCP flow control and congestion control
summary: Flow control protects the receiver and congestion control the network; the sender obeys the smaller of the two windows.
syllabus:
- cs:computer-networks/tcp-flow-control-and-congestion-control-socket-api
prerequisites:
- tcp-connections
sources:
- label: RFC 5681
  url: https://www.rfc-editor.org/rfc/rfc5681
- label: RFC 9438
  url: https://www.rfc-editor.org/rfc/rfc9438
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

The receiver announces how much space it has left (receive window). The sender estimates by itself how much the network can take (congestion window). It may have at most the smaller of both on its way. The congestion window grows until loss shows that the network is full, and then shrinks.

## Intuition

Flow control: do not pour faster than the glass can take. Congestion control: do not drive onto a road that is already jammed. The glass tells you its size, but the road does not, so you have to try carefully.

## Definitions and theorems

| Phase | When | Growth per round trip |
| --- | --- | --- |
| Slow start | window below the threshold | doubles |
| Congestion avoidance | window at or above the threshold | + 1 segment |

| Event | TCP Tahoe | TCP Reno |
| --- | --- | --- |
| Timeout | threshold = window / 2, window = 1 | the same |
| 3 duplicate ACKs | threshold = window / 2, window = 1 | threshold = window / 2, window = threshold (fast recovery) |

- **AIMD:** additive increase, multiplicative decrease. This leads to a fair division between similar connections.
- **Zero window:** the receiver is full. The sender then sends small probes until space is free.
- **Silly window syndrome:** many tiny segments. **Nagle's algorithm** at the sender and delayed acknowledgements at the receiver prevent it.
- **CUBIC**, the default in Linux, grows with a cubic function of time and suits fast long links. **BBR** measures bandwidth and delay instead of waiting for loss.

### Industry and security view

- A long, fast path needs large windows. Check window scaling if a transfer is much slower than the line.
- For small messages in quick exchange, switch Nagle's algorithm off (`TCP_NODELAY`).
- A sender that ignores the rules takes capacity from everybody. Networks use fair queueing against this.
- **Slow attacks** such as Slowloris announce tiny windows or send very slowly to occupy a server's connections. Defences are time limits, minimum rates and a proxy in front.

## Formulas

```text
allowed data on the way = min(receive window, congestion window)
throughput ≈ window / RTT
Reno with loss rate p : throughput ≈ 1.22 × MSS / (RTT × sqrt(p))
sawtooth between W/2 and W : average window = 0.75 W
```

## Worked examples

The threshold is 8 segments, and the window starts at 1. A timeout happens when the window is 12.

| Round | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Window | 1 | 2 | 4 | 8 | 9 | 10 | 11 | 12 | 1 | 2 | 4 | 6 | 7 |

After the timeout, the threshold is 12 / 2 = 6. In round 12 the window would double to 8, but it stops at the threshold 6 and then grows by 1.

With three duplicate ACKs instead, Reno would continue with 6, 7, 8 and so on.

```python
"""Simulates the congestion window of TCP Reno, counted in segments per round trip."""


def reno_windows(threshold, events, rounds):
    """Return the window of each round; events maps a round to "timeout" or "duplicates"."""
    window, windows = 1, []
    for current in range(1, rounds + 1):
        windows.append(window)
        event = events.get(current)
        if event:
            threshold = max(window // 2, 2)
            window = 1 if event == "timeout" else threshold
        elif window < threshold:
            window = min(2 * window, threshold)
        else:
            window += 1
    return windows


assert reno_windows(8, {8: "timeout"}, 13) == [1, 2, 4, 8, 9, 10, 11, 12, 1, 2, 4, 6, 7]
assert reno_windows(8, {8: "duplicates"}, 11) == [1, 2, 4, 8, 9, 10, 11, 12, 6, 7, 8]
```

## Shortcuts

- Slow start reaches a window of `2^k` after `k` round trips.
- From W/2 back to W in congestion avoidance takes W/2 round trips.

## Traps

- "Slow start" grows exponentially. Only its beginning is slow.
- The threshold becomes half of the **current window**, not half of the old threshold.
- Check whether the question means Tahoe or Reno.
- Flow control is between the two ends. Congestion control concerns the network between them.
- Check whether windows are counted in bytes or in segments.

## Revision sheet

- send at most min(receive window, congestion window)
- slow start: double; congestion avoidance: + 1 per RTT
- timeout: threshold = W/2, window = 1
- 3 duplicates in Reno: threshold = window = W/2
- Tahoe always goes back to 1
- AIMD is fair
- average of the sawtooth = 0.75 W
- Nagle and delayed ACK against tiny segments

## Connections

The window idea comes from [sliding-window-protocols](sliding-window-protocols.md), and the limit window / RTT from [network-performance-metrics](network-performance-metrics.md).

## Sources

RFC 5681 defines slow start, congestion avoidance and fast recovery. RFC 9438 describes CUBIC.
