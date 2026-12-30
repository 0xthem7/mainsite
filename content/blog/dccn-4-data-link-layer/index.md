---
title: "DCCN 4: Framing, sliding window, ARQ, HDLC and PPP"
date: 2026-12-30T12:00:00+05:45
description: "Data link layer design issues, bit and byte stuffing, flow control, Go-Back-N, Selective Repeat, and the HDLC and PPP frame formats."
tags: ["DCCN"]
---

Framing, sliding window and HDLC keep coming back in Group B, at 8 marks each. The two ARQ diagrams are the part people mix up, so draw them side by side once before the exam.

**In this post**

- [Design issues of the data link layer](#design)
- [Framing and its methods](#framing)
- [Bit stuffing and byte stuffing](#stuffing)
- [Flow control](#flow)
- [Sliding window protocol](#sliding)
- [ARQ: purpose and steps](#arq)
- [Go-Back-N](#gbn)
- [Selective Repeat (Selective Reject)](#sr)
- [HDLC and its frame format](#hdlc)
- [PPP: services and frame format](#ppp)

## What are the design issues of the data link layer? {#design}

*Asked: 2019 A3(a) (6, with bit and byte stuffing)*

The data link layer takes packets from the network layer and carries them, as frames, over one link to the next node. Its design issues are:

1. **Services to the network layer.** Three kinds are possible:
   - *Unacknowledged connectionless:* frames are sent with no connection and no ACK. Good for reliable links such as Ethernet.
   - *Acknowledged connectionless:* no connection, but every frame is acknowledged. Good for wireless, as in Wi-Fi.
   - *Acknowledged connection oriented:* a connection is set up first, frames are numbered, and each is delivered exactly once and in order.
2. **Framing.** The bit stream is broken into frames so that the receiver can find where each frame starts and ends.
3. **Error control.** Lost and damaged frames are handled with CRC, acknowledgements, timers and sequence numbers.
4. **Flow control.** A fast sender must not drown a slow receiver.
5. **Physical addressing and access control.** On a shared link, the frame needs a MAC address, and something must decide who sends next.

## What is framing? Discuss the framing methods used in the data link layer. {#framing}

*Asked: 2018 B6, 2019 B6, 2021 B4 (8 marks each)*

**Framing** is the process of dividing the stream of bits from the physical layer into separate units called **frames**, and marking the start and end of each. Without it the receiver can't tell where one message ends and the next begins. If an error occurs, only one frame has to be sent again, not the whole message.

A frame has a header, a payload (the packet) and a trailer. It can be **fixed size**, where the length itself is the boundary, as in ATM cells, or **variable size**, which needs one of the methods below.

**1. Character count**

A field in the header gives the number of characters in the frame, counting itself.

```text
4 A B C | 3 D E | 5 F G H I
```

It's simple. The trouble is that if the count is damaged, say 4 becomes 7, the receiver loses its place and all later frames are read wrong. It is rarely used alone.

**2. Flag bytes with byte (character) stuffing**

Every frame starts and ends with a special byte called FLAG. If the FLAG byte appears inside the data, the sender puts an escape byte (ESC) before it. If ESC itself appears in the data, one more ESC is added. The receiver removes the extra bytes.

```text
Data:         A  FLAG  B  ESC  C
Sent:   FLAG  A  ESC FLAG  B  ESC ESC  C  FLAG
```

Used in PPP. It depends on 8-bit characters. In older character-oriented protocols the start and end were marked with DLE STX and DLE ETX, and DLE was the byte that got stuffed.

**3. Flags with bit stuffing**

Every frame starts and ends with the pattern **01111110**. In the data, after five 1s in a row, the sender adds a 0. The receiver removes the 0 that follows five 1s. So the flag can never appear inside the data.

```text
Data:   0110 11111 11111 00
Sent:   0110 11111 0 11111 0 00
```

Used in HDLC. It works with any number of bits, not only 8-bit characters.

**4. Physical layer coding violations**

Used where the line code has spare signals. In Manchester code a normal bit is always high-low or low-high. High-high and low-low are never used for data, so they can mark the frame boundary. No stuffing is needed. Token ring and token bus use this for their start and end delimiters.

Many real protocols combine two methods, for example a count together with a flag, for extra safety.

| Method | Boundary | Problem |
|---|---|---|
| Character count | Length field | One error loses all later frames |
| Byte stuffing | FLAG byte + ESC | Tied to 8-bit characters, extra bytes |
| Bit stuffing | 01111110 | Frame length changes with the data |
| Coding violation | Illegal signal | Only for codes with spare signals |

## Explain bit stuffing and byte stuffing with suitable examples. {#stuffing}

*Asked: 2019 A3(a)*

**Bit stuffing** adds one extra 0 bit after every five consecutive 1s in the data, so that the flag 01111110 can't appear by accident.

```text
Original data      0110111111111100
After stuffing     011011111011111000
                            ^     ^      stuffed zeros
Frame on the line  01111110 011011111011111000 01111110
```

The receiver counts 1s. After five 1s, if the next bit is 0, it is a stuffed bit and is removed. If the next bits are 10, it is the end flag.

**Byte stuffing** adds one extra byte (ESC) before any FLAG or ESC byte that is part of the data.

| Data from network layer | After byte stuffing |
|---|---|
| A FLAG B | A ESC FLAG B |
| A ESC B | A ESC ESC B |
| A ESC FLAG B | A ESC ESC ESC FLAG B |
| A ESC ESC B | A ESC ESC ESC ESC B |

| Basis | Bit stuffing | Byte stuffing |
|---|---|---|
| What is added | A 0 bit | An ESC byte (8 bits) |
| When | After five 1s | Before FLAG or ESC |
| Used in | Bit-oriented protocols, HDLC | Byte-oriented protocols, PPP |
| Overhead | Small | Up to double in the worst case |

## What is flow control? {#flow}

*Asked: 2019 B1, 2021 B6 (with sliding window, 8)*

**Flow control** is a set of rules that limits how much data the sender can send before it must wait for an acknowledgement. The receiver has a limited processing speed and limited buffer memory. If frames come faster than it can handle, they are lost, even when the line has no errors.

There are two common methods:

- **Stop-and-wait:** send one frame, wait for its ACK, then send the next. Simple. But the line is idle while waiting, so it is slow on long links.
- **Sliding window:** send several frames before waiting for an ACK. The line is used much better.

![Stop-and-wait, with one lost frame sent again after timeout](stop-and-wait.svg)

## Explain the sliding window protocol. {#sliding}

*Asked: 2016 Q2(a) (6), 2019 B1, 2021 B6 (8)*

In the **sliding window protocol** the sender can send several frames, up to the window size, before it receives an acknowledgement. So several frames can be on the way at the same time.

**How it works**

1. Every frame has a **sequence number** of *m* bits, from 0 to 2^m − 1, and then it starts again from 0. With *m* = 3 the numbers are 0 to 7.
2. The **sender window** is the list of frames it is allowed to send. The **receiver window** is the list of frames it is allowed to accept.
3. When a frame is sent, it stays in the sender's buffer until it is acknowledged, in case it must be sent again.
4. The receiver sends **ACK n**, meaning "everything before *n* has arrived, now I expect frame *n*". One ACK can cover many frames (cumulative ACK).
5. When the ACK arrives, the left edge of the window moves forward and new frames come in on the right. The window *slides*.
6. If the window is used up, the sender stops and waits. That is the flow control.

![Window of 7 before and after ACK 3](sliding-window.svg)

Example with window size 7: the sender sends frames 0, 1, 2. It can still send 4 more. The receiver returns ACK 3, so the window becomes 7 again and covers frames 3, 4, 5, 6, 7, 0, 1.

![Message flow: three frames, ACK 3, four frames, ACK 7](sliding-window-flow.svg)

**Piggybacking:** when data goes both ways, the ACK is put inside a data frame going back, so no separate ACK frame is needed.

**Types**

| Protocol | Sender window | Receiver window |
|---|---|---|
| 1-bit sliding window (stop-and-wait) | 1 | 1 |
| Go-Back-N | Up to 2^m − 1 | 1 |
| Selective Repeat | Up to 2^(m−1) | Up to 2^(m−1) |

**Efficiency.** Let *a* = propagation time / frame transmission time. Stop-and-wait gives U = 1 / (1 + 2a). A window of W gives U = W / (1 + 2a), with a maximum of 1. That is why a large window suits satellite links.

## What is the main purpose of ARQ in error control? What are the steps in ARQ? {#arq}

*Asked: 2015 Q3(b) (2+4), 2018 B1 (8), 2022 B3 (8)*

**ARQ (Automatic Repeat reQuest)** is an error control method in which the receiver detects an error and the sender automatically sends the frame again. Its main purpose is to turn an unreliable link into a reliable one: every frame arrives without error, once only, and in order.

It deals with two kinds of trouble. One is the **lost frame**, which never arrives. The other is the **damaged frame**, which arrives with wrong bits.

**Steps in ARQ**

1. **Error detection:** the sender adds a CRC, and the receiver checks it.
2. **Positive acknowledgement (ACK):** the receiver confirms frames that arrive correctly.
3. **Retransmission after timeout:** the sender starts a timer for each frame. If no ACK comes in time, it sends the frame again.
4. **Negative acknowledgement (NAK) and retransmission:** the receiver reports a bad or missing frame, and the sender sends it again.

Sequence numbers are used in all steps, so that a repeated frame is not taken as a new one.

**Types:** stop-and-wait ARQ, Go-Back-N ARQ and Selective Repeat ARQ.

## Explain Go-Back-N ARQ with diagram. {#gbn}

*Asked: 2018 B1, 2022 B3*

In **Go-Back-N** the sender can send up to *N* frames without waiting. The receiver accepts frames only **in order**, so its window size is 1. If a frame is lost or damaged, the receiver discards that frame **and all frames after it**. The sender then goes back to the bad frame and sends it and everything after it again.

![Go-Back-N: frame 2 is lost, 3 and 4 are discarded, 2, 3 and 4 are sent again](go-back-n.svg)

1. Frames 0 to 4 are sent one after another. Frame 2 is lost.
2. Frame 3 arrives, but the receiver was expecting 2. It discards 3, sends REJ 2, and discards 4 also.
3. The sender goes back and sends 2, 3 and 4 again.
4. If the REJ or ACK is itself lost, the sender's timer for frame 2 runs out and the same thing happens.

- Sender window: at most 2^m − 1. For *m* = 3 it is 7.
- Advantage: simple receiver, needs a buffer for one frame only.
- Disadvantage: good frames are thrown away and sent again, which wastes bandwidth on a noisy link.

*Why not 2^m?* Suppose *m* = 2 and the window is 4. Frames 0 to 3 are sent and all the ACKs are lost. The sender repeats old frame 0, but the receiver is now expecting a *new* frame 0 and accepts the old one by mistake. With a window of 3 this can't happen.

## Explain Selective Repeat (Selective Reject) ARQ with diagram. {#sr}

*Asked: 2015 Q3(b) (4), 2018 B1, 2022 B3*

In **Selective Repeat** only the damaged or lost frame is sent again. Frames that arrive correctly but out of order are kept in a **buffer** at the receiver. When the missing frame arrives, all the frames are put in order and passed to the network layer.

![Selective Repeat: frame 2 is lost, 3 and 4 are buffered, only 2 is sent again](selective-repeat.svg)

1. Frames 0 to 4 are sent. Frame 2 is lost.
2. Frames 3 and 4 arrive correctly. The receiver stores them and sends SREJ 2 (a NAK for frame 2).
3. The sender repeats only frame 2.
4. The receiver now has 2, 3 and 4. It delivers them in order and sends ACK 5.

- Sender and receiver windows: at most 2^(m−1). For *m* = 3 it is 4. A larger window would let a repeated old frame be taken as a new one.
- Advantage: least retransmission, best on noisy links.
- Disadvantage: the receiver needs buffers and logic for sorting, so it is complex.

| Basis | Go-Back-N | Selective Repeat |
|---|---|---|
| What is sent again | The bad frame and all after it | Only the bad frame |
| Receiver window | 1 | More than 1 |
| Out-of-order frames | Discarded | Stored in buffer |
| Maximum sender window | 2^m − 1 | 2^(m−1) |
| Sorting at the receiver | Not needed | Needed |
| Bandwidth waste | High on a noisy link | Low |
| Complexity | Simple | Complex |
| Other name | REJ | SREJ, Selective Reject |

## What is HDLC? Discuss the frame format of HDLC. {#hdlc}

*Asked: 2018 B9 (8), 2019 B8 (8), 2021 B9(a) (4), 2017 Q5, 2022 B2 (first part)*

**HDLC (High-level Data Link Control)** is a **bit-oriented**, synchronous data link protocol standardised by ISO. It works on point-to-point and multipoint links, in half duplex and full duplex, and gives framing, flow control and error control using sliding window ARQ.

**Stations:** *primary* (sends commands and controls the link), *secondary* (sends responses only), *combined* (does both).

**Transfer modes**

- **NRM (Normal Response Mode):** a secondary can send only when the primary allows it.
- **ABM (Asynchronous Balanced Mode):** both are combined stations, and either can send at any time. The common mode today.
- **ARM (Asynchronous Response Mode):** a secondary can send without permission, but the primary still controls the link. Rarely used.

**Frame format**

![HDLC frame: flag, address, control, information, FCS, flag](hdlc-frame.svg)

- **Flag (8 bits):** 01111110, marks the start and end of the frame and helps synchronisation. Bit stuffing keeps this pattern out of the data.
- **Address (8 bits, can be extended):** address of the secondary station. It is all 1s for broadcast.
- **Control (8 or 16 bits):** gives the frame type, sequence numbers and acknowledgements.
- **Information (variable):** data from the network layer. Present in I-frames and some U-frames only.
- **FCS (16 or 32 bits):** Frame Check Sequence, a CRC for error detection.

**Types of frame,** decided by the first bits of the control field:

![Control field bits of I, S and U frames](hdlc-control.svg)

1. **I-frame (Information), starts with 0.** Carries user data. N(S) is the number of this frame. N(R) is the next frame expected, a piggybacked ACK.
2. **S-frame (Supervisory), starts with 10.** Carries flow and error control, no data. The two code bits give RR (Receive Ready), RNR (Receive Not Ready), REJ (Reject, for Go-Back-N) or SREJ (Selective Reject).
3. **U-frame (Unnumbered), starts with 11.** Used for link management, such as SABM to set up the link, DISC to disconnect and UA to acknowledge.

The **P/F bit** is *poll* when the primary sends it (asking for a reply) and *final* when the secondary sends it (the last frame of the reply).

> For the 4-mark short note, write the definition, the frame figure, one line per field and the three frame types.

## Explain the services provided by PPP and the frame format of PPP. {#ppp}

*Asked: 2017 Q5 (8), 2022 B2 (8), together with "What is HDLC?"*

**PPP (Point-to-Point Protocol)** is a **byte-oriented** data link protocol used to connect two nodes directly: a home user to an ISP over a modem or DSL line, or router to router. Its frame is based on HDLC.

**Services provided by PPP**

1. **Framing:** defines the frame format and uses byte stuffing.
2. **Link control (LCP, Link Control Protocol):** sets up, configures, tests and closes the link.
3. **Network control (NCP, Network Control Protocol):** one NCP for each network layer protocol, so IP, IPX and others can use the same link. IPCP is the one for IP.
4. **Authentication:** PAP (sends the password in plain text) or CHAP (challenge and response, the password is never sent).
5. **Error detection** by FCS.
6. **Dynamic IP address:** gives a temporary address to a home user.
7. **Multilink:** joins several physical lines into one logical link.

**Not provided:** flow control, error correction by retransmission, sequence numbers, and multipoint links. It leaves these to the upper layers.

**Frame format**

![PPP frame: flag, address, control, protocol, payload, FCS, flag](ppp-frame.svg)

- **Flag (1 byte):** 01111110, start and end of the frame.
- **Address (1 byte):** always 11111111 (broadcast), as there are only two stations.
- **Control (1 byte):** 00000011, which means an unnumbered frame, so no sequence numbers.
- **Protocol (1 or 2 bytes):** tells what the payload is: an IP packet, LCP, NCP and so on.
- **Payload (variable):** user data, 1500 bytes maximum by default. Byte stuffing is used if the flag appears in it.
- **FCS (2 or 4 bytes):** CRC for error detection.

**Phases of a PPP link:** Dead → Establish (LCP) → Authenticate (PAP/CHAP) → Network (NCP) → Open (data transfer) → Terminate → Dead.

| Basis | HDLC | PPP |
|---|---|---|
| Type | Bit oriented | Byte oriented |
| Stuffing | Bit stuffing | Byte stuffing |
| Link | Point to point and multipoint | Point to point only |
| Authentication | No | Yes, PAP and CHAP |
| Protocol field | No | Yes, supports many protocols |
| Flow control | Yes | No |
| Dynamic address | No | Yes |
