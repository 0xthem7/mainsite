---
title: "DCCN 5: MAC, LLC, Ethernet, token ring, token bus and ATM"
date: 2026-12-30T13:00:00+05:45
description: "MAC and LLC sublayers with formats, ALOHA, CSMA/CD and its frame, IEEE 802.4 token bus, token ring, switch, ATM and its reference model."
tags: ["DCCN"]
---

Mostly frame formats here. For each one, learn the order of the fields first, then the sizes, then one line per field. An answer with a correct frame figure is already past half marks.

**In this post**

- [MAC and LLC: functions and general format](#mac-llc)
- [Short note on MAC](#mac-note)
- [ALOHA](#aloha)
- [CSMA/CD](#csma-cd)
- [CSMA/CD (802.3) frame format](#ethernet)
- [IEEE 802.4 token bus frame format](#token-bus)
- [Token ring compared with token bus](#ring-vs-bus)
- [Switch](#switch)
- [ATM and the ATM reference model](#atm)

## Mention the function and general format of Media Access Control and Logical Link Control. {#mac-llc}

*Asked: 2016 Q6 (8), 2019 B4(a)*

The IEEE 802 project divides the data link layer into two sublayers: **LLC** (upper) and **MAC** (lower).

![LLC sits above MAC inside the data link layer, one LLC over many MACs](llc-mac.svg)

### Logical Link Control (LLC), IEEE 802.2

It is the same for all LANs, so the network layer does not need to know which LAN is below it.

**Functions**

1. Gives a common interface between the network layer and any MAC.
2. Flow control and error control on the link, when required.
3. Multiplexing: the SAP fields tell which upper protocol the data belongs to.
4. Offers three services: unacknowledged connectionless, acknowledged connectionless, and connection oriented.

**Format of the LLC PDU**

![LLC PDU: DSAP, SSAP, LLC control, information](llc-pdu.svg)

- **DSAP (1 byte):** Destination Service Access Point, the upper protocol at the receiver. Its first bit tells whether it is an individual or a group address.
- **SSAP (1 byte):** Source Service Access Point, the upper protocol at the sender. Its first bit tells whether the PDU is a command or a response.
- **LLC control (1 or 2 bytes):** frame type and sequence numbers, the same style as HDLC (I, S and U).
- **Information (variable):** the packet from the network layer.

### Media Access Control (MAC)

It is different for each kind of LAN: 802.3 (CSMA/CD), 802.4 (token bus), 802.5 (token ring), 802.11 (wireless).

**Functions**

1. Controls access to the shared medium, so it decides who sends next.
2. Framing: puts the LLC PDU in a frame with addresses and a CRC, and takes it out at the receiver.
3. Physical addressing with 48-bit MAC addresses.
4. Error detection using the CRC. Bad frames are dropped.

**General format of the MAC frame**

![General MAC frame: MAC control, destination address, source address, LLC PDU, CRC](mac-frame.svg)

- **MAC control:** control information for the protocol, such as the priority or frame type.
- **Destination MAC address:** the station that should receive the frame.
- **Source MAC address:** the station that sent it.
- **LLC PDU:** data from the LLC sublayer.
- **CRC (4 bytes):** Cyclic Redundancy Check, also called FCS.

| Basis | LLC | MAC |
|---|---|---|
| Position | Upper sublayer | Lower sublayer |
| Standard | 802.2 | 802.3, 802.4, 802.5, 802.11 |
| Depends on the medium | No | Yes |
| Address | SAP (which protocol) | MAC address (which machine) |
| Main job | Flow and error control, multiplexing | Channel access, framing, CRC |

## Short note: MAC {#mac-note}

*Asked: 2018 B10(a) (4)*

**MAC (Media Access Control)** is the lower sublayer of the data link layer. When many stations share one medium, two of them sending together would destroy both frames. MAC decides which station may send, and when.

Its functions are channel access, framing, physical addressing and error detection by CRC.

**MAC address:** a 48-bit physical address written into the network card, shown as 12 hex digits such as `00:1A:2B:3C:4D:5E`. The first 24 bits identify the manufacturer (OUI) and the last 24 bits are the serial number of the card.

**MAC protocols:**

- **Random access:** any station can try at any time, so collisions are possible. ALOHA, CSMA, CSMA/CD, CSMA/CA.
- **Controlled access:** stations take turns. Reservation, polling, token passing.
- **Channelisation:** the channel is divided. FDMA, TDMA, CDMA.

Add the MAC frame figure from the answer above.

## Short note: ALOHA {#aloha}

*Asked: 2015 Q13(b) (4)*

**ALOHA** is the earliest random access protocol. It was made at the University of Hawaii around 1970 to connect islands by radio. A station sends whenever it has data. If no ACK comes back, it assumes a collision, waits a **random time**, and sends again.

![Vulnerable time is 2T in pure ALOHA and T in slotted ALOHA](aloha.svg)

**Pure ALOHA.** A station can send at any moment. A frame is destroyed if any other frame starts within one frame time before it or one frame time after it starts, so the vulnerable time is **2T** (T = frame time).

```text
Throughput S = G x e^(-2G)      maximum = 0.184 (18.4%) at G = 0.5
```

**Slotted ALOHA.** Time is divided into slots of T, and a station can start only at the beginning of a slot. The vulnerable time falls to **T**.

```text
Throughput S = G x e^(-G)       maximum = 0.368 (36.8%) at G = 1
```

Here G is the average number of frames generated in one frame time.

| Basis | Pure | Slotted |
|---|---|---|
| Start of sending | Any time | Start of a slot only |
| Vulnerable time | 2T | T |
| Maximum throughput | 18.4% | 36.8% |
| Clock synchronisation | Not needed | Needed |

## Short note: CSMA/CD {#csma-cd}

*Asked: 2015 Q13(c) (4), 2022 B7(c) (4)*

**CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** is the access method of classic Ethernet, IEEE 802.3. A station **listens before sending** (carrier sense) and **keeps listening while sending** (collision detection).

![CSMA/CD flow chart with binary exponential back-off](csma-cd-flow.svg)

1. A station with a frame checks the channel. If it is busy, it waits until it becomes idle.
2. If idle, it sends the frame and watches the line.
3. If no collision is found until the end, the frame has been sent successfully.
4. If there is a collision, it stops at once and sends a **jam signal** (32 bits) so that every station knows.
5. It waits for a random time by **binary exponential back-off**: after the *K*th collision, it picks a random number R from 0 to 2^K − 1 (K is limited to 10) and waits R slot times. Then it goes back to step 1.
6. After 16 failed attempts it gives up and reports an error.

A collision can happen even after listening, because the signal takes time to travel. To be sure of detecting it, the frame must last at least twice the maximum propagation time: **T(frame) ≥ 2 × T(propagation)**. That is the reason for the 64-byte minimum frame in Ethernet.

It does not suit wireless networks, where a station can't hear a collision while it is sending. Wi-Fi uses CSMA/CA instead.

## Explain the CSMA/CD frame format. {#ethernet}

*Asked: 2021 B5, second part*

The frame of CSMA/CD is the **IEEE 802.3 (Ethernet)** frame.

![802.3 frame: preamble, SFD, destination, source, length or type, data and pad, CRC](ethernet-frame.svg)

- **Preamble (7 bytes):** alternating 1s and 0s (10101010...), so that the receiver can synchronise its clock.
- **SFD, Start Frame Delimiter (1 byte):** 10101011. The last two 1s say that the frame starts now.
- **Destination address (6 bytes):** MAC address of the receiver. All 1s means broadcast.
- **Source address (6 bytes):** MAC address of the sender.
- **Length or type (2 bytes):** up to 1500 it is the length of the data. 1536 (0x0600) or more means the protocol type, for example 0x0800 for IPv4.
- **Data and pad (46 to 1500 bytes):** data from the upper layer. If it is less than 46 bytes, padding is added.
- **CRC (4 bytes):** CRC-32 for error detection.

**Minimum frame = 64 bytes, maximum = 1518 bytes**, counted from the destination address to the CRC. The preamble and SFD are not counted.

## Explain the frame format of IEEE 802.4 token bus. {#token-bus}

*Asked: 2016 Q2(b) (6)*

**Token bus (IEEE 802.4)** is a LAN in which stations are connected to a **physical bus** but form a **logical ring**. A special small frame, the **token**, passes from station to station in descending order of address. Only the station holding the token can send, so there are no collisions. It was made for factory automation, where a guaranteed maximum waiting time is needed.

![Token bus frame: preamble, SD, FC, destination, source, data, checksum, ED](token-bus-frame.svg)

- **Preamble (1 byte or more):** synchronises the receiver's clock.
- **SD, Start Delimiter (1 byte):** marks the start of the frame. It uses illegal signals that never occur in data, so no length field is needed.
- **FC, Frame Control (1 byte):** separates data frames from control frames. For a data frame it carries the priority (0, 2, 4 or 6). For a control frame it says which kind it is.
- **Destination address (2 or 6 bytes):** the receiver.
- **Source address (2 or 6 bytes):** the sender.
- **Data (0 to 8182 bytes):** 8182 when 2-byte addresses are used, and 8174 with 6-byte addresses.
- **Checksum (4 bytes):** CRC for error detection.
- **ED, End Delimiter (1 byte):** marks the end of the frame.

**Control frames** kept in the FC field:

| FC | Name | Use |
|---|---|---|
| 00000000 | Claim_token | Claim the token when the ring starts |
| 00000001 | Solicit_successor_1 | Allow new stations to join |
| 00000010 | Solicit_successor_2 | Allow new stations to join |
| 00000011 | Who_follows | Recover from a lost token |
| 00000100 | Resolve_contention | When many stations want to join |
| 00001000 | Token | Pass the token |
| 00001100 | Set_successor | Allow a station to leave the ring |

## Differentiate between token ring and token bus. {#ring-vs-bus}

*Asked: 2021 B5 (8, with the CSMA/CD frame)*

In both, a token circulates and only its holder can send. The difference is in the wiring and in how the ring is kept.

![Token ring is a physical ring, token bus is a bus with a logical ring](token-ring-bus.svg)

| Basis | Token ring | Token bus |
|---|---|---|
| Standard | IEEE 802.5 | IEEE 802.4 |
| Physical topology | Ring (often wired as a star) | Bus or tree |
| Logical topology | Ring | Ring |
| Order of the token | To the next station on the wire | By station address, high to low |
| Medium | Twisted pair, fibre | Coaxial cable (broadband), fibre |
| Speed | 4 or 16 Mbps | 1, 5 or 10 Mbps |
| Signalling | Digital, differential Manchester | Analog |
| Maximum data | No fixed limit, set by token holding time | 8182 bytes |
| Who removes the frame | The sender, after one full round | Not needed, the bus ends absorb it |
| Acknowledgement | Frame Status bits set by the receiver | No such field |
| Control | One monitor station | Spread over all stations |
| If the cable breaks | The ring stops (without a wire centre) | The bus is cut |
| Used in | Offices, IBM networks | Factories |

The token ring frame, in case you want to show both:

![Token ring token and data frame formats](token-ring-frame.svg)

SD = start delimiter, AC = access control (priority, token bit, monitor bit), FC = frame control, ED = end delimiter, FS = frame status.

## Short note: switch {#switch}

*Asked: 2017 Q11(c) (4)*

A **switch** is a data link layer (layer 2) device that connects many computers in a LAN. Unlike a hub, which repeats a signal to every port, a switch reads the **destination MAC address** and sends the frame only to the port where that machine is connected.

**Working**

1. When a frame arrives, the switch notes its source MAC address and port in the **MAC address table**. This is learning.
2. It looks for the destination address in the table.
3. If found, the frame goes to that port only (forwarding). If the destination is on the same port, it is dropped (filtering).
4. If not found, or if it is a broadcast, the frame goes to all other ports (flooding).

**Switching methods:** *store-and-forward* (receives the full frame and checks the CRC), *cut-through* (forwards as soon as it reads the destination address), *fragment-free* (checks the first 64 bytes).

Advantages: each port is a separate collision domain, full duplex, less traffic, better security than a hub, VLANs possible. Limitation: all ports are still in one broadcast domain. A router is needed to separate broadcasts.

| Basis | Hub | Switch | Router |
|---|---|---|---|
| Layer | Physical | Data link | Network |
| Address used | None | MAC | IP |
| Sends to | All ports | The right port | The next network |

## What is Asynchronous Transfer Mode (ATM)? Explain the ATM reference model. {#atm}

*Asked: 2019 B4(b)*

**ATM (Asynchronous Transfer Mode)** is a **connection-oriented**, high-speed switching technology that carries voice, video and data in small packets of fixed size called **cells**. Each cell is **53 bytes: a 5-byte header and a 48-byte payload**. It is called asynchronous because cells of a source do not come at fixed times; a slot is used only when there is data.

Small fixed cells can be switched in hardware very fast, and a voice cell never waits long behind a large data packet. The usual speeds are 155 Mbps and 622 Mbps.

![ATM cell, with the UNI and NNI headers](atm-cell.svg)

- **GFC (4 bits):** generic flow control, only at the user-network interface.
- **VPI and VCI:** virtual path and virtual channel identifiers. Together they name the connection.
- **PTI (3 bits):** payload type. **CLP (1 bit):** cell loss priority; a cell with 1 is dropped first in congestion.
- **HEC (8 bits):** header error control.

**ATM reference model**

![ATM reference model with three layers and the user, control and management planes](atm-model.svg)

**1. Physical layer.** Sends the bits of the cell on the medium. It has two sublayers. **PMD** (Physical Medium Dependent) handles the actual bits, voltages and timing. **TC** (Transmission Convergence) turns cells into a bit stream and back, finds cell boundaries and creates the HEC.

**2. ATM layer.** The centre of the model. It adds and removes the 5-byte header, sets up virtual paths and channels, switches cells by VPI/VCI, and does flow and congestion control. It is like the network layer.

**3. ATM Adaptation Layer (AAL).** Lets the applications use ATM. It has two sublayers. **CS** (Convergence Sublayer) gives the service that the application needs. **SAR** (Segmentation And Reassembly) cuts the data into 48-byte pieces and joins them again at the receiver.

| AAL type | Used for |
|---|---|
| AAL1 | Constant bit rate: voice, uncompressed video |
| AAL2 | Variable bit rate with timing: compressed video |
| AAL3/4 | Data, connection oriented and connectionless |
| AAL5 | Data, simple with low overhead: IP over ATM |

**4. Upper layers.** The user's applications.

**Planes**

- **User plane:** carries user data, with flow and error control.
- **Control plane:** sets up and releases connections (signalling).
- **Management plane:** *layer management* looks after each layer, and *plane management* coordinates all the planes.
