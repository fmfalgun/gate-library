---
slug: error-detection
kind: topic
title: 'Error detection: parity, checksum and CRC'
summary: Extra bits let the receiver notice damaged data; CRC is the strongest of the common methods, but none of them stops an attacker.
syllabus:
- cs:computer-networks/data-link-layer-error-detection-medium-access-control-ethernet
prerequisites:
- network-layering
sources:
- label: RFC 1071
  url: https://www.rfc-editor.org/rfc/rfc1071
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

The sender adds redundant bits computed from the data. The receiver computes them again and compares. Parity is the simplest method, the Internet checksum is cheap in software, and the cyclic redundancy check (CRC) finds almost all errors that occur on real links.

## Intuition

It works like the last digit of a card number, which is computed from the other digits. If you mistype one digit, the check fails. A CRC treats the bits as a long number and keeps the remainder of a special division.

## Definitions and theorems

| Method | Extra bits | Finds | Used in |
| --- | --- | --- | --- |
| Single parity | 1 | every odd number of wrong bits | memory, serial lines |
| Two-dimensional parity | one per row and column | all 1, 2 and 3-bit errors; corrects 1 bit | teaching, storage |
| Internet checksum | 16 | most errors, but not swapped words | IPv4, TCP, UDP |
| CRC-32 | 32 | all bursts up to 32 bits | Ethernet, Wi-Fi, ZIP |

**Hamming distance** `d`: the smallest number of positions in which two valid code words differ.

- To detect `e` errors: `d ≥ e + 1`.
- To correct `e` errors: `d ≥ 2e + 1`.

**CRC with a generator `G` of degree `r`:**

1. Append `r` zeros to the data.
2. Divide by `G` with XOR instead of subtraction.
3. Replace the zeros by the remainder.
4. The receiver divides the whole frame. A remainder of 0 means "no error found".

**What a CRC detects:**

- all single-bit errors, if `G` has at least two terms
- all odd numbers of errors, if `(x + 1)` divides `G`
- all bursts of length `≤ r` (when `G` contains the term 1)
- a burst of length `r + 1` with probability `1 - 2^(-(r-1))`, and longer ones with `1 - 2^(-r)`

### Industry and security view

- Checksums and CRCs protect against **accidents only**. An attacker who changes the data can compute a new CRC.
- The old Wi-Fi protection WEP used a CRC for integrity. Because a CRC is linear, attackers could change encrypted packets without being noticed.
- Against attackers, use a keyed code (HMAC) or authenticated encryption, as TLS does.
- Many CRC errors on a switch port point to a bad cable, a bad connector or a duplex mismatch. Look at them with `ip -s link` or `ethtool -S`.

## Formulas

```text
transmitted frame = x^r D(x) + (x^r D(x) mod G(x))
```

```text
checksum = ~(one's complement sum of all 16-bit words)
```

## Worked examples

**CRC.** Data 1101011011 and generator 10011 (degree 4). Divide 11010110110000 by 10011 with XOR. The remainder is 1110, so the frame 11010110111110 is sent.

**Internet checksum** of the words 0001, f203, f4f5, f6f7 (hexadecimal). The sum is 2ddf0. Add the carry 2 to ddf0 and get ddf2. The complement is **220d**. The receiver adds all words and the checksum and must get ffff.

### CRC-32 and the Internet checksum in eight languages

Each program checks the example above and the standard CRC-32 test value for the text 123456789.

#### Python

```python
"""Internet checksum, CRC-32 and the CRC division by hand."""


def internet_checksum(data):
    """Return the 16-bit one's complement checksum of data."""
    padded = data + b"\x00" * (len(data) % 2)
    total = sum(int.from_bytes(padded[i:i + 2], "big") for i in range(0, len(padded), 2))
    while total > 0xFFFF:
        total = (total & 0xFFFF) + (total >> 16)  # add the carry back in
    return ~total & 0xFFFF


def crc32(data):
    """Return the CRC-32 of data as used by Ethernet and ZIP."""
    crc = 0xFFFFFFFF
    for byte in data:
        crc ^= byte
        for _ in range(8):
            crc = (crc >> 1) ^ (0xEDB88320 if crc & 1 else 0)
    return crc ^ 0xFFFFFFFF


def crc_remainder(bits, generator):
    """Return the remainder of bits (zeros appended) divided by generator, both as text."""
    rest = [int(bit) for bit in bits] + [0] * (len(generator) - 1)
    for start in range(len(bits)):
        if rest[start]:
            for offset, bit in enumerate(generator):
                rest[start + offset] ^= int(bit)
    return "".join(map(str, rest[len(bits):]))


assert internet_checksum(bytes.fromhex("0001f203f4f5f6f7")) == 0x220D
assert crc32(b"123456789") == 0xCBF43926
assert crc_remainder("1101011011", "10011") == "1110"
```

