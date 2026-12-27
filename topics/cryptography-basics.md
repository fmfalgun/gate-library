---
slug: cryptography-basics
kind: topic
title: Cryptography basics for networks
summary: Symmetric encryption hides data, message codes protect it from changes, and public-key methods solve the exchange of keys and prove identity.
syllabus:
- net:network-security/cryptography-and-tls
prerequisites:
- network-layering
sources:
- label: RFC 2104
  url: https://www.rfc-editor.org/rfc/rfc2104
- label: RFC 4231
  url: https://www.rfc-editor.org/rfc/rfc4231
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

Secure protocols are built from a few parts: symmetric encryption, hash functions, message authentication codes, key exchange and signatures. Each part has one job. Most mistakes come from using the wrong part or from inventing your own.

## Intuition

- **Symmetric encryption:** a box with one key that both sides have.
- **Public-key encryption:** an open padlock that anybody can snap shut, while only you have the key.
- **Hash:** a fingerprint of a document.
- **Signature:** a seal that only you can make and everybody can check.

## Definitions and theorems

| Goal | Question | Tool |
| --- | --- | --- |
| Confidentiality | Can others read it? | AES, ChaCha20 |
| Integrity | Was it changed? | HMAC, authenticated encryption |
| Authentication | Who sent it? | HMAC, signatures, certificates |
| Non-repudiation | Can the sender deny it? | signatures only |

| Kind | Keys | Speed | Examples |
| --- | --- | --- | --- |
| Symmetric | one shared key | fast | AES-GCM, ChaCha20-Poly1305 |
| Public key | public and private | slow | RSA, elliptic curves |
| Hash | none | fast | SHA-256, SHA-3 |

- **Hybrid method:** a public-key method agrees on a key, and a symmetric method then encrypts the data. TLS, SSH and VPNs all do this.
- **Diffie-Hellman:** two sides agree on a common secret, although everybody can listen. Without authentication, a man in the middle can still attack it.
- **Forward secrecy:** a fresh key for every connection. A key stolen later does not open old recordings.
- **Hash properties:** the input cannot be found from the output, and no two inputs with the same output can be found.
- **Kerckhoffs's principle:** only the key must be secret, never the method.

### Industry and security view

- Use well-known libraries, and never your own cipher.
- Use **authenticated encryption** (AES-GCM, ChaCha20-Poly1305). Never use a number (nonce) twice with the same key.
- Store passwords with slow functions made for this purpose, such as Argon2 or bcrypt. SHA-256 alone is too fast.
- Outdated: MD5, SHA-1 for signatures, DES, RC4, RSA with 1024 bits.
- **Quantum computers** would break RSA and elliptic curves. Standards such as ML-KEM replace them step by step, often combined with a classic method.

## Formulas

```text
keys for n people, symmetric  = n × (n - 1) / 2
keys for n people, public key = 2 × n
RSA            : n = p × q,  e × d mod φ(n) = 1,  c = m^e mod n,  m = c^d mod n
Diffie-Hellman : A = g^a mod p,  B = g^b mod p,  common key = B^a mod p = A^b mod p
collision of a b-bit hash after about 2^(b/2) attempts (birthday problem)
```

## Worked examples

**RSA with tiny numbers.** p = 3, q = 11, so n = 33 and φ = 20. With e = 7, d = 3, because 21 mod 20 = 1. The message 4 becomes `4⁷ mod 33 = 16`, and `16³ mod 33 = 4` gives it back.

**Diffie-Hellman.** p = 23, g = 5, a = 6, b = 15. A = 8, B = 19, and both get the key 2.

### Checking a message with HMAC

These languages have HMAC in their standard library. In C, C++ and Rust, use a tested library such as OpenSSL, libsodium or RustCrypto. All programs check test case 2 of RFC 4231.

#### Python

```python
"""HMAC, and RSA and Diffie-Hellman with numbers that are far too small for real use."""
import hashlib
import hmac


def is_authentic(key, message, received_code):
    """Return whether the code belongs to the message; the comparison takes constant time."""
    return hmac.compare_digest(hmac.new(key, message, hashlib.sha256).hexdigest(), received_code)


code = "5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843"
assert is_authentic(b"Jefe", b"what do ya want for nothing?", code)
assert not is_authentic(b"Jefe", b"what do ya want for something?", code)

private = pow(7, -1, 20)  # the inverse of e modulo φ(n)
assert private == 3 and pow(4, 7, 33) == 16 and pow(16, private, 33) == 4
assert pow(pow(5, 15, 23), 6, 23) == pow(pow(5, 6, 23), 15, 23) == 2
```

#### Go

```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"encoding/hex"
)

func main() {
	expected, err := hex.DecodeString("5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843")
	if err != nil {
		panic(err)
	}
	code := hmac.New(sha256.New, []byte("Jefe"))
	code.Write([]byte("what do ya want for nothing?"))
	if !hmac.Equal(code.Sum(nil), expected) { // constant time
		panic("not authentic")
	}
}
```

#### Java

```java
import java.security.MessageDigest;
import java.util.HexFormat;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class Main {
    public static void main(String[] args) throws Exception {
        byte[] expected = HexFormat.of().parseHex("5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843");
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec("Jefe".getBytes(), "HmacSHA256"));
        byte[] code = mac.doFinal("what do ya want for nothing?".getBytes());
        if (!MessageDigest.isEqual(code, expected)) throw new AssertionError("not authentic"); // constant time
    }
}
```

#### C# (.NET)

```csharp
using System.Security.Cryptography;

var expected = Convert.FromHexString("5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843");
var code = HMACSHA256.HashData("Jefe"u8, "what do ya want for nothing?"u8);
if (!CryptographicOperations.FixedTimeEquals(code, expected)) throw new Exception("not authentic");
```

#### JavaScript

```javascript
import assert from 'node:assert/strict';
import { createHmac, timingSafeEqual } from 'node:crypto';

const expected = Buffer.from('5bdcc146bf60754e6a042426089575c75a003f089d2739839dec58b964ec3843', 'hex');
const code = createHmac('sha256', 'Jefe').update('what do ya want for nothing?').digest();
assert.ok(timingSafeEqual(code, expected));
```

## Shortcuts

- Encrypt with the **public** key of the receiver. Sign with your own **private** key.
- Shared key: fast, but how do both get it? Public key: slow, but solves exactly this.

## Traps

- Encryption alone does not protect against changes.
- A hash without a key proves nothing against an attacker, who can compute it again.
- HMAC gives no non-repudiation, because both sides have the key.
- Encoding such as Base64 is not encryption.
- Comparing codes with `==` can reveal, through the time it takes, how many characters are right.

## Revision sheet

- confidentiality, integrity, authentication, non-repudiation
- symmetric: n(n - 1)/2 keys; public key: 2n
- encrypt with the receiver's public key, sign with the own private key
- RSA: n = pq, ed mod φ(n) = 1
- Diffie-Hellman: g^(ab) mod p; needs authentication
- forward secrecy = fresh keys
- AES-GCM: never repeat a nonce
- passwords: Argon2 or bcrypt

## Connections

The parts come together in [tls-and-certificates](tls-and-certificates.md) and [vpn](vpn.md).

## Sources

RFC 2104 defines HMAC, and RFC 4231 contains the test case.
