---
slug: zero-trust
kind: topic
title: Zero trust and network segmentation
summary: 'Being inside the network gives no rights: each access is checked by identity, device and purpose, and limited to the minimum.'
syllabus:
- net:network-security/secure-access
prerequisites:
- network-authentication
- firewalls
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

Classic networks trust everything behind the firewall. Zero trust gives up this idea. Every request is checked, no matter where it comes from. Users and services get only the access they need. Segmentation keeps an intruder in one small part.

## Intuition

An old castle has one strong wall, and inside all doors are open. A modern hotel checks the card at each door, and your card opens only your room.

## Definitions and theorems

**Principles:**

1. **Verify explicitly:** identity, device, place and behaviour, for each access.
2. **Least privilege:** only the needed rights, for a limited time.
3. **Assume breach:** plan as if an attacker were already inside.

- **Policy decision point:** decides by rules. **Policy enforcement point:** a proxy, gateway or agent that carries the decision out.
- **Segmentation:** divide the network into zones, for example with VLANs and firewalls.
- **Microsegmentation:** rules for single machines or services.
- **Lateral movement:** the attacker's way from the first machine to more important ones.
- **Service identity:** programs prove themselves to each other as well, usually with mutual TLS.

| Question | Castle model | Zero trust |
| --- | --- | --- |
| Who is trusted? | everybody inside | nobody without a check |
| Access to | the whole network | one application |
| Check | once at the entrance | for each access, repeatedly |
| Remote work | VPN into the network | access proxy per application |

### Industry and security view

- It is a way of working, not a product. Start with an inventory of users, devices, data and connections.
- A sensible order: a second factor for everybody, managed devices, separate administrator accounts, then segments around the most important systems.
- Watch traffic first and write rules after that. Otherwise you will block hidden dependencies.
- The policy service becomes critical itself. Plan for its failure and protect it especially well.
- In Kubernetes, all pods may talk to each other by default. Network policies limit this.
- Measure progress: how many systems can be reached from an ordinary laptop?

## Formulas

```text
access = identity proven AND device healthy AND right granted AND not expired
paths in a flat network of n machines   = n × (n - 1)
paths with k equal, separated segments  = k × (n/k) × (n/k - 1)
```

## Worked examples

**Effect of segments.** 200 machines in a flat network have `200 × 199 = 39800` possible directed paths. In 10 separate segments of 20, there are only `10 × 20 × 19 = 3800`, less than a tenth.

```python
"""Decides about access by policy and shows how far an attacker could move."""


def may_access(request, grants, now):
    """Return whether every condition of the policy holds; unknown requests are refused."""
    expires_at = grants.get((request["user"], request["application"]))
    return bool(request["second_factor"] and request["device_healthy"] and expires_at is not None and now < expires_at)


def reachable(start, allowed_connections):
    """Return all machines that can be reached step by step from start."""
    found, waiting = {start}, [start]
    while waiting:
        for target in allowed_connections.get(waiting.pop(), ()):
            if target not in found:
                found.add(target)
                waiting.append(target)
    return found


grants = {("meena", "payroll"): 1000}
request = {"user": "meena", "application": "payroll", "second_factor": True, "device_healthy": True}
assert may_access(request, grants, now=500)
assert not may_access(request, grants, now=1500)  # the right has expired
assert not may_access({**request, "device_healthy": False}, grants, now=500)
assert not may_access({**request, "application": "database"}, grants, now=500)

flat = {name: ["laptop", "web", "database"] for name in ("laptop", "web", "database")}
segmented = {"laptop": ["web"], "web": []}  # the web server gets no way to the database in this example
assert reachable("laptop", flat) == {"laptop", "web", "database"}
assert reachable("laptop", segmented) == {"laptop", "web"}
assert 200 * 199 == 39_800 and 10 * 20 * 19 == 3_800
```

## Shortcuts

- "Never trust, always verify."
- Ask: if this machine falls, what can the attacker reach next?

## Traps

- Zero trust does not mean "no firewall". It adds checks.
- A VPN alone is not zero trust, because it opens the network and not one application.
- VLANs without rules between them separate only broadcasts, not attackers.
- Indirect paths count: laptop to web server to database.

## Revision sheet

- verify explicitly, least privilege, assume breach
- decision point and enforcement point
- segmentation against lateral movement
- identity and device instead of location
- mutual TLS between services
- rights for a limited time
- inventory first, then rules
- a way of working, not a product

## Connections

Identities come from [network-authentication](network-authentication.md), and the zones are built with [firewalls](firewalls.md). Compare the access through a [vpn](vpn.md).

## Sources

The model is described in the NIST publication SP 800-207, "Zero Trust Architecture".