#### C

```c
#include <assert.h>
#include <stddef.h>
#include <stdint.h>

/* Returns the 16-bit one's complement checksum of length bytes. */
static uint16_t internet_checksum(const uint8_t *bytes, size_t length) {
    uint32_t total = 0;
    for (size_t i = 0; i < length; i += 2)
        total += (uint32_t)bytes[i] << 8 | (i + 1 < length ? bytes[i + 1] : 0);
    while (total > 0xFFFF) total = (total & 0xFFFF) + (total >> 16);
    return (uint16_t)~total;
}

/* Returns the CRC-32 of length bytes. */
static uint32_t crc32(const uint8_t *bytes, size_t length) {
    uint32_t crc = 0xFFFFFFFF;
    for (size_t i = 0; i < length; i++) {
        crc ^= bytes[i];
        for (int bit = 0; bit < 8; bit++) crc = (crc >> 1) ^ (crc & 1 ? 0xEDB88320 : 0);
    }
    return ~crc;
}

int main(void) {
    const uint8_t words[] = {0x00, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7};
    assert(internet_checksum(words, sizeof words) == 0x220d);
    assert(crc32((const uint8_t *)"123456789", 9) == 0xCBF43926);
}
```

#### C++

```cpp
#include <cassert>
#include <cstdint>
#include <string_view>
#include <vector>

/// Returns the 16-bit one's complement checksum of the bytes.
std::uint16_t internet_checksum(const std::vector<std::uint8_t>& bytes) {
    std::uint32_t total = 0;
    for (std::size_t i = 0; i < bytes.size(); ++i) total += i % 2 == 0 ? bytes[i] << 8 : bytes[i];
    while (total > 0xFFFF) total = (total & 0xFFFF) + (total >> 16);
    return static_cast<std::uint16_t>(~total);
}

/// Returns the CRC-32 of the text.
std::uint32_t crc32(std::string_view text) {
    std::uint32_t crc = 0xFFFFFFFF;
    for (const char character : text) {
        crc ^= static_cast<std::uint8_t>(character);
        for (int bit = 0; bit < 8; ++bit) crc = (crc >> 1) ^ (crc & 1 ? 0xEDB88320 : 0);
    }
    return ~crc;
}

int main() {
    assert(internet_checksum({0x00, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7}) == 0x220d);
    assert(crc32("123456789") == 0xCBF43926);
}
```

#### C# (.NET)

```csharp
if (InternetChecksum([0x00, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7]) != 0x220d) throw new Exception("checksum");
if (Crc32("123456789"u8.ToArray()) != 0xCBF43926) throw new Exception("crc");

// Returns the 16-bit one's complement checksum of the bytes.
static ushort InternetChecksum(byte[] bytes)
{
    uint total = 0;
    for (var i = 0; i < bytes.Length; i++) total += i % 2 == 0 ? (uint)bytes[i] << 8 : bytes[i];
    while (total > 0xFFFF) total = (total & 0xFFFF) + (total >> 16);
    return (ushort)~total;
}

// Returns the CRC-32 of the bytes.
static uint Crc32(byte[] bytes)
{
    var crc = 0xFFFFFFFF;
    foreach (var value in bytes)
    {
        crc ^= value;
        for (var bit = 0; bit < 8; bit++) crc = (crc >> 1) ^ ((crc & 1) == 1 ? 0xEDB88320 : 0);
    }
    return ~crc;
}
```

#### Go

```go
package main

// internetChecksum returns the 16-bit one's complement checksum of bytes.
func internetChecksum(bytes []byte) uint16 {
	total := uint32(0)
	for i, value := range bytes {
		if i%2 == 0 {
			total += uint32(value) << 8
		} else {
			total += uint32(value)
		}
	}
	for total > 0xFFFF {
		total = total&0xFFFF + total>>16
	}
	return ^uint16(total)
}

// crc32 returns the CRC-32 of bytes; the package hash/crc32 is faster.
func crc32(bytes []byte) uint32 {
	crc := ^uint32(0)
	for _, value := range bytes {
		crc ^= uint32(value)
		for range 8 {
			lowest := crc & 1
			crc = crc>>1 ^ lowest*0xEDB88320
		}
	}
	return ^crc
}

func main() {
	words := []byte{0x00, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7}
	if internetChecksum(words) != 0x220d || crc32([]byte("123456789")) != 0xCBF43926 {
		panic("check failed")
	}
}
```

