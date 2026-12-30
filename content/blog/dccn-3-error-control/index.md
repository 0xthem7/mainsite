---
title: "DCCN 3: Error detection and correction, with every numerical solved"
date: 2026-12-30T11:00:00+05:45
description: "Transmission errors, parity, LRC, checksum, CRC and Hamming code. All CRC, LRC and Hamming questions from 2015 to 2022 worked out."
tags: ["DCCN"]
---

If you only have one evening, spend it here. A CRC question has come in 2015, 2017, 2018 and 2022, and in 2018 and 2022 it was the *same numbers*. Numericals give full marks when the steps are right.

**In this post**

- [Transmission errors: causes and types](#errors)
- [Error detection and correction, how it's done](#detect-correct)
- [Error detecting methods](#methods)
- [CRC: how it detects errors, with a short example](#crc)
- [CRC numerical, 1101011011 (2018, 2022)](#crc-2018)
- [CRC numerical, x⁵+x³+x⁰ (2015)](#crc-2015)
- [LRC numerical (2021)](#lrc)
- [Checksum](#checksum)
- [Hamming code, and the 1110101 numerical (2019)](#hamming)

## What is a transmission error? Why do errors occur? Explain the types with examples. {#errors}

*Asked: 2017 Q3, 2018 A2(a), 2022 A3*

A **transmission error** happens when the bits received are not the same as the bits sent: a 0 changes to 1, or a 1 changes to 0.

**Why errors occur**

1. **Attenuation:** the signal loses energy over distance, so the receiver can't read the level correctly.
2. **Distortion:** different frequencies travel at different speeds, so the shape of the signal changes.
3. **Noise:** unwanted energy is added to the signal.
   - *Thermal noise*, from random movement of electrons in the wire.
   - *Induced noise*, from motors and other appliances.
   - *Crosstalk*, one wire affecting the next one.
   - *Impulse noise*, a short spike from lightning or a power line. This is the main cause of burst errors.
4. **Loss of synchronisation** between sender and receiver clocks.

**Types of errors**

![Single-bit error changes one bit, burst error changes several bits over a length of 8](error-types.svg)

**Single-bit error.** Only one bit of the data unit is changed. Example: 0000**0**010 is sent and 0000**1**010 is received. It is rare in serial transmission, because noise usually lasts longer than one bit. It is more likely in parallel transmission, when one of the wires is noisy.

**Burst error.** Two or more bits of the data unit are changed. The **length of the burst** is counted from the first corrupted bit to the last corrupted bit. Bits in between may be correct. Example: 0100010001000011 is sent and 0101110101100011 is received. Four bits are wrong, but the burst length is 8. It is the common type in serial transmission.

A noise of 0.01 s on a 1 Mbps line can hit 10,000 bits, but on a 1 kbps line only 10. Faster links suffer longer bursts.

Some books add a third type, the **multiple-bit error**, where two or more *non-adjacent* bits change.

## How is error detection and correction done? {#detect-correct}

*Asked: 2015 Q10, first part (3)*

Both depend on **redundancy**: the sender adds some extra bits to the data, and the receiver uses them to check the data. The extra bits are removed after checking.

**Error detection** only finds out *whether* an error has occurred. Methods are parity check (VRC), LRC, checksum and CRC.

**Error correction** finds *which bits* are wrong and gets the right data back. It is done in two ways:

- **Backward error correction (retransmission):** the receiver detects the error and asks the sender to send the frame again. This is ARQ. Used on normal links.
- **Forward error correction (FEC):** enough extra bits are sent that the receiver corrects the error itself, as in **Hamming code**. Used where sending again is costly or slow, such as satellite links.

The power of a code depends on its **minimum Hamming distance** *d*, the smallest number of bit positions in which two valid codewords differ. To detect *s* errors, *d* = *s* + 1. To correct *t* errors, *d* = 2*t* + 1.

## Explain the different error detecting methods. {#methods}

*Asked: 2017 Q3 (12), 2022 A3 (12)*

**1. Parity check (VRC, Vertical Redundancy Check)**

One extra bit, the parity bit, is added to each data unit so that the total number of 1s becomes even (even parity) or odd (odd parity).

```text
Even parity
Data      1s   Parity   Sent
1100001   3    1        1100001 1
1100101   4    0        1100101 0
```

It detects every single-bit error, and burst errors only when an odd number of bits change. If two bits change, the parity still looks correct.

**2. LRC (Longitudinal Redundancy Check), or two-dimensional parity**

The block is arranged in rows, and a parity bit is found for each *column*. The new row of parity bits is sent with the data. It detects burst errors much better than VRC. It fails when two bits in one unit and two bits in exactly the same positions of another unit are damaged. See the [2021 numerical](#lrc).

**3. Checksum**

Data is divided into equal words, the words are added using one's complement arithmetic, and the complement of the sum is sent. Used by IP, TCP and UDP. See [checksum](#checksum).

**4. CRC (Cyclic Redundancy Check)**

Based on binary division instead of addition. The remainder of the division is sent as the check bits. This is the strongest of the four and is used in Ethernet, HDLC and PPP. Full explanation next.

| Method | Works by | Extra bits | Strength |
|---|---|---|---|
| VRC | Parity of each unit | 1 per unit | Odd number of errors only |
| LRC | Parity of each column | 1 unit per block | Most burst errors |
| Checksum | Addition | 8, 16 or 32 | Good, weaker than CRC |
| CRC | Modulo-2 division | Degree of divisor | Best |

## How do you detect errors using CRC? Explain with an example. {#crc}

*Asked: 2017 Q3, 2018 A2(b), 2022 A3*

In CRC a bit string is treated as a polynomial with coefficients 0 and 1. For example, 1101 means x³ + x² + 1. Sender and receiver agree on a **generator polynomial G(x)** in advance. All arithmetic is **modulo 2**: addition and subtraction are both XOR, with no carry or borrow.

![The sender appends the remainder, the receiver divides again and checks for zero](crc-flow.svg)

**At the sender**

1. Let the degree of G(x) be *n*. The divisor then has *n* + 1 bits.
2. Append *n* zeros to the data.
3. Divide by the divisor using modulo-2 division (XOR).
4. The remainder, written in exactly *n* bits, is the **CRC**.
5. Replace the *n* zeros with the CRC and send this codeword.

**At the receiver**

1. Divide the received codeword by the same divisor.
2. If the remainder is **zero**, accept the data and drop the last *n* bits.
3. If the remainder is **not zero**, there is an error, so reject the frame.

**Example.** Data = 100100, G(x) = x³ + x² + 1 = 1101, so *n* = 3.

```text
          111101   (quotient)
       ---------
1101 ) 100100000
       1101
       ----
        1000
        1101
        ----
         1010
         1101
         ----
          1110
          1101
          ----
            1100
            1101
            ----
             001   (remainder = CRC)
```

Codeword sent = 100100 **001**. The receiver divides 100100001 by 1101 and gets 000, so there is no error.

**What CRC can detect** (with a good generator)

- All single-bit errors.
- All double-bit errors.
- Any odd number of errors, if G(x) has the factor (x + 1).
- All burst errors of length up to *n*, the degree of G(x).

Standard generators are CRC-16 (x¹⁶ + x¹⁵ + x² + 1), CRC-CCITT (x¹⁶ + x¹² + x⁵ + 1, used in HDLC) and CRC-32 (Ethernet).

## Generate the CRC code for the data word 1101011011. The divisor is x⁴ + x + 1. {#crc-2018}

*Asked: 2018 A2(b), 2022 A3*

**Given**

- Data = 1101011011 (10 bits)
- G(x) = x⁴ + x + 1 = 1·x⁴ + 0·x³ + 0·x² + 1·x + 1, so the divisor = **10011**
- Degree *n* = 4, so append 4 zeros: 1101011011 **0000**

**Division (XOR at each step)**

```text
            1100001010   (quotient)
        --------------
10011 ) 11010110110000
        10011
        -----
         10011
         10011
         -----
              10110
              10011
              -----
                10100
                10011
                -----
                  1110   (remainder = CRC)
```

**Result**

- CRC = **1110**
- Transmitted codeword = 1101011011 **1110** = **11010110111110**

**Check at the receiver:** 11010110111110 divided by 10011 gives remainder 0000, so the data is accepted. If one bit is damaged, say 1101011011**0**110 arrives, the remainder is 1000. That is not zero, so the frame is rejected.

## Assuming the generator polynomial x⁵ + x³ + x⁰, what is the CRC code for 0110111001111011110111111010111? {#crc-2015}

*Asked: 2015 Q3(a) (6)*

**Given**

- G(x) = x⁵ + x³ + x⁰, so the divisor = **101001**
- Degree *n* = 5, so append 5 zeros to the data

```text
               111000110010011101010001101111   (quotient)
         ------------------------------------
101001 ) 011011100111101111011111101011100000
          101001
          ------
           111100
           101001
           ------
            101010
            101001
            ------
                111111
                101001
                ------
                 101100
                 101001
                 ------
                    101111
                    101001
                    ------
                       110101
                       101001
                       ------
                        111001
                        101001
                        ------
                         100001
                         101001
                         ------
                           100011
                           101001
                           ------
                             101010
                             101001
                             ------
                                 111011
                                 101001
                                 ------
                                  100101
                                  101001
                                  ------
                                    110000
                                    101001
                                    ------
                                     110010
                                     101001
                                     ------
                                      110110
                                      101001
                                      ------
                                       111110
                                       101001
                                       ------
                                        10111   (remainder = CRC)
```

**Result**

- CRC = **10111**
- Codeword = 0110111001111011110111111010111 **10111**

> In the scanned paper someone has written one extra 0 by hand at the front, which makes it 32 bits. It makes no difference. Leading zeros never change the remainder, so the CRC is 10111 either way.

## Calculate LRC for the block of data 110001010011010111100010. {#lrc}

*Asked: 2021 A3(b) (6)*

**LRC (Longitudinal Redundancy Check)** arranges the data in rows of equal length and finds the parity of each column. The parity row is added at the end of the block.

There are 24 bits, so divide them into 3 units of 8 bits. Use **even parity**: if a column has an odd number of 1s, its LRC bit is 1; if even, 0.

| | b1 | b2 | b3 | b4 | b5 | b6 | b7 | b8 |
|---|---|---|---|---|---|---|---|---|
| Unit 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| Unit 2 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| Unit 3 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 |
| Number of 1s | 2 | 2 | 2 | 1 | 0 | 2 | 1 | 2 |
| **LRC** | **0** | **0** | **0** | **1** | **0** | **0** | **1** | **0** |

**LRC = 00010010**

Data sent = 11000101 00110101 11100010 **00010010**

The receiver finds the LRC of the three data units again. If it matches the received LRC, the block is accepted. If any bit differs, the block is rejected.

> With odd parity every LRC bit flips, giving 11101101. Even parity is the usual choice, so write "using even parity" and go on.

## Short note: checksum {#checksum}

*Asked: 2021 B9(b) (4)*

**Checksum** is an error detecting method based on addition. It is used by the upper layers: IP, TCP and UDP.

**Sender**

1. Divide the data into *k* words of *n* bits each (16 bits in the Internet).
2. Add all the words. If there is a carry out of the last bit, wrap it round and add it to the sum (one's complement addition).
3. Complement the sum. This is the **checksum**, sent with the data.

**Receiver**

1. Add all the words, including the checksum, in the same way.
2. Complement the result. If it is **0**, accept. Otherwise reject.

**Example** with four 8-bit words:

```text
  10110011
  10101011
  01011010
  11010101
-----------
1010001101        sum (10 bits)
        10        wrap the carry 10 round
-----------
  10001111        sum
  01110000        checksum = complement of sum

Receiver: 10001111 + 01110000 = 11111111, complement = 00000000, accept
```

It detects all errors in an odd number of bits and most in an even number. But if one word goes up by some value and another goes down by the same value, the sum does not change and the error is missed. It is weaker than CRC and easy to do in software.

## Why do we use Hamming code? A 7-bit Hamming code is received as 1110101. Find the correct code. {#hamming}

*Asked: 2019 A2 (12), short note in 2021 B9(c) (4)*

**Hamming code**, developed by R. W. Hamming, is an **error correcting code**. Parity, checksum and CRC only say that an error exists. Hamming code also gives the **position** of the wrong bit, so the receiver can flip that bit and correct the data.

**Why we use it**

1. It corrects a single-bit error without asking for retransmission (forward error correction).
2. Used only for detection, it can find double-bit errors as well.
3. It saves time on long-delay or one-way links, such as satellite, and in computer memory (ECC RAM).
4. It needs few extra bits and simple XOR circuits.

**Number of redundant bits.** For *m* data bits, choose the smallest *r* with

```text
2^r >= m + r + 1
```

For *m* = 4: 2³ = 8 ≥ 4 + 3 + 1 = 8, so *r* = 3. The code has 7 bits.

**Position of the bits.** Parity bits sit at the positions that are powers of 2 (1, 2, 4). Data bits fill the rest (3, 5, 6, 7).

| Parity bit | Checks positions |
|---|---|
| P1 | 1, 3, 5, 7 |
| P2 | 2, 3, 6, 7 |
| P4 | 4, 5, 6, 7 |

### Solution for the received code 1110101

Assume even parity, with bit 7 on the left, as most books write it.

| Position | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|---|---|
| Name | D7 | D6 | D5 | P4 | D3 | P2 | P1 |
| Received | 1 | 1 | 1 | 0 | 1 | 0 | 1 |

**Check each parity group (XOR of the bits)**

```text
C1 = bits 1,3,5,7 = 1 + 1 + 1 + 1 = 4 ones -> even -> C1 = 0
C2 = bits 2,3,6,7 = 0 + 1 + 1 + 1 = 3 ones -> odd  -> C2 = 1
C4 = bits 4,5,6,7 = 0 + 1 + 1 + 1 = 3 ones -> odd  -> C4 = 1
```

**Error position** = C4 C2 C1 = 110 in binary = **6**

Bit 6 is wrong. Flip it from 1 to 0:

| Position | 7 | 6 | 5 | 4 | 3 | 2 | 1 |
|---|---|---|---|---|---|---|---|
| Received | 1 | **1** | 1 | 0 | 1 | 0 | 1 |
| Corrected | 1 | **0** | 1 | 0 | 1 | 0 | 1 |

**The code that was transmitted = 1010101**, and the data bits D7 D6 D5 D3 = 1011.

**Check:** for 1010101, C1 = 1+1+1+1 = even, C2 = 0+1+0+1 = even, C4 = 0+1+0+1 = even. All zero, so it is a valid code.

> Some teachers number the bits from the *left* (P1 P2 D3 P4 D5 D6 D7). Then C4 C2 C1 = 010, so bit 2 from the left is wrong. That is the same physical bit, and the corrected code is again **1010101**. Your final answer is safe in both methods; just say which side you count from. Only the extracted data bits differ (D3 D5 D6 D7 = 1101).

### How the sender makes the code (for the short note)

Data 1011 goes in positions 7, 6, 5 and 3. With even parity:

```text
P1 = D3 xor D5 xor D7 = 1 xor 1 xor 1 = 1
P2 = D3 xor D6 xor D7 = 1 xor 0 xor 1 = 0
P4 = D5 xor D6 xor D7 = 1 xor 0 xor 1 = 0

D7 D6 D5 P4 D3 P2 P1 = 1 0 1 0 1 0 1
```

Limitation: basic Hamming code corrects only **one** wrong bit per codeword.
