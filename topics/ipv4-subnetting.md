---
slug: ipv4-subnetting
kind: topic
title: IPv4 addresses, subnetting and CIDR
summary: An IPv4 address has 32 bits; the prefix length says how many of them name the network and how many the host.
syllabus:
- cs:computer-networks/ipv4-fragmentation-cidr-notation-network-address-translation
prerequisites:
- network-layering
sources:
- label: RFC 791
  url: https://www.rfc-editor.org/rfc/rfc791
- label: RFC 1918
  url: https://www.rfc-editor.org/rfc/rfc1918
- label: RFC 4632
  url: https://www.rfc-editor.org/rfc/rfc4632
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

An IPv4 address has 32 bits. In CIDR notation, `192.168.10.77/26` means that the first 26 bits name the network and the last 6 bits the host. Subnetting cuts a network into smaller ones, and aggregation joins neighbours into a larger one.

## Intuition

It works like a phone number with an area code. Everybody with the same area code is reached locally. For all others you go through the exchange, which here is the router. CIDR allows the area code to have any length.

## Definitions and theorems

- **Subnet mask:** ones for the network part, zeros for the host part. A /26 has the mask 255.255.255.192.
- **Network address:** all host bits 0. **Broadcast address:** all host bits 1. Neither is given to a host.
- **Usable hosts:** `2^h - 2` for `h` host bits. Exceptions are /31 for links between two routers and /32 for a single address.
- **Same network?** Two hosts are in the same subnet if (address AND mask) is equal.

| Old class | First byte | Default prefix |
| --- | --- | --- |
| A | 1 to 126 | /8 |
| B | 128 to 191 | /16 |
| C | 192 to 223 | /24 |
| D (multicast) | 224 to 239 | none |
| E (reserved) | 240 to 255 | none |

| Special range | Use |
| --- | --- |
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | private networks |
| 127.0.0.0/8 | the host itself (loopback) |
| 169.254.0.0/16 | automatic address when DHCP fails |
| 0.0.0.0/0 | default route, matches everything |

**Aggregation:** networks can be joined into one prefix if they have equal size, are neighbours, their count is a power of two, and the first one starts at a multiple of the total size.

### Industry and security view

- Plan addresses with reserve and in blocks, so that routes can be aggregated.
- Separate subnets for users, servers, guests and management limit the damage of a break-in. Firewalls then control the traffic between them.
- Packets that arrive from the Internet with a private source address are false and must be dropped.
- In cloud networks, a rule that opens a port to `0.0.0.0/0` opens it to the whole world. This is a very common mistake.

## Formulas

```text
hosts in a /p           = 2^(32 - p) - 2
subnets when going from /p to /q = 2^(q - p)
block size in the last mixed byte = 256 - mask byte
```

## Worked examples

**Find everything for 192.168.10.77/26.** The mask byte is 192, so the blocks have size 64: 0, 64, 128, 192. The address 77 lies in the block starting at 64.

- network 192.168.10.64, broadcast 192.168.10.127
- hosts .65 to .126, that is `2⁶ - 2 = 62`

**Different sizes (VLSM).** From 10.0.0.0/24, serve 100, 50 and 20 hosts. Start with the largest: 100 hosts need /25 (10.0.0.0/25), 50 need /26 (10.0.0.128/26), and 20 need /27 (10.0.0.192/27). 10.0.0.224/27 remains free.

**Aggregation.** 200.10.4.0/24 to 200.10.7.0/24 are four networks, and 4 is a multiple of 4. The result is 200.10.4.0/22.

### Network, broadcast and host count in eight languages

#### Python

```python
"""IPv4 subnet calculations by hand; the standard module ipaddress confirms them."""
import ipaddress


def to_number(address):
    """Return a dotted address as a 32-bit number."""
    number = 0
    for part in address.split("."):
        number = number << 8 | int(part)
    return number


def to_text(number):
    """Return a 32-bit number as a dotted address."""
    return ".".join(str(number >> shift & 255) for shift in (24, 16, 8, 0))


def subnet(address, prefix):
    """Return (network, broadcast, usable hosts) for a prefix from 0 to 30."""
    host_mask = (1 << (32 - prefix)) - 1
    network = to_number(address) & ~host_mask
    return to_text(network), to_text(network | host_mask), host_mask - 1


assert subnet("192.168.10.77", 26) == ("192.168.10.64", "192.168.10.127", 62)
assert ipaddress.ip_interface("192.168.10.77/26").network.broadcast_address.exploded == "192.168.10.127"
four = [ipaddress.ip_network(f"200.10.{n}.0/24") for n in range(4, 8)]
assert list(ipaddress.collapse_addresses(four)) == [ipaddress.ip_network("200.10.4.0/22")]
```

#### C

```c
#include <arpa/inet.h>
#include <assert.h>
#include <stdint.h>

/* Returns a dotted address as a number in host byte order. */
static uint32_t to_number(const char *address) {
    struct in_addr parsed;
    assert(inet_pton(AF_INET, address, &parsed) == 1);
    return ntohl(parsed.s_addr);
}

/* Returns the bits of the host part; prefix is 1 to 32, since a shift by 32 is undefined in C. */
static uint32_t host_mask(int prefix) { return prefix == 32 ? 0 : UINT32_MAX >> prefix; }

int main(void) {
    uint32_t network = to_number("192.168.10.77") & ~host_mask(26);
    assert(network == to_number("192.168.10.64"));
    assert((network | host_mask(26)) == to_number("192.168.10.127"));
    assert(host_mask(26) - 1 == 62);
}
```

#### C++