#### Java

```java
public class Main {
    /** Returns the 16-bit one's complement checksum of the bytes. */
    static int internetChecksum(byte[] bytes) {
        int total = 0;
        for (int i = 0; i < bytes.length; i++) total += (bytes[i] & 0xFF) << (i % 2 == 0 ? 8 : 0);
        while (total > 0xFFFF) total = (total & 0xFFFF) + (total >>> 16);
        return ~total & 0xFFFF;
    }

    /** Returns the CRC-32 of the bytes; >>> shifts in zeros because int is signed. */
    static int crc32(byte[] bytes) {
        int crc = -1;
        for (byte value : bytes) {
            crc ^= value & 0xFF;
            for (int bit = 0; bit < 8; bit++) crc = (crc >>> 1) ^ ((crc & 1) == 1 ? 0xEDB88320 : 0);
        }
        return ~crc;
    }

    public static void main(String[] args) {
        byte[] words = {0x00, 0x01, (byte) 0xf2, 0x03, (byte) 0xf4, (byte) 0xf5, (byte) 0xf6, (byte) 0xf7};
        if (internetChecksum(words) != 0x220d) throw new AssertionError("checksum");
        if (crc32("123456789".getBytes()) != 0xCBF43926) throw new AssertionError("crc");
    }
}
```

#### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the 16-bit one's complement checksum of the bytes. */
function internetChecksum(bytes) {
  let total = bytes.reduce((sum, value, i) => sum + (i % 2 === 0 ? value * 256 : value), 0);
  while (total > 0xffff) total = (total % 65536) + Math.floor(total / 65536);
  return 0xffff - total;
}

/** Returns the CRC-32 of the bytes; ">>> 0" turns the result into an unsigned number. */
function crc32(bytes) {
  let crc = 0xffffffff;
  for (const value of bytes) {
    crc ^= value;
    for (let bit = 0; bit < 8; bit += 1) crc = (crc >>> 1) ^ (crc & 1 ? 0xedb88320 : 0);
  }
  return ~crc >>> 0;
}

assert.equal(internetChecksum([0x00, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7]), 0x220d);
assert.equal(crc32(new TextEncoder().encode('123456789')), 0xcbf43926);
```

#### Rust

```rust
/// Returns the 16-bit one's complement checksum of the bytes.
fn internet_checksum(bytes: &[u8]) -> u16 {
    let mut total: u32 = bytes
        .chunks(2)
        .map(|pair| u32::from(pair[0]) << 8 | u32::from(*pair.get(1).unwrap_or(&0)))
        .sum();
    while total > 0xFFFF {
        total = (total & 0xFFFF) + (total >> 16);
    }
    !(total as u16)
}

/// Returns the CRC-32 of the bytes.
fn crc32(bytes: &[u8]) -> u32 {
    let mut crc = u32::MAX;
    for &byte in bytes {
        crc ^= u32::from(byte);
        for _ in 0..8 {
            crc = (crc >> 1) ^ (if crc & 1 == 1 { 0xEDB8_8320 } else { 0 });
        }
    }
    !crc
}

fn main() {
    assert_eq!(internet_checksum(&[0x00, 0x01, 0xf2, 0x03, 0xf4, 0xf5, 0xf6, 0xf7]), 0x220d);
    assert_eq!(crc32(b"123456789"), 0xCBF4_3926);
}
```

## Shortcuts

- The number of CRC bits is the length of the generator in bits minus 1.
- `x⁴ + x + 1` is written 10011.
- XOR has no borrow: equal bits give 0, different bits give 1.

## Traps

- Append as many zeros as the **degree** of the generator, not as many as its length.
- The remainder must keep its leading zeros, so it always has exactly `r` bits.
- The Internet checksum does not notice two swapped 16-bit words.
- The IPv4 checksum covers only the header. TCP and UDP cover the data and a pseudo-header with the IP addresses.
- Detecting an error does not correct it. The frame is usually dropped.

## Revision sheet

- detect e errors: d >= e + 1; correct e errors: d >= 2e + 1
- CRC: append r zeros, divide with XOR, send the remainder
- generator of degree r gives r check bits
- CRC finds all bursts of length <= r
- factor (x + 1) finds all odd numbers of errors
- Internet checksum: one's complement sum of 16-bit words, then complement
- receiver of a checksum expects ffff
- CRC is no protection against attackers; use HMAC

## Connections

Damaged frames are dropped and must be sent again, which is the job of [sliding-window-protocols](sliding-window-protocols.md).

## Sources

RFC 1071 describes how to compute the Internet checksum and contains the example used here.
