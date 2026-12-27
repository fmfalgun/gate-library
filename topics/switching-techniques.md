---
slug: switching-techniques
kind: topic
title: Circuit, packet and virtual-circuit switching
summary: Circuit switching reserves a path, packet switching shares links packet by packet, and virtual circuits fix the path but usually share the links.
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

There are three ways to move data through a network of switches. Circuit switching reserves capacity for the whole call. Datagram packet switching sends each packet on its own. Virtual-circuit switching sets up a path first and then sends packets along it.

## Intuition

- **Circuit:** a railway track booked for one train. No waiting on the way, but empty track is wasted.
- **Datagram:** cars on a road. Each finds its own way, and there may be traffic jams.
- **Virtual circuit:** a bus line. The route is fixed, but the road is shared.

## Definitions and theorems

| Property | Circuit | Datagram | Virtual circuit |
| --- | --- | --- | --- |
| Set-up phase | yes | no | yes |
| Capacity reserved | yes | no | optional |
| Address in each packet | none needed | full destination address | short circuit number |
| Path of the packets | fixed | may differ | fixed |
| Order of arrival | kept | may change | kept |
| State in the switches | per call | only routing tables | per circuit |
| When a switch fails | call is lost | later packets go around | circuits through it are lost |
| Delay on the way | constant | varies (queues) | varies (queues) |
| Example | old telephone network | IP | MPLS, ATM, Frame Relay |

- **Store and forward:** a switch receives the whole packet before it sends the first bit on.
- **Cut-through:** a switch starts to forward as soon as it has read the destination address.
- **Statistical multiplexing:** many bursty users share a link, because they rarely all send at once.
- **FDM and TDM** divide a circuit-switched link by frequency or by time.

### Industry and security view

- The Internet uses datagrams. Providers often run **MPLS**, which works with labels like a virtual circuit, inside their own network.
- Shared links make packet networks cheap, but one sender can fill the queues of others. Rate limits, fair queueing and quality-of-service classes reduce this.
- Reserved circuits resist overload better, but the set-up phase can itself be flooded with requests.

## Formulas

For a message of `L` bits, `k` links of rate `R`, and propagation delay `d` per link:

- Circuit switching: `T = t_setup + L / R + k d`
- Store and forward with `N` packets of `P` bits each: `T = (N + k - 1)P / R + k d`

## Worked examples

A 40,000-bit file crosses 3 links of 1 Mbps. Ignore propagation and headers.

- **One message, store and forward:** `3 × 40 = 120` ms.
- **5 packets of 8,000 bits:** each takes 8 ms per link, so `(5 + 3 - 1) × 8 = 56` ms. Several links work at the same time (pipelining).
- **Circuit with 50 ms set-up:** `50 + 40 = 90` ms.

**Sharing.** A 1 Mbps link serves users who need 100 kbps but are active only 10% of the time. Circuit switching allows 10 users. With packet switching and 35 users, the chance that more than 10 are active at once is only about 0.0004.

```python
"""Checks the delay formula by simulation, and the sharing example."""
from math import comb


def store_and_forward_time(packets, links, time_per_packet):
    """Return the arrival time of the last packet when every switch stores whole packets."""
    link_free = [0] * links
    for _ in range(packets):
        ready = 0  # all packets wait at the sender from the start
        for link in range(links):
            ready = max(ready, link_free[link]) + time_per_packet
            link_free[link] = ready
    return link_free[-1]


def chance_of_overload(users, active_share, capacity):
    """Return the probability that more than capacity users are active at once."""
    return sum(comb(users, active) * active_share**active * (1 - active_share) ** (users - active)
               for active in range(capacity + 1, users + 1))


assert store_and_forward_time(5, 3, 8) == (5 + 3 - 1) * 8 == 56
assert store_and_forward_time(1, 3, 40) == 120
assert 0.0004 < chance_of_overload(35, 0.1, 10) < 0.0005
```

## Shortcuts

- Number of links = number of switches between the ends + 1.
- Very small packets have too much header, and very large ones lose the pipelining. The best size lies in between.

## Traps

- Count **links**, not routers, in the formula.
- A virtual circuit does not automatically reserve capacity.
- Packets of one virtual circuit arrive in order, but they can still be lost.
- In circuit switching there is no store-and-forward delay at the switches.

## Revision sheet

- circuit: set-up, reserved, constant delay, wasted when idle
- datagram: no set-up, full address, any path, any order
- virtual circuit: set-up, circuit number, fixed path, in order
- store and forward: T = (N + k - 1) * P/R + k * d
- circuit: T = setup + L/R + k * d
- IP = datagram; MPLS, ATM, Frame Relay = virtual circuit

## Connections

The single delay components are explained in [network-performance-metrics](network-performance-metrics.md).

## Sources

The formulas follow from the definitions and are checked by the simulation above.
