---
slug: dns
kind: topic
title: 'DNS: from names to addresses'
summary: DNS is a distributed, hierarchical database that turns names such as example.com into addresses; caches make it fast.
syllabus:
- cs:computer-networks/dns-and-http
prerequisites:
- udp
sources:
- label: RFC 1034
  url: https://www.rfc-editor.org/rfc/rfc1034
- label: RFC 1035
  url: https://www.rfc-editor.org/rfc/rfc1035
- label: RFC 8484
  url: https://www.rfc-editor.org/rfc/rfc8484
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

The Domain Name System translates names into addresses and other records. No server knows everything. The root servers know the servers of the top-level domains, these know the servers of each domain, and those give the final answer. Answers are cached for a given time.

## Intuition

You look for a person in a large company. The reception sends you to the right building, the building to the right department, and the department knows the desk. Next time you remember the way and go directly.

## Definitions and theorems

1. The program asks the **resolver** of its system or provider.
2. The resolver asks a **root server**: "Who knows .com?"
3. It asks the **top-level domain server**: "Who knows example.com?"
4. It asks the **authoritative server**: "What is the address of www.example.com?"
5. It stores the answer for its **time to live (TTL)** and returns it.

- **Recursive question:** "Bring me the final answer." The client asks the resolver this way.
- **Iterative question:** "Tell me what you know, or whom to ask." The resolver asks the other servers this way.

| Record | Contains |
| --- | --- |
| A, AAAA | IPv4 address, IPv6 address |
| CNAME | another name for the same host |
| MX | mail server with a priority |
| NS | name server of a zone |
| TXT | text, for example SPF and DKIM for email |
| PTR | name for an address (reverse lookup) |
| SOA | basic data of the zone |

DNS uses port 53, normally UDP, and TCP for long answers and zone transfers.

### Industry and security view

- Lower the TTL some time **before** you move a service. Old answers live on in caches until they expire.
- Tools: `dig example.com A`, `dig +trace example.com`, `resolvectl query example.com`.
- **Cache poisoning:** a false answer gets into the cache and leads users to a wrong server. Random source ports and question numbers make it hard, and **DNSSEC** signs answers, so that false ones are noticed.
- **DNS over TLS and DNS over HTTPS** hide questions from listeners on the way. They do not check whether the content is true.
- **Tunnelling:** malware hides data in names. Signs are very long random names and many TXT questions to one domain.
- **Subdomain takeover:** a CNAME still points to a cancelled cloud service that somebody else can register. Delete old records.
- Open resolvers are misused for amplification attacks.

## Formulas

```text
time without a cache (iterative) = client-resolver RTT + sum of the RTTs to root, top-level domain and authoritative server
average time = hit rate × t(cache) + (1 - hit rate) × t(full lookup)
```

## Worked examples

The resolver is 5 ms away (round trip), and each of the three servers 40 ms. The first question takes `5 + 3 × 40 = 125` ms. With a cached answer it takes 5 ms. At a hit rate of 90%, the average is `0.9 × 5 + 0.1 × 125 = 17` ms.

```python
"""Builds a DNS question by hand and simulates the iterative lookup."""
import struct


def build_question(name, question_id=0x1234, record_type=1):
    """Return the bytes of a DNS question; record type 1 is A."""
    header = struct.pack("!6H", question_id, 0x0100, 1, 0, 0, 0)  # 0x0100: recursion desired
    labels = b"".join(bytes([len(label)]) + label.encode() for label in name.split("."))
    return header + labels + b"\x00" + struct.pack("!2H", record_type, 1)


def resolve(name, servers, cache):
    """Follow referrals from the root and return (address, number of servers asked)."""
    if name in cache:
        return cache[name], 0
    server, asked = "root", 0
    while True:
        asked += 1
        zone = next(zone for zone in servers[server] if name.endswith(zone))
        kind, value = servers[server][zone]
        if kind == "address":
            cache[name] = value
            return value, asked
        server = value


servers = {
    "root": {"com": ("ask", "com-server")},
    "com-server": {"example.com": ("ask", "example-server")},
    "example-server": {"www.example.com": ("address", "192.0.2.10")},
}
cache = {}
assert resolve("www.example.com", servers, cache) == ("192.0.2.10", 3)
assert resolve("www.example.com", servers, cache) == ("192.0.2.10", 0)
question = build_question("www.example.com")
assert len(question) == 12 + 17 + 4 and question[12:16] == b"\x03www"
```

## Shortcuts

- Read names from right to left: root, com, example, www.
- Client to resolver is recursive. Resolver to the others is iterative.

## Traps

- DNS uses UDP **and** TCP.
- The root server does not know the address of www.example.com.
- A CNAME points to a name, never to an address.
- A cached part shortens the way: if the server of .com is known, the root is not asked.
- There are 13 root server **names**, but far more than a thousand machines.

## Revision sheet

- root, top-level domain, authoritative server
- recursive: complete answer; iterative: next server
- A, AAAA, CNAME, MX, NS, TXT, PTR, SOA
- port 53, UDP and TCP
- TTL controls the caches
- DNSSEC: true answers; DoT and DoH: private questions

## Connections

DNS normally runs over [udp](udp.md). The found address is then used by [http](http.md).

## Sources

RFC 1034 and 1035 define DNS, and RFC 8484 DNS over HTTPS. The address 192.0.2.10 is reserved for examples.