```cpp
#include <cassert>
#include <cstdint>
#include <sstream>
#include <string>

/// Returns a dotted address as a number.
std::uint32_t to_number(const std::string& address) {
    std::istringstream parts(address);
    std::uint32_t number = 0;
    for (std::string part; std::getline(parts, part, '.');) number = number << 8 | static_cast<std::uint32_t>(std::stoul(part));
    return number;
}

struct Subnet {
    std::uint32_t network, broadcast, hosts;
};

/// Computes the subnet of an address for a prefix from 1 to 30.
Subnet subnet_of(const std::string& address, int prefix) {
    const std::uint32_t host_mask = UINT32_MAX >> prefix;
    const std::uint32_t network = to_number(address) & ~host_mask;
    return {network, network | host_mask, host_mask - 1};
}

int main() {
    const auto [network, broadcast, hosts] = subnet_of("192.168.10.77", 26);
    assert(network == to_number("192.168.10.64") && broadcast == to_number("192.168.10.127") && hosts == 62);
}
```

#### C# (.NET)

```csharp
var hostMask = uint.MaxValue >> 26;
var network = ToNumber("192.168.10.77") & ~hostMask;
if (ToText(network) != "192.168.10.64") throw new Exception("network");
if (ToText(network | hostMask) != "192.168.10.127" || hostMask - 1 != 62) throw new Exception("broadcast");

// Returns a dotted address as a number.
static uint ToNumber(string address) => address.Split('.').Aggregate(0u, (number, part) => number << 8 | uint.Parse(part));

// Returns a number as a dotted address.
static string ToText(uint number) => string.Join('.', new[] { 24, 16, 8, 0 }.Select(shift => number >> shift & 255));
```

#### Go

```go
package main

import "net/netip"

func main() {
	address := netip.MustParsePrefix("192.168.10.77/26")
	network := address.Masked()
	if network.String() != "192.168.10.64/26" {
		panic("network")
	}
	bytes := network.Addr().As4()
	bytes[3] |= 0xFF >> (26 - 24) // set the host bits, which all lie in the last byte
	if netip.AddrFrom4(bytes).String() != "192.168.10.127" {
		panic("broadcast")
	}
	if !network.Contains(netip.MustParseAddr("192.168.10.100")) || 1<<(32-26)-2 != 62 {
		panic("hosts")
	}
}
```

#### Java

```java
public class Main {
    /** Returns a dotted address as a number; long avoids negative values. */
    static long toNumber(String address) {
        long number = 0;
        for (String part : address.split("\\.")) number = number << 8 | Integer.parseInt(part);
        return number;
    }

    public static void main(String[] args) {
        long hostMask = (1L << (32 - 26)) - 1;
        long network = toNumber("192.168.10.77") & ~hostMask;
        if (network != toNumber("192.168.10.64")) throw new AssertionError("network");
        if ((network | hostMask) != toNumber("192.168.10.127") || hostMask - 1 != 62) throw new AssertionError("broadcast");
    }
}
```

#### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns a dotted address as a number; ">>> 0" keeps it unsigned. */
const toNumber = (address) => address.split('.').reduce((number, part) => (number << 8 | Number(part)) >>> 0, 0);

/** Returns a number as a dotted address. */
const toText = (number) => [24, 16, 8, 0].map((shift) => number >>> shift & 255).join('.');

const hostMask = 0xffffffff >>> 26;
const network = (toNumber('192.168.10.77') & ~hostMask) >>> 0;
assert.equal(toText(network), '192.168.10.64');
assert.equal(toText(network | hostMask), '192.168.10.127');
assert.equal(hostMask - 1, 62);
```

#### Rust

```rust
use std::net::Ipv4Addr;

/// Returns (network, broadcast, usable hosts) for a prefix from 1 to 30.
fn subnet(address: Ipv4Addr, prefix: u32) -> (Ipv4Addr, Ipv4Addr, u32) {
    let host_mask = u32::MAX >> prefix;
    let network = u32::from(address) & !host_mask;
    (network.into(), (network | host_mask).into(), host_mask - 1)
}

fn main() {
    let expected = (Ipv4Addr::new(192, 168, 10, 64), Ipv4Addr::new(192, 168, 10, 127), 62);
    assert_eq!(subnet(Ipv4Addr::new(192, 168, 10, 77), 26), expected);
}
```

## Shortcuts

- Mask bytes: 128, 192, 224, 240, 248, 252, 254, 255. Block size = 256 - mask byte.
- /24 has 256 addresses. Each step doubles or halves: /25 = 128, /23 = 512.
- The network address is the largest multiple of the block size that is not above the address.

## Traps

- Subtract 2 for hosts, but not when the question asks for **addresses**.
- 100 hosts fit into /25, and so do 126, but 127 do not.
- 172.16.0.0/12 ends at 172.31.255.255.
- Four neighbouring networks starting at 200.10.6.0/24 do **not** form one /22, because 6 is not a multiple of 4.
- In modern networks, classes play no role. Use them only if the question says "classful".

## Revision sheet

- hosts = 2^(32 - p) - 2
- block = 256 - mask byte
- network = address AND mask; broadcast = network OR inverted mask
- going from /p to /q gives 2^(q - p) subnets
- private: 10/8, 172.16/12, 192.168/16
- VLSM: largest need first
- aggregation: equal size, neighbours, power of two, aligned start
- /30 = 2 hosts, /29 = 6, /28 = 14, /27 = 30, /26 = 62, /25 = 126, /24 = 254

## Connections

Routers use prefixes in [ip-forwarding](ip-forwarding.md). Private addresses need [network-address-translation](network-address-translation.md).

## Sources

RFC 791 defines IPv4, RFC 1918 the private ranges, and RFC 4632 CIDR.
