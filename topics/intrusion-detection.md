---
slug: intrusion-detection
kind: topic
title: Intrusion detection and network monitoring
summary: Detection systems search traffic and logs for known attack patterns and for unusual behaviour; the main problem is false alarms.
syllabus:
- net:network-security/filtering-and-detection
prerequisites:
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

An intrusion detection system (IDS) watches and raises alarms. An intrusion prevention system (IPS) stands in the path and can also block. Both search for known patterns, for deviations from normal behaviour, or for both.

## Intuition

A firewall is a locked door. An IDS is the camera behind it. The camera does not stop a burglar, but without it nobody would know that one had been there.

## Definitions and theorems

| Method | Finds | Weakness |
| --- | --- | --- |
| Signatures | known attacks, precisely | nothing new |
| Anomalies | new and unusual events | many false alarms |
| Rules on protocol behaviour | broken protocol rules | needs exact knowledge |

- **Network-based:** sees traffic at one point, for example Suricata, Snort and Zeek.
- **Host-based:** sees files, processes and logs of one machine, for example Wazuh.
- **SIEM:** collects the logs of all systems and connects events.
- **Honeypot:** a decoy without real use. Every contact with it is suspicious.

| | Attack | No attack |
| --- | --- | --- |
| Alarm | true positive | false positive |
| No alarm | false negative | true negative |

### Industry and security view

- Start with a **baseline**: which hosts talk to whom, how much and when?
- Useful signs: many ports in a short time, regular small connections to one address (beaconing), sudden large uploads, sign-ins at odd hours, and new administrator accounts.
- Most traffic is encrypted. Addresses, sizes, timing and the TLS handshake still tell a lot.
- Reduce noise: tune rules, group alarms and describe what to do for each one. Teams that get too many alarms overlook the real ones.
- An IPS in the path can also block real customers. Run new rules in alarm mode first.
- **MITRE ATT&CK** lists the techniques of attackers and helps to find gaps in detection.
- Synchronise the clocks of all systems with NTP, or events cannot be put in order.

## Formulas

```text
detection rate (recall) = TP / (TP + FN)
false alarm rate        = FP / (FP + TN)
precision               = TP / (TP + FP)
```

## Worked examples

**The base rate problem.** One of 10,000 connections is an attack. The system finds 99% of the attacks and has a false alarm rate of 1%. Of 1,000,000 connections, 100 are attacks. The result is 99 true alarms and 9,999 false ones. Precision is `99 / 10098 = 0.98%`: about 99 of 100 alarms are false, although the system sounds excellent.

```python
"""Shows the base rate problem and finds port scans in a connection log."""
from collections import defaultdict, deque


def precision(base_rate, detection_rate, false_alarm_rate):
    """Return the share of alarms that are real attacks."""
    true_alarms = base_rate * detection_rate
    return true_alarms / (true_alarms + (1 - base_rate) * false_alarm_rate)


def scanning_hosts(log, seconds=10, port_limit=5):
    """Return sources that touch more than port_limit different ports within some seconds.

    The log holds (time, source, port) entries in order of time.
    """
    recent, suspicious = defaultdict(deque), set()
    for time, source, port in log:
        entries = recent[source]
        entries.append((time, port))
        while entries[0][0] < time - seconds:
            entries.popleft()  # forget old entries
        if len({seen for _, seen in entries}) > port_limit:
            suspicious.add(source)
    return suspicious


assert round(precision(1 / 10_000, 0.99, 0.01) * 100, 2) == 0.98
scan = [(second, "203.0.113.5", 20 + second) for second in range(8)]
browsing = [(second, "10.0.0.8", 443) for second in range(8)]
slow_scan = [(second * 60, "198.51.100.9", 20 + second) for second in range(8)]
assert scanning_hosts(sorted(scan + browsing)) == {"203.0.113.5"}
assert scanning_hosts(slow_scan) == set()  # slow scans stay below the limit
```

## Shortcuts

- IDS = detects, IPS = prevents, and it stands in the path.
- Rare events and even a small false alarm rate mean mostly false alarms.

## Traps

- Detection rate and precision are different things.
- A signature system cannot find an attack that nobody has described yet.
- An IDS at the border does not see movement from host to host inside.
- "No alarm" does not prove "no attack".

## Revision sheet

- IDS watches a copy, IPS stands in the path
- signature: known attacks; anomaly: unusual events
- network-based and host-based
- recall = TP/(TP + FN); precision = TP/(TP + FP)
- base rate problem
- baseline, tuning, response plan
- SIEM collects and connects logs
- honeypot: every contact is suspicious

## Connections

Typical events to detect are described in [network-scanning](network-scanning.md) and [denial-of-service](denial-of-service.md).

## Sources

The numbers are recomputed by the program above.
