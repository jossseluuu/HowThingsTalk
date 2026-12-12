---
title: "Why does HTTP/3 leave TCP behind and run over UDP?"
section: "04_DataTransfer"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "UDP guarantees nothing, but HTTP/3 does not give up on reliability: it rebuilds it on top with QUIC. QUIC delivers each request on its own stream, so one lost packet does not hold up the others. It also merges the transport and encryption handshakes into a single round trip, and encrypts almost the whole header. Running over UDP is how it gets through today's routers and firewalls, and how the protocol can change with a browser update rather than an operating system update."
prerequisites:
  - "How TCP delivers data in order (article 04·01)"
  - "How TCP decides how fast to send (article 04·02)"
  - "What TLS is and how a certificate is checked (article 10·02)"
translation: "../../ES/04_TransferenciaDeDatos/04-PorQueHTTP3DejaTCPYViajaSobreUDP.md"
---

# Why does HTTP/3 leave TCP behind and run over UDP?

## Question and framing

For decades, the web has travelled over TCP. TCP numbers the bytes, resends what gets lost and delivers everything in order. UDP does none of that: it carries loose datagrams that can be lost or arrive out of order. Yet when a phone's browser opens a large website today, it often no longer uses TCP. It uses HTTP/3, which runs over QUIC, and QUIC travels inside UDP datagrams. Why swap a reliable transport for one that guarantees nothing?

This article explains which TCP problems led to QUIC, what QUIC rebuilds on top of UDP and what the change costs.

- **Depth:** intermediate. There is some simple arithmetic with round-trip times (RTT) and a few sizes in bytes.
- **Prerequisites:** it helps to know how TCP orders bytes, covered in [How does TCP deliver data in order when packets arrive out of order?](01-HowTCPDeliversDataInOrder.md), and how it paces itself, covered in [How does TCP know how fast it can send without overloading the network?](02-HowTCPDecidesHowFastToSend.md). For the encryption part, see [How does your phone know a website is really who it claims to be?](../10_SecurityAndCryptography/02-HowYourPhoneKnowsAWebsiteIsGenuine.md).
- **Out of scope:** the details of header compression (QPACK), extensions such as Multipath QUIC or WebTransport, and what an observer on the network can see, which is covered in [What can your internet provider see of what you do, even when the site uses HTTPS?](../11_PrivacyAndFootprint/02-WhatYourISPSeesDespiteHTTPS.md). Browsers and servers are not compared.

## Short answer

HTTP/3 does not abandon reliability: QUIC rebuilds it on top of UDP in a way TCP cannot adopt, with independent streams and built-in encryption, and UDP is just the envelope that today's network already lets through.

### 60-second summary

TCP has three problems for the modern web. The first is head-of-line blocking. HTTP/2 puts many requests into a single TCP connection, but TCP sees only one line of bytes. If a packet is lost, everything behind it waits, even data for a different image (RFC 9114, Section 1.1).

The second is start-up. TCP needs one round trip to open the connection, and TLS 1.3 needs another to agree on keys. That is two RTTs before anything can be requested.

The third is ossification. TCP lives in the operating system kernel, and changing it means updating systems that take years to be replaced. On top of that, many devices in the network read and modify TCP headers, and they break what they do not recognize (Langley *et al.*, 2017, Section 2).

A brand-new transport protocol does not help either, because firewalls and NATs block what they do not know. UDP gets through. So QUIC travels inside UDP and rebuilds reliability, ordering and congestion control on top.

QUIC does it per stream: each request has its own and is ordered separately. It merges the transport handshake with the TLS 1.3 handshake and opens in a single RTT, or zero if it already knows the server. It encrypts almost the whole header, so the network cannot come to depend on it. And it identifies the connection with its own number, not the IP address, so it can survive a change of network.

The price is more CPU work and an escape route: in a small share of networks UDP is blocked, and the browser falls back to TCP.

## Mental model

Picture a single-lane tunnel used by vans from many delivery companies. If one van breaks down, every van behind it stops, even those heading somewhere else with nothing to do with it. That is HTTP/2 over TCP: many requests in a single line.

