---
slug: firewalls
kind: topic
title: Firewalls and packet filtering
summary: A firewall compares traffic with an ordered list of rules; good rule sets allow only what is needed and drop the rest.
syllabus:
- net:network-security/filtering-and-detection
prerequisites:
- ip-forwarding
- tcp-connections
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

A firewall stands between networks, or runs on a host, and decides which packets may pass. Simple filters look at each packet alone. Stateful firewalls remember connections. Application firewalls also understand the content.

## Intuition

A doorman with a list. A simple one checks each person's name again and again. A stateful one remembers: "You went out a minute ago, so you may come back in."

## Definitions and theorems

| Kind | Looks at | Strength | Weakness |
| --- | --- | --- | --- |
| Stateless filter | addresses, ports, flags of each packet | very fast | needs rules for answers too |
| Stateful firewall | connections as well | answers pass automatically | table can fill up |
| Application firewall, proxy | content, such as HTTP | stops injections | slow, must decrypt TLS |
| Next-generation firewall | programs and users | fine rules | expensive, complex |

- **Order matters:** most systems use the first rule that matches.
- **Default deny:** the last rule drops everything that was not allowed before.
- **DROP** gives no answer, while **REJECT** sends an error message.
- **DMZ:** a separate zone for servers that are reachable from the Internet. If one falls, the internal network is still protected.
- **Ingress** rules control incoming traffic, and **egress** rules outgoing traffic.

### Industry and security view

- Control outgoing traffic too. It limits malware that calls home and data theft.
- Before you change rules on a remote machine, make sure that you do not lock yourself out. Use a timed rollback.
- Give every rule a reason and an expiry date, and remove unused ones. Old rules such as "allow any" are typical findings in audits.
- **Evasion:** fragments, tunnels through allowed ports (DNS, HTTPS) and false source addresses. Defences are reassembly, protocol checks and address filters.
- Block only the ICMP types that you do not need, since path MTU discovery needs ICMP.

A minimal host rule set for Linux with nftables:

```text
table inet filter {
  chain input {
    type filter hook input priority 0; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif lo accept
    ip saddr 10.0.5.0/24 tcp dport 22 accept     # SSH only from the admin network
    tcp dport 443 accept
    icmp type { echo-request, destination-unreachable, time-exceeded } accept
    icmpv6 type { nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert, packet-too-big, echo-request } accept
  }
}
```

## Formulas

```text
decision = action of the first rule that matches, otherwise the default policy
memory of a stateful firewall = connections × size of one entry
```

## Worked examples

| Nr. | Source | Port | Action |
| --- | --- | --- | --- |
| 1 | 10.0.5.0/24 | 22 | allow |
| 2 | any | 443 | allow |
| 3 | 10.0.0.0/8 | any | deny |
| 4 | 10.0.7.0/24 | 80 | allow |

A packet from 10.0.7.9 to port 80 matches rule 3 first and is dropped. Rule 4 can never match, because rule 3 covers it completely. It is a **shadowed** rule and must move above rule 3.

```python
"""Evaluates firewall rules in order, remembers connections and finds shadowed rules."""
import ipaddress

ANY = ipaddress.ip_network("0.0.0.0/0")


def make_rule(source, port, action):
    """Return a rule; port None means every port."""
    return (ANY if source == "any" else ipaddress.ip_network(source), port, action)


def decide(rules, source, port):
    """Return the action of the first matching rule, or deny."""
    for network, rule_port, action in rules:
        if ipaddress.ip_address(source) in network and rule_port in (None, port):
            return action
    return "deny"


def shadowed_rules(rules):
    """Return the numbers of rules that an earlier single rule covers completely."""
    return [later + 1 for later, (network, port, _) in enumerate(rules)
            if any(network.subnet_of(earlier) and earlier_port in (None, port) for earlier, earlier_port, _ in rules[:later])]


rules = [make_rule("10.0.5.0/24", 22, "allow"), make_rule("any", 443, "allow"),
         make_rule("10.0.0.0/8", None, "deny"), make_rule("10.0.7.0/24", 80, "allow")]
assert decide(rules, "10.0.5.4", 22) == "allow"
assert decide(rules, "198.51.100.7", 22) == "deny"
assert decide(rules, "10.0.7.9", 80) == "deny"
assert shadowed_rules(rules) == [4]
```

## Shortcuts

- Specific rules first, general rules later, "deny all" at the end.
- Ask for each rule: who, where to, which port, why?

## Traps

- A stateless filter must also allow the answers, usually to high ports.
- Rules for IPv4 do not cover IPv6. Check both.
- A firewall at the border does not see traffic inside one subnet.
- An open port 443 lets every program through that speaks TLS, not only browsers.

## Revision sheet

- first match wins, default deny
- stateless: each packet alone; stateful: connections
- proxy or application firewall = layer 7
- DMZ for public servers
- ingress and egress
- DROP: silence, REJECT: answer
- shadowed rule: covered by an earlier one
- do not forget IPv6 and ICMP

## Connections

What passes the firewall is watched by [intrusion-detection](intrusion-detection.md).

## Sources

The rule example is checked by the program above. The nftables text is an example and must be adapted before use.
