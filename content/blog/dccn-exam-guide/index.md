---
title: "DCCN exam guide: every question from 2015 to 2022, answered"
date: 2026-12-30T20:00:00+05:45
description: "Start here. Purbanchal University BIT373CO Computer Network: seven past papers, each question linked to its answer, plus what repeats most and a formula sheet."
tags: ["DCCN"]
---

These notes answer the final papers of **BIT373CO Computer Network** (Purbanchal University, BIT sixth semester) for 2015, 2016, 2017, 2018, 2019, 2021 and 2022. The same questions return again and again, so I wrote one full answer for each topic instead of repeating it seven times. Find your question in the paper lists below and follow the link.

**On this page**

- [The ten notes](#notes)
- [What repeats most](#repeats)
- [How to spend the three hours](#time)
- [Formula sheet](#formulas)
- Papers: [2015](#p2015), [2016](#p2016), [2017](#p2017), [2018](#p2018), [2019](#p2019), [2021](#p2021), [2022](#p2022)

## The ten notes {#notes}

1. [Network models, OSI and TCP/IP](/blog/dccn-1-network-models/)
2. [Transmission, line coding, multiplexing and media](/blog/dccn-2-physical-layer/)
3. [Error detection and correction](/blog/dccn-3-error-control/)
4. [Framing, sliding window, ARQ, HDLC and PPP](/blog/dccn-4-data-link-layer/)
5. [MAC, LLC, Ethernet, token ring, token bus, ATM](/blog/dccn-5-mac-and-lan/)
6. [Switching, routing and congestion control](/blog/dccn-6-network-layer/)
7. [IP addressing and subnetting](/blog/dccn-7-ip-addressing/)
8. [Transport layer, TCP, UDP and QoS](/blog/dccn-8-transport-layer/)
9. [HTTP, FTP, Telnet, DHCP, SMTP and SNMP](/blog/dccn-9-application-layer/)
10. [Cryptography, digital signature, firewall and VPN](/blog/dccn-10-network-security/)

## What repeats most {#repeats}

Counted over the seven papers. If time is short, go down this table from the top.

| Topic | Papers | Years | Answer |
|---|---|---|---|
| Leaky bucket and token bucket | 6 | 2015, 2016, 2018, 2019, 2021, 2022 | [read](/blog/dccn-6-network-layer/#buckets) |
| Subnetting or CIDR numerical | 6 | 2015, 2016, 2017, 2018, 2019, 2022 | [read](/blog/dccn-7-ip-addressing/#method) |
| OSI and TCP/IP | 5 | 2015, 2016, 2017, 2018, 2021 | [read](/blog/dccn-1-network-models/#compare) |
| Cryptography: symmetric, asymmetric, signature | 5 | 2015, 2017, 2018, 2021, 2022 | [read](/blog/dccn-10-network-security/#compare) |
| HDLC | 5 | 2017, 2018, 2019, 2021, 2022 | [read](/blog/dccn-4-data-link-layer/#hdlc) |
| Transmission media, mostly wireless | 5 | 2016, 2017, 2018, 2019, 2022 | [read](/blog/dccn-2-physical-layer/#wireless) |
| CRC | 4 | 2015, 2017, 2018, 2022 | [read](/blog/dccn-3-error-control/#crc) |
| Datagram and virtual circuit | 4 | 2016, 2017, 2019, 2022 | [read](/blog/dccn-6-network-layer/#datagram-vc) |
| Distance vector and link state | 4 | 2015, 2018, 2019, 2021 | [read](/blog/dccn-6-network-layer/#dv-ls) |
| Synchronous and asynchronous | 4 | 2015, 2016, 2019, 2022 | [read](/blog/dccn-2-physical-layer/#sync-async) |
| Elements of transport layer | 4 | 2016, 2017, 2018, 2019 | [read](/blog/dccn-8-transport-layer/#elements) |
| Dijkstra shortest path | 3 | 2018, 2019, 2021 | [read](/blog/dccn-6-network-layer/#dijkstra) |
| ARQ, Go-Back-N, Selective Repeat | 3 | 2015, 2018, 2022 | [read](/blog/dccn-4-data-link-layer/#arq) |
| Sliding window | 3 | 2016, 2019, 2021 | [read](/blog/dccn-4-data-link-layer/#sliding) |
| Framing | 3 | 2018, 2019, 2021 | [read](/blog/dccn-4-data-link-layer/#framing) |
| TCP and UDP with format | 3 | 2016, 2021, 2022 | [read](/blog/dccn-8-transport-layer/#tcp-udp) |
| Three-way handshake | 3 | 2015, 2021, 2022 | [read](/blog/dccn-8-transport-layer/#handshake) |
| Multiplexing | 3 | 2015, 2017, 2022 | [read](/blog/dccn-2-physical-layer/#mux) |
| ICMP (short note) | 3 | 2016, 2017, 2019 | [read](/blog/dccn-6-network-layer/#icmp) |

## How to spend the three hours {#time}

The paper is 80 marks in 180 minutes, so a little over 2 minutes per mark.

| Part | Do | Marks | Time |
|---|---|---|---|
| Group A | 2 of 3 questions | 2 × 12 = 24 | About 50 minutes (25 each) |
| Group B | 7 questions | 7 × 8 = 56 | About 115 minutes (16 each) |
| Checking | Numbers, labels, question numbers | | 15 minutes |

A few habits that help:

1. **Do a numerical early.** CRC, LRC, Hamming, subnetting and token bucket have one right answer. Show every step and box the result.
2. **Begin with a one or two line definition,** even if the question only says "differentiate".
3. **Draw a figure in every answer that can take one,** and label it.
4. **"Differentiate" and "compare" need a table.** Write about 6 rows for 4 to 6 marks and 8 to 10 rows for 8 marks.
5. **Split your effort by the marks.** For 3+5, the second part should be longer.
6. **Write in your own words.** It is printed at the top of the paper. Learn the points and the figure, and build the sentences yourself.
7. Try all the required questions. Half an answer to a seventh question earns more than extra polish on the sixth.

## Formula sheet {#formulas}

```text
CRC           append n zeros (n = degree of G), divide by XOR, remainder = CRC
Hamming       2^r >= m + r + 1        parity bits at positions 1, 2, 4, 8
Hamming dist  detect s errors: s + 1     correct t errors: 2t + 1
Subnets       2^n (n = borrowed bits)     usable hosts = 2^h - 2
Block size    256 - last non-zero octet of the mask
Token bucket  S = C / (M - r)
Sliding win.  Go-Back-N: 2^m - 1          Selective Repeat: 2^(m-1)
Efficiency    stop-and-wait: 1/(1 + 2a)   window W: W/(1 + 2a), a = Tp/Tt
Pure ALOHA    S = G e^(-2G), max 18.4%    Slotted: S = G e^(-G), max 36.8%
CSMA/CD       frame time >= 2 x propagation time
Keys          symmetric: n(n-1)/2         asymmetric: 2n
RSA           n = pq, phi = (p-1)(q-1), ed mod phi = 1
              C = P^e mod n             P = C^d mod n
```

Header sizes: TCP 20 to 60 bytes, UDP 8, IPv4 20 to 60, IPv6 40, ATM cell 53 (5 + 48), Ethernet frame 64 to 1518.

**Final answers of all the numericals,** to check yourself:

| Paper | Question | Answer |
|---|---|---|
| 2015 | CRC with x⁵+x³+x⁰ | [10111](/blog/dccn-3-error-control/#crc-2015) |
| 2015 | Hosts for 255.255.240.0 | [4094](/blog/dccn-7-ip-addressing/#q2015) |
| 2016 | Devices A and B | [Same subnet, 172.16.16.0](/blog/dccn-7-ip-addressing/#q2016) |
| 2017 | 192.167.0.0, six subnets | [/27, 8 subnets, 30 hosts each](/blog/dccn-7-ip-addressing/#q2017) |
| 2018, 2022 | CRC of 1101011011 | [1110, codeword 11010110111110](/blog/dccn-3-error-control/#crc-2018) |
| 2018 | 192.168.10.1/26 | [4 subnets, 62 hosts each](/blog/dccn-7-ip-addressing/#q2018) |
| 2018 | Token bucket | [1.6 seconds](/blog/dccn-6-network-layer/#token-numerical) |
| 2019 | Hamming 1110101 | [1010101](/blog/dccn-3-error-control/#hamming) |
| 2019 | 192.168.10.0/27 | [8 subnets, 30 hosts each](/blog/dccn-7-ip-addressing/#q2019) |
| 2019 | 192.168.0.3/25 | [Network 192.168.0.0, broadcast 192.168.0.127](/blog/dccn-7-ip-addressing/#q2019b) |
| 2019 | 10.10.1.97/23 | [Network 10.10.0.0, broadcast 10.10.1.255](/blog/dccn-7-ip-addressing/#q2019b) |
| 2021 | LRC | [00010010](/blog/dccn-3-error-control/#lrc) |
| 2022 | 201.70.64.0, six subnets | [/27, 8 subnets, 30 hosts each](/blog/dccn-7-ip-addressing/#q2022) |

## 2015 paper {#p2015}

| Q | Question | Marks | Answer |
|---|---|---|---|
| 1 | Layered architecture; ISO-OSI and TCP/IP compared | 12 | [layered](/blog/dccn-1-network-models/#layered), [comparison](/blog/dccn-1-network-models/#compare) |
| 2(a) | Synchronous and asynchronous with bit stream | 6 | [answer](/blog/dccn-2-physical-layer/#sync-async) |
| 2(b) | Purpose of multiplexing; FDM and TDM | 6 | [purpose](/blog/dccn-2-physical-layer/#mux), [FDM and TDM](/blog/dccn-2-physical-layer/#fdm-tdm) |
| 3(a) | CRC code, x⁵+x³+x⁰ | 6 | [solved](/blog/dccn-3-error-control/#crc-2015) |
| 3(b) | Steps in ARQ; selective repeat | 2+4 | [ARQ](/blog/dccn-4-data-link-layer/#arq), [selective repeat](/blog/dccn-4-data-link-layer/#sr) |
| 4 | Distance vector and link state compared | 8 | [answer](/blog/dccn-6-network-layer/#dv-ls) |
| 5 | QoS over the transport layer | 8 | [answer](/blog/dccn-8-transport-layer/#qos) |
| 6 | Leaky bucket and token bucket | 8 | [answer](/blog/dccn-6-network-layer/#buckets) |
| 7 | IPv4 and IPv6 | 8 | [answer](/blog/dccn-7-ip-addressing/#ipv4-ipv6) |
| 8 | Use of digital signature; symmetric and asymmetric | 2+6 | [signature](/blog/dccn-10-network-security/#signature), [comparison](/blog/dccn-10-network-security/#compare) |
| 9 | CIDR; hosts for mask 255.255.240.0 | 3+5 | [solved](/blog/dccn-7-ip-addressing/#q2015) |
| 10 | Error detection and correction; transport layer features | 3+5 | [errors](/blog/dccn-3-error-control/#detect-correct), [features](/blog/dccn-8-transport-layer/#features) |
| 11 | Three-way handshaking | 8 | [answer](/blog/dccn-8-transport-layer/#handshake) |
| 12 | Desirable characteristics of security mechanism | 8 | [answer](/blog/dccn-10-network-security/#mechanism) |
| 13 | Notes: SMTP, ALOHA, CSMA/CD | 4+4 | [SMTP](/blog/dccn-9-application-layer/#smtp), [ALOHA](/blog/dccn-5-mac-and-lan/#aloha), [CSMA/CD](/blog/dccn-5-mac-and-lan/#csma-cd) |

## 2016 paper {#p2016}

| Q | Question | Marks | Answer |
|---|---|---|---|
| 1 | Leaky bucket and token bucket in detail | 12 | [answer](/blog/dccn-6-network-layer/#buckets), [numerical](/blog/dccn-6-network-layer/#token-numerical) |
| 2(a) | Sliding window protocol | 6 | [answer](/blog/dccn-4-data-link-layer/#sliding) |
| 2(b) | IEEE 802.4 token bus frame format | 6 | [answer](/blog/dccn-5-mac-and-lan/#token-bus) |
| 3(a) | OSI and TCP/IP: similarities and differences | 8 | [answer](/blog/dccn-1-network-models/#compare) |
| 3(b) | Asynchronous and synchronous transmission | 4 | [answer](/blog/dccn-2-physical-layer/#sync-async) |
| 4 | Virtual circuit and datagram | 8 | [answer](/blog/dccn-6-network-layer/#datagram-vc) |
| 5 | Types of transmission media | 8 | [guided](/blog/dccn-2-physical-layer/#guided), [wireless](/blog/dccn-2-physical-layer/#wireless) |
| 6 | Function and general format of MAC and LLC | 8 | [answer](/blog/dccn-5-mac-and-lan/#mac-llc) |
| 7 | TCP and UDP; data format of TCP | 8 | [TCP and UDP](/blog/dccn-8-transport-layer/#tcp-udp), [format](/blog/dccn-8-transport-layer/#tcp-format) |
| 8 | FTP in detail | 8 | [answer](/blog/dccn-9-application-layer/#ftp) |
| 9 | 172.16.17.30/20 and 172.16.28.15/20, same subnet? | 8 | [solved](/blog/dccn-7-ip-addressing/#q2016) |
| 10 | Firewall and two types | 8 | [answer](/blog/dccn-10-network-security/#firewall) |
| 11 | Notes: HTTP, elements of transport layer, ICMP | 8 | [HTTP](/blog/dccn-9-application-layer/#http), [elements](/blog/dccn-8-transport-layer/#elements), [ICMP](/blog/dccn-6-network-layer/#icmp) |

## 2017 paper {#p2017}

| Q | Question | Marks | Answer |
|---|---|---|---|
| 1 | IP address, subnet mask, subnetting; 192.167.0.0, six subnets | 12 | [definitions](/blog/dccn-7-ip-addressing/#basics), [solved](/blog/dccn-7-ip-addressing/#q2017) |
| 2 | Functions of each OSI layer | 12 | [answer](/blog/dccn-1-network-models/#osi) |
| 3 | Transmission error; detection methods; CRC with example | 12 | [errors](/blog/dccn-3-error-control/#errors), [methods](/blog/dccn-3-error-control/#methods), [CRC](/blog/dccn-3-error-control/#crc) |
| 4 | Why cryptography; private and public key for message authentication | 8 | [why](/blog/dccn-10-network-security/#crypto), [authentication](/blog/dccn-10-network-security/#authentication) |
| 5 | HDLC; services and frame format of PPP | 8 | [HDLC](/blog/dccn-4-data-link-layer/#hdlc), [PPP](/blog/dccn-4-data-link-layer/#ppp) |
| 6 | When multiplexing is used; FDM and TDM performance | 8 | [when](/blog/dccn-2-physical-layer/#mux), [FDM and TDM](/blog/dccn-2-physical-layer/#fdm-tdm) |
| 7 | Switching and routing; virtual circuit and datagram | 8 | [switching, routing](/blog/dccn-6-network-layer/#switching), [comparison](/blog/dccn-6-network-layer/#datagram-vc) |
| 8 | Elements of transport layer protocol | 8 | [answer](/blog/dccn-8-transport-layer/#elements) |
| 9 | HTTP, why stateless, how it works | 8 | [answer](/blog/dccn-9-application-layer/#http) |
| 10 | Transmission media; types of wireless media | 8 | [definition](/blog/dccn-2-physical-layer/#guided), [wireless](/blog/dccn-2-physical-layer/#wireless) |
| 11 | Notes: ICMP, firewall, switch, WiMAX | 2×4 | [ICMP](/blog/dccn-6-network-layer/#icmp), [firewall](/blog/dccn-10-network-security/#firewall), [switch](/blog/dccn-5-mac-and-lan/#switch), [WiMAX](/blog/dccn-2-physical-layer/#wimax) |

## 2018 paper {#p2018}

| Q | Question | Marks | Answer |
|---|---|---|---|
| A1(a) | Computer network and architectures | 12 for A1 | [answer](/blog/dccn-1-network-models/#network) |
| A1(b) | Layered architecture; OSI and TCP/IP compared |  | [layered](/blog/dccn-1-network-models/#layered), [comparison](/blog/dccn-1-network-models/#compare) |
| A2(a) | Why errors occur; types of errors | 12 for A2 | [answer](/blog/dccn-3-error-control/#errors) |
| A2(b) | CRC for 1101011011, divisor x⁴+x+1 |  | [method](/blog/dccn-3-error-control/#crc), [solved](/blog/dccn-3-error-control/#crc-2018) |
| A3 | Encoding, draw 110011010; guided and unguided media | 12 | [waveforms](/blog/dccn-2-physical-layer/#line-2018), [media](/blog/dccn-2-physical-layer/#guided), [wireless](/blog/dccn-2-physical-layer/#wireless) |
| B1 | ARQ; selective reject and Go-Back-N | 8 | [ARQ](/blog/dccn-4-data-link-layer/#arq), [Go-Back-N](/blog/dccn-4-data-link-layer/#gbn), [selective reject](/blog/dccn-4-data-link-layer/#sr) |
| B2 | Distance vector and link state; Dijkstra | 8 | [comparison](/blog/dccn-6-network-layer/#dv-ls), [Dijkstra](/blog/dccn-6-network-layer/#dijkstra) |
| B3 | 192.168.10.1/26 | 8 | [solved](/blog/dccn-7-ip-addressing/#q2018) |
| B4 | (a) IPv4 and IPv6 (b) shortest path routing | 8 | [IPv4 and IPv6](/blog/dccn-7-ip-addressing/#ipv4-ipv6), [shortest path](/blog/dccn-6-network-layer/#dijkstra) |
| B5 | Connection oriented and connectionless; elements of transport layer | 8 | [services](/blog/dccn-8-transport-layer/#co-cl), [elements](/blog/dccn-8-transport-layer/#elements) |
| B6 | Framing methods | 8 | [answer](/blog/dccn-4-data-link-layer/#framing) |
| B7 | Leaky bucket; token bucket numerical, 6 Mbps | 8 | [leaky bucket](/blog/dccn-6-network-layer/#buckets), [solved](/blog/dccn-6-network-layer/#token-numerical) |
| B8 | Symmetric and asymmetric; digital signature | 8 | [comparison](/blog/dccn-10-network-security/#compare), [signature](/blog/dccn-10-network-security/#signature) |
| B9 | HDLC and its frame format | 8 | [answer](/blog/dccn-4-data-link-layer/#hdlc) |
| B10 | Notes: MAC, VSAT, VPN | 8 | [MAC](/blog/dccn-5-mac-and-lan/#mac-note), [VSAT](/blog/dccn-2-physical-layer/#vsat), [VPN](/blog/dccn-10-network-security/#vpn) |

## 2019 paper {#p2019}

| Q | Question | Marks | Answer |
|---|---|---|---|
| A1(a) | Synchronous and asynchronous with bit stream | 12 for A1 | [answer](/blog/dccn-2-physical-layer/#sync-async) |
| A1(b) | Packet switched network; datagram and virtual circuit |  | [answer](/blog/dccn-6-network-layer/#datagram-vc) |
| A2 | Hamming code, 1110101 received | 12 | [solved](/blog/dccn-3-error-control/#hamming) |
| A3(a) | Data link layer design issues; bit and byte stuffing | 12 for A3 | [design issues](/blog/dccn-4-data-link-layer/#design), [stuffing](/blog/dccn-4-data-link-layer/#stuffing) |
| A3(b) | Wireless transmission media |  | [answer](/blog/dccn-2-physical-layer/#wireless) |
| B1 | Flow control and sliding window | 8 | [flow control](/blog/dccn-4-data-link-layer/#flow), [sliding window](/blog/dccn-4-data-link-layer/#sliding) |
| B2 | Distance vector and link state; Dijkstra | 8 | [comparison](/blog/dccn-6-network-layer/#dv-ls), [Dijkstra](/blog/dccn-6-network-layer/#dijkstra) |
| B3 | 192.168.10.0/27; network and broadcast addresses | 8 | [/27 solved](/blog/dccn-7-ip-addressing/#q2019), [/25 and /23 solved](/blog/dccn-7-ip-addressing/#q2019b) |
| B4 | (a) MAC and LLC (b) ATM reference model | 8 | [MAC and LLC](/blog/dccn-5-mac-and-lan/#mac-llc), [ATM](/blog/dccn-5-mac-and-lan/#atm) |
| B5 | Design issues and elements of transport layer | 8 | [design issues](/blog/dccn-8-transport-layer/#design), [elements](/blog/dccn-8-transport-layer/#elements) |
| B6 | Framing methods | 8 | [answer](/blog/dccn-4-data-link-layer/#framing) |
| B7 | Why congestion occurs; leaky and token bucket | 8 | [congestion](/blog/dccn-6-network-layer/#congestion), [buckets](/blog/dccn-6-network-layer/#buckets) |
| B8 | HDLC and its frame format | 8 | [answer](/blog/dccn-4-data-link-layer/#hdlc) |
| B9 | Notes: DES, VSAT, ICMP | 8 | [DES](/blog/dccn-10-network-security/#des), [VSAT](/blog/dccn-2-physical-layer/#vsat), [ICMP](/blog/dccn-6-network-layer/#icmp) |

## 2021 paper {#p2021}

| Q | Question | Marks | Answer |
|---|---|---|---|
| A1 | TCP/IP and OSI with advantages and disadvantages | 12 | [OSI](/blog/dccn-1-network-models/#osi), [TCP/IP](/blog/dccn-1-network-models/#tcpip), [pros and cons](/blog/dccn-1-network-models/#pros-cons) |
| A2(a) | Routing algorithm; shortest path | 12 for A2 | [answer](/blog/dccn-6-network-layer/#dijkstra) |
| A2(b) | Distance vector and link state with example |  | [distance vector](/blog/dccn-6-network-layer/#dv), [link state](/blog/dccn-6-network-layer/#ls) |
| A3(a) | NRZ-L, NRZ-I, Manchester | 12 for A3 | [waveforms](/blog/dccn-2-physical-layer/#line-2021) |
| A3(b) | LRC of 110001010011010111100010 |  | [solved](/blog/dccn-3-error-control/#lrc) |
| B1 | Transport service primitives; three-way handshake | 8 | [primitives](/blog/dccn-8-transport-layer/#primitives), [handshake](/blog/dccn-8-transport-layer/#handshake) |
| B2 | Congestion control and prevention; leaky and token bucket | 8 | [congestion](/blog/dccn-6-network-layer/#congestion), [buckets](/blog/dccn-6-network-layer/#buckets) |
| B3 | FTP and Telnet; DHCP operations | 8 | [FTP and Telnet](/blog/dccn-9-application-layer/#telnet), [DHCP](/blog/dccn-9-application-layer/#dhcp) |
| B4 | Framing methods | 8 | [answer](/blog/dccn-4-data-link-layer/#framing) |
| B5 | Token ring and token bus; CSMA/CD frame format | 8 | [comparison](/blog/dccn-5-mac-and-lan/#ring-vs-bus), [frame](/blog/dccn-5-mac-and-lan/#ethernet) |
| B6 | Flow control; sliding window | 8 | [flow control](/blog/dccn-4-data-link-layer/#flow), [sliding window](/blog/dccn-4-data-link-layer/#sliding) |
| B7 | TCP and UDP; data format of UDP | 8 | [TCP and UDP](/blog/dccn-8-transport-layer/#tcp-udp), [format](/blog/dccn-8-transport-layer/#udp-format) |
| B8 | Cryptography; asymmetric | 8 | [cryptography](/blog/dccn-10-network-security/#crypto), [asymmetric](/blog/dccn-10-network-security/#asymmetric) |
| B9 | Notes: HDLC frame format, checksum, Hamming code | 8 | [HDLC](/blog/dccn-4-data-link-layer/#hdlc), [checksum](/blog/dccn-3-error-control/#checksum), [Hamming](/blog/dccn-3-error-control/#hamming) |

## 2022 paper {#p2022}

| Q | Question | Marks | Answer |
|---|---|---|---|
| A1(a) | IP address, mask, CIDR, subnetting; 201.70.64.0, six subnets | 12 for A1 | [definitions](/blog/dccn-7-ip-addressing/#basics), [solved](/blog/dccn-7-ip-addressing/#q2022) |
| A1(b) | Datagram and virtual circuit |  | [answer](/blog/dccn-6-network-layer/#datagram-vc) |
| A2(a) | Asynchronous and synchronous transmission | 12 for A2 | [answer](/blog/dccn-2-physical-layer/#sync-async) |
| A2(b) | Congestion control; leaky and token bucket |  | [congestion](/blog/dccn-6-network-layer/#congestion), [buckets](/blog/dccn-6-network-layer/#buckets) |
| A3 | Transmission errors; detecting methods; CRC for 1101011011 | 12 | [errors](/blog/dccn-3-error-control/#errors), [methods](/blog/dccn-3-error-control/#methods), [solved](/blog/dccn-3-error-control/#crc-2018) |
| B1 | When multiplexing is used; types | 8 | [answer](/blog/dccn-2-physical-layer/#mux) |
| B2 | HDLC; services and frame format of PPP | 8 | [HDLC](/blog/dccn-4-data-link-layer/#hdlc), [PPP](/blog/dccn-4-data-link-layer/#ppp) |
| B3 | ARQ, Go-Back-N, selective repeat; VPN; SNMP | 8 | [ARQ](/blog/dccn-4-data-link-layer/#arq), [Go-Back-N](/blog/dccn-4-data-link-layer/#gbn), [selective repeat](/blog/dccn-4-data-link-layer/#sr), [VPN](/blog/dccn-10-network-security/#vpn), [SNMP](/blog/dccn-9-application-layer/#snmp) |
| B4 | Transmission media; wireless media | 8 | [definition](/blog/dccn-2-physical-layer/#guided), [wireless](/blog/dccn-2-physical-layer/#wireless) |
| B5 | TCP and UDP; format of TCP; three-way handshake | 8 | [TCP and UDP](/blog/dccn-8-transport-layer/#tcp-udp), [format](/blog/dccn-8-transport-layer/#tcp-format), [handshake](/blog/dccn-8-transport-layer/#handshake) |
| B6 | Digital signature; symmetric and asymmetric | 8 | [signature](/blog/dccn-10-network-security/#signature), [symmetric](/blog/dccn-10-network-security/#symmetric), [asymmetric](/blog/dccn-10-network-security/#asymmetric) |
| B7 | Notes: router, BGP, CSMA/CD | 8 | [router](/blog/dccn-6-network-layer/#router), [BGP](/blog/dccn-6-network-layer/#bgp), [CSMA/CD](/blog/dccn-5-mac-and-lan/#csma-cd) |
