---
slug: ssh-and-ftp
kind: topic
title: SSH, SFTP and FTP
summary: SSH gives an encrypted command line, file transfer and tunnels; FTP is old, sends passwords in plain text and should be replaced.
syllabus:
- net:network-engineering/application-protocols
prerequisites:
- cryptography-basics
- tcp-connections
sources:
- label: RFC 4253
  url: https://www.rfc-editor.org/rfc/rfc4253
- label: RFC 959
  url: https://www.rfc-editor.org/rfc/rfc959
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

SSH is the standard for managing remote machines. It encrypts everything, checks the server and signs the user in, best with a key. SFTP transfers files over it. FTP does the same without protection and with two connections.

## Intuition

FTP is a postcard with your password on it. SSH is a locked tube between two houses, through which you can send commands, files and even other connections.

## Definitions and theorems

**Building an SSH connection:** exchange versions, agree on keys (Diffie-Hellman), **check the server's key**, sign the user in, open channels.

| Task | Command |
| --- | --- |
| Create a key | `ssh-keygen -t ed25519` |
| Copy it to the server | `ssh-copy-id user@host` |
| Local tunnel | `ssh -L 8080:localhost:80 user@host` |
| Through a jump host | `ssh -J jump user@internal` |
| Transfer files | `sftp user@host`, `rsync -a dir/ user@host:dir/` |

| Property | FTP | FTPS | SFTP |
| --- | --- | --- | --- |
| Encryption | none | TLS | SSH |
| Ports | 21 and 20, or a random one | 21 or 990, plus others | 22 only |
| Connections | control and data | control and data | one |

**Active FTP:** the server connects back to the client, which fails with NAT. **Passive FTP:** the client opens both connections.

### Industry and security view

- For servers: sign-in only with keys, no direct root sign-in, a list of allowed users, reachable only through VPN or a jump host.
- Protect private keys with a passphrase or a hardware key. Large companies use short-lived **SSH certificates** instead of permanent keys.
- "The host key has changed" can be a new installation or a man in the middle. **Clarify it before you accept.**
- Agent forwarding lets administrators of the other machine use your key. Prefer `-J`.
- Tunnels can go around firewalls. Allow them only where needed.
- Automatic password attempts on port 22 are normal on the Internet. Key sign-in makes them pointless.

## Formulas

```text
passive FTP data port = p1 × 256 + p2     (from the answer "227 ... (h1,h2,h3,h4,p1,p2)")
SSH fingerprint = Base64( SHA-256( public key ) )
```

## Worked examples

The server answers `227 Entering Passive Mode (192,0,2,10,195,80)`. The client opens the data connection to 192.0.2.10, port `195 × 256 + 80 = 50000`.

```python
"""Reads a passive FTP answer and compares host keys the way SSH does."""
import base64
import hashlib
import re


def passive_target(answer):
    """Return (address, port) from a 227 answer."""
    numbers = [int(part) for part in re.search(r"\(([\d,]+)\)", answer).group(1).split(",")]
    return ".".join(map(str, numbers[:4])), numbers[4] * 256 + numbers[5]


def fingerprint(public_key):
    """Return the SHA-256 fingerprint in the form shown by ssh."""
    return "SHA256:" + base64.b64encode(hashlib.sha256(public_key).digest()).decode().rstrip("=")


def check_host(known_hosts, host, public_key):
    """Return known, new or changed."""
    if host not in known_hosts:
        return "new"
    return "known" if known_hosts[host] == fingerprint(public_key) else "changed"


assert passive_target("227 Entering Passive Mode (192,0,2,10,195,80)") == ("192.0.2.10", 50000)
known_hosts = {"server": fingerprint(b"key one")}
assert [check_host(known_hosts, "server", key) for key in (b"key one", b"key two")] == ["known", "changed"]
assert check_host(known_hosts, "other", b"key") == "new"
```

## Shortcuts

- SFTP = over SSH, FTPS = FTP with TLS. They are different things.
- FTP: 21 commands, 20 data.

## Traps

- The question about the fingerprint at the first connection is a real security check.
- FTP is "out of band": control and data use separate connections.
- The public key goes to the server, and the private one never leaves your machine.

## Revision sheet

- SSH 22, FTP 21 and 20, Telnet 23 (plain text)
- keys instead of passwords
- host key against man in the middle
- -L tunnel, -J jump host
- active and passive FTP
- port = p1 × 256 + p2

## Connections

The methods are explained in [cryptography-basics](cryptography-basics.md).

## Sources

RFC 4253 defines the SSH transport, and RFC 959 FTP.
