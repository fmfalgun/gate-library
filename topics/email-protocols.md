---
slug: email-protocols
kind: topic
title: 'Email: SMTP, IMAP, SPF, DKIM and DMARC'
summary: SMTP carries mail between servers, IMAP lets you read it, and three DNS records make faked senders visible.
syllabus:
- net:network-engineering/application-protocols
prerequisites:
- dns
- tcp-connections
sources:
- label: RFC 5321
  url: https://www.rfc-editor.org/rfc/rfc5321
- label: RFC 9051
  url: https://www.rfc-editor.org/rfc/rfc9051
- label: RFC 7208
  url: https://www.rfc-editor.org/rfc/rfc7208
- label: RFC 6376
  url: https://www.rfc-editor.org/rfc/rfc6376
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

Your program hands a message to your mail server by SMTP. This server finds the receiving server through DNS (MX) and sends the message there, again by SMTP. The reader fetches it with IMAP. SPF, DKIM and DMARC protect against faked senders.

## Intuition

Anybody can write any sender on an envelope. SPF is the list of allowed post offices, DKIM a seal on the letter, and DMARC the instruction what to do with letters that fail the check.

## Definitions and theorems

| Protocol | Task | Port |
| --- | --- | --- |
| SMTP | server to server | 25 |
| Submission | program to own server | 465 (TLS) or 587 |
| IMAP | read, mail stays on the server | 993 (TLS), 143 |
| POP3 | fetch, usually deletes on the server | 995 (TLS), 110 |

| Check | What it proves | Where |
| --- | --- | --- |
| SPF | the sending address is allowed for the envelope domain | TXT record of the domain |
| DKIM | the message was signed by the domain and not changed | public key in DNS |
| DMARC | SPF or DKIM fits the **visible** sender; says what to do | TXT record at `_dmarc` |

- **MIME** allows attachments and all characters, usually with Base64, which adds a third.
- SMTP **pushes**, IMAP and POP3 **pull**.

### Industry and security view

- Set all three records. Start DMARC with `p=none`, read the reports, and then change to `quarantine` and `reject`.
- New mail servers need a fitting reverse DNS name and a good reputation. Many companies use a service for this.
- **Open relay:** a server that forwards mail for everybody. It is misused for spam at once.
- TLS between mail servers is often optional. **MTA-STS** makes it binding.
- **Phishing** often uses similar names that pass all checks. Training, warnings and passkeys help here.

## Formulas

```text
size with Base64 = 4 × ceil(n / 3)
DMARC passed = (SPF passed AND domain fits) OR (DKIM passed AND domain fits)
```

## Worked examples

A 3 MB attachment (3,000,000 bytes) grows to 4,000,000 bytes, before line breaks. A newsletter service sends for example.com from its own envelope domain. SPF passes, but does not fit the visible sender. With a DKIM signature of example.com, DMARC still passes.

```python
"""Evaluates simple SPF records and the DMARC rule."""
import ipaddress
from math import ceil


def spf_result(record, address):
    """Return pass, fail, softfail or neutral for records with ip4 entries and a final all."""
    sender = ipaddress.ip_address(address)
    for part in record.split()[1:]:
        if part.startswith("ip4:") and sender in ipaddress.ip_network(part[4:]):
            return "pass"
        if part.endswith("all"):
            return {"-": "fail", "~": "softfail"}.get(part[0], "neutral")
    return "neutral"


def dmarc_passes(visible_domain, spf, dkim):
    """Return whether one check passed for the visible domain; each check is (passed, domain)."""
    return any(passed and domain == visible_domain for passed, domain in (spf, dkim))


record = "v=spf1 ip4:192.0.2.0/28 -all"
assert [spf_result(record, address) for address in ("192.0.2.5", "192.0.2.99")] == ["pass", "fail"]
assert dmarc_passes("example.com", (True, "newsletter.test"), (True, "example.com"))
assert not dmarc_passes("example.com", (True, "newsletter.test"), (False, "example.com"))
assert 4 * ceil(3_000_000 / 3) == 4_000_000
```

## Shortcuts

- Send = SMTP. Read = IMAP.
- SPF = where from, DKIM = unchanged, DMARC = what to do.

## Traps

- SPF checks the envelope sender, not the one that the reader sees.
- Forwarding often breaks SPF, while DKIM usually survives.
- TLS protects the way, but the mail lies readable on the servers. Only end-to-end encryption (S/MIME, OpenPGP) prevents that.

## Revision sheet

- SMTP 25, submission 465 and 587, IMAP 993, POP3 995
- MX record leads to the mail server
- SPF, DKIM, DMARC
- Base64: + 33%
- SMTP pushes, IMAP pulls
- no open relay

## Connections

The records are part of [dns](dns.md). Phishing-resistant sign-in is described in [network-authentication](network-authentication.md).

## Sources

RFC 5321 defines SMTP, RFC 9051 IMAP, RFC 7208 SPF and RFC 6376 DKIM.
