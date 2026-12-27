---
slug: tls-and-certificates
kind: topic
title: TLS and certificates
summary: TLS gives a connection a proven server identity, secret content and protection against changes; certificates connect a name with a public key.
syllabus:
- net:network-security/cryptography-and-tls
prerequisites:
- cryptography-basics
- tcp-connections
sources:
- label: RFC 9846
  url: https://www.rfc-editor.org/rfc/rfc9846
- label: RFC 5280
  url: https://www.rfc-editor.org/rfc/rfc5280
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

Transport Layer Security (TLS) runs between TCP and the application. First, both sides agree on keys, and the server proves its identity with a certificate. After that, all data is encrypted and protected against changes. HTTPS is HTTP over TLS.

## Intuition

A certificate is like a passport. You do not know the traveller, but you trust the office that issued the passport. You check the photo, the date and the stamp. The browser checks the name, the date and the signature.

## Definitions and theorems

**Handshake in TLS 1.3 (one round trip):**

1. Client: supported methods and its half of the key exchange.
2. Server: chosen method, its half of the key exchange. From here on everything is encrypted: certificate, signature, finished.
3. Client: checks the certificate and the signature, sends finished and its first data.

| Property | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| Round trips before data | 2 | 1, or 0 when resuming |
| Forward secrecy | optional | always |
| Certificate visible to listeners | yes | no |
| Old methods (RSA key exchange, CBC, RC4) | possible | removed |

**Chain of trust:** a root authority signs an intermediate authority, and this one signs the server certificate. The root certificates are already in the operating system or browser.

**The client checks:** name, validity period, unbroken chain to a trusted root, allowed use, and possibly revocation.

- **Mutual TLS:** the client shows a certificate too. This is common between services.
- **SNI:** the client names the wanted website in its first message, so that one address can serve many sites.
- **Certificate Transparency:** public logs of all issued certificates.

### Industry and security view

- Renew certificates automatically (ACME, for example Let's Encrypt). An expired certificate is a very common cause of outages.
- Allow only TLS 1.2 and 1.3. TLS 1.0, 1.1 and all SSL versions are outdated.
- **Never switch off certificate checks** to "solve" an error. Any man in the middle then goes unnoticed. Add your internal authority to the trusted ones instead.
- **Downgrade and stripping attacks** push users to weaker versions or to plain HTTP. HSTS and current versions prevent this.
- Watch the transparency logs for certificates of your domain that you did not order.
- 0-RTT data can be recorded and sent again. Use it only for requests that change nothing.
- Tools: `openssl s_client -connect example.com:443 -servername example.com`, `testssl.sh`.

## Formulas

```text
time to the first answer (new connection) :
  HTTP            = 2 RTT
  HTTPS, TLS 1.3  = 3 RTT
  HTTPS, TLS 1.2  = 4 RTT
```

## Worked examples

With an RTT of 60 ms, the first answer needs 120 ms over HTTP, 180 ms with TLS 1.3 and 240 ms with TLS 1.2.

**Reading an error.** "Certificate is not valid for this name" means that the chain may be fine, but the certificate belongs to another host. "Unable to get local issuer certificate" often means that the server does not send its intermediate certificate.

```python
"""Checks that Python's default TLS settings are safe, and compares names with a simple wildcard rule."""
import ssl


def is_name_covered(host, pattern):
    """Return whether a certificate name covers a host; * stands for exactly one label at the front."""
    host_labels, pattern_labels = host.lower().split("."), pattern.lower().split(".")
    if len(host_labels) != len(pattern_labels):
        return False
    return pattern_labels[0] in ("*", host_labels[0]) and host_labels[1:] == pattern_labels[1:]


context = ssl.create_default_context()
context.minimum_version = ssl.TLSVersion.TLSv1_2
assert context.check_hostname and context.verify_mode == ssl.CERT_REQUIRED  # do not change these two

assert is_name_covered("www.example.com", "*.example.com")
assert not is_name_covered("a.b.example.com", "*.example.com")
assert not is_name_covered("example.com", "*.example.com")
assert [rounds * 60 for rounds in (2, 3, 4)] == [120, 180, 240]
```

## Shortcuts

- TLS 1.3 = 1 RTT, TLS 1.2 = 2 RTT, both after the TCP handshake.
- Certificate = name + public key + signature of an authority.

## Traps

- The lock symbol shows that the connection is secure, not that the website is honest.
- The certificate contains the public key, never the private one.
- The data is not encrypted with the key from the certificate, but with keys made for this session.
- TLS does not hide the IP address, and usually not the name in the SNI.

## Revision sheet

- TLS sits between TCP and the application; HTTPS = port 443
- handshake: agree on keys, prove identity, then encrypt
- TLS 1.3: 1 RTT, forward secrecy always
- chain: root, intermediate, server
- check: name, date, chain, use
- mutual TLS: both sides show certificates
- HSTS against stripping
- never switch off the checks

## Connections

The methods are explained in [cryptography-basics](cryptography-basics.md). The attack that TLS prevents is described in [spoofing-and-mitm](spoofing-and-mitm.md).

## Sources

RFC 9846 defines TLS 1.3 and replaces the older RFC 8446. RFC 5280 defines certificates.
