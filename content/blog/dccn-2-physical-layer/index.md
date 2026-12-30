---
title: "DCCN 2: Transmission, line coding, multiplexing and media"
date: 2026-12-30T10:00:00+05:45
description: "Synchronous and asynchronous transmission, NRZ, RZ, AMI and Manchester waveforms, FDM and TDM, guided and wireless media, VSAT, WiMAX."
tags: ["DCCN"]
---

Physical layer questions are mostly drawings. Good news for marks, because a correct waveform or a labelled bit stream is hard to argue with.

**In this post**

- [Synchronous and asynchronous transmission](#sync-async)
- [Encoding, and the 2018 waveform question](#line-2018)
- [NRZ-L, NRZ-I and Manchester](#line-2021)
- [Multiplexing and its types](#mux)
- [FDM compared with TDM](#fdm-tdm)
- [Transmission media, guided](#guided)
- [Wireless (unguided) media](#wireless)
- [VSAT](#vsat)
- [WiMAX](#wimax)

## Using a sample bit stream and a diagram, differentiate synchronous and asynchronous transmission. {#sync-async}

*Asked: 2015 Q2(a) (6), 2016 Q3(b) (4), 2019 A1(a), 2022 A2(a)*

Both are methods of **serial transmission**, where bits go one after another on a single line. The receiver must know when each bit begins. The two methods solve this in different ways.

**Asynchronous transmission** sends one character (usually 8 bits) at a time. Every character starts with a **start bit (0)** and ends with one or more **stop bits (1)**. There can be a gap of any length between characters. The clocks of sender and receiver are not tied together; the start bit wakes the receiver up for each character.

**Synchronous transmission** sends a whole block (frame) of characters continuously, with no start bits, stop bits or gaps. Sender and receiver run on the same clock, sent on a separate line or hidden in the signal itself, as in Manchester coding. Sync bytes or a flag mark where the block begins.

Sample: sending **A = 01000001** and **B = 01000010**.

![A and B sent asynchronously with start and stop bits, and synchronously as one block](sync-async.svg)

In the asynchronous case 8 data bits need 10 bits on the line, so 2 out of 10 bits, or 20%, is overhead. In the synchronous case a block of 1000 characters may need only about 6 extra bytes, which is less than 1%.

| Basis | Asynchronous | Synchronous |
|---|---|---|
| Unit sent | One character | Block or frame of many characters |
| Start and stop bits | Needed for every character | Not needed |
| Gap between units | Yes, any length | No gap inside a block |
| Clock | Separate clocks, no common clock | Common clock |
| Speed | Slow | Fast |
| Overhead | High (about 20%) | Very low |
| Cost and hardware | Simple and cheap | Complex and costly |
| Buffer | Not needed | Needed, to hold the block |
| Suitable for | Small, irregular data | Large volume of data |
| Example | Keyboard to computer, RS-232 terminal | Computer to computer, HDLC links |

> For 4 marks, two definitions and six rows are enough. For 6, add the figure.

## What do you mean by encoding? Draw polar NRZ, unipolar RZ, AMI and differential Manchester for the bit stream 110011010. {#line-2018}

*Asked: 2018 A3 (with guided and unguided media, 12 marks)*

**Encoding (line coding)** is the process of converting digital data, a sequence of bits, into a digital signal, a sequence of voltage levels, so that it can travel on the medium. The sender encodes and the receiver decodes. A good line code helps the receiver keep in step, has no DC component, uses little bandwidth and helps detect errors.

Rules for the four codes:

- **Polar NRZ (NRZ-L):** the level stays fixed for the full bit. Here 0 = +V and 1 = −V.
- **Unipolar RZ:** only zero and positive levels. 1 = +V for the first half of the bit, then back to zero. 0 = zero for the full bit.
- **AMI (Alternate Mark Inversion):** 0 = zero voltage. Each 1 is a pulse, and the pulses alternate: +V, −V, +V and so on.
- **Differential Manchester:** there is always a transition in the middle of the bit. A **0** has another transition at the start of the bit. A **1** has no transition at the start.

![Waveforms of 110011010 in polar NRZ-L, unipolar RZ, AMI and differential Manchester](line-codes-2018.svg)

> Write your convention beside the drawing. Some teachers use 1 = +V and 0 = −V for polar NRZ. That is also correct and simply turns the first waveform upside down. For differential Manchester I assumed the line was at +V just before the first bit. If you assume −V, the whole waveform flips and is still correct.

The second half of this question, guided and unguided media with one example each, is answered [below](#guided).

## Explain NRZ-L, NRZ-I and Manchester encoding techniques with figure. {#line-2021}

*Asked: 2021 A3(a) (6)*

These are **polar** line codes: they use both a positive and a negative voltage level. Sample bit stream: **01001110**.

![Waveforms of 01001110 in NRZ-L, NRZ-I and Manchester](line-codes-2021.svg)

**NRZ-L (Non-Return-to-Zero Level).** The *level* of the voltage decides the bit. 0 is +V and 1 is −V (or the reverse). The signal does not return to zero inside the bit. It is simple, but a long run of 0s or 1s gives a flat line, so the receiver can lose synchronisation. If the two wires are swapped, all bits are read wrong.

**NRZ-I (Non-Return-to-Zero Invert).** A *change* of voltage decides the bit. If the bit is 1, the level inverts at the start of the bit. If the bit is 0, there is no change. A long run of 1s is now safe, but a long run of 0s still causes loss of synchronisation. Swapping the wires does no harm.

**Manchester.** Each bit is split in two halves, and there is always a transition in the middle. Low to high means 1. High to low means 0. This is the IEEE 802.3 convention, used in classic 10 Mbps Ethernet. The middle transition carries the clock, so the code is **self-synchronising** and has no DC component. The price is bandwidth: it needs twice as much as NRZ.

| Basis | NRZ-L | NRZ-I | Manchester |
|---|---|---|---|
| Bit decided by | Voltage level | Change of level | Direction of mid-bit change |
| Transitions per bit | 0 or 1 | 0 or 1 | 1 or 2 |
| Synchronisation | Poor | Poor for long 0s | Very good |
| DC component | Yes | Yes | No |
| Bandwidth | Low | Low | Double |

## In which situation is multiplexing used? Explain the types of multiplexing. {#mux}

*Asked: 2015 Q2(b), 2017 Q6, 2022 B1*

**Multiplexing** is a technique that sends several signals at the same time over one shared link. A **multiplexer (MUX)** at the sender combines *n* signals into one. A **demultiplexer (DEMUX)** at the receiver separates them again.

![A multiplexer joins four sources on one link and a demultiplexer splits them](mux.svg)

**When it is used (purpose)**

- When the bandwidth of the link is greater than what one device needs, so the rest would be wasted.
- When many users must share one costly link, such as an undersea fibre, a satellite channel or a telephone trunk line.
- When laying a separate cable for each pair of devices is too expensive.
- In radio, TV and cable TV, where many stations use the same medium.

**Types**

**1. Frequency Division Multiplexing (FDM).** An analog technique. The bandwidth of the link is divided into frequency bands, and each signal is modulated on a different carrier frequency. All signals travel at the same time. Unused strips called **guard bands** keep neighbours from overlapping. Used in FM/AM radio, TV and cable TV.

**2. Wavelength Division Multiplexing (WDM).** The same idea as FDM, but for light in optical fibre. Each signal uses a different wavelength (colour). A prism or grating combines and splits the beams. Dense WDM carries many wavelengths on one fibre and is used in backbone networks.

**3. Time Division Multiplexing (TDM).** A digital technique. The link is given to each source in turn for a small **time slot**, and in its slot the source uses the full bandwidth. A set of slots, one per source, makes a **frame**.

- **Synchronous TDM:** each source has a fixed slot in every frame, even when it has nothing to send. Simple, but empty slots are wasted. Used in T1 and E1 lines.
- **Statistical (asynchronous) TDM:** slots are given only to sources that have data. No waste, but each slot must carry an address.

**4. Code Division Multiplexing (CDM / CDMA).** All users send at the same time on the same frequency, each with a unique code. The receiver uses the same code to pick out its own signal. Used in 3G mobile.

![FDM divides the frequency axis and TDM divides the time axis](fdm-tdm.svg)

## Compare FDM and TDM: strengths, weaknesses and performance. {#fdm-tdm}

*Asked: 2015 Q2(b) (6), 2017 Q6 (8)*

Write the purpose of multiplexing from the answer above, draw the FDM/TDM figure, then this.

| Basis | FDM | TDM |
|---|---|---|
| What is shared | Frequency (bandwidth) | Time |
| Signals | Analog | Digital (also sampled analog) |
| Sending | All channels at the same time | One after another |
| Separation | Guard bands | Guard times and sync bits |
| Synchronisation | Not needed | Needed |
| Interference | Crosstalk between channels | Very little crosstalk |
| Efficiency | Lower, guard bands waste bandwidth | Higher; statistical TDM is best |
| Circuit | Complex: a modulator and filter per channel | Simpler, digital |
| Delay | Very low, a channel is always open | Each source waits for its slot |
| Example | Radio, TV, cable TV | T1/E1 lines, digital telephone |

**FDM strengths:** no synchronisation between sender and receiver, no waiting, a fault in one channel affects only that channel.
**FDM weaknesses:** guard bands waste bandwidth, crosstalk and intermodulation noise, many filters, needs a wide-band link.

**TDM strengths:** full bandwidth for each user in its slot, less crosstalk, flexible, suits computers and digital circuits.
**TDM weaknesses:** needs exact synchronisation, synchronous TDM wastes empty slots, adds delay.

## What is transmission media? What do you mean by guided and unguided media? {#guided}

*Asked: 2016 Q5 (8), 2018 A3, 2017 Q10, 2022 B4*

**Transmission media** is the physical path between sender and receiver through which the signal travels. It lies below the physical layer. There are two classes:

- **Guided (wired) media:** the signal is held inside a solid path, such as a cable. Twisted pair, coaxial cable, optical fibre.
- **Unguided (wireless) media:** the signal travels through air or space as electromagnetic waves, with no conductor. Radio waves, microwaves, infrared, satellite.

![Twisted pair, coaxial cable and optical fibre](guided-media.svg)

**1. Twisted pair cable.** Two insulated copper wires twisted around each other. Twisting reduces crosstalk and outside noise, because both wires pick up nearly the same noise and the receiver uses only the difference. There are two kinds: **UTP** (unshielded, cheap, used in LANs with an RJ-45 connector) and **STP** (with a metal shield, better against noise, costlier). Used in telephone lines and Ethernet up to 100 m. Cheap and easy to install, but it has high attenuation and low bandwidth compared with the others.

**2. Coaxial cable.** A central copper core, an insulator, a braided metal shield and a plastic jacket. The shield also works as the second conductor. It has a higher bandwidth and less noise than twisted pair. Used in cable TV and old Ethernet (10Base2, 10Base5) with a BNC connector.

**3. Optical fibre.** Carries data as **light** through a thin glass core. The cladding around the core has a lower refractive index, so light is kept inside by **total internal reflection**. The source is an LED or a laser, and the detector is a photodiode. Modes: single-mode (long distance) and multimode (short distance, step or graded index).

- Advantages: very high bandwidth, very low loss, no electromagnetic interference, light weight, hard to tap.
- Disadvantages: costly, difficult to join, one-way light, so two fibres are used for two-way traffic.

| Basis | Twisted pair | Coaxial | Optical fibre |
|---|---|---|---|
| Signal | Electrical | Electrical | Light |
| Bandwidth | Low | Medium | Very high |
| Attenuation | High | Medium | Very low |
| Noise | Affected | Less affected | Not affected |
| Cost | Low | Medium | High |
| Installation | Easy | Medium | Difficult |

| Basis | Guided media | Unguided media |
|---|---|---|
| Path | Solid cable | Air or space |
| Direction | Point to point along the cable | Broadcast, or a directed beam |
| Mobility | No | Yes |
| Noise and security | Less noise, more secure | More noise, less secure |
| Example | Fibre, UTP | Radio, microwave, satellite |

> For 2018 A3 pick **optical fibre** as the guided example and **microwave** as the unguided one. For 2016 Q5 write all three guided types and four lines on wireless.

## Explain the types of wireless transmission media in detail. {#wireless}

*Asked: 2017 Q10 (8), 2019 A3(b) (6), 2022 B4 (8)*

**Wireless (unguided) media** carry electromagnetic waves without a physical conductor. The antenna sends the waves into the air, and any device with a proper antenna can receive them. Signals travel in three ways:

![Ground wave, sky wave and line-of-sight propagation](propagation.svg)

- **Ground wave:** follows the curve of the earth. Low frequency, below 2 MHz.
- **Sky wave:** reflected back from the ionosphere, so it covers long distance. 2 to 30 MHz.
- **Line of sight:** travels straight between antennas that face each other. Above 30 MHz.

**1. Radio waves (3 kHz to 1 GHz).** They are **omnidirectional**: the antenna sends in all directions, so sender and receiver need no alignment. Low frequencies pass through walls. Good for broadcasting: AM and FM radio, TV, cordless phones. The weak points are low data rate and interference between users on the same frequency, and government permission is needed for most bands.

**2. Microwaves (1 to 300 GHz).** They are **unidirectional**. The beam is narrow, so the two antennas (parabolic dish or horn) must be aligned in line of sight. Towers are tall, and repeaters are needed about every 50 km because of the earth's curve. High bandwidth. They can't pass through walls well, and rain weakens the higher frequencies. Used in telephone links between cities, mobile networks and wireless LANs.

**3. Satellite.** This is a microwave system with the repeater in space. The ground station sends on the **uplink** frequency, and the satellite's **transponder** amplifies the signal, shifts it to the **downlink** frequency and sends it back. Orbits: **GEO** (35,786 km, looks fixed from the ground), **MEO** (GPS) and **LEO** (low delay, satellite phones and Internet). It covers a very large area, but a GEO hop has about 270 ms delay and the cost is high. Used in TV broadcasting, GPS and VSAT.

**4. Infrared (300 GHz to 400 THz).** For short range, inside one room. It can't pass through walls. That stops interference with the next room and gives security, and no licence is needed. It fails in sunlight, which also contains infrared. Used in TV remotes and old laptop or phone links.

**5. Light (laser).** A narrow laser beam between two buildings. High bandwidth and no licence, but exact alignment is needed and fog stops it.

| Basis | Radio | Microwave | Infrared |
|---|---|---|---|
| Range of frequency | 3 kHz to 1 GHz | 1 to 300 GHz | 300 GHz to 400 THz |
| Direction | All directions | One direction | Short, one room |
| Walls | Passes (low freq.) | Mostly blocked | Blocked |
| Data rate | Low | High | Moderate |
| Licence | Needed | Needed (mostly) | Not needed |
| Use | AM, FM, TV | Mobile, satellite, WLAN | Remote control |

## Short note: VSAT {#vsat}

*Asked: 2018 B10(b), 2019 B9(b) (4)*

**VSAT (Very Small Aperture Terminal)** is a small two-way satellite ground station with a dish antenna usually between 0.75 m and 2.4 m wide. It connects remote sites through a **geostationary satellite**, without any ground cable.

![Four VSAT sites connected to a hub through a GEO satellite](vsat.svg)

Parts: the **outdoor unit** (dish, transmitter and receiver), the **indoor unit** (modem, connects to the LAN or PC), the satellite, and a large **hub station** that controls the network.

- **Star topology:** all traffic goes through the hub. The common form, since small dishes are too weak to reach each other directly. A message from VSAT to VSAT makes two satellite hops.
- **Mesh topology:** VSATs talk directly through the satellite. Lower delay, but bigger dishes are needed.

Advantages: works in hills and villages where no cable reaches, quick to install, the same service everywhere.
Disadvantages: long delay (about 270 ms per hop, 540 ms through the hub), rain fade, limited bandwidth.
Uses: bank branches and ATMs, petrol pumps, rural telephone and Internet, disaster areas.

## Short note: WiMAX {#wimax}

*Asked: 2017 Q11(d) (4)*

**WiMAX (Worldwide Interoperability for Microwave Access)** is a wireless broadband technology based on the **IEEE 802.16** standard. It gives high-speed Internet over a whole city, so it is called a wireless MAN. It is used where laying cable or DSL to each house is costly.

It has two parts:

- **Base station (tower):** connected to the Internet by fibre or microwave.
- **Subscriber station:** the receiver at the home, or inside a laptop.

Features:

- Range up to about 50 km in line of sight, less in cities. Data rate up to about 70 Mbps per channel, shared by the users.
- Works in 2 to 11 GHz (non line of sight) and 10 to 66 GHz (line of sight).
- Uses OFDM/OFDMA, which handles reflected signals well.
- The MAC layer is connection oriented. The base station schedules each user, so there are no collisions and QoS is possible.
- **802.16d** is fixed WiMAX and **802.16e** is mobile WiMAX.

| Basis | Wi-Fi | WiMAX |
|---|---|---|
| Standard | 802.11 | 802.16 |
| Range | About 100 m | Up to about 50 km |
| Network type | LAN | MAN |
| Access | CSMA/CA, contention | Scheduled by the base station |
| Licence | Free band | Mostly licensed |
