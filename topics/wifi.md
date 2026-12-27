---
slug: wifi
kind: topic
title: 'Wi-Fi: standards, connection and security'
summary: Wi-Fi shares a radio channel between all stations; the band, the channel width and the encryption decide speed and safety.
syllabus:
- net:network-engineering/switching-and-wireless
prerequisites:
- medium-access-control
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

Wi-Fi (IEEE 802.11) is a local network over radio. All stations of a channel share the time on air. The access point connects them with the cable network. WPA2 and WPA3 encrypt the traffic.

## Intuition

A group conversation in one room: only one person can speak at a time. Slow speakers make everybody wait. A second room, which is another channel, helps more than louder voices.

## Definitions and theorems

| Name | Standard | Bands |
| --- | --- | --- |
| Wi-Fi 4 | 802.11n | 2.4 and 5 GHz |
| Wi-Fi 5 | 802.11ac | 5 GHz |
| Wi-Fi 6 and 6E | 802.11ax | 2.4 and 5 GHz, 6E also 6 GHz |
| Wi-Fi 7 | 802.11be | 2.4, 5 and 6 GHz |

- **2.4 GHz:** far reach, but only three channels without overlap (1, 6, 11). **5 and 6 GHz:** more channels, shorter reach.
- **SSID:** name of the network. **BSSID:** MAC address of one access point.
- **Connecting:** find (beacon, probe), authenticate, associate, then the four-way handshake for the keys, then DHCP.
- **MIMO:** several antennas send several streams. **OFDMA:** one transmission serves several stations.

| Protection | Assessment |
| --- | --- |
| Open | no encryption |
| WEP, WPA | broken, do not use |
| WPA2-Personal | good with a long password; can be guessed offline |
| WPA3-Personal | protects against offline guessing |
| WPA2 or WPA3-Enterprise | own sign-in for everybody (802.1X) |

### Industry and security view

- Plan by measuring. More transmission power often makes things worse, because neighbours disturb each other.
- Use narrow channels where many access points stand close together.
- **Deauthentication:** faked messages throw stations out. Protected management frames (802.11w), required in WPA3, prevent this.
- **Evil twin:** a false access point with the same name. Defences are 802.1X with certificate checks, and TLS for all services.
- Put guests and smart devices into separate networks, and switch WPS off.

## Formulas

```text
dBm = 10 × log10(power in mW)
free-space loss in dB = 20 log10(d in km) + 20 log10(f in MHz) + 32.44
real throughput is often about half of the advertised rate
```

## Worked examples

20 dBm are 100 mW. At a distance of 10 m, the free-space loss at 2437 MHz is `-40 + 67.7 + 32.4 = 60.2` dB. The receiver gets about -40 dBm, which is excellent. Doubling the distance costs 6 dB more.

```python
"""Radio calculations for Wi-Fi planning."""
from math import log10


def to_dbm(milliwatts):
    """Return a power in dBm."""
    return 10 * log10(milliwatts)


def free_space_loss(kilometres, megahertz):
    """Return the loss in dB without any obstacles."""
    return 20 * log10(kilometres) + 20 * log10(megahertz) + 32.44


assert to_dbm(100) == 20 and to_dbm(1) == 0
assert round(free_space_loss(0.01, 2437), 1) == 60.2
assert round(free_space_loss(0.02, 2437) - free_space_loss(0.01, 2437), 1) == 6.0
assert round(free_space_loss(0.01, 5500) - free_space_loss(0.01, 2437), 1) == 7.1  # 5 GHz reaches less far
```

## Shortcuts

- -50 dBm excellent, -67 dBm good for calls, -80 dBm poor.
- Double the power = + 3 dB. Double the distance = - 6 dB.

## Traps

- Hiding the SSID is no protection.
- With WPA2-Personal, everybody who knows the password and records the handshake can read the others' traffic.
- A strong signal with many neighbours on the channel is still slow.

## Revision sheet

- CSMA/CA, shared medium, half duplex
- 2.4 GHz: channels 1, 6, 11
- WEP and WPA broken; WPA2 good, WPA3 better
- Enterprise = 802.1X
- 802.11w protects management frames
- 20 dBm = 100 mW

## Connections

Access to the medium is explained in [medium-access-control](medium-access-control.md), and 802.1X in [network-authentication](network-authentication.md).

## Sources

The standards belong to the IEEE 802.11 family. The numbers are recomputed above.