QUIC paints several lanes inside the same tunnel, one per request. If a van stops in one lane, only that lane waits. The others keep moving.

The analogy breaks at an important point. QUIC's lanes are not extra width: they all share the same packets and the same congestion control. A single packet can carry pieces of several streams. If that packet is lost, every stream that had data in it waits. And when there is congestion, the whole connection slows down, not just one lane.

## Technical mechanism

### 1. What happens in the system

This is a first visit to a website over HTTP/3:

1. **Discovery.** The browser needs to know that the server speaks HTTP/3. It can learn this from the `Alt-Svc` header in an earlier HTTP/1.1 or HTTP/2 response (RFC 9114, Section 3.1). It can also read it before connecting, from a DNS record of type HTTPS carrying `alpn=h3` (RFC 9460, Sections 7.1 and 10.4.1).
2. **First datagram.** The client sends an *Initial* packet inside a UDP datagram, usually to port 443 (RFC 9308, Section 8). Inside is the TLS 1.3 greeting (*ClientHello*) in a CRYPTO frame. The datagram is padded to at least 1200 bytes (RFC 9000, Section 14.1).
3. **Server reply.** The server answers with its own *Initial* and *Handshake* packets. They carry the rest of the TLS handshake: its half of the key agreement, the certificate and the confirmation. Until it has validated the client's address, it may not send more than three times the bytes it has received from it (RFC 9000, Section 8.1).
4. **Request.** The client completes its side of the handshake and, in the same flight, already sends its HTTP request. One RTT has passed. The whole handshake can fit in as few as four datagrams (RFC 9000, Section 7.1).
5. **Streams.** Each request and its response travel on their own bidirectional stream: 0, 4, 8 and so on (RFC 9114, Section 6.1). Data travels in STREAM frames, and one packet can carry frames from several streams.
6. **Acknowledgements and loss.** The receiver confirms packets with ACK frames. If one is lost, the sender does not resend the packet: it sends its contents again in new packets, with new numbers (RFC 9000, Section 13.3). Meanwhile, streams that had no data in the lost packet keep delivering.
7. **Later visits.** If the client kept data from a previous connection, it can send the request in the very first datagram, without waiting any RTT. This is 0-RTT mode, which carries a replay risk explained below (RFC 9001, Section 4.6).
8. **Network change.** If the phone moves from WiFi to the cellular network, its IP address changes. The server recognizes the connection by its identifier and checks the new path with a PATH_CHALLENGE and PATH_RESPONSE exchange (RFC 9000, Sections 8.2 and 9).

### 2. What each component does

**UDP.** It adds only ports, a length and a checksum: an 8-byte header (RFC 768). It does not order, does not resend and does not control congestion. Its role here is different: it is a kind of traffic that NATs and firewalls already know how to handle. And because it does almost nothing, it lets everything else live inside the application.

**QUIC packet.** During the handshake, long-header packets are used (*Initial*, *0-RTT*, *Handshake*, *Retry*). After that, short-header packets (RFC 9000, Section 17). Almost everything is encrypted and authenticated. Even the packet number is hidden by a separate header protection (RFC 9001, Section 5.4). Only a few fields stay visible, such as the connection ID.

**Frames.** Each packet carries frames of different types: STREAM carries data for a stream, ACK confirms packets, CRYPTO carries the TLS handshake and PATH_CHALLENGE checks a new path (RFC 9000, Section 19).

**Streams.** Each stream delivers its bytes in order, but QUIC does not order streams relative to each other (RFC 9000, Section 2). So a gap in one stream does not hold back the rest (RFC 9308, Section 4). Flow control, which keeps the receiver's memory from filling up, applies per stream and per connection (RFC 9000, Section 4).

**Packet numbers and acknowledgements.** Packet numbers only go up and are never reused (RFC 9000, Section 12.3). In TCP, a retransmission carries the same sequence number as the original. So when the acknowledgement arrives, TCP cannot tell which of the two transmissions it confirms. In QUIC that ambiguity does not exist, and the RTT measurement is cleaner (RFC 9002, Section 4.2). QUIC ACKs can describe many received ranges, compared with the three SACK blocks TCP usually allows (RFC 9002, Section 4.5).

