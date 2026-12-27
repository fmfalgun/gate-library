---
slug: hamming-code
kind: topic
title: 'Hamming code: correcting single-bit errors'
summary: Parity bits at the positions 1, 2, 4, 8 and so on let the receiver compute the position of a single wrong bit.
syllabus:
- cs:computer-networks/data-link-layer-error-detection-medium-access-control-ethernet
prerequisites:
- error-detection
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

A Hamming code adds several parity bits to the data. Each of them checks a different group of positions. If one bit is damaged, the failed checks together spell its position, and the receiver simply flips it back.

## Intuition

It is a guessing game with yes-or-no questions: "Is the wrong position in this group?" With 3 questions you can tell 8 cases apart: 7 positions, or no error.

## Definitions and theorems

- Positions are numbered from 1. Parity bits stand at the powers of two: 1, 2, 4, 8 and so on. Data bits fill the rest.
- Parity bit `p` checks all positions whose binary number contains `p`: bit 1 checks 1, 3, 5, 7; bit 2 checks 2, 3, 6, 7; bit 4 checks 4, 5, 6, 7.
- **Syndrome:** the sum of the parity positions whose check fails. It is 0 if all is well, and otherwise the position of the wrong bit.
- The smallest distance is 3: the code corrects 1 error **or** detects 2.
- One more parity bit over everything gives distance 4 (SECDED): correct one error **and** detect two.

### Industry and security view

- Server memory with ECC uses SECDED codes. Radio, storage and satellites use stronger codes, such as Reed-Solomon and LDPC.
- Networks with a short round trip usually detect and repeat. Correction pays off when repeating is slow or impossible.
- The Rowhammer attack flips memory bits on purpose. ECC makes it harder, but does not stop it completely.

## Formulas

```text
2^r ≥ m + r + 1      (m data bits, r parity bits)
code rate = m / (m + r)
```

## Worked examples

**Encode 1011** with even parity. The positions 3, 5, 6, 7 hold 1, 0, 1, 1.

- p1 checks 3, 5, 7: 1 + 0 + 1 is even, so p1 = 0
- p2 checks 3, 6, 7: 1 + 1 + 1 is odd, so p2 = 1
- p4 checks 5, 6, 7: 0 + 1 + 1 is even, so p4 = 0

The code word is 0110011. If position 5 is damaged, 0110111 arrives. The checks 1 and 4 fail, and 1 + 4 = 5.

```python
"""Hamming code of any length with even parity."""


def encode(data):
    """Return the code word for a text of data bits."""
    parity_count = 0
    while 2**parity_count < len(data) + parity_count + 1:
        parity_count += 1
    word = [0] * (len(data) + parity_count + 1)  # index 0 stays unused
    rest = iter(data)
    for position in range(1, len(word)):
        if position & (position - 1):  # not a power of two
            word[position] = int(next(rest))
    for power in range(parity_count):
        word[2**power] = sum(word[i] for i in range(1, len(word)) if i & 2**power) % 2
    return "".join(map(str, word[1:]))


def wrong_position(word):
    """Return the position of a single wrong bit, or 0 if there is none."""
    result = 0
    for position, bit in enumerate(word, start=1):
        if bit == "1":
            result ^= position  # the XOR of all positions with a 1 is the syndrome
    return result


assert encode("1011") == "0110011"
assert wrong_position("0110011") == 0
assert wrong_position("0110111") == 5
assert len(encode("1" * 8)) == 12 and len(encode("1" * 64)) == 71
```

## Shortcuts

- Syndrome = XOR of all positions that hold a 1.
- Parity bits for 4, 11, 26 and 57 data bits: 3, 4, 5 and 6.

## Traps

- The formula contains the parity bits themselves: `m + r + 1`, not `m + 1`.
- Two errors lead to a wrong "correction" without the additional parity bit.
- Check the numbering of the question: some count positions from the right.
- Check whether even or odd parity is wanted.

## Revision sheet

- 2^r ≥ m + r + 1
- parity bits at 1, 2, 4, 8, ...
- syndrome = position of the wrong bit, 0 = no error
- distance 3: correct 1 or detect 2
- SECDED: distance 4, one more parity bit
- (7,4), (15,11), (31,26)

## Connections

Distance and detection are explained in [error-detection](error-detection.md).

## Sources

The code word and the lengths are checked by the program above.
