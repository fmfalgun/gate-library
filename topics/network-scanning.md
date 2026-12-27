---
slug: network-scanning
kind: topic
title: Network scanning and how to defend against it
summary: Scanning finds hosts, open ports and services by sending packets and reading the answers; defenders use it to know their own network.
syllabus:
- net:network-security/attacks-and-defences
prerequisites:
- tcp-connections
- udp
sources:
- label: RFC 9293
  url: https://www.rfc-editor.org/rfc/rfc9293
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

A scan answers three questions: Which hosts exist? Which ports are open? Which programs run there? Attackers use it to prepare, and administrators use it to find forgotten services. The answers follow directly from the rules of TCP and UDP.

## Intuition

Somebody walks along a street and tries every door handle. Nothing is stolen yet, but it shows which doors are open. You should try your own doors regularly, before somebody else does.

## Definitions and theorems

| Sent | Answer | Meaning |
| --- | --- | --- |
| TCP SYN | SYN + ACK | open |
| TCP SYN | RST | closed, host is alive |
| TCP SYN | nothing, or an ICMP error | filtered by a firewall |
| UDP datagram | a UDP answer | open |
| UDP datagram | ICMP "port unreachable" | closed |
| UDP datagram | nothing | open or filtered |

- **Host discovery:** ARP in the local network, otherwise ICMP echo or TCP to common ports.
- **Connect scan:** completes the handshake and needs no special rights. It appears in the logs of the service.
- **SYN scan:** stops after the second step, and needs administrator rights.
- **Service detection:** reads greetings and answers, and compares them with a list of known programs.

### Industry and security view

- **Only scan what you are allowed to scan.** Get written permission with addresses, time and contact person. Unauthorised scans can be illegal and break contracts.
- Typical commands for your own network: `nmap -sn 192.168.1.0/24` (hosts), `nmap -sV 192.168.1.10` (services). On the host itself, `ss -tulpn` shows all listening ports.
- Keep an inventory. Compare each scan with the last one, and ask about every new open port.
- **Defence:** close unused services, bind internal ones to internal addresses, default deny in the firewall, and alarms for many ports in a short time.
- Hiding a service on an unusual port only reduces noise. It is no protection.
- Fragile devices, such as old industrial controllers, can crash during a scan. Clarify this first.

## Formulas

```text
probes = hosts × ports
time   ≈ probes / rate        (filtered ports also cost the waiting time)
```

## Worked examples

A /24 network with 254 hosts and all 65,535 ports needs 16,645,890 probes. At 1,000 probes per second, this takes 4.6 hours. With the 1,000 most common ports, it takes 254 seconds. That is why scans often start with common ports.

```python
"""Interprets scan answers and compares two inventories of one's own network."""


def port_state(protocol, answer):
    """Return the state that follows from the answer to a probe."""
    states = {("tcp", "syn-ack"): "open", ("tcp", "rst"): "closed", ("tcp", None): "filtered",
              ("udp", "udp"): "open", ("udp", "port-unreachable"): "closed", ("udp", None): "open or filtered"}
    return states.get((protocol, answer), "filtered")


def inventory_changes(before, after):
    """Return (newly open, no longer open) as sorted lists of (host, port)."""
    return sorted(after - before), sorted(before - after)


assert [port_state("tcp", a) for a in ("syn-ack", "rst", None)] == ["open", "closed", "filtered"]
assert port_state("udp", None) == "open or filtered"
last_week = {("10.0.0.5", 22), ("10.0.0.5", 443)}
today = {("10.0.0.5", 443), ("10.0.0.9", 3389)}
assert inventory_changes(last_week, today) == ([("10.0.0.9", 3389)], [("10.0.0.5", 22)])
assert 254 * 65535 == 16_645_890 and round(254 * 65535 / 1000 / 3600, 1) == 4.6
```

## Shortcuts

- SYN + ACK: open. RST: closed. Silence: filtered.
- UDP scans are slow and unclear, because silence has two meanings.

## Traps

- "Closed" proves that the host is alive.
- No answer to ping does not mean that there is no host.
- A scan from outside sees something different from a scan from inside. Do both.
- The service on port 443 is usually HTTPS, but the port number proves nothing.

## Revision sheet

- open: SYN + ACK; closed: RST; filtered: nothing
- UDP: silence = open or filtered
- connect scan completes the handshake, SYN scan does not
- permission in writing first
- own ports: ss -tulpn
- inventory and comparison over time
- defence: close, bind, filter, watch

## Connections

The answers follow from [tcp-connections](tcp-connections.md). Finding scans is a task of [intrusion-detection](intrusion-detection.md).

## Sources

RFC 9293 defines how TCP answers on open and closed ports.