**Built-in TLS 1.3.** QUIC does not use TLS records. It carries the TLS handshake messages in CRYPTO frames and protects packets with the keys that handshake produces (RFC 9001, Section 4.1.3). It does not accept TLS versions older than 1.3 (RFC 9001, Section 4.2).

**Connection IDs.** Each endpoint picks its own, up to 20 bytes in version 1 (RFC 9000, Section 19.15). They let the connection carry on even if the IP address or port changes. After migrating, the client uses a new ID so an observer cannot link the old path to the new one (RFC 9000, Section 9.5).

**Congestion control.** QUIC implements it itself. RFC 9002 describes one similar to TCP NewReno, and lets the sender use another, such as CUBIC (RFC 9002, Section 7). The logic is the one in [article 04·02](02-HowTCPDecidesHowFastToSend.md). What changes is that it applies to the whole connection, with all its streams together (RFC 9114, Section 1.2).

**User-space implementation.** TCP is in the operating system kernel. QUIC usually lives in a library inside the browser or the app. That way it can change at the pace of app updates (Langley *et al.*, 2017, Section 1).

### 3. Key parameters

| Parameter | Value | Source |
|---|---|---|
| Default HTTP/3 port | UDP 443 | RFC 9308, Section 8 |
| Minimum datagram size the path must support | 1200 bytes; otherwise QUIC is not used | RFC 9000, Section 14 |
| Anti-amplification limit before validating the client | 3 times the bytes received | RFC 9000, Section 8.1 |
| Round trips before the request can be sent | 1 RTT the first time; 0 RTT on resumption | RFC 9001, Section 4.6; RFC 9000, Section 7 |
| Packet numbers | 0 to 2⁶²−1, encoded in 1 to 4 bytes | RFC 9000, Sections 12.3 and 17.1 |
| Connection ID | up to 20 bytes (version 1) | RFC 9000, Section 19.15 |
| Loss thresholds | 3 later packets acknowledged, or 9/8 of the RTT | RFC 9002, Sections 6.1.1 and 6.1.2 |
| Initial RTT with no measurement | 333 ms, giving a first probe timer of 1 s | RFC 9002, Section 6.2.2 |
| Initial congestion window | 10 times the maximum datagram size, capped at the larger of 14,720 bytes or 2 datagrams | RFC 9002, Section 7.2 |
| UDP state expiry in a NAT | about 30 s without traffic | RFC 9308, Section 3.2 |
| Networks that block UDP | 3% to 5%, according to cited measurements | RFC 9308, Section 2 |

**Worked example.** Assume an RTT of 50 ms, an illustrative value for a cellular network. Ignore server processing time.

- **TCP + TLS 1.3.** The TCP handshake takes one RTT (RFC 9293) and the TLS 1.3 handshake another (RFC 8446, Section 2). The request leaves at 100 ms and the first byte of the response arrives at 150 ms.
- **QUIC, first visit.** The request leaves at 50 ms and the response arrives at 100 ms.
- **QUIC with 0-RTT.** The request leaves with the first datagram and the response arrives at 50 ms.

The difference is one RTT per new connection. At 50 ms it is barely noticeable. At 200 ms, on a poor cellular network or a satellite link, it is 200 ms per connection.

### 4. Diagram or flow

Connection set-up, with time running downwards:

```text
TCP + TLS 1.3                          QUIC (first visit)

Client             Server              Client             Server
  |--- SYN ----------->|                 |--- Initial ------->|  ClientHello
  |<-- SYN-ACK --------|  1 RTT          |<-- Initial -------|  ServerHello
  |--- ACK ----------->|                 |<-- Handshake -----|  certificate, Finished
  |--- ClientHello --->|                 |--- Handshake ---->|  Finished
  |<-- ServerHello ----|                 |--- request ------>|  (1 RTT)
  |<-- cert, Finished -|  2 RTT          |<-- response ------|  2 RTT
  |--- Finished ------>|
  |--- request ------->|
  |<-- response -------|  3 RTT
```

