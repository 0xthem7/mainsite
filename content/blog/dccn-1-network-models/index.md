---
title: "DCCN 1: Network models, OSI and TCP/IP"
date: 2026-12-30T09:00:00+05:45
description: "Computer network, client-server and P2P, layered architecture, the seven OSI layers, TCP/IP, and the full comparison."
tags: ["DCCN"]
---

This is the first unit, and it's a safe one. OSI against TCP/IP has come in 2015, 2016, 2018 and 2021, and 2017 asked the OSI layers on their own. Learn the layer figure and the comparison table and you can answer all five.

**In this post**

- [Computer network and its architectures](#network)
- [Layered architecture](#layered)
- [Functions of each OSI layer](#osi)
- [TCP/IP reference model](#tcpip)
- [OSI compared with TCP/IP](#compare)
- [Advantages and disadvantages of both models](#pros-cons)

## What is a computer network? Explain the different architectures used in computer networks. {#network}

*Asked: 2018 A1(a)*

A **computer network** is a set of devices (nodes) connected by communication links so that they can exchange data and share resources. A node can be a computer, printer, router or any device that sends or receives data. The link can be a cable or a wireless channel.

Networks are used for:

- **Resource sharing:** one printer, disk or program serves many users.
- **Communication:** email, chat, video calls.
- **Reliability:** the same file can be kept on two machines, so one failure does not lose it.
- **Scalability:** a new computer can be added without rebuilding the system.
- **Lower cost:** many small computers are cheaper than one very large one.

**Network architecture** is the way the computers are organised: which machine gives a service and which machine uses it. There are two main types.

![Client-server and peer-to-peer architecture side by side](client-server-p2p.svg)

### 1. Client-server architecture

One powerful computer, the **server**, stores data and provides services. The other computers, the **clients**, send requests and the server replies. Web, email and bank systems work this way.

- **Two-tier:** the client talks directly to the database server.
- **Three-tier:** client, application server and database server are separate. Large websites use this.

Advantages: central control, better security, easy backup, easy to add clients.
Disadvantages: the server is costly, it needs an administrator, and if the server fails the service stops.

### 2. Peer-to-peer (P2P) architecture

There is no fixed server. Every computer (peer) is equal and works as both client and server. BitTorrent and simple file sharing in a small office are examples.

Advantages: cheap, easy to set up, no single point of failure.
Disadvantages: weak security, no central backup, hard to manage beyond about 10 computers.

| Basis | Client-server | Peer-to-peer |
|---|---|---|
| Control | Central, at the server | Spread over all peers |
| Role of a node | Fixed: client or server | Every node is both |
| Security | Strong | Weak |
| Cost | High | Low |
| If one node fails | Server failure stops the service | The others keep working |
| Suitable for | Large networks | Small networks |

A **hybrid architecture** mixes the two. A central server helps peers find each other, and then the peers exchange data directly, as in many chat and calling apps.

## What is layered architecture? {#layered}

*Asked: 2015 Q1, 2018 A1(b), first half of the question*

**Layered architecture** divides the whole job of network communication into a stack of layers. Each layer does one part of the job, uses the service of the layer below it, and gives a service to the layer above it.

Three terms belong here:

- **Protocol:** the rules used between the *same* layer on two different machines (peer to peer).
- **Service:** what a layer offers to the layer *above* it on the same machine.
- **Interface:** the boundary between two neighbouring layers, where the service is requested.

When data goes down the stack, each layer adds its own header. This is **encapsulation**. At the receiver each layer removes its header, which is **decapsulation**.

![Data gets a header at each layer and becomes a segment, packet, frame and then bits](encapsulation.svg)

Benefits of layering:

1. A big, complex problem is split into small parts that are easier to design.
2. One layer can be changed without changing the others, as long as the interface stays the same.
3. Equipment from different vendors can work together.
4. Faults are easier to find, because each layer has a fixed job.
5. It is easier to teach and to standardise.

Issues to decide while designing layers are addressing, error control, flow control, multiplexing and routing.

## What are the functions of each layer in the OSI reference model? {#osi}

*Asked: 2017 Q2 (12 marks)*

The **OSI (Open Systems Interconnection)** model was released by the **ISO (International Organization for Standardization)** in 1984. It has **seven layers** and explains how data from an application on one computer reaches an application on another computer. It is a reference model. It says what each layer should do, not the exact protocol to use.

![Seven OSI layers on two hosts, with a router that uses only the lower three](osi-layers.svg)

The router in the middle needs only the lower three layers. The upper four run only on the two end hosts, so they are called end-to-end layers.

**1. Physical layer** (data unit: bit)

- Sends raw bits over the medium as electrical, light or radio signals.
- Defines voltage levels, bit duration, data rate, cables and connectors.
- Decides the transmission mode (simplex, half duplex, full duplex) and the topology.
- Devices: hub, repeater.

**2. Data link layer** (frame)

- Framing: groups bits into frames.
- Physical addressing: adds source and destination MAC addresses.
- Error control and flow control on one link (hop to hop).
- Access control: decides who uses a shared medium.
- Has two sublayers, LLC and MAC. Devices: switch, bridge.

**3. Network layer** (packet)

- Logical addressing with IP addresses.
- Routing: finds the best path from source to destination.
- Packet forwarding, fragmentation and congestion control.
- Device: router. Protocols: IP, ICMP.

**4. Transport layer** (segment)

- Delivers data from process to process, using port numbers.
- Segmentation and reassembly.
- Connection control, end-to-end flow control and error control.
- Protocols: TCP, UDP.

**5. Session layer** (data)

- Sets up, manages and closes sessions between two applications.
- Dialog control: decides whose turn it is to send.
- Synchronisation: puts checkpoints in a long transfer, so after a crash it restarts from the last checkpoint and not from the beginning.

**6. Presentation layer** (data)

- Translation between data formats, for example ASCII and EBCDIC.
- Encryption and decryption.
- Compression.

**7. Application layer** (data)

- Gives network services directly to the user's program.
- File transfer, email, remote login, web browsing.
- Protocols: HTTP, FTP, SMTP, DNS, Telnet.

> To remember the order from layer 1 to 7: **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.

## Explain the TCP/IP reference model. {#tcpip}

*Asked: 2021 A1 (with OSI, 12 marks)*

The **TCP/IP model** was developed by the US Department of Defense (ARPANET project). The goal was a network that keeps working even when some links or machines are destroyed. It is named after its two main protocols and it is the model the Internet actually uses. It has **four layers**.

![OSI seven layers mapped to TCP/IP four layers](osi-vs-tcpip.svg)

1. **Application layer:** does the work of the OSI application, presentation and session layers. Protocols: HTTP, FTP, SMTP, DNS, Telnet, SNMP.
2. **Transport layer:** carries data between processes on two hosts. **TCP** is reliable and connection oriented. **UDP** is fast, connectionless and gives no guarantee.
3. **Internet layer:** sends packets from any network to any other network, each packet independently. The main protocol is **IP**. ICMP, ARP and RARP help it.
4. **Host-to-network (network access) layer:** connects the host to the physical network so that it can send IP packets. The model does not define a protocol here; Ethernet, Wi-Fi, PPP or any other can be used.

Some books, and our Chapter 2 slides, split the lowest layer into data link and physical and draw **five** layers. Both are accepted. Say which one you are drawing.

## Compare the OSI reference model with the TCP/IP model. {#compare}

*Asked: 2015 Q1 (12), 2016 Q3(a) (8), 2018 A1(b), 2021 A1*

Start with one line on each model, draw the mapping figure above, then write the similarities and the table.

**Similarities**

1. Both are layered, and both use a stack of independent protocols.
2. Both have a transport layer that gives end-to-end service.
3. Both have a network (internet) layer that does routing and logical addressing.
4. In both, layers above transport are for the application's use.
5. Both use encapsulation and packet switching.

**Differences**

| Basis | OSI | TCP/IP |
|---|---|---|
| Full form | Open Systems Interconnection | Transmission Control Protocol / Internet Protocol |
| Developed by | ISO | US Department of Defense (ARPANET) |
| Number of layers | 7 | 4 (5 in some books) |
| Order of birth | Model first, protocols later | Protocols first, model later |
| Service, interface, protocol | Clearly separated | Not clearly separated |
| Session and presentation layers | Present | Absent, merged in application |
| Network layer service | Connection oriented and connectionless | Connectionless only (IP) |
| Transport layer service | Connection oriented only | Both: TCP and UDP |
| Data link and physical | Two separate layers | Joined in one layer |
| Protocol dependence | Protocol independent, general | Built around its own protocols |
| Replacing a protocol | Easy, protocols are hidden | Harder |
| Use today | Teaching and reference | The real Internet |

## Advantages and disadvantages of OSI and TCP/IP. {#pros-cons}

*Asked: 2021 A1*

**OSI, advantages**

1. Service, interface and protocol are clearly separated.
2. It is general, so it can describe any kind of network.
3. Layers are independent, so a change in one does not disturb the rest.
4. Supports both connection-oriented and connectionless service in the network layer.
5. Very good for learning and for finding faults.

**OSI, disadvantages**

1. Only a theoretical model; its own protocols were hardly used.
2. Session and presentation layers have very little work, while data link and network layers are overloaded.
3. Some functions, such as error control and flow control, repeat in several layers.
4. Complex and slow to implement.
5. It came late. TCP/IP was already in wide use.

**TCP/IP, advantages**

1. It is practical and is the base of the Internet.
2. Open standard, free for anyone to use.
3. Works on any hardware and any operating system.
4. Scalable: a new network can be joined without disturbing the old ones.
5. Survives failure, since packets can take another route.

**TCP/IP, disadvantages**

1. Service, interface and protocol are not clearly separated.
2. It is not general. It cannot describe a network that uses other protocols.
3. The host-to-network layer is really an interface, not a proper layer.
4. Physical and data link layers are not described separately.
5. Original design had little security.

> **For 12 marks (2021):** OSI figure with one or two lines per layer, TCP/IP figure with one or two lines per layer, then four advantages and four disadvantages of each. **For 8 marks (2016):** mapping figure, four similarities, eight rows of the table.
