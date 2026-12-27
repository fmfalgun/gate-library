---
slug: physical-layer
kind: topic
title: 'Physical layer: media, encoding and channel capacity'
summary: The physical layer turns bits into signals; bandwidth and noise set an upper limit to the data rate.
syllabus:
- net:network-engineering/physical-media-and-devices
prerequisites:
- network-layering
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

The physical layer sends bits as voltage, light or radio waves. The medium, the encoding and the noise decide how fast and how far this works. Nyquist and Shannon give the limits.

## Intuition

Talking in a loud room: speak faster and the other side misses words. The wider the range of tones and the quieter the room, the more information gets through.

## Definitions and theorems

| Medium | Typical reach | Strength | Weakness |
| --- | --- | --- | --- |
| Twisted pair (copper) | 100 m | cheap, carries power (PoE) | interference, short |
| Multimode fibre | some 100 m | fast, no electrical interference | more expensive |
| Single-mode fibre | many km | very fast and far | precise, expensive optics |
| Radio | m to km | no cable | shared, disturbed, can be overheard |

- **Bit rate** is bits per second. **Baud rate** is signal changes per second. With `L` signal levels, one change carries `log2 L` bits.
- **NRZ:** 1 = high, 0 = low. Long runs without change lose the clock.
- **Manchester:** a change in the middle of each bit. It carries its own clock, but needs twice the baud rate.
- **4B/5B, 8B/10B, 64B/66B:** add some bits so that changes occur often enough.
- **Modulation:** amplitude, frequency or phase carry the bits. QAM combines amplitude and phase: 256-QAM carries 8 bits per symbol.
- **Simplex, half duplex, full duplex:** one direction, one at a time, or both at once.

### Industry and security view

- Cat 6A copper carries 10 Gbps over 100 m. Longer or faster links use fibre.
- Dirty fibre connectors and bent cables are common faults. Check the received light level.
- Copper radiates and can be tapped, and fibre can be tapped by bending it. Lock cable rooms, switch off unused sockets, and encrypt important links.

## Formulas

```text
Nyquist (no noise)  : C = 2 × B × log2(L)
Shannon (with noise): C = B × log2(1 + S/N)
S/N in dB           = 10 × log10(S/N)
bit rate            = baud rate × log2(L)
```

## Worked examples

A telephone channel has 3000 Hz and a signal-to-noise ratio of 30 dB. 30 dB means a factor of 1000, so `C = 3000 × log2(1001) = 29.9` kbps. Without noise and with 4 levels, Nyquist gives `2 × 3000 × 2 = 12` kbps. If both are given, the **smaller** value counts.

```python
"""Channel limits and Manchester encoding."""
from math import log2


def shannon_capacity(bandwidth, decibels):
    """Return the highest error-free bit rate for a signal-to-noise ratio in dB."""
    return bandwidth * log2(1 + 10 ** (decibels / 10))


def nyquist_rate(bandwidth, levels):
    """Return the highest bit rate of a channel without noise."""
    return 2 * bandwidth * log2(levels)


def manchester(bits):
    """Encode with the IEEE 802.3 rule: 0 is high-low, 1 is low-high."""
    return " ".join({"0": "HL", "1": "LH"}[bit] for bit in bits)


assert round(shannon_capacity(3000, 30) / 1000, 1) == 29.9
assert nyquist_rate(3000, 4) == 12000
assert manchester("1001") == "LH HL HL LH"
```

## Shortcuts

- 3 dB = factor 2, 10 dB = factor 10, 30 dB = factor 1000.
- For a large S/N: `C ≈ B × dB / 3`.

## Traps

- Convert dB before you use Shannon's formula.
- Manchester needs a baud rate of twice the bit rate.
- More levels need less noise. They do not help without limit.

## Revision sheet

- Nyquist: 2B log2 L; Shannon: B log2(1 + S/N)
- use the smaller of the two
- dB = 10 log10
- Manchester: own clock, 50% efficiency; 4B/5B: 80%
- QAM-256 = 8 bits per symbol
- copper 100 m, fibre for distance

## Connections

Rates and delays are used in [network-performance-metrics](network-performance-metrics.md).

## Sources

The numbers are recomputed by the program above.