Head-of-line blocking, with three responses (A, B and C) and one lost packet that only carries data for B:

```text
HTTP/2 over TCP: a single line of bytes
  [A1][B1][C1][A2][B2 lost][C2][A3][C3]
                    ^
                    A2 is already delivered. A3, C2 and C3 wait for B2 to be resent.

HTTP/3 over QUIC: one stream per response
  stream A: [A1][A2][A3]       -> delivered without waiting
  stream B: [B1][ gap ][...]   -> waits for B2 to be resent
  stream C: [C1][C2][C3]       -> delivered without waiting
```

## Limits, exceptions, and real-world cases

- **Head-of-line blocking does not disappear completely.** Within a stream, bytes still go in order. If a lost packet carried data for several streams, all of them wait. Header compression can also create dependencies between streams; QPACK lets the encoder choose between compressing more and blocking less (RFC 9114, Section 4.2.1).
- **Congestion is shared.** A loss shrinks the congestion window of the whole connection, not just that of the affected stream (RFC 9114, Section 1.2).
- **UDP does not always get through.** Between 3% and 5% of networks block UDP, according to the measurements cited in RFC 9308 (Section 2). In Google's deployment, 4.4% of video clients could not use QUIC, mostly on corporate networks (Langley *et al.*, 2017, Section 7.2). In that case the client should fall back to HTTP over TCP (RFC 9114, Section 3.1).
- **It costs more CPU.** In Google's deployment, QUIC started out using about 3.5 times more server CPU than TLS over TCP, and after optimization about 2 times (Langley *et al.*, 2017, Section 6.7). Those figures are for Google's original version, which predates the IETF standard. The cost in current RFC 9000 implementations is unverified here.
- **0-RTT data can be replayed.** An attacker who captures the first datagram can send it again, and the server cannot discard just part of that data (RFC 9001, Section 2.1; RFC 9308, Section 3.1). So it should only be used for requests that change nothing if repeated, such as reading a page, and never for a payment.
- **Migration has limits.** In version 1 only the client can change address. Validating the new path costs at least one RTT, and congestion control starts over (RFC 9308, Section 9).
- **NATs forget sooner.** UDP state in a NAT can expire after 30 s without traffic. An idle connection needs keep-alive packets, which cost data and battery (RFC 9308, Section 3.2).
- **The gains depend on the network.** With its original version of QUIC, Google measured 8.0% lower search latency on desktop and 3.6% on mobile. YouTube rebuffering fell by 18.0% on desktop and 15.3% on mobile (Langley *et al.*, 2017, Tables 1 and 2). These are averages for one specific service in 2017, not a guaranteed gain.

## Practical consequences

- **Pages with many resources on lossy networks.** A loss does not freeze all the images at once, only those that had data in the lost packet.
- **Faster new connections.** Each new connection saves one RTT, and a repeat visit can save two. The higher the RTT, the more it shows.
- **Moving from WiFi to cellular without reconnecting.** If client and server support it, a download or a video call can continue after the network change without a new handshake.
- **Corporate networks.** Where UDP is blocked, the browser falls back to HTTP/2 or HTTP/1.1 over TCP. The site works the same, but without these advantages.
- **Faster evolution.** Because QUIC lives in the app and almost everything is encrypted, the protocol can be improved with a browser update. Network devices cannot come to depend on fields they cannot see.
- **For designers.** The application takes on work the kernel used to do: congestion control, timers and encrypting every packet. That uses more CPU and demands more care in the implementation.

## Frequently asked questions

### Is HTTP/3 less reliable because it runs over UDP?

No. UDP guarantees nothing, but QUIC adds acknowledgements, retransmissions, ordering within each stream and congestion control on top. The application gets the same reliable delivery as with TCP. What changes is that order is guaranteed per stream rather than for the whole connection.

### Are QUIC and HTTP/3 the same thing?

