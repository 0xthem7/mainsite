---
title: "DCCN 8: Transport layer, TCP, UDP and QoS"
date: 2026-12-30T16:00:00+05:45
description: "Transport layer features, elements and design issues, service primitives, TCP and UDP formats, three-way handshake and quality of service."
tags: ["DCCN"]
---

The transport layer gave at least one 8-mark question in all seven papers. The TCP header and the three-way handshake are the two figures to know without looking.

**In this post**

- [Features of the transport layer](#features)
- [Connection-oriented and connectionless service](#co-cl)
- [Design issues of the transport layer](#design)
- [Elements of transport protocols](#elements)
- [Transport service primitives](#primitives)
- [TCP and UDP](#tcp-udp)
- [Data format of TCP](#tcp-format)
- [Data format of UDP](#udp-format)
- [Three-way handshake](#handshake)
- [QoS over the transport layer](#qos)

## Explain the features of the transport layer. {#features}

*Asked: 2015 Q10, second part (5)*

The **transport layer** is the fourth layer of OSI. It gives **process-to-process** (end-to-end) delivery of the whole message, whereas the network layer delivers only from host to host.

1. **Process-to-process delivery:** port numbers identify the application, for example 80 for HTTP.
2. **Segmentation and reassembly:** a large message is cut into numbered segments, and they are joined in order at the receiver.
3. **Connection control:** connection oriented (TCP) or connectionless (UDP).
4. **End-to-end error control:** checksum, acknowledgement and retransmission.
5. **End-to-end flow control:** sliding window, so that a slow receiver is not flooded.
6. **Multiplexing and demultiplexing:** many applications share one network connection.
7. **Congestion control:** TCP slows down when the network is congested.
8. **Quality of service:** delay, throughput and reliability can be asked for.

## What are connection-oriented and connectionless services (networks)? {#co-cl}

*Asked: 2018 B5 (8, with elements of the transport layer)*

**Connection-oriented service** works like a telephone call. A connection is set up first, then data is sent, then the connection is released. Data arrives in order, and lost data is sent again. Examples: TCP, ATM, X.25.

**Connectionless service** works like the postal system. Each message carries the full address and is sent on its own, with no setup. Messages may be lost or arrive out of order. Examples: UDP, IP.

| Basis | Connection oriented | Connectionless |
|---|---|---|
| Setup | Needed | Not needed |
| Phases | Setup, transfer, release | Transfer only |
| Path | Usually the same for all packets | May be different for each |
| Order | Kept | Not guaranteed |
| Reliability | High, ACK and retransmission | Low, best effort |
| Address | Full address at setup only | Full address in every packet |
| Speed | Slower, more overhead | Faster |
| Resources | Reserved in advance | Not reserved |
| Suitable for | File transfer, email, web | DNS, live voice and video |

## Explain the design issues of the transport layer. {#design}

*Asked: 2019 B5 (8, with elements)*

1. **Services to the upper layer:** should the service be reliable and connection oriented, or simple and connectionless?
2. **Addressing:** how to name the right process on the right machine (port numbers).
3. **Connection management:** how to set up and release a connection safely, when packets can be delayed, lost or duplicated.
4. **Error control:** find and repair loss, damage and duplication, end to end.
5. **Flow control and buffering:** match the speeds of sender and receiver, and decide how much buffer each connection gets.
6. **Multiplexing:** how many connections share one network path.
7. **Congestion control:** do not send more than the network can carry.
8. **Crash recovery:** what to do when a host or router fails in the middle.
9. **Quality of service:** which delay, throughput and priority the user needs.

## Explain the elements of transport protocols. {#elements}

*Asked: 2017 Q8 (8), 2018 B5, 2019 B5, 2016 Q11(b) (4)*

A transport protocol is similar to a data link protocol, as both do error control, sequencing and flow control. But the data link layer works over one wire, and the transport layer works over a whole network that can store, delay and repeat packets. So these elements are needed.

**1. Addressing.** The application must say which remote process it wants. The transport address is called a **TSAP** (Transport Service Access Point); in the Internet it is the **port number**. IP address + port = **socket**. Well-known services have fixed ports: 21 FTP, 25 SMTP, 80 HTTP.

**2. Connection establishment.** Sending one request and one reply is not safe, because an old duplicate request may arrive late and open a false connection. The solution is the **three-way handshake** with initial sequence numbers.

**3. Connection release.** *Asymmetric release:* one side disconnects and both directions close at once, and data may be lost. *Symmetric release:* each direction is closed separately, which is safer. TCP uses the symmetric kind, with FIN and ACK from each side, and a timer in case the last message is lost (the two-army problem).

**4. Flow control and buffering.** The sender keeps copies of unacknowledged segments. The receiver tells how much buffer it has left, and the sender limits itself to that (**variable-size sliding window**). Buffers may be fixed size, variable size, or one large circular buffer per connection.

**5. Multiplexing.**

![Upward multiplexing shares one path, downward multiplexing splits one connection](multiplexing.svg)

- *Upward:* many transport connections share one network connection. This saves cost.
- *Downward (splitting):* one transport connection is spread over many network connections. This gives more bandwidth.

**6. Error control and crash recovery.** Checksum, ACK and retransmission deal with lost segments. If a router crashes, the end hosts still have the data and send it again. If a host crashes, the client has to find out from its own state what must be sent again; full recovery needs help from the application.

> For the 4-mark note (2016), write the six names with one or two lines each.

## What are transport service primitives? {#primitives}

*Asked: 2021 B1, first part*

**Transport service primitives** are the basic operations (calls) by which an application program uses the service of the transport layer. A simple connection-oriented service has five:

| Primitive | Packet sent | Meaning |
|---|---|---|
| LISTEN | (none) | The server waits until some process tries to connect |
| CONNECT | CONNECTION REQUEST | The client actively tries to set up a connection |
| SEND | DATA | Send information |
| RECEIVE | (none) | Wait until a DATA packet arrives |
| DISCONNECT | DISCONNECTION REQUEST | This side wants to release the connection |

**How they are used.** The server calls LISTEN and is blocked. The client calls CONNECT, which sends a CONNECTION REQUEST. The server wakes up and returns CONNECTION ACCEPTED. Now both sides use SEND and RECEIVE. At the end, DISCONNECT is called and the connection is released.

In real systems the **Berkeley socket** primitives are used for TCP:

| Primitive | Meaning |
|---|---|
| SOCKET | Create a new communication end point |
| BIND | Attach a local address (port) to the socket |
| LISTEN | Announce willingness to accept connections; give the queue size |
| ACCEPT | Wait for an incoming connection |
| CONNECT | Actively try to establish a connection |
| SEND | Send data |
| RECEIVE | Receive data |
| CLOSE | Release the connection |

The server uses SOCKET, BIND, LISTEN, ACCEPT. The client uses SOCKET, CONNECT.

## What do you mean by TCP and UDP? {#tcp-udp}

*Asked: 2016 Q7, 2021 B7, 2022 B5 (8 marks, each with a header format)*

**TCP (Transmission Control Protocol)** is a **connection-oriented, reliable** transport protocol. It sets up a connection by the three-way handshake, numbers every byte, uses acknowledgements and retransmission, and gives flow control and congestion control. Data is treated as a stream of bytes and is full duplex. Used by HTTP, FTP, SMTP and Telnet.

**UDP (User Datagram Protocol)** is a **connectionless, unreliable** transport protocol. It sends independent datagrams without setup, ACK, ordering or flow control. It only adds port numbers and a checksum to IP. It is fast and has a small header. Used by DNS, DHCP, SNMP, TFTP, live voice and video.

| Basis | TCP | UDP |
|---|---|---|
| Connection | Connection oriented | Connectionless |
| Reliability | Reliable, ACK and retransmission | Unreliable, best effort |
| Order | Kept, by sequence numbers | Not kept |
| Header | 20 to 60 bytes | 8 bytes |
| Flow and congestion control | Yes | No |
| Speed | Slower | Faster |
| Data unit | Segment (byte stream) | User datagram (message) |
| Broadcast and multicast | No | Yes |
| Protocol number in IP | 6 | 17 |
| Used by | HTTP, FTP, SMTP, Telnet | DNS, DHCP, SNMP, VoIP |

## Describe the data format of TCP. {#tcp-format}

*Asked: 2016 Q7 (8), 2022 B5 (8)*

A TCP segment has a header of **20 to 60 bytes** followed by data. The fixed part is 20 bytes, and options can add up to 40.

![TCP header, 32 bits wide](tcp-header.svg)

- **Source port (16 bits):** port of the sending process.
- **Destination port (16 bits):** port of the receiving process.
- **Sequence number (32 bits):** number of the first data byte in this segment.
- **Acknowledgement number (32 bits):** the next byte the receiver expects. Valid only when ACK = 1.
- **HLEN (4 bits):** header length in units of 4 bytes. The value is 5 to 15, meaning 20 to 60 bytes.
- **Reserved (6 bits):** kept for future use.
- **Control flags (6 bits):**

| Flag | Meaning |
|---|---|
| URG | Urgent pointer is valid |
| ACK | Acknowledgement number is valid |
| PSH | Give the data to the application at once |
| RST | Reset the connection |
| SYN | Synchronise sequence numbers, set up a connection |
| FIN | Sender has finished, release the connection |

- **Window size (16 bits):** how many bytes the receiver can accept now. Used for flow control. Maximum 65,535.
- **Checksum (16 bits):** error check over the header, the data and a pseudo header. Compulsory in TCP.
- **Urgent pointer (16 bits):** where the urgent data ends. Used when URG = 1.
- **Options and padding (0 to 40 bytes):** maximum segment size, window scale, timestamp. Padding makes the header a multiple of 4 bytes.

> Newer standards took 2 of the reserved bits for two more flags (CWR and ECE). Textbooks still draw 6 reserved and 6 flags, so draw that.

## Describe the data format of UDP. {#udp-format}

*Asked: 2021 B7 (8, with TCP and UDP)*

A UDP packet is called a **user datagram**. It has a fixed header of **8 bytes**, with four fields of 16 bits each, followed by the data.

![UDP header: source port, destination port, length, checksum](udp-header.svg)

- **Source port (16 bits):** port of the sending process, 0 to 65,535. It can be 0 if no reply is needed.
- **Destination port (16 bits):** port of the receiving process, for example 53 for DNS.
- **Length (16 bits):** total length of the datagram, header + data. Minimum 8 bytes, which is a header with no data.
- **Checksum (16 bits):** error check over a pseudo header (parts of the IP header), the UDP header and the data. Optional in IPv4 (all 0s if not used), compulsory in IPv6.

The user datagram is carried inside an IP packet:

![User datagram inside an IP packet](udp-in-ip.svg)

**Example.** The header in hex is `CB84 000D 001C 001C`. Source port = CB84 = 52100, destination port = 000D = 13 (daytime service), total length = 001C = 28 bytes, so the data is 28 − 8 = 20 bytes. Since the destination is a well-known port, the packet goes from client to server.

**Why use UDP when it is unreliable?** Small overhead, no setup delay, simple, supports broadcast, and for live voice a late packet is as useless as a lost one.

## Explain the three-way handshake for TCP connection establishment. {#handshake}

*Asked: 2015 Q11 (8), 2021 B1 (8, with primitives), 2022 B5*

TCP is connection oriented, so both sides must agree before data is sent. The **three-way handshake** sets up the connection in three messages. Its purpose is to make sure that both sides are ready, and to exchange the **initial sequence numbers (ISN)** of both.

![SYN, SYN+ACK, ACK between client and server](handshake.svg)

Before starting, the server does a **passive open** (it listens on a port). The client does an **active open**.

**Step 1, SYN.** The client sends a segment with SYN = 1 and its own initial sequence number, seq = x. It carries no data but uses one sequence number. The client goes to SYN-SENT.

**Step 2, SYN + ACK.** The server sends SYN = 1 and ACK = 1, with its own sequence number seq = y and ack = x + 1, meaning "I received x, now send x + 1". The server goes to SYN-RECEIVED.

**Step 3, ACK.** The client sends ACK = 1, seq = x + 1, ack = y + 1. Both sides are now ESTABLISHED and data can flow in both directions.

Example with numbers:

| Step | Direction | Flags | seq | ack |
|---|---|---|---|---|
| 1 | Client to server | SYN | 8000 | - |
| 2 | Server to client | SYN, ACK | 15000 | 8001 |
| 3 | Client to server | ACK | 8001 | 15001 |

**Why three messages and not two?** With only two, the server can't know that its own sequence number reached the client. Also, an old delayed SYN could arrive and the server would open a connection that nobody wants. With the third message, the client can refuse (RST) such an old request.

**Security point:** in a **SYN flood attack**, the attacker sends many SYNs and never sends the third message, so the server's memory fills with half-open connections. SYN cookies are one defence.

**Closing the connection** takes four messages, because each direction is closed separately:

![Connection release with FIN and ACK from each side](tcp-close.svg)

> For 8 marks on the handshake alone (2015), write everything here, including the release. When it is half of a question, stop after "why three".

## Illustrate QoS over the transport layer. {#qos}

*Asked: 2015 Q5 (8)*

**Quality of Service (QoS)** is a measure of how good the service given to the user is, and the ability to give different treatment to different traffic. The transport layer's job here is to improve on the service of the network layer. If the network is poor, the transport layer must fill the gap between what the network gives and what the user wants.

**QoS parameters of the transport layer**

When a connection is set up, the user can state the *desired* and the *minimum acceptable* value of these:

1. **Connection establishment delay:** time between asking for a connection and getting the confirmation. Shorter is better.
2. **Connection establishment failure probability:** the chance that a connection is not set up within the maximum time.
3. **Throughput:** bytes of user data transferred per second, measured in each direction.
4. **Transit delay:** time between sending a message and receiving it at the other end.
5. **Residual error ratio:** lost or wrong messages as a fraction of the total sent. In theory it should be zero.
6. **Protection:** security against unauthorised reading or changing of data.
7. **Priority:** when there is congestion, important connections are served first.
8. **Resilience:** the chance that the transport layer itself ends the connection because of internal problems.

**Option negotiation.** The user gives the desired and minimum values in the connection request. If the transport layer sees at once that it can't meet them, it refuses without contacting the other side. If the remote side can only give a lower value that is still above the minimum, that value is agreed. If not even the minimum is possible, the connection is rejected.

```text
Caller asks:   throughput 10 Mbps, minimum 4 Mbps
Remote offers: 6 Mbps                -> accepted at 6 Mbps
Remote offers: 2 Mbps                -> rejected, below the minimum
```

**What different applications need**

| Application | Need for reliability | Sensitive to delay | Sensitive to jitter | Bandwidth |
|---|---|---|---|---|
| Email | High | Low | Low | Low |
| File transfer | High | Low | Low | Medium |
| Web | High | Medium | Low | Medium |
| Telephone (VoIP) | Low | High | High | Low |
| Video conference | Low | High | High | High |

Jitter is the variation in delay from one packet to the next.

**Techniques to improve QoS:** over-provisioning, buffering (removes jitter), traffic shaping (leaky bucket and token bucket), scheduling (priority queue, weighted fair queue), resource reservation (RSVP, integrated services), admission control, and differentiated services.

In the Internet, **TCP** gives reliability to applications that can't accept loss, and **UDP** (with RTP) gives low delay to live voice and video.
