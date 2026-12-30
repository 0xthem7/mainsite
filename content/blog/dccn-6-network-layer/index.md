---
title: "DCCN 6: Switching, routing and congestion control"
date: 2026-12-30T14:00:00+05:45
description: "Datagram and virtual circuit, Dijkstra, distance vector, link state, leaky bucket, token bucket with numerical, router, BGP and ICMP."
tags: ["DCCN"]
---

This is the unit with the most repeats. Leaky and token bucket has come in **six of the seven papers**. Datagram against virtual circuit came four times, and so did distance vector against link state. If time is short, do those three first.

**In this post**

- [Switching and routing](#switching)
- [Packet switching: datagram and virtual circuit](#datagram-vc)
- [Routing algorithm, and Dijkstra's shortest path](#dijkstra)
- [Distance vector routing](#dv)
- [Link state routing](#ls)
- [Distance vector compared with link state](#dv-ls)
- [Congestion: causes, control and prevention](#congestion)
- [Leaky bucket and token bucket](#buckets)
- [Token bucket numerical (2018)](#token-numerical)
- [Router](#router)
- [BGP](#bgp)
- [ICMP](#icmp)

## What are switching and routing? {#switching}

*Asked: 2017 Q7, first part (8 with the next question)*

**Switching** is the way data is moved from an input link to the right output link inside a network, so that two devices can communicate without a direct cable between them. There are three types:

1. **Circuit switching:** a dedicated path is set up before data is sent and stays reserved until the end. Example: the old telephone network.
2. **Message switching:** the whole message is stored at each node and then forwarded. Slow, needs large storage.
3. **Packet switching:** the message is cut into small packets that are sent separately. It has two forms, datagram and virtual circuit. Used in the Internet.

**Routing** is the process of choosing the best path for a packet from source to destination across several networks. Routers do this in the network layer, using a **routing table** filled by hand (static) or by a routing protocol (dynamic).

| Basis | Switching | Routing |
|---|---|---|
| Scope | Inside one network (LAN) | Between different networks |
| Layer | Data link (layer 2) | Network (layer 3) |
| Address | MAC | IP |
| Device | Switch | Router |
| Table | MAC address table | Routing table |

## What is a packet switched network? Differentiate between datagram and virtual circuit networks. {#datagram-vc}

*Asked: 2016 Q4 (8), 2017 Q7 (8), 2019 A1(b) (6), 2022 A1(b) (6)*

In a **packet switched network** the message is divided into small packets. Each has a header with addressing information and a part of the data. No link is reserved. Packets from many users share the links, and each router stores a packet and then forwards it (store and forward). The two approaches are:

![Datagram packets take different paths, virtual circuit packets follow one path](datagram-vc.svg)

**Datagram approach (connectionless).** Each packet is independent and carries the **full destination address**. Routers decide the path of each packet separately, so packets of the same message may take different routes, arrive out of order, or get lost. No setup is needed. Example: the Internet (IP).

**Virtual circuit approach (connection oriented).** A path is fixed before data is sent. There are three phases: **setup, data transfer and teardown**. Each packet carries only a short **virtual circuit identifier (VCI)**. All packets follow the same path and arrive in order. Examples: X.25, Frame Relay, ATM.

| Basis | Datagram | Virtual circuit |
|---|---|---|
| Connection setup | Not needed | Needed |
| Address in a packet | Full source and destination address | Short VC number |
| Route | Chosen for each packet | Chosen once at setup, same for all |
| Order of packets | May arrive out of order | Always in order |
| State in routers | No information about connections | Each VC needs a table entry |
| If a router fails | Only packets in that router are lost | All VCs through it are ended |
| Quality of service | Difficult | Easy, resources reserved in advance |
| Congestion control | Difficult | Easy |
| Header overhead | Larger | Smaller |
| Delay | No setup delay, more delay per packet | Setup delay, then fast |
| Reliability | Less | More |
| Service type | Connectionless | Connection oriented |
| Example | Internet (IP) | ATM, Frame Relay, X.25 |

**Common to both** (for "compare and contrast"): both use packets, both share links by store and forward, both use bandwidth better than circuit switching, and both have variable delay.

## What is a routing algorithm? Explain the shortest path (Dijkstra) algorithm with an example. {#dijkstra}

*Asked: 2018 B2, 2018 B4(b), 2019 B2, 2021 A2(a)*

A **routing algorithm** is the part of the network layer software that decides on which output line an incoming packet should be sent. A good one is correct, simple, robust, stable, fair and efficient.

- **Non-adaptive (static):** routes are worked out in advance and do not change with traffic. Shortest path, flooding.
- **Adaptive (dynamic):** routes change with traffic and topology. Distance vector, link state.

**Shortest path routing.** The network is drawn as a graph. Each node is a router and each edge is a link. The number on an edge is its cost: distance, delay, hop count or bandwidth. The algorithm finds the path of least total cost between two nodes. The best known is **Dijkstra's algorithm** (1959).

**Steps**

1. Set the distance of the source to 0 and all others to infinity (∞). Mark all nodes tentative.
2. Take the tentative node with the smallest distance and make it **permanent**. This is the working node.
3. For each neighbour of the working node, find: distance of the working node + cost of the link. If this is smaller than its present label, change the label and note the previous node.
4. Repeat steps 2 and 3 until all nodes are permanent.

**Example.** Find the shortest path from A to F.

![Graph with nodes A to F and link costs](dijkstra-graph.svg)

Each entry is (distance, previous node). The bold entry is the smallest one in its row, so that node becomes permanent in the next step.

| Step | Permanent nodes | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | A | 4, A | **2, A** | ∞ | ∞ | ∞ |
| 2 | A, C | **3, C** | | 10, C | 12, C | ∞ |
| 3 | A, C, B | | | **8, B** | 12, C | ∞ |
| 4 | A, C, B, D | | | | **10, D** | 14, D |
| 5 | A, C, B, D, E | | | | | **13, E** |
| 6 | A, C, B, D, E, F | | | | | |

How the labels change:

- From C: B = 2 + 1 = 3, better than 4. D = 2 + 8 = 10. E = 2 + 10 = 12.
- From B: D = 3 + 5 = 8, better than 10.
- From D: E = 8 + 2 = 10, better than 12. F = 8 + 6 = 14.
- From E: F = 10 + 3 = 13, better than 14.

Now go back from F: F ← E ← D ← B ← C ← A.

**Shortest path = A → C → B → D → E → F, cost = 13**

![Shortest path tree from A, with final distances in red](dijkstra-tree.svg)

| Destination | Path | Cost |
|---|---|---|
| B | A-C-B | 3 |
| C | A-C | 2 |
| D | A-C-B-D | 8 |
| E | A-C-B-D-E | 10 |
| F | A-C-B-D-E-F | 13 |

Limitation: it does not work with negative link costs, and every node must know the full map of the network.

## Explain the distance vector routing algorithm with an example. {#dv}

*Asked: 2021 A2(b), 2015 Q4, 2018 B2, 2019 B2*

In **distance vector routing** each router keeps a table (a vector) with the best known **distance** to every destination and the **next hop** to reach it. Routers exchange these tables with their **direct neighbours only**, at regular intervals. It is also called the **Bellman-Ford** algorithm. RIP uses it, with an update every 30 seconds.

Rule used to update the table:

```text
D(x, y) = minimum over all neighbours v of [ cost(x, v) + D(v, y) ]
```

**Steps**

1. Each router starts by knowing only the cost to its own neighbours.
2. It sends its whole table to its neighbours.
3. When a table comes from neighbour *v*, the router adds the cost of reaching *v* to every entry.
4. If the new value is smaller, it updates the entry and sets *v* as next hop.
5. This repeats until no table changes (convergence).

**Example**

![Graph: A-B 2, A-C 7, B-C 1, C-D 3](dv-graph.svg)

Table of router A after each exchange:

| Destination | Start | After 1st exchange | After 2nd exchange | Next hop |
|---|---|---|---|---|
| A | 0 | 0 | 0 | - |
| B | 2 | 2 | 2 | B |
| C | 7 | min(7, 2+1) = **3** | 3 | B |
| D | ∞ | 7+3 = **10** | min(10, 2+4) = **6** | B |

After the first exchange B has learned that D costs 1 + 3 = 4. So in the second exchange A finds D through B at 2 + 4 = 6. Final distances for all routers:

| From / to | A | B | C | D |
|---|---|---|---|---|
| A | 0 | 2 | 3 | 6 |
| B | 2 | 0 | 1 | 4 |
| C | 3 | 1 | 0 | 3 |
| D | 6 | 4 | 3 | 0 |

**Problem: count to infinity.** Good news travels fast, bad news travels slowly. When a link fails, two routers may keep believing each other's old route, and the cost climbs step by step towards infinity. Solutions are split horizon, poison reverse, and a maximum hop count (16 means unreachable in RIP).

## Explain the link state routing algorithm with an example. {#ls}

*Asked: 2021 A2(b), 2015 Q4, 2018 B2, 2019 B2*

In **link state routing** every router learns the **complete map** of the network and then runs Dijkstra's algorithm on it to find the best paths. OSPF and IS-IS use it.

**Five steps**

1. **Discover the neighbours** and learn their addresses, by sending HELLO packets.
2. **Measure the cost** (delay) to each neighbour, by sending ECHO packets.
3. **Build a link state packet (LSP)** with the sender's identity, a sequence number, the age, and the list of neighbours with costs.
4. **Send the LSP to all routers** by flooding. The sequence number stops old copies from going round again, and the age removes dead ones.
5. **Compute the shortest path** to every other router with Dijkstra's algorithm.

**Example.** For the same four-router network as above, the LSPs are:

| LSP of A | LSP of B | LSP of C | LSP of D |
|---|---|---|---|
| Seq, Age | Seq, Age | Seq, Age | Seq, Age |
| B 2 | A 2 | A 7 | C 3 |
| C 7 | C 1 | B 1 | |
| | | D 3 | |

After flooding, every router has all four packets and can draw the full graph. Router A runs Dijkstra and gets:

| Destination | Path | Cost | Next hop |
|---|---|---|---|
| B | A-B | 2 | B |
| C | A-B-C | 3 | B |
| D | A-B-C-D | 6 | B |

The result is the same as distance vector, but the method is not. A sees the whole map here, and there it saw only what its neighbours told it.

## Compare distance vector and link state routing. {#dv-ls}

*Asked: 2015 Q4 (8), 2018 B2, 2019 B2*

| Basis | Distance vector | Link state |
|---|---|---|
| Algorithm | Bellman-Ford | Dijkstra |
| What a router knows | Its neighbours only | Map of the whole network |
| What it sends | Its full routing table | Only the state of its own links |
| To whom | Direct neighbours | All routers, by flooding |
| When | Periodically (30 s in RIP) | When something changes |
| Convergence | Slow | Fast |
| Count to infinity | Yes | No |
| Routing loops | Possible | Rare, short-lived |
| CPU and memory | Low | High |
| Bandwidth for updates | More, the full table each time | Less after the first flooding |
| Metric | Hop count | Cost, from bandwidth or delay |
| Network size | Small | Large |
| Configuration | Easy | Complex |
| Example | RIP, IGRP | OSPF, IS-IS |

**Similarities:** both are dynamic (adaptive), both find least-cost paths, both are used inside an autonomous system, and both share information with other routers.

> For 8 marks (2015): four lines on how each works, then ten rows. For 2018 and 2019: this table with six to eight rows, plus the Dijkstra example.

## What is congestion? Why does it occur? Explain congestion control and prevention. {#congestion}

*Asked: 2019 B7, 2021 B2, 2022 A2(b)*

**Congestion** is the condition in which too many packets are present in a part of the network, so its performance falls. The load is more than the capacity: queues become long, delay grows, and packets are dropped.

**Why it occurs**

1. Packets from many input lines all need the same output line.
2. The router has too little memory, so packets are dropped when the queue is full.
3. Slow processor in the router.
4. Low bandwidth links.
5. Bursty traffic.
6. Retransmission. Lost packets are sent again, which adds more load and makes it worse.

**Congestion control** is the set of techniques that keep the load below the capacity, or bring it back there. It concerns the *whole network*. Flow control concerns only one sender and one receiver.

**Open loop control (prevention).** Good design stops congestion before it starts:

- Suitable retransmission and window policy (Selective Repeat is better than Go-Back-N).
- Acknowledgement policy: fewer ACKs, less load.
- Discard policy: drop the less important packets first.
- Admission control: refuse a new connection if there is no room.
- **Traffic shaping:** leaky bucket and token bucket.

**Closed loop control (removal).** Acts after congestion is found:

- **Backpressure:** the congested node tells the node before it to slow down, and so on back to the source.
- **Choke packet:** the congested router sends a packet straight to the source asking it to slow down (ICMP source quench was one).
- **Implicit signalling:** the source guesses from missing ACKs or long delay. TCP does this.
- **Explicit signalling:** a bit is set in packets going forward or backward.
- **Load shedding:** the router drops packets when nothing else works.

## Explain the leaky bucket and token bucket algorithms, and differentiate them. {#buckets}

*Asked: 2015 Q6 (8), 2016 Q1 (12), 2018 B7, 2019 B7 (8), 2021 B2 (8), 2022 A2(b) (6)*

Both are **traffic shaping** algorithms. Traffic shaping controls the amount and the rate of traffic sent into the network, so that bursts do not cause congestion.

![Leaky bucket gives constant output, token bucket allows bursts](buckets.svg)

### Leaky bucket

Think of a bucket with a small hole at the bottom. Water may be poured in at any speed, but it comes out of the hole at a **constant rate**. If the bucket is full, extra water spills over and is lost. In the network, the bucket is a finite queue in the host's interface.

**Algorithm**

1. When a packet arrives, check the queue. If there is room, add it to the queue. If the queue is full, **discard the packet**.
2. At each clock tick, send one packet (or a fixed number of bytes).
3. If the queue is empty, send nothing.

So a bursty input becomes a smooth, fixed-rate output.

*Example:* a host sends at 12 Mbps for 2 s, stays silent for 5 s, then sends at 2 Mbps for 3 s. The total is 24 + 6 = 30 Mbit in 10 s. A leaky bucket sends it at a steady 3 Mbps for the full 10 s.

For packets of different sizes, a byte counter is used. At each tick the counter is set to *n*. If the packet at the front is not bigger than the counter, it is sent and its size is subtracted. This goes on until the next packet does not fit.

*Drawback:* the output is always at the same rate, even when the network is free. An idle host gets no credit for having stayed quiet.

### Token bucket

Here the bucket holds **tokens**, not packets. Tokens are added at a fixed rate *r*, up to a maximum of *C*. To send a packet, the host must take out one token (or tokens equal to the size of the packet).

**Algorithm**

1. Add one token to the bucket every 1/*r* seconds.
2. If the bucket already has *C* tokens, throw away the new **token**.
3. When a packet is ready, check the bucket. If enough tokens are there, remove them and send the packet.
4. If not, the packet waits until enough tokens have collected. It is not dropped.

An idle host saves tokens, up to *C*, and can later send a **burst** at full speed.

**Maximum burst time**

```text
C + r x S = M x S     so     S = C / (M - r)

S = burst time (s),  C = bucket capacity,  r = token rate,  M = maximum output rate
```

### Difference

| Basis | Leaky bucket | Token bucket |
|---|---|---|
| Bucket holds | Packets | Tokens |
| Output rate | Constant | Variable, can be bursty |
| Bursts | Not allowed | Allowed, up to C |
| When the bucket is full | Packets are discarded | Tokens are discarded, not packets |
| Condition to send | Clock tick | A token must be available |
| Idle host | Gains nothing | Saves tokens for later |
| Flexibility | Rigid | Flexible |
| Packet loss | More | Less |
| Parameters | Output rate, bucket size | Token rate, capacity, maximum rate |
| Suitable for | Constant rate traffic such as voice | Bursty data traffic |

> The two can be joined: a token bucket followed by a leaky bucket. Bursts are allowed, but never above the leaky bucket's rate.

## A computer on a 6 Mbps network is regulated by a token bucket. The bucket is filled at 1 Mbps and is initially full with 8 megabits. How long can the computer transmit at the full 6 Mbps? {#token-numerical}

*Asked: 2018 B7 (with leaky bucket, 8)*

> The printed paper says "8Mbps" and "How can computer transmit". The standard problem is *8 megabits* and *how long*, since a capacity is an amount and not a rate.

**Given**

- Maximum output rate M = 6 Mbps
- Token arrival rate r = 1 Mbps
- Bucket capacity C = 8 Mb

**Solution.** In S seconds the computer sends M × S. This must equal the tokens stored plus the tokens that arrive meanwhile:

```text
M x S = C + r x S
S = C / (M - r)
  = 8 / (6 - 1)
  = 8 / 5
  = 1.6 seconds
```

**The computer can transmit at the full 6 Mbps for 1.6 seconds.** In that time it sends 6 × 1.6 = 9.6 Mb. After that it can send only at the token rate, 1 Mbps.

The common mistake is 8/6 = 1.33 s, which forgets that new tokens keep arriving during the burst.

## Short note: router {#router}

*Asked: 2022 B7(a) (4)*

A **router** is a network layer (layer 3) device that connects two or more different networks and forwards packets between them using the **IP address**. It connects a LAN to the Internet, for example.

**Functions**

1. **Path determination:** finds the best route using a routing table, built by hand (static) or by RIP, OSPF or BGP (dynamic).
2. **Packet forwarding:** reads the destination IP, looks in the table (longest prefix match), reduces the TTL by 1 and sends the packet out of the right interface.
3. Joins networks of different types, such as Ethernet and serial links.
4. Separates broadcast domains, since it does not forward broadcasts.
5. Fragmentation, packet filtering (ACL) and NAT.

**Parts:** input ports, switching fabric, output ports, routing processor.

Advantages: chooses the best path, reduces broadcast traffic, gives security. Disadvantages: slower than a switch, costlier, needs configuration.

## Short note: BGP {#bgp}

*Asked: 2022 B7(b) (4)*

**BGP (Border Gateway Protocol)** is the **exterior gateway protocol** of the Internet. It exchanges routing information *between* **autonomous systems (AS)**. An AS is a group of networks under one administration, such as an ISP. The present version is BGP-4.

![Three autonomous systems joined by eBGP, with iBGP inside each](bgp.svg)

- It is a **path vector** protocol. Each route carries the full list of ASes on the way. If a router sees its own AS number in the list, it rejects the route, so loops and count to infinity do not occur.
- It selects routes by **policy** (business and political rules), not only by shortest distance.
- It runs over **TCP, port 179**, so delivery is reliable.
- **eBGP** runs between routers of different ASes, and **iBGP** between routers of the same AS.
- After the first full exchange, only changes are sent.

**Messages:** OPEN (start a session), UPDATE (announce or withdraw routes), KEEPALIVE (still alive), NOTIFICATION (error, close the session).

## Short note: ICMP {#icmp}

*Asked: 2016 Q11(c), 2017 Q11(a), 2019 B9(c) (4 each)*

**ICMP (Internet Control Message Protocol)** is a helper protocol of IP in the network layer. IP has no way to report errors or ask questions; ICMP does both jobs. Its messages travel inside IP packets (protocol number 1). ICMP only **reports** errors to the source. It does not correct them.

![ICMP message format: type, code, checksum, rest of header, data](icmp-format.svg)

The **type** gives the kind of message, the **code** gives the reason, and the **checksum** protects the message.

| Class | Type | Message | When |
|---|---|---|---|
| Error reporting | 3 | Destination unreachable | Network, host or port can't be reached |
| | 4 | Source quench | Router congested (no longer used) |
| | 5 | Redirect | A better route exists |
| | 11 | Time exceeded | TTL became 0 |
| | 12 | Parameter problem | Bad header field |
| Query | 8 and 0 | Echo request and reply | Test if a host is alive |
| | 13 and 14 | Timestamp request and reply | Measure round trip time |

**Uses:** `ping` uses echo request and reply. `traceroute` uses time exceeded messages.

No ICMP error message is sent for another ICMP error message, for a broadcast or multicast packet, or for any fragment except the first.
