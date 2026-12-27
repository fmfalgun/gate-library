---
slug: network-authentication
kind: topic
title: 'Network authentication: 802.1X, RADIUS, Kerberos and second factors'
summary: Before a device or user gets access, a central server checks who they are, what they may do, and records it (AAA).
syllabus:
- net:network-security/secure-access
prerequisites:
- cryptography-basics
sources:
- label: RFC 2865
  url: https://www.rfc-editor.org/rfc/rfc2865
- label: RFC 4120
  url: https://www.rfc-editor.org/rfc/rfc4120
- label: RFC 6238
  url: https://www.rfc-editor.org/rfc/rfc6238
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

Networks need a central place that checks identities. **802.1X** protects switch ports and Wi-Fi, **RADIUS** carries the request to the central server, and **Kerberos** gives users tickets for services inside a company. A second factor protects against stolen passwords.

## Intuition

Kerberos works like a fair. At the entrance you show your identity card once and get a wristband. With the wristband you get tickets for single rides. The rides never see your identity card.

## Definitions and theorems

**AAA:** authentication (who are you?), authorisation (what may you do?), accounting (what did you do?).

**802.1X:**

1. The device (supplicant) connects. The switch or access point (authenticator) lets only sign-in messages through.
2. They are passed on by RADIUS to the authentication server.
3. After a success, the port is opened, often in a VLAN that fits the user.

**Kerberos:**

1. The user signs in at the **authentication server** and gets a ticket-granting ticket (TGT).
2. With the TGT, the client asks the **ticket-granting server** for a ticket for one service.
3. The client shows this ticket to the service. The password never travels over the network.

| Factor | Examples | Resists phishing |
| --- | --- | --- |
| Knowledge | password, PIN | no |
| Possession | code by SMS or app | no, codes can be passed on |
| Possession with a key | passkey, FIDO2 key | yes, bound to the website |
| Property | fingerprint, face | depends on the use |

### Industry and security view

- **WPA2/WPA3-Enterprise** uses 802.1X, so everybody has their own sign-in. Devices must check the certificate of the server. Otherwise a false access point can collect sign-in data.
- Kerberos needs clocks that differ by at most about 5 minutes. A wrong clock is a common cause of errors.
- **Kerberoasting:** attackers request service tickets and guess weak service passwords offline. Defence: long random passwords, managed service accounts and AES instead of RC4.
- **Golden ticket:** whoever steals the key of the ticket service can make tickets for everybody. Protect domain controllers strictly.
- RADIUS over plain UDP is weakly protected. Use it only in separate networks or inside TLS.
- Use phishing-resistant factors for administrators first.

## Formulas

```text
time step of a one-time code = floor(Unix time / 30)
code = last digits of HMAC(shared secret, time step)
keys in Kerberos = one per user and service, instead of one per pair
```

## Worked examples

**One-time code (TOTP).** RFC 6238 contains a test: at the time 59 seconds, the step number is 1, and the 8-digit code is 94287082.

**Number of keys.** 1,000 users and 50 services would need up to 50,000 shared keys in pairs. Kerberos needs 1,050.

```python
"""Time-based one-time codes, checked with the test value of RFC 6238."""
import hashlib
import hmac
import struct


def one_time_code(shared_key, unix_time, digits=6):
    """Return the code for a moment in time."""
    digest = hmac.new(shared_key, struct.pack("!Q", unix_time // 30), hashlib.sha1).digest()
    offset = digest[-1] & 0x0F  # the last 4 bits choose the place
    number = int.from_bytes(digest[offset:offset + 4], "big") & 0x7FFFFFFF
    return str(number % 10**digits).zfill(digits)


def is_valid_code(shared_key, code, unix_time):
    """Accept the current code and its two neighbours, because clocks differ a little."""
    return any(hmac.compare_digest(one_time_code(shared_key, unix_time + shift), code) for shift in (-30, 0, 30))


test_key = b"1234567890" * 2  # the public test key of the RFC
assert one_time_code(test_key, 59, digits=8) == "94287082"
assert is_valid_code(test_key, one_time_code(test_key, 1_000_000), 1_000_020)
assert not is_valid_code(test_key, one_time_code(test_key, 1_000_000), 1_000_200)
assert 1000 * 50 == 50_000 and 1000 + 50 == 1050
```

## Shortcuts

- 802.1X = the door, RADIUS = the messenger, the directory = the list of names.
- TGT = wristband, service ticket = ticket for one ride.

## Traps

- Authentication is not authorisation.
- RADIUS uses UDP 1812 and 1813, and Kerberos port 88.
- Two passwords are not two factors.
- A second factor does not help if the attacker steals the session after the sign-in.

## Revision sheet

- AAA: authentication, authorisation, accounting
- 802.1X: supplicant, authenticator, authentication server
- RADIUS: UDP 1812, 1813
- Kerberos: port 88, TGT, service tickets, clock within 5 minutes
- factors: knowledge, possession, property
- passkeys resist phishing, SMS codes do not
- TOTP: HMAC over time / 30

## Connections

HMAC is explained in [cryptography-basics](cryptography-basics.md).

## Sources

RFC 2865 defines RADIUS, RFC 4120 Kerberos, and RFC 6238 time-based codes.
