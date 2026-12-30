---
title: "DCCN 7: IP addressing and subnetting, all numericals solved"
date: 2026-12-30T15:00:00+05:45
description: "IP address, subnet mask, CIDR and subnetting, with every subnetting question from 2015 to 2022 solved, plus IPv4 against IPv6."
tags: ["DCCN"]
---

A subnetting numerical has appeared in every paper here except 2021. The method never changes: count the bits, find the block size, write the table. Five minutes, full marks.

**In this post**

- [IP address, subnet mask, subnetting and CIDR](#basics)
- [The method for any subnetting question](#method)
- [201.70.64.0, six subnets (2022)](#q2022)
- [192.167.0.0, six subnets (2017)](#q2017)
- [192.168.10.1/26 (2018)](#q2018)
- [192.168.10.0/27 (2019)](#q2019)
- [Network and broadcast address (2019)](#q2019b)
- [Are devices A and B on the same subnet? (2016)](#q2016)
- [CIDR, and mask 255.255.240.0 (2015)](#q2015)
- [IPv4 compared with IPv6](#ipv4-ipv6)

## What are IP address, subnet mask, subnetting and CIDR? {#basics}

*Asked: 2017 Q1, 2022 A1(a), 2015 Q9*

**IP address.** A logical address that identifies a device on a network uniquely. An IPv4 address has **32 bits**, written as four decimal numbers from 0 to 255 with dots, for example 192.168.10.1. It has two parts: the **network ID** (which network) and the **host ID** (which device in that network).

| Class | First octet | Default mask | Network / host bits | Use |
|---|---|---|---|---|
| A | 1 to 126 | 255.0.0.0 (/8) | 8 / 24 | Very large networks |
| B | 128 to 191 | 255.255.0.0 (/16) | 16 / 16 | Medium networks |
| C | 192 to 223 | 255.255.255.0 (/24) | 24 / 8 | Small networks |
| D | 224 to 239 | - | - | Multicast |
| E | 240 to 255 | - | - | Reserved, research |

127.x.x.x is kept for loopback testing. Private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16.

**Subnet mask.** A 32-bit number with 1s in the network (and subnet) part and 0s in the host part. ANDing an IP address with the mask gives the network address.

```text
IP address   192.168.10.70    11000000.10101000.00001010.01000110
Mask         255.255.255.192  11111111.11111111.11111111.11000000
AND          192.168.10.64    11000000.10101000.00001010.01000000
```

**Subnetting.** Dividing one large network into smaller networks (subnets) by **borrowing bits from the host part** and using them as subnet bits.

![Three host bits borrowed as subnet bits](subnet-bits.svg)

Its benefits: smaller broadcast domains and less traffic, better security between departments, easier management, and less waste of addresses.

**CIDR (Classless Inter-Domain Routing).** A method of giving and writing IP addresses without classes A, B and C. The network part can have *any* length, shown after a slash: 201.70.64.0**/27** means 27 network bits. It wastes fewer addresses, and many small routes can be joined into one (supernetting, or route aggregation), so routing tables are smaller.

## The method for any subnetting question {#method}

Let *n* = borrowed bits and *h* = host bits left.

```text
Number of subnets        = 2^n
Usable hosts per subnet  = 2^h - 2      (minus network and broadcast address)
Block size               = 256 - last non-zero octet of the mask
Broadcast                = next subnet - 1
First host               = subnet + 1
Last host                = broadcast - 1
```

| Prefix | Mask | Borrowed from class C | Subnets | Block size | Usable hosts |
|---|---|---|---|---|---|
| /25 | 255.255.255.128 | 1 | 2 | 128 | 126 |
| /26 | 255.255.255.192 | 2 | 4 | 64 | 62 |
| /27 | 255.255.255.224 | 3 | 8 | 32 | 30 |
| /28 | 255.255.255.240 | 4 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 5 | 32 | 8 | 6 |
| /30 | 255.255.255.252 | 6 | 64 | 4 | 2 |

> **The "−2 subnets" rule.** Old books (RFC 950) do not use the first subnet (all 0s) and the last one (all 1s), so they write 2^n − 2 valid subnets. Modern routers use all of them. Where a question asks for "valid subnets", give 2^n and add one line on the old rule. That covers both markers.

## A company is granted the site address 201.70.64.0 and needs six subnets. Design the subnets. {#q2022}

*Asked: 2022 A1(a) (6 of 12)*

Start with the definitions of IP address, subnet mask, CIDR and subnetting [from above](#basics). Then:

**Step 1. Class.** The first octet is 201, so it is **class C**. Default mask 255.255.255.0 (/24), 8 host bits.

**Step 2. Bits to borrow.** We need 6 subnets. 2² = 4 is too small, and 2³ = 8 ≥ 6. So borrow **3 bits**.

**Step 3. New mask.** 24 + 3 = **/27**

```text
11111111.11111111.11111111.11100000 = 255.255.255.224
```

**Step 4. Hosts per subnet.** Host bits left = 5, so 2⁵ = 32 addresses, and 32 − 2 = **30 usable hosts**.

**Step 5. Block size** = 256 − 224 = **32**

| Subnet | Subnetwork address | Usable host range | Broadcast address | Hosts |
|---|---|---|---|---|
| 1 | 201.70.64.0 | 201.70.64.1 to .30 | 201.70.64.31 | 30 |
| 2 | 201.70.64.32 | 201.70.64.33 to .62 | 201.70.64.63 | 30 |
| 3 | 201.70.64.64 | 201.70.64.65 to .94 | 201.70.64.95 | 30 |
| 4 | 201.70.64.96 | 201.70.64.97 to .126 | 201.70.64.127 | 30 |
| 5 | 201.70.64.128 | 201.70.64.129 to .158 | 201.70.64.159 | 30 |
| 6 | 201.70.64.160 | 201.70.64.161 to .190 | 201.70.64.191 | 30 |
| 7 | 201.70.64.192 | 201.70.64.193 to .222 | 201.70.64.223 | 30 |
| 8 | 201.70.64.224 | 201.70.64.225 to .254 | 201.70.64.255 | 30 |

The company uses any **six** of these, for example subnets 1 to 6, and keeps two for the future.

## A company is granted the site address 192.167.0.0 and needs six subnets. Design the subnets. Is the given IP address usable or not? {#q2017}

*Asked: 2017 Q1 (12)*

Write the definitions [from above](#basics), then the design.

- First octet 192, so **class C**, default mask 255.255.255.0 (/24).
- 6 subnets needed: 2³ = 8 ≥ 6, so borrow **3 bits**.
- New mask = /27 = **255.255.255.224**
- Hosts per subnet = 2⁵ − 2 = **30**
- Block size = 256 − 224 = **32**

| Subnet | Subnetwork address | Usable host range | Broadcast address | Hosts |
|---|---|---|---|---|
| 1 | 192.167.0.0 | 192.167.0.1 to .30 | 192.167.0.31 | 30 |
| 2 | 192.167.0.32 | 192.167.0.33 to .62 | 192.167.0.63 | 30 |
| 3 | 192.167.0.64 | 192.167.0.65 to .94 | 192.167.0.95 | 30 |
| 4 | 192.167.0.96 | 192.167.0.97 to .126 | 192.167.0.127 | 30 |
| 5 | 192.167.0.128 | 192.167.0.129 to .158 | 192.167.0.159 | 30 |
| 6 | 192.167.0.160 | 192.167.0.161 to .190 | 192.167.0.191 | 30 |
| 7 | 192.167.0.192 | 192.167.0.193 to .222 | 192.167.0.223 | 30 |
| 8 | 192.167.0.224 | 192.167.0.225 to .254 | 192.167.0.255 | 30 |

Six are given to the departments and two are spare.

**Is the given address usable?** **No, 192.167.0.0 can't be given to a host.** All its host bits are 0, so it is the **network address**, which names the network itself. In the same way 192.167.0.255 can't be used, because it is the broadcast address. The first usable host address is 192.167.0.1.

One more point worth a line: 192.167.0.0 is a **public** address. The private range is 192.**168**.0.0, so this block must be given by an ISP or an Internet registry.

## Consider a network with IP address 192.168.10.1/26. Find the subnets, valid hosts and broadcast addresses. {#q2018}

*Asked: 2018 B3 (8)*

**Given:** 192.168.10.1/26, class C, default /24.

- Mask = /26 = **255.255.255.192**
- Borrowed bits = 26 − 24 = 2. Host bits = 32 − 26 = 6.

**(a) Number of subnets** = 2² = **4**. Block size = 256 − 192 = 64, so the subnets are 192.168.10.**0**, .**64**, .**128** and .**192**.
(Under the old rule 2² − 2 = 2 valid subnets: .64 and .128.)

**(b) Valid hosts per subnet** = 2⁶ − 2 = **62**

**(c) and (d) Broadcast address and valid hosts of each subnet**

| Subnet | Network address | Valid hosts | Broadcast address |
|---|---|---|---|
| 1 | 192.168.10.0 | 192.168.10.1 to 192.168.10.62 | 192.168.10.63 |
| 2 | 192.168.10.64 | 192.168.10.65 to 192.168.10.126 | 192.168.10.127 |
| 3 | 192.168.10.128 | 192.168.10.129 to 192.168.10.190 | 192.168.10.191 |
| 4 | 192.168.10.192 | 192.168.10.193 to 192.168.10.254 | 192.168.10.255 |

The given address 192.168.10.1 is the first host of subnet 1. Its network is 192.168.10.0 and its broadcast address is **192.168.10.63**.

## For the network address 192.168.10.0/27, calculate the subnets, hosts and broadcast addresses. {#q2019}

*Asked: 2019 B3 (8, with the next question)*

- Mask = /27 = **255.255.255.224**
- Borrowed bits = 27 − 24 = 3. Host bits = 5.

**(a) Subnets** = 2³ = **8** (old rule: 2³ − 2 = 6)

**(b) Valid hosts per subnet** = 2⁵ − 2 = **30**

**(c) Valid subnets:** block size = 256 − 224 = 32, so 0, 32, 64, 96, 128, 160, 192, 224.

**(d) and (e) Broadcast address and valid hosts**

| Subnet | Valid hosts | Broadcast address |
|---|---|---|
| 192.168.10.0 | .1 to .30 | 192.168.10.31 |
| 192.168.10.32 | .33 to .62 | 192.168.10.63 |
| 192.168.10.64 | .65 to .94 | 192.168.10.95 |
| 192.168.10.96 | .97 to .126 | 192.168.10.127 |
| 192.168.10.128 | .129 to .158 | 192.168.10.159 |
| 192.168.10.160 | .161 to .190 | 192.168.10.191 |
| 192.168.10.192 | .193 to .222 | 192.168.10.223 |
| 192.168.10.224 | .225 to .254 | 192.168.10.255 |

## Identify the network and broadcast address for 192.168.0.3/25 and 10.10.1.97/23. {#q2019b}

*Asked: 2019 B3(b). Part (iii) is blank in the printed paper.*

**(i) 192.168.0.3/25**

Mask = 255.255.255.128, and the block size in the 4th octet = 256 − 128 = 128. The blocks are 0 to 127 and 128 to 255. Since 3 lies in 0 to 127:

- Network address = **192.168.0.0**
- Broadcast address = **192.168.0.127**

**(ii) 10.10.1.97/23**

Mask = 255.255.254.0, and the block size in the **3rd** octet = 256 − 254 = 2. The blocks are 0-1, 2-3, 4-5 and so on. The 3rd octet is 1, which lies in block 0-1.

```text
3rd octet of address:  1   = 00000001
3rd octet of mask:     254 = 11111110
AND                        = 00000000 = 0
```

- Network address = **10.10.0.0**
- Broadcast address = **10.10.1.255**

The trap is to answer 10.10.1.0 as the network. With /23 one bit of the third octet belongs to the host part.

## Device A is 172.16.17.30/20 and device B is 172.16.28.15/20. Are they on the same subnet? {#q2016}

*Asked: 2016 Q9 (8)*

Two devices are on the same subnet if **IP address AND subnet mask** gives the same network address for both.

Mask /20 = 11111111.11111111.11110000.00000000 = **255.255.240.0**

**Device A**

```text
172.16.17.30    10101100.00010000.00010001.00011110
255.255.240.0   11111111.11111111.11110000.00000000
---------------------------------------------------
AND             10101100.00010000.00010000.00000000 = 172.16.16.0
```

**Device B**

```text
172.16.28.15    10101100.00010000.00011100.00001111
255.255.240.0   11111111.11111111.11110000.00000000
---------------------------------------------------
AND             10101100.00010000.00010000.00000000 = 172.16.16.0
```

Both give **172.16.16.0**, so **devices A and B are on the same subnet**. They can talk to each other directly, without a router.

**Check by block size:** 256 − 240 = 16 in the third octet, so the subnets start at 0, 16, 32, 48 and so on. The subnet 172.16.16.0 runs up to 172.16.31.255. Both 17 and 28 lie between 16 and 31. Hosts per subnet = 2¹² − 2 = 4094.

## Define CIDR. A network on the Internet has a subnet mask of 255.255.240.0. What is the maximum number of hosts it can handle? {#q2015}

*Asked: 2015 Q9 (3+5)*

**CIDR (Classless Inter-Domain Routing)** is a method of allocating IP addresses and routing packets without the fixed classes A, B and C. The network prefix can be of any length and is written after a slash, as in 200.10.16.0/20. It was introduced in 1993 to slow down the use of IPv4 addresses and to keep routing tables small. An organisation gets a block close to the size it really needs, and many continuous blocks can be advertised as one route.

**Solution**

```text
255.255.240.0 = 11111111.11111111.11110000.00000000

Network bits (1s) = 8 + 8 + 4 = 20    so the prefix is /20
Host bits (0s)    = 32 - 20   = 12

Total addresses   = 2^12      = 4096
Usable hosts      = 4096 - 2  = 4094
```

**The network can handle a maximum of 4094 hosts.** Two addresses are subtracted because the one with all host bits 0 is the network address, and the one with all host bits 1 is the broadcast address.

## Compare and contrast IPv4 and IPv6. {#ipv4-ipv6}

*Asked: 2015 Q7 (8), 2018 B4(a)*

**IPv4** is the fourth version of the Internet Protocol and has 32-bit addresses. About 4.3 billion addresses are possible, and they have run out. **IPv6** is the newer version with 128-bit addresses, made mainly to solve this shortage and also to give a simpler header and better security.

IPv4 header (20 to 60 bytes):

![IPv4 header fields](ipv4-header.svg)

IPv6 header (fixed 40 bytes):

![IPv6 header fields](ipv6-header.svg)

| Basis | IPv4 | IPv6 |
|---|---|---|
| Address length | 32 bits | 128 bits |
| Number of addresses | 2³² (about 4.3 billion) | 2¹²⁸ (about 3.4 × 10³⁸) |
| Written in | Decimal with dots | Hexadecimal with colons |
| Example | 192.168.1.1 | 2001:db8::1 |
| Header size | 20 to 60 bytes, variable | 40 bytes, fixed |
| Header fields | 12, plus options | 8, simpler |
| Checksum in header | Yes | No |
| Options | In the header | In extension headers |
| Fragmentation | By the source and by routers | By the source only |
| Configuration | Manual or DHCP | Automatic (SLAAC) or DHCPv6 |
| Broadcast | Yes | No, multicast and anycast instead |
| Security (IPsec) | Optional, added later | Built into the design |
| Quality of service | Type of Service field | Traffic class and flow label |
| Address to MAC | ARP | Neighbour Discovery |
| Need for NAT | Yes, commonly | No |
| Life field | Time to live | Hop limit |

**Similarities:** both are connectionless, best-effort, network layer protocols. Both carry source and destination addresses in the header, and both work with TCP and UDP above them.

**Moving from IPv4 to IPv6:** *dual stack* (a device runs both), *tunnelling* (an IPv6 packet inside an IPv4 packet) and *header translation*.
