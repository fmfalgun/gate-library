---
slug: denial-of-service
kind: topic
title: Denial of service and how to survive it
summary: Denial of service uses up a limited resource, such as bandwidth, connections or computing time, until real users get no answer.
syllabus:
- net:network-security/attacks-and-defences
prerequisites:
- tcp-congestion-control
- udp
sources:
- label: RFC 4732
  url: https://www.rfc-editor.org/rfc/rfc4732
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

A denial-of-service attack makes a service unusable. A distributed attack (DDoS) comes from many machines at once. It can fill the line, fill tables in memory, or trigger expensive work in the application. Each kind needs a different defence.

## Intuition

A shop can be blocked in three ways: so many people that the street is full, people who occupy all changing rooms, or people who ask the only assistant extremely long questions.

## Definitions and theorems

| Kind | Uses up | Examples | Main defence |
| --- | --- | --- | --- |
| Volume | bandwidth | UDP flood, amplification | filtering at the provider or CDN |
| Protocol | connection tables | SYN flood, slow connections | SYN cookies, time limits |
| Application | computing time, database | costly searches, sign-ins | rate limits, caching, CAPTCHA |

- **Amplification factor:** size of the answer divided by the size of the question.
- **Reflection:** questions with the faked address of the victim, so that servers send their answers there.
- **Botnet:** many infected devices, often badly protected cameras and routers.
- **Token bucket:** each request costs a token. Tokens are refilled at a fixed rate up to a maximum, so short bursts are allowed.

### Industry and security view

- A full line cannot be repaired behind the line. Arrange protection **before** an attack, with your provider or a CDN.
- Keep the real address of the server secret if a CDN stands in front, and accept only traffic from the CDN.
- Prepare a plan: contacts, thresholds, a simple static page, and features that can be switched off.
- Limit every resource: connections per address, request size, time and memory. Answer 429 when a limit is reached.
- **Anycast** announces one address from many places and spreads the load.
- Do not become part of an attack: no open DNS resolvers, NTP or memcached servers, and filters for false source addresses.
- Attacks sometimes distract from a break-in. Watch the other systems too.

## Formulas

```text
traffic at the victim = sending rate × amplification factor
half-open connections = SYN rate × waiting time
token bucket : allowed requests in t seconds ≤ capacity + rate × t
```

## Worked examples

**Amplification.** A sender with 100 Mbps and a factor of 50 causes 5 Gbps at the victim. A line with 1 Gbps is full, no matter how strong the server is.

**SYN flood.** 1,000 SYNs per second and a waiting time of 60 seconds mean 60,000 half-open connections. A table with 4,096 places is full after 4.1 seconds. SYN cookies need no table.

```python
"""A token bucket that limits requests; the clock is passed in, so that the test is exact."""


class TokenBucket:
    """Allows bursts up to capacity and rate requests per second in the long run."""

    def __init__(self, capacity, rate):
        """Start with a full bucket at time 0."""
        self.capacity, self.rate = capacity, rate
        self.tokens, self.last_time = capacity, 0.0

    def allows(self, now):
        """Return whether a request at time now (in seconds) may pass."""
        self.tokens = min(self.capacity, self.tokens + (now - self.last_time) * self.rate)
        self.last_time = now
        if self.tokens < 1:
            return False
        self.tokens -= 1
        return True


bucket = TokenBucket(capacity=5, rate=2)
assert [bucket.allows(0) for _ in range(7)] == [True] * 5 + [False] * 2  # a burst of 5 passes
assert bucket.allows(0.5) and not bucket.allows(0.5)  # one token after half a second
flood = TokenBucket(capacity=5, rate=2)
assert sum(flood.allows(step / 100) for step in range(1000)) == 5 + 2 * 10 - 1  # 100 per second for 10 seconds
assert 1000 * 60 == 60_000 and round(4096 / 1000, 1) == 4.1
```

## Shortcuts

- Line full: only somebody in front of the line can help.
- Tables full: shorter times, cookies. Processor full: limits and caching.

## Traps

- Blocking single addresses hardly helps against thousands of sources, and faked addresses may hit innocent people.
- A rate limit per address can block a whole company behind one NAT address.
- More servers alone do not help if the line is full.
- A sudden rush can also be real success. Compare the pages requested and the behaviour.

## Revision sheet

- volume, protocol, application
- reflection + amplification need faked source addresses
- factor = answer size / question size
- SYN cookies: no memory for half-open connections
- token bucket: capacity + rate × t
- CDN, anycast, filtering at the provider
- status 429 = too many requests
- plan before the attack

## Connections

The SYN flood uses the handshake of [tcp-connections](tcp-connections.md). Amplification uses [udp](udp.md).

## Sources

RFC 4732 gives an overview of denial of service on the Internet. The numbers are recomputed by the program above.
