---
title: "DCCN 10: Cryptography, digital signature, firewall and VPN"
date: 2026-12-30T18:00:00+05:45
description: "Symmetric and asymmetric cryptography, message authentication, RSA and DES, digital signatures, security mechanisms, firewalls and VPN."
tags: ["DCCN"]
---

Cryptography is asked almost every year, and the question is usually one idea in different words: symmetric against asymmetric, plus digital signature. Three figures cover all of it.

**In this post**

- [Cryptography and why it is essential](#crypto)
- [Symmetric (private key) cryptography](#symmetric)
- [Asymmetric (public key) cryptography](#asymmetric)
- [Symmetric compared with asymmetric](#compare)
- [Private and public key cryptography for message authentication](#authentication)
- [Digital signature](#signature)
- [DES](#des)
- [Desirable characteristics of a security mechanism](#mechanism)
- [Firewall and its types](#firewall)
- [VPN](#vpn)

## What is cryptography? Why is it essential in network security? {#crypto}

*Asked: 2017 Q4 (8), 2021 B8 (8)*

**Cryptography** is the science of changing a readable message into an unreadable form, so that only the intended receiver can read it. The word comes from Greek and means "secret writing".

- **Plaintext:** the original message.
- **Ciphertext:** the message after it has been scrambled.
- **Encryption:** changing plaintext to ciphertext. **Decryption:** the reverse.
- **Key:** a number used by the algorithm. The algorithm is public, and only the key is secret (Kerckhoffs's principle).

**Why it is essential.** Data on the Internet passes through many routers and links that we don't control. Anyone on the way can read, change or forge it. Cryptography gives:

1. **Confidentiality:** only the right person can read the message.
2. **Integrity:** any change on the way is detected.
3. **Authentication:** the receiver can confirm who sent it.
4. **Non-repudiation:** the sender can't deny it later.
5. Safe online banking, shopping, passwords and remote login.

There are two types, depending on the keys: **symmetric** and **asymmetric**.

## Explain symmetric (private key) cryptography. {#symmetric}

*Asked: 2015 Q8, 2018 B8, 2022 B6*

In **symmetric key cryptography** the **same secret key** is used for encryption and decryption. The sender and receiver must share this key beforehand and keep it secret. It is also called private key or secret key cryptography.

![The same secret key encrypts and decrypts](symmetric.svg)

**Working**

1. A and B agree on a secret key K through a safe channel.
2. A encrypts the plaintext: C = E(K, P).
3. The ciphertext is sent over the network.
4. B decrypts it with the same key: P = D(K, C).

*Simple example:* the Caesar cipher with key 3 changes HELLO into KHOOR. The receiver shifts back by 3.

**Algorithms:** DES, 3DES, AES, Blowfish, RC4.
**Advantages:** very fast, needs little computing power, good for large data.
**Disadvantages:** sending the key safely is difficult (key distribution problem). Every pair of users needs its own key, so *n* users need n(n − 1)/2 keys: 100 users need 4950. It can't give non-repudiation, since both sides have the same key.

## Explain asymmetric (public key) cryptography. {#asymmetric}

*Asked: 2021 B8 (8), 2015 Q8, 2018 B8, 2022 B6*

In **asymmetric key cryptography** each user has a **pair of keys**: a **public key**, which everybody can know, and a **private key**, which only the owner has. What one key encrypts, only the other can decrypt. It is not practical to find the private key from the public key. Diffie and Hellman proposed the idea in 1976.

![Encrypt with the receiver's public key, decrypt with the receiver's private key](asymmetric.svg)

**Working (for secrecy)**

1. B creates a key pair and publishes the public key.
2. A encrypts the message with **B's public key**.
3. The ciphertext travels over the network.
4. B decrypts it with **B's private key**. Nobody else can, not even A.

**Algorithms:** RSA, Diffie-Hellman (key exchange), ElGamal, ECC, DSA (signatures only).

**RSA with a small example**

1. Choose two primes: p = 3, q = 11.
2. n = p × q = 33.
3. φ(n) = (p − 1)(q − 1) = 2 × 10 = 20.
4. Choose e with no common factor with 20: e = 7.
5. Find d so that (d × e) mod 20 = 1: d = 3, because 3 × 7 = 21.
6. Public key = (7, 33). Private key = (3, 33).

```text
Message P = 2
Encrypt:  C = P^e mod n = 2^7 mod 33  = 128 mod 33   = 29
Decrypt:  P = C^d mod n = 29^3 mod 33 = 24389 mod 33 = 2
```

RSA is safe because finding p and q from a very large n is extremely hard.

**Advantages:** no secret key has to be shared, only 2n keys for n users, and it makes digital signatures possible.
**Disadvantages:** slow, needs long keys (2048 bits or more), not suitable for large data. One must also be sure that a public key really belongs to its owner, and that is what digital certificates are for.

## Compare symmetric and asymmetric cryptography. {#compare}

*Asked: 2015 Q8 (6), 2018 B8, 2022 B6*

| Basis | Symmetric | Asymmetric |
|---|---|---|
| Keys | One key for both | Two keys, public and private |
| Other name | Private key, secret key | Public key |
| Key sharing | Must be shared secretly | Public key is shared openly |
| Speed | Fast | Slow (100 to 1000 times slower) |
| Key length | Short: 56, 128, 256 bits | Long: 1024, 2048 bits and more |
| Keys for n users | n(n − 1)/2 | 2n |
| Data size | Large data | Small data: keys, hashes |
| Digital signature | Not possible | Possible |
| Services | Confidentiality mainly | Confidentiality, authentication, non-repudiation |
| Mathematics | Substitution and permutation | Number theory, large primes |
| Examples | DES, 3DES, AES | RSA, Diffie-Hellman, ECC |

In practice **both are used together**. The slow public key method exchanges a session key, and the fast symmetric method encrypts the data with it. HTTPS works this way.

## Explain private and public key cryptography for message authentication. {#authentication}

*Asked: 2017 Q4 (8, with "why cryptography is essential")*

**Message authentication** proves two things to the receiver: the message really came from the claimed sender, and it was not changed on the way.

**1. With private key (symmetric) cryptography**

A and B share a secret key K. The sender runs the message and the key through a function and gets a small fixed-size block called the **MAC (Message Authentication Code)**.

```text
Sender:    MAC = F(K, M)      sends  M + MAC
Receiver:  MAC' = F(K, M)     if MAC' = MAC, the message is genuine
```

An attacker who changes M can't make the correct MAC, because the attacker does not know K. **HMAC** (a hash function used with a key) is the common method. It is fast. The weak point: B could have made the same MAC, so a third person can't tell which of the two wrote the message. No non-repudiation.

**2. With public key (asymmetric) cryptography**

The sender encrypts with **his or her own private key**, and the receiver decrypts with the **sender's public key**.

```text
Sender A:    S = E(private A, hash of M)     sends  M + S
Receiver B:  D(public A, S) must equal hash of M
```

If it matches, only A could have made it, since only A has that private key. This is a **digital signature**, and it gives non-repudiation as well. The figure is in the next answer.

For **secrecy and authentication together**, A first signs with A's private key and then encrypts the result with B's public key.

> Take care with the direction. **Secrecy:** receiver's public key. **Authentication:** sender's private key.

## What is the use of a digital signature? Explain digital signature in detail. {#signature}

*Asked: 2015 Q8 (2), 2018 B8, 2022 B6*

A **digital signature** is a value attached to an electronic message that proves who sent it and that it was not changed. It does the job of a handwritten signature, and it is based on public key cryptography and a hash function.

**Uses**

1. **Authentication:** confirms the identity of the sender.
2. **Integrity:** if even one bit of the message changes, the check fails.
3. **Non-repudiation:** the sender can't deny having signed.
4. Used in e-banking, online tax and legal documents, software updates, email and digital certificates.

![The sender signs the digest with the private key, the receiver verifies with the public key](digital-signature.svg)

**Signing (sender A)**

1. The message M goes through a hash function (such as SHA-256) and gives a short, fixed-size **message digest** h.
2. The digest is encrypted with **A's private key**. The result is the signature S.
3. A sends M together with S.

**Verifying (receiver B)**

1. B finds the digest h1 of the received message with the same hash function.
2. B decrypts S with **A's public key** and gets h2.
3. If **h1 = h2**, the signature is valid. If not, the message was changed or it did not come from A.

**Why sign the digest and not the whole message?** Public key encryption is slow, and the digest is small. The hash is also one-way, and it is not practical to find two messages with the same digest.

A signature alone does **not** hide the message. Anyone can read M. For secrecy, the message must also be encrypted.

Algorithms: RSA, DSA, ECDSA. A **Certificate Authority (CA)** issues digital certificates that confirm whose public key it is.

## Short note: DES {#des}

*Asked: 2019 B9(a) (4)*

**DES (Data Encryption Standard)** is a **symmetric block cipher** developed by IBM and adopted as a US standard in 1977. It encrypts a block of **64 bits** with a key of **56 bits** (64 bits with 8 parity bits) in **16 rounds**.

![DES: initial permutation, 16 Feistel rounds, swap and inverse permutation](des.svg)

**Steps**

1. **Initial permutation:** the 64 bits are rearranged.
2. The block is split into a left half L and a right half R of 32 bits each.
3. **16 rounds**, each with a different 48-bit subkey made from the main key:

```text
L(i) = R(i-1)
R(i) = L(i-1) XOR f( R(i-1), K(i) )
```

The function *f* expands R from 32 to 48 bits, XORs it with the subkey, passes it through 8 **S-boxes** (48 to 32 bits), and permutes the result.

4. The two halves are swapped.
5. **Inverse initial permutation** gives the 64-bit ciphertext.

Decryption uses the same steps, with the subkeys in reverse order (K16 to K1).

*Weakness:* 56 bits is too short. In 1998 a special machine broke it in less than three days by trying keys. **3DES** applies DES three times, and **AES** (128, 192 or 256-bit keys) has replaced it.

## What are the desirable characteristics of a security mechanism? Explain with suitable examples. {#mechanism}

*Asked: 2015 Q12 (8)*

A **security mechanism** is a method, tool or procedure that detects, prevents or recovers from a security attack. A good one should give the following:

**1. Confidentiality.** Only authorised people can read the data. *Example:* a bank encrypts your card number with TLS, so a person watching the Wi-Fi sees only ciphertext.

**2. Integrity.** Data can't be changed without being noticed. *Example:* you send Rs. 1,000 and an attacker changes it to Rs. 10,000. The hash no longer matches, so the bank rejects the message.

**3. Authentication.** The identity of the user or the source is checked. *Example:* password plus OTP at login.

**4. Non-repudiation.** Neither side can deny having sent or received a message. *Example:* a digitally signed contract.

**5. Access control (authorisation).** Each user can do only what he or she is allowed to. *Example:* a student can see marks, and only a teacher can edit them.

**6. Availability.** The service is there when an authorised user needs it. *Example:* backup servers and protection from denial of service attacks.

**Good design qualities**

- **Simple:** a small design is easier to check for mistakes.
- **Safe by default:** access is refused unless permission is given. *Example:* a firewall whose last rule is "deny all".
- **Least privilege:** each user or program gets only the rights it needs.
- **Open design:** security depends on the key and not on hiding the method. *Example:* AES is public.
- **Complete checking:** every access is checked, not only the first one.
- **Easy to use:** if it is too troublesome, people will find a way round it.
- **Low cost and overhead**, compared with the value of what it protects.

**Common mechanisms and what they provide**

| Mechanism | Provides |
|---|---|
| Encryption | Confidentiality |
| Hash, MAC | Integrity, authentication |
| Digital signature | Authentication, integrity, non-repudiation |
| Password, OTP, biometrics | Authentication |
| Firewall, access control list | Access control |
| Backup, redundant servers | Availability |

## Discuss the use of a firewall in a secure network. Explain two types of firewall. {#firewall}

*Asked: 2016 Q10 (8), short note in 2017 Q11(b) (4)*

A **firewall** is hardware, software or both, placed between a trusted internal network and an untrusted network such as the Internet. It checks all traffic going in and out, and allows or blocks it according to a set of **rules**.

![A firewall between the inside network and the Internet](firewall.svg)

**Uses**

1. Blocks unauthorised access from outside.
2. Controls which websites and services the inside users can reach.
3. Hides the internal addresses with NAT.
4. Keeps a log of traffic, which helps to find attacks.
5. Gives one single point where security policy is applied.
6. Stops many worms and unwanted services from spreading.
7. Can work as a VPN end point.

**Type 1: Packet filtering firewall**

It works at the **network and transport layers**. It looks at the header of each packet separately: source and destination IP, source and destination port, and protocol. It compares them with the rules from top to bottom and forwards or drops the packet.

| Rule | Source | Destination | Port | Action |
|---|---|---|---|---|
| 1 | Any | 192.168.1.10 | 80 | Allow |
| 2 | 192.168.1.0/24 | Any | Any | Allow |
| 3 | Any | Any | 23 | Deny |
| 4 | Any | Any | Any | Deny |

- Advantages: fast, cheap, users do not notice it.
- Disadvantages: can't check the content of the packet, can be fooled by IP spoofing, long rule lists are hard to manage.

**Type 2: Application gateway (proxy firewall)**

It works at the **application layer**. No direct connection exists between inside and outside. The client connects to the proxy. The proxy checks the full message (URL, commands, content) and then makes its own connection to the server on behalf of the client.

- Advantages: checks the content, can ask for user login, detailed logs, hides the inside network fully.
- Disadvantages: slower, and a separate proxy is needed for each application (HTTP, FTP, SMTP).

| Basis | Packet filter | Application gateway |
|---|---|---|
| Layer | Network and transport | Application |
| Checks | Header only | Header and content |
| Speed | Fast | Slow |
| Security | Lower | Higher |
| Cost | Low | High |

Other types are the **stateful inspection firewall**, which remembers the state of each connection, and the **circuit-level gateway**, which checks only the TCP handshake.

**Limitations:** a firewall can't stop attacks from inside the network, traffic that does not pass through it, or a virus inside an allowed file (unless it scans content).

## What is VPN? {#vpn}

*Asked: 2018 B10(c) (4), 2022 B3*

**VPN (Virtual Private Network)** is a technology that creates a **secure, encrypted connection over a public network** such as the Internet. Two offices, or an employee at home and the office, can communicate as if they were on one private network. It is *virtual* because there is no real private line, and *private* because the data is encrypted.

![Two office LANs joined by an encrypted tunnel through the Internet](vpn.svg)

**Working**

1. The user or the office gateway connects to the VPN gateway and is authenticated.
2. Both sides agree on encryption keys.
3. Each packet is encrypted and put inside a new IP packet. This is **tunnelling**.
4. The packet crosses the Internet. Others can see only the two gateway addresses.
5. The other gateway takes out the original packet, decrypts it and sends it to the inside network.

**Types**

- **Remote access VPN:** one user connects to the company network.
- **Site-to-site VPN:** two whole networks are joined. *Intranet* VPN is between branches of the same company, and *extranet* VPN is with a partner company.

**Protocols:** IPsec, L2TP, PPTP (old and weak), SSL/TLS (OpenVPN), WireGuard.

Advantages: much cheaper than a leased line, secure, works from anywhere, easy to extend.
Disadvantages: speed depends on the Internet connection, encryption adds delay, needs careful configuration.