No. QUIC is a general-purpose transport protocol (RFC 9000). HTTP/3 is the way HTTP is carried over QUIC (RFC 9114). QUIC also carries other protocols, such as DNS over QUIC (RFC 9250).

### Why not improve TCP instead of creating something new?

People tried. TCP Fast Open, for example, lets data go in the first packet. But its deployment fell short because of interference from middleboxes and the slow pace of operating system updates (Langley *et al.*, 2017, Section 8). Also, TCP Fast Open is limited to a single packet, whereas QUIC's 0-RTT has no such limit (RFC 9308, Section 2).

### Can my internet provider see what I do if I use HTTP/3?

It sees less of the transport header than with TCP, but it still sees IP addresses, sizes and timing. Also, the first handshake packets can be decrypted with public data (RFC 9001, Section 5.2). The details are in [What can your internet provider see of what you do, even when the site uses HTTPS?](../11_PrivacyAndFootprint/02-WhatYourISPSeesDespiteHTTPS.md).

## Sources

- [RFC 9000 — QUIC: A UDP-Based Multiplexed and Secure Transport, IETF (May 2021)](https://www.rfc-editor.org/rfc/rfc9000.html). Streams (2, 4), handshake (7), anti-amplification and path validation (8), migration (9), packet numbers (12.3), frame retransmission (13.3), datagram size (14) and packet formats (17).
- [RFC 9001 — Using TLS to Secure QUIC, IETF (May 2021)](https://www.rfc-editor.org/rfc/rfc9001.html). CRYPTO frames (4.1.3), TLS 1.3 minimum (4.2), 0-RTT and replay (2.1, 4.6), *Initial* packet keys (5.2) and header protection (5.4).
- [RFC 9002 — QUIC Loss Detection and Congestion Control, IETF (May 2021)](https://www.rfc-editor.org/rfc/rfc9002.html). Differences from TCP (4), loss thresholds and initial RTT (6), congestion control and initial window (7).
- [RFC 9114 — HTTP/3, IETF (June 2022)](https://www.rfc-editor.org/rfc/rfc9114.html). Blocking in HTTP/2 over TCP (1.1), what QUIC brings (1.2), discovery and TCP fallback (3.1), QPACK (4.2.1) and per-request streams (6.1).
- [RFC 9308 — Applicability of the QUIC Transport Protocol, IETF (September 2022)](https://www.rfc-editor.org/rfc/rfc9308.html). UDP blocking and TCP fallback (2), 0-RTT (3.1), NAT timeouts (3.2), streams (4), ports (8) and migration (9).
- [RFC 9460 — Service Binding and Parameter Specification via the DNS (SVCB and HTTPS RRs), IETF (November 2023)](https://www.rfc-editor.org/rfc/rfc9460.html). HTTPS DNS record and `alpn` parameter (7.1, 10.4.1).
- [RFC 8446 — The Transport Layer Security (TLS) Protocol Version 1.3, IETF (August 2018)](https://www.rfc-editor.org/rfc/rfc8446.html). One-RTT handshake and 0-RTT data without replay guarantees (2, 2.3).
- [RFC 9293 — Transmission Control Protocol (TCP), IETF (August 2022)](https://www.rfc-editor.org/rfc/rfc9293.html). Three-way handshake.
- [RFC 768 — User Datagram Protocol, IETF (August 1980)](https://www.rfc-editor.org/rfc/rfc768.html). UDP header format.
- [RFC 9250 — DNS over Dedicated QUIC Connections, IETF (May 2022)](https://www.rfc-editor.org/rfc/rfc9250.html). An example of another protocol over QUIC.
- A. Langley *et al.* "The QUIC Transport Protocol: Design and Internet-Scale Deployment". *ACM SIGCOMM 2017*, Los Angeles. [PDF](https://storage.googleapis.com/gweb-research2023-media/pubtools/4102.pdf). Motivation (1, 2), CPU cost (6.7), UDP blocking (7.2), TCP Fast Open (8) and measured gains (Tables 1 and 2).
