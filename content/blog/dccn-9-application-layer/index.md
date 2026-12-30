---
title: "DCCN 9: HTTP, FTP, Telnet, DHCP, SMTP and SNMP"
date: 2026-12-30T17:00:00+05:45
description: "Application layer protocols as asked in the papers: how HTTP works and why it is stateless, FTP in detail, Telnet, DHCP operation, SMTP, SNMP."
tags: ["DCCN"]
---

Short unit, easy marks. Every answer here has the same shape: what it is, which port and transport it uses, a figure, the steps, and a few commands or messages.

**In this post**

- [HTTP](#http)
- [FTP](#ftp)
- [FTP and Telnet](#telnet)
- [DHCP operations](#dhcp)
- [SMTP](#smtp)
- [SNMP and its role](#snmp)
- [Port numbers to remember](#ports)

## What is HTTP? Why is it called a stateless protocol? How does HTTP work? {#http}

*Asked: 2017 Q9 (8), short note in 2016 Q11(a) (4)*

**HTTP (HyperText Transfer Protocol)** is the application layer protocol of the World Wide Web. It is used to transfer web pages, images and other files between a web browser (client) and a web server. It runs over **TCP, port 80**. The secure form, HTTPS, uses port 443 with TLS.

**Why it is stateless.** The server does **not keep any information about earlier requests**. Each request is independent and is treated as new, even when it comes from the same client a second later. If you open page 1 and then page 2, the server does not know that both came from you.

- *Benefit:* the server is simple and fast, needs less memory, and can serve many clients. After a crash there is no state to recover.
- *Problem:* login and shopping carts need memory of the user. This is solved with **cookies**: the server sends a small ID in `Set-Cookie`, the browser stores it and sends it back with every request, and the server matches it with its own session record.

**How HTTP works**

![The browser opens a TCP connection, sends GET requests and receives responses](http.svg)

1. The user types a URL such as `http://www.example.com/index.html`.
2. The browser finds the IP address of the server using **DNS**.
3. The browser opens a **TCP connection** to port 80 (three-way handshake).
4. It sends an **HTTP request**.
5. The server finds the file and returns an **HTTP response** with a status code and the page.
6. The browser displays the page, and requests the images and other files named in it.
7. The connection is closed, or kept open for more requests.

**Message format**

```http
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0

```

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1256

<html> ... </html>
```

A request has a request line, headers, a blank line and an optional body. A response has a status line, headers, a blank line and the body.

| Method | Use |
|---|---|
| GET | Read a page |
| HEAD | Read only the headers |
| POST | Send data to the server, such as a form |
| PUT | Store a file |
| DELETE | Remove a file |

| Status code | Meaning | Example |
|---|---|---|
| 1xx | Information | 100 Continue |
| 2xx | Success | 200 OK |
| 3xx | Redirection | 301 Moved Permanently |
| 4xx | Client error | 404 Not Found |
| 5xx | Server error | 500 Internal Server Error |

**Types of connection:** *non-persistent* (HTTP/1.0) opens a new TCP connection for every object. *Persistent* (HTTP/1.1, the default) sends many objects over one connection, which is faster.

## Describe the File Transfer Protocol (FTP) in detail. {#ftp}

*Asked: 2016 Q8 (8), 2021 B3*

**FTP (File Transfer Protocol)** is a standard application layer protocol for copying files from one host to another over a TCP/IP network. It solves the problems of two systems having different file names, directory structures and data formats. It uses the client-server model and runs over **TCP**.

The special thing about FTP is that it uses **two connections**:

![FTP control connection on port 21 and data connection on port 20](ftp.svg)

1. **Control connection, port 21.** Carries commands and replies. It stays open for the whole session.
2. **Data connection, port 20.** Carries the files. It is opened for each file transfer and closed when the transfer ends.

Because control information goes on a separate connection, FTP is said to send its control **out of band**.

**Working**

1. The client opens a control connection to port 21 of the server.
2. The user logs in with a user name and password.
3. The user gives a command, such as get or put.
4. A data connection is opened and the file is transferred.
5. The data connection closes. Steps 3 to 5 repeat for more files.
6. The user quits and the control connection closes.

**Modes of data connection**

- **Active:** the server opens the data connection from port 20 to a port given by the client. Often blocked by a firewall on the client side.
- **Passive:** the client opens the data connection to a port given by the server. Works through firewalls.

**What is agreed before a transfer:** *file type* (ASCII, EBCDIC, image/binary), *data structure* (file, record, page) and *transmission mode* (stream, block, compressed).

| Command | Use | | Reply code | Meaning |
|---|---|---|---|---|
| USER, PASS | Log in | | 220 | Service ready |
| LIST | List files | | 331 | User name OK, password needed |
| RETR | Download a file | | 230 | Login OK |
| STOR | Upload a file | | 150 | File status OK, opening data connection |
| CWD | Change directory | | 226 | Transfer complete |
| DELE | Delete a file | | 530 | Login failed |
| QUIT | End the session | | | |

**Anonymous FTP:** public files can be downloaded with the user name `anonymous`, without an account.

**Advantages:** fast for large files, many files in one session, can resume a broken transfer.
**Disadvantages:** user name, password and data travel as **plain text**. SFTP or FTPS is used where security is needed. **TFTP** is a simpler form over UDP port 69, without login.

## What are FTP and Telnet? {#telnet}

*Asked: 2021 B3 (8, with DHCP)*

**FTP** is for transferring files: it uses TCP, port 21 for control and port 20 for data. For this question write the definition, the two-connection figure and three or four commands from the [answer above](#ftp).

**Telnet (TErminaL NETwork)** is a client-server protocol for **remote login**. The user sits at one computer and works on another over the network, as if using its own keyboard and screen. It uses **TCP, port 23**.

**Working**

1. The user runs `telnet hostname`, and a TCP connection to port 23 is opened.
2. The user logs in with a user name and password.
3. Each key pressed is changed by the Telnet client to a common format called **NVT (Network Virtual Terminal)** and sent.
4. The Telnet server changes NVT to the form its own system understands and gives it to the operating system.
5. The output comes back in the same way and appears on the user's screen.

NVT is what allows two different systems to work together. Client and server can also agree on extra features by option negotiation (WILL, WONT, DO, DONT).

*Limitation:* everything, including the password, is sent as plain text. **SSH (port 22)** encrypts the session and has replaced it. Telnet is still handy for testing whether a port is open.

| Basis | FTP | Telnet |
|---|---|---|
| Purpose | File transfer | Remote login |
| Port | 21 and 20 | 23 |
| Connections | Two | One |
| Secure replacement | SFTP, FTPS | SSH |

## Explain DHCP operations. {#dhcp}

*Asked: 2021 B3*

**DHCP (Dynamic Host Configuration Protocol)** gives a computer its IP address and other network settings **automatically** when it joins a network. It gives the IP address, subnet mask, default gateway and DNS server address. It uses **UDP**, with port **67** at the server and **68** at the client.

Without DHCP an administrator must set each machine by hand, which takes time and causes duplicate addresses.

**The four steps (DORA)**

![DHCP discover, offer, request and acknowledge](dhcp.svg)

1. **Discover.** The new client has no address, so it broadcasts DHCPDISCOVER from 0.0.0.0 to 255.255.255.255: "is there any DHCP server?"
2. **Offer.** Each server that hears it reserves a free address and replies with DHCPOFFER, containing the IP address, mask, gateway, DNS and **lease time**.
3. **Request.** The client chooses one offer, usually the first, and broadcasts DHCPREQUEST. It is a broadcast so that the other servers can take back their offers.
4. **Acknowledge.** The chosen server sends DHCPACK. The client can now use the address. If the address is not available any more, the server sends DHCPNAK and the client starts again.

**Lease renewal.** The address is only on lease. At **50%** of the lease time the client asks the same server to renew it. If there is no answer, at **87.5%** it asks any server. If the lease ends, it must stop using the address and begin again with Discover. When a client leaves properly, it sends DHCPRELEASE.

**Methods of allocation:** *dynamic* (temporary, from a pool), *automatic* (permanent, from a pool), *manual or static* (fixed address tied to a MAC address).

If the server is on another network, a **DHCP relay agent** in the router passes the messages, because routers do not forward broadcasts.

## Short note: SMTP {#smtp}

*Asked: 2015 Q13(a) (4)*

**SMTP (Simple Mail Transfer Protocol)** is the application layer protocol for **sending** email from a client to a mail server, and from one mail server to another. It uses **TCP, port 25** (587 for mail submitted by a user).

![Mail goes by SMTP to the receiver's server and is read with POP3 or IMAP](smtp.svg)

- **User Agent (UA):** the program used to write and read mail, such as Outlook or Thunderbird.
- **Mail Transfer Agent (MTA):** the mail server that sends and receives mail with SMTP.

**Working in three phases:** connection setup, mail transfer, connection termination.

```text
S: 220 mail.example.com ready
C: HELO client.example.org
S: 250 OK
C: MAIL FROM:<ram@example.org>
S: 250 OK
C: RCPT TO:<sita@example.com>
S: 250 OK
C: DATA
S: 354 Start mail input
C: Subject: Hello
C: How are you?
C: .
S: 250 OK
C: QUIT
S: 221 Closing connection
```

SMTP is a **push** protocol. To *read* mail from the server a **pull** protocol is needed: **POP3** (port 110, downloads the mail) or **IMAP** (port 143, keeps the mail on the server).

SMTP can carry only 7-bit ASCII text. **MIME** converts images, audio and other languages into ASCII so that they can be sent. Basic SMTP has no encryption; STARTTLS adds it.

## Explain the role of SNMP. {#snmp}

*Asked: 2022 B3, last part*

**SNMP (Simple Network Management Protocol)** is an application layer protocol for **monitoring and managing network devices** such as routers, switches, servers and printers from one place. It uses **UDP, port 161** for requests and **port 162** for traps.

![An SNMP manager talks to agents on a router, a switch and a server](snmp.svg)

**Components**

- **Manager (NMS):** the administrator's computer that runs the management software.
- **Agent:** a small program in each managed device that collects its data.
- **MIB (Management Information Base):** a database of objects in the device, such as the number of packets or the interface status. Each object has an ID (OID).
- **SMI (Structure of Management Information):** the rules for naming the objects and defining their types.

**Messages**

| Message | Direction | Use |
|---|---|---|
| GetRequest | Manager to agent | Read a value |
| GetNextRequest | Manager to agent | Read the next value in a table |
| GetBulkRequest | Manager to agent | Read a lot of data at once |
| SetRequest | Manager to agent | Change a value |
| Response | Agent to manager | Answer |
| Trap | Agent to manager | Report an event without being asked |

**Role of SNMP in a network**

1. **Fault management:** a trap tells the administrator at once when a link or device goes down.
2. **Performance management:** checks traffic, errors, CPU load and bandwidth.
3. **Configuration management:** changes device settings from a distance.
4. **Accounting:** records how much each user or link is used.
5. **Security management:** reports things like failed logins.

Versions: SNMPv1 and v2c use a plain text *community string* as the password. **SNMPv3** adds authentication and encryption.

## Port numbers to remember {#ports}

| Protocol | Port | Transport | Use |
|---|---|---|---|
| FTP | 20 data, 21 control | TCP | File transfer |
| SSH | 22 | TCP | Secure remote login |
| Telnet | 23 | TCP | Remote login |
| SMTP | 25 | TCP | Send mail |
| DNS | 53 | UDP, TCP | Name to IP address |
| DHCP | 67 server, 68 client | UDP | Automatic IP settings |
| TFTP | 69 | UDP | Simple file transfer |
| HTTP | 80 | TCP | Web |
| POP3 | 110 | TCP | Read mail |
| IMAP | 143 | TCP | Read mail |
| SNMP | 161, 162 | UDP | Network management |
| BGP | 179 | TCP | Routing between ASes |
| HTTPS | 443 | TCP | Secure web |
