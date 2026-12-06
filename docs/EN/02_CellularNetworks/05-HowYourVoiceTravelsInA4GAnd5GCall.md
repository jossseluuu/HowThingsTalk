---
title: "How does your voice travel in a 4G or 5G call if those networks only carry data?"
section: "02_CellularNetworks"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "In 4G and 5G, voice is a stream of IP packets. The codec cuts your voice into 20 ms frames and each frame travels in an RTP packet over UDP. Before the other phone rings, SIP signalling agrees on a codec and the network opens a channel reserved for voice, with guaranteed bit rate and a 100 ms delay budget. Over the radio, headers are compressed, the base station reserves a slot every 20 ms and the receiver evens out delays with a buffer."
prerequisites:
  - "How a cell tower shares its capacity: scheduler, control channel and HARQ (article 02·01)"
  - "How the network finds an idle phone (article 02·03)"
  - "What TCP does and why not all traffic uses it (article 04·01)"
translation: "../../ES/02_RedesMoviles/05-ComoViajaTuVozEnUnaLlamadaPor4GY5G.md"
---

# How does your voice travel in a 4G or 5G call if those networks only carry data?

## Question and framing

In 2G and 3G, a call took up a circuit: a path reserved end to end for as long as the conversation lasted. 4G (LTE) was designed without that part. Its network only moves IP packets, just like your internet connection. 5G follows the same idea. Yet you dial a number, the other phone rings and the conversation flows without gaps. The question is how a data network becomes a voice network.

The answer has a commercial name: VoLTE in 4G and VoNR in 5G. Both use the same calling system, the 3GPP IMS (IP Multimedia Subsystem). This article explains what happens from the moment you dial until your voice plays on the other phone.

- **Depth:** intermediate. There is a simple calculation of bytes and delays.
- **Prerequisites:** what the base station scheduler and HARQ are, explained in [How does a cell tower share its capacity among all the connected phones at once?](01-HowACellTowerSharesItsCapacity.md). It helps to have read [How does the network find your phone to tell it about a call when it is idle?](03-HowTheNetworkFindsAnIdlePhone.md) and [How does TCP deliver data in order when packets arrive out of order?](../04_DataTransfer/01-HowTCPDeliversDataInOrder.md).
- **Out of scope:** WiFi calling, emergency calls, call encryption, the inner workings of the codecs, and billing.

## Short answer

Your voice travels in IP packets of 20 ms each, but not as ordinary data: before the other phone rings, the network opens a channel reserved for voice, with guaranteed bit rate and a delay limit, and the base station keeps a slot for it every 20 ms.

### 60-second summary

At power-on, the phone opens a data channel towards the IMS, the operator's calling system, and registers with it. That channel carries the signalling, in a text protocol called SIP.

When you dial, the phone sends a SIP invitation. Inside is the list of codecs it can use. The other phone replies with its own and both settle on a common one.

With that information, the network opens a second channel just for voice. It has a guaranteed bit rate and a delay budget of 100 ms. Both phones wait until that channel is ready. Only then does the called phone ring.

During the conversation, the codec produces one frame every 20 ms. Each frame travels in an RTP packet over UDP and IP. Over the radio, the headers of those packets are compressed to very few bytes. The base station can reserve a fixed slot for the phone every 20 ms. At the other end, a buffer evens out the delays and the decoder fills in missing packets. When you stop talking, the phone almost stops sending.

## Mental model

Think of sending a conversation by courier. Every 20 ms you put a piece of your voice in an envelope and hand it over. If the envelopes travelled with ordinary mail, some would arrive fast and others late. Conversation would be impossible. So, before you start, you book a special service: a van that passes your door every 20 ms with a slot reserved for you. The envelopes carry a very short address label, because the driver already knows the route. At the destination, someone holds a few envelopes before opening them, so they can be read at a steady pace even if they arrive in bursts.

The envelope is the RTP packet. The booking is the channel reserved for voice. The punctual van is the slot the base station reserves. The short label is header compression. The person holding envelopes is the receive buffer.

**Where the analogy breaks down.** A lost courier envelope is claimed and resent. Not here. A voice packet that arrives late is useless, so it is not requested again end to end. The receiver invents a believable substitute from the previous ones. Also, the booking is not an exclusive line as in 2G: it is a priority inside a shared network. If the cell is overloaded, the network can refuse the booking before the call starts.

## Technical mechanism

### 1. What happens in the system

The example uses 4G (VoLTE) terminology. The end of this subsection notes what changes in 5G.

1. **Prior registration.** The phone opens a default bearer towards the IMS. The GSMA profile requires that bearer to use quality class QCI 5 (IR.92 V24.0, section 4.4.1). All SIP signalling travels over it. The phone registers with the IMS through its first point of contact, the P-CSCF.
2. **Invitation.** When you dial, the phone sends a SIP INVITE message over that bearer. It carries a session description in SDP format with the codecs it offers. If it offers wideband, it must include at least AMR-WB and AMR (IR.92 V24.0, section 2.4.3.2). If the other phone is idle, its network first finds it with a page.
3. **Answer with a codec.** The other end replies with its own description. Both settle on a common codec and parameters (offer and answer, RFC 3264).
4. **Voice channel.** The P-CSCF tells the network's policy function (the PCRF in 4G) which media flow has been agreed. The network then creates a dedicated bearer for voice. The network starts it, not the phone (IR.92 V24.0, section 4.4.2). That bearer uses class QCI 1, with guaranteed bit rate (GBR). This happens at both ends of the call.
5. **Preconditions.** Each phone considers that it has no resources until the dedicated bearer exists (IR.92 V24.0, section 2.4.3.1). Once it does, it says so with a SIP UPDATE message (IR.92 V24.0, section 2.4.1; mechanism from RFC 3312). This prevents a phone from ringing when there is no way to carry the voice.
6. **Ringing and answer.** The called phone rings and signals it with a 180 Ringing. When the user picks up, it replies with a 200 OK and the caller confirms with an ACK.
7. **Conversation.** Every 20 ms, the codec produces a frame. It is packed into RTP, UDP and IP and goes down to the radio over the dedicated bearer.
8. **End.** On hang-up, a SIP BYE message closes the session and the network releases the dedicated bearer.

**What changes in 5G.** In standalone 5G (VoNR), the dedicated bearer is called a QoS flow and its class is 5QI 1, with the same delay and loss values (TS 23.501, table 5.7.4-1). The policy function is called the PCF. The SIP signalling and the codecs are the same.

### 2. What each component does

**SIP and SDP: the signalling.** SIP is the text protocol that starts, changes and ends the call (RFC 3261). SDP describes what is going to be sent: codec, ports and addresses. SIP messages carry no voice, only the agreement.

**The codec: from voice to frames.** The codec turns digitised voice into compressed 20 ms frames (TS 26.171, clause 4). Terminal standards require support for AMR, with its 8 modes. If the phone offers wideband, also AMR-WB, with its 9 modes. If it offers super-wideband or fullband, also EVS (TS 26.114 V18.9.0, clause 5.2.1.1).

| Codec | Sampling or bandwidth | Bit rates | Source |
|---|---|---|---|
| AMR-WB | 16,000 samples/s | 6.60 to 23.85 kbit/s, 9 modes | TS 26.171, clauses 4 and 5 |
| EVS | Up to 20 kHz audio bandwidth | 5.9 to 128 kbit/s | 3GPP, note on EVS |

The codec can switch mode on every 20 ms frame when instructed (TS 26.171, clause 4). That lets it lower the rate when the radio gets worse.

**RTP and UDP: the transport.** Each frame travels in an RTP packet (RFC 3550). RTP adds a sequence number and a timestamp. With them, the receiver knows in what order and at what moment to play each frame. Underneath is UDP, not TCP. TCP retransmits what is lost and delivers in order, but an end-to-end retransmission would arrive too late for a conversation. By default one frame per packet is requested: the SDP sets `ptime` to 20 (IR.92 V24.0, section 3.2.5). Alongside, RTCP sends quality reports, such as losses and delays, at least every 5 seconds (IR.92 V24.0, section 3.2.4).

**ROHC: header compression.** IPv4, UDP and RTP headers add up to 40 bytes; with IPv6, 60 bytes (RFC 3095, section 1). The payload of a voice packet can be as small as 15 to 20 bytes (RFC 3095, section 1). That is why the radio compresses headers with ROHC, which is mandatory in VoLTE (IR.92 V24.0, section 4.2). Both ends of the radio link remember the fields that do not change. After that they only send what varies, such as the sequence number. The smallest format, UO-0, takes 1 byte: 1 type bit, 4 sequence number bits and 3 check bits (RFC 3095, section 5.7.1).

**The radio: no layer-2 retransmission, but HARQ.** Voice goes over a radio bearer in unacknowledged mode (RLC UM) (IR.92 V24.0, section 4.3.3). The RLC layer does not ask for repeats, which would add delay. Fast HARQ retransmissions in the MAC layer still work. They fix radio errors within a few milliseconds, inside the delay budget.

**Semi-persistent scheduling.** Voice is very regular: one small packet every 20 ms. Instead of asking permission for each one, the base station can configure an assignment that repeats on its own at a fixed interval. In LTE, the n-th assignment falls in the subframe obtained by adding n times that interval to the start time (TS 36.321 V15.9.0, clauses 5.10.1 and 5.10.2). If the phone stops using the uplink assignment for a configured number of occasions, it is released automatically (TS 36.321 V15.9.0, clause 5.10.2). This saves signalling on the control channel. 5G has the equivalent: transmission and reception without dynamic scheduling (TS 38.321 V16.8.0, clause 5.8).

**Discontinuous reception.** Between packets, the phone can switch off part of its radio. VoLTE requires support for this discontinuous reception (DRX) to save battery (IR.92 V24.0, section 4.3.2).

**The receive buffer.** Packets do not arrive at exact 20 ms intervals. The jitter buffer holds a few before playing them and absorbs those variations. The standards set minimum performance requirements for that buffer (TS 26.114, clause 8.2; IR.92 V24.0, section 3.2.6). If a frame does not arrive, the decoder replaces it with an estimate based on the previous ones (error concealment, TS 26.191).

**Silence.** While you are not talking, the codec sends no voice frames. Now and then it sends a small SID frame that describes the background noise. The receiver uses it to generate comfort noise, so the silence does not sound like a dropout (TS 26.171, clauses 8 to 10). In EVS, the interval between SID frames can be fixed, from 3 to 100 frames, or adaptive (TS 26.114 V18.9.0, clause 5.2.1.4).

### 3. Key parameters

**Quality classes.** The values are the same in 4G and in 5G:

| Class | Type | Priority (4G · 5G) | Packet delay budget | Packet error rate | Use |
|---|---|---|---|---|---|
| QCI 1 · 5QI 1 | Guaranteed bit rate | 2 · 20 | 100 ms | 10⁻² | Conversational voice |
| QCI 5 · 5QI 5 | Non-guaranteed bit rate | 1 · 10 | 100 ms | 10⁻⁶ | IMS signalling |

Sources: TS 23.203 V16.2.0, table 6.1.7-A; TS 23.501, table 5.7.4-1. In each standard, a lower priority number means higher priority.

Two details of this table explain the design:

- **Voice tolerates losing one packet in a hundred.** Signalling, one in a million. A lost voice frame can be concealed. A lost SIP message can drop the call.
- **The 100 ms do not all belong to the radio.** The standard subtracts 20 ms for the stretch between the network gateway and the base station. That leaves about 80 ms for the radio interface. Those 20 ms are an average between a nearby case, about 10 ms, and a distant one, about 50 ms, such as roaming with traffic routed through the home network (TS 23.203 V16.2.0, note 1 to table 6.1.7-A).

**The total delay target.** The ITU considers that below 150 ms one way, most voice applications have essentially transparent interactivity. For network planning it recommends not exceeding 400 ms (ITU-T G.114, section 4). That delay adds up the codec, packetisation, the radio at both ends, the network and the receive buffer.

**A byte count.** Example with EVS at 13.2 kbit/s over IPv6. It is our own estimate and leaves out the radio-layer headers and the small RTP payload-format header:

```text
Voice payload per frame:  13,200 bit/s × 0.020 s = 264 bits = 33 bytes
IPv6+UDP+RTP headers:     60 bytes
Uncompressed packet:      93 bytes  → 65 % is headers
Rate:                     1 packet / 20 ms = 50 packets/s
Without ROHC:  93 bytes × 8 × 50 = 37.2 kbit/s
With ROHC (1-byte header, UO-0 format):
               34 bytes × 8 × 50 = 13.6 kbit/s
```

Without compression, the radio would spend almost three times the capacity on each call.

**The scheduling rhythm.** In LTE, semi-persistent scheduling counts in subframes (TS 36.321 V15.9.0, clauses 5.10.1 and 5.10.2). Each subframe lasts 1 ms (TS 36.211 V15.12.0, clause 4.1). With one packet every 20 ms, the phone only needs to transmit voice in 1 out of every 20 subframes.

### 4. Diagram or flow

```text
 Phone A          A's network (IMS + core)       B's network        Phone B
    │  [default bearer, QCI 5: SIP signalling]                        │
    │── INVITE (SDP: EVS, AMR-WB, AMR) ──►│──────────►│── page + INVITE ───►│
    │◄── 183 Session Progress (SDP: chosen codec) ────┼─────────────────────│
    │                                     │           │                     │
    │   P-CSCF ──► PCRF ──► gateway: create dedicated bearer QCI 1 (GBR)    │
    │◄═ dedicated bearer QCI 1 ═══════════│           │═════ QCI 1 ════════►│
    │── UPDATE (resources ready) ────────►│──────────►│────────────────────►│
    │                                     │           │       [B rings]     │
    │◄── 180 Ringing ─────────────────────┼───────────┼─────────────────────│
    │◄── 200 OK (B answers) ──────────────┼───────────┼─────────────────────│
    │── ACK ─────────────────────────────►│──────────►│────────────────────►│
    │                                                                       │
    │  Every 20 ms:  voice → codec → RTP/UDP/IP → ROHC → radio (SPS, HARQ)  │
    │  ═══════════════ RTP packets over the QCI 1 bearer ════════════════►  │
    │                   at B: receive buffer → decoder → speaker            │
    │  Silence: occasional SID frames  ·  RTCP: reports at least every 5 s  │
    │                                                                       │
    │── BYE ─────────────────────────────►│──────────►│────────────────────►│
    │        the network releases the dedicated bearers at both ends       │
```

## Limits, exceptions, and real-world cases

- **Not every phone or network has VoLTE.** Without voice over IMS, the phone can drop to 3G or 2G to make the call over circuits. That jump is called CSFB and the GSMA profile covers it in networks with circuit-switched coverage (IR.92 V24.0, annex A.2). It adds time to call setup.
- **Leaving 4G coverage mid-call.** If the phone moves into an area without LTE but with 3G or 2G, the network can move the call to the circuit-switched domain. The procedure is called SRVCC. The base station decides based on the phone's measurements, and a network server transfers the session (TS 23.216 V16.6.0, clauses 4.2.2 and 5.3.2).
- **5G without VoNR.** In non-standalone 5G, the core network is the 4G one, so the call follows the VoLTE path. In standalone 5G, if the network does not support VoNR, it can reject the voice flow and move the phone to 4G for the call. This is called EPS fallback and is done by handover or by redirection (TS 23.502, clause 4.13.6.1).
- **The guaranteed channel can be refused.** In an overloaded cell, the network may not create the dedicated bearer. Each phone then considers that it has no resources and the call does not progress (IR.92 V24.0, sections 2.4.2.3 and 2.4.3.1). The standard does not set how each network decides when to refuse it.
- **Both ends decide the codec.** If the other phone only supports narrowband, or the call goes out to a fixed network, the conversation drops to the common codec. Towards circuit-switched networks, a media gateway converts the format and may limit packetisation to at most 80 ms per packet (IR.92 V24.0, section 3.2.5).
- **The delay budget is a target.** The network uses it for scheduling. It is not an absolute guarantee: with poor coverage, HARQ retransmissions and congestion can make some packets arrive late. The buffer discards them and the decoder conceals them.

## Practical consequences

- **The call starts before it rings.** Between dialling and the other phone ringing there are several SIP exchanges and the creation of two dedicated bearers. If the called phone is idle, paging is added.
- **You can browse while you talk.** App data travels over other bearers, with other quality classes. The scheduler gives voice priority.
- **Better sound when both ends allow it.** With AMR-WB or EVS on both phones, the voice keeps frequencies that 2G narrowband cut off.
- **Battery during a call.** The phone transmits and receives in short bursts and can sleep between them. In silence it barely transmits.
- **For network designers, voice is small but demanding traffic.** Few bits, but with a fixed deadline. That is why it pays to reserve resources, compress headers and avoid per-packet signalling.

## Frequently asked questions

### Is this the same as a call with a messaging app?

Not quite. An internet calling app also sends voice in packets. But it travels over the normal data bearer, with no guaranteed bit rate or delay budget. VoLTE and VoNR use the operator's IMS, which opens a reserved channel before the phone rings and uses your phone number as your identity.

### Why not use TCP, if it is more reliable?

Because for voice, arriving late is worse than not arriving. TCP retransmits what was lost and holds back what arrives afterwards until it recovers. A 20 ms frame that arrives 200 ms late is useless. It is better to drop it and let the decoder conceal the gap. The useful retransmissions are HARQ's over the radio, which take a few milliseconds.

### Why does it sound better now than before?

Because of the codec, not the network itself. AMR-WB samples voice at 16,000 samples per second and EVS reaches 20 kHz of audio bandwidth. The packet network lets them be used when both phones and both networks support them.

## Sources

- GSMA. *IR.92: IMS Profile for Voice and SMS* (V24.0). Sections 2.4.1, 2.4.2.3, 2.4.3.1, 2.4.3.2, 3.2.4, 3.2.5, 3.2.6, 4.2, 4.3.2, 4.3.3, 4.4.1, 4.4.2 and annex A. <https://www.gsma.com/newsroom/wp-content/uploads/IR.92-v24.0.pdf>
- ETSI / 3GPP. *TS 23.203: Policy and charging control architecture* (V16.2.0, Rel-16). Table 6.1.7-A and its note 1. <https://www.etsi.org/deliver/etsi_ts/123200_123299/123203/16.02.00_60/ts_123203v160200p.pdf>
- ETSI / 3GPP. *TS 23.501: System architecture for the 5G System (5GS)* (V16.12.0, Rel-16). Clause 5.7.4, table 5.7.4-1. <https://etsi.org/deliver/etsi_TS/123500_123599/123501/16.12.00_60/ts_123501v161200p.pdf>
- 3GPP. *TS 23.502: Procedures for the 5G System (5GS)*, clause 4.13.6.1 (EPS fallback), Rel-18 text consulted in a copy of the standard. <https://itecspec.com/spec/3gpp-23-502-4-13-6-support-of-ims-voice>
- ETSI / 3GPP. *TS 23.216: Single Radio Voice Call Continuity (SRVCC); Stage 2* (V16.6.0, Rel-16). Clauses 3.1, 4.2.2 and 5.3.2. <https://etsi.org/deliver/etsi_TS/123200_123299/123216/16.06.00_60/ts_123216v160600p.pdf>
- ETSI / 3GPP. *TS 26.114: IP Multimedia Subsystem (IMS); Multimedia telephony; Media handling and interaction* (V18.9.0, Rel-18). Clauses 5.2.1.1, 5.2.1.4, 6.2.2.1 and 8.2. <https://etsi.org/deliver/etsi_TS/126100_126199/126114/18.09.00_60/ts_126114v180900p.pdf>
- ETSI / 3GPP. *TS 26.171: Speech codec speech processing functions; AMR Wideband speech codec; General description* (V18.0.0, Rel-18). Clauses 4, 5 and 8 to 10. <https://www.etsi.org/deliver/etsi_ts/126100_126199/126171/18.00.00_60/ts_126171v180000p.pdf>
- ETSI / 3GPP. *TS 26.191: AMR Wideband speech codec; Error concealment of erroneous or lost frames* (V18.0.0, Rel-18). <https://www.etsi.org/deliver/etsi_TS/126100_126199/126191/18.00.00_60/ts_126191v180000p.pdf>
- 3GPP. *Enhanced Voice Services Codec for LTE*. EVS bit rates and bandwidth. <https://www.3gpp.org/news-events/3gpp-news/evs-news>
- ETSI / 3GPP. *TS 36.321: E-UTRA; Medium Access Control (MAC) protocol specification* (V15.9.0, Rel-15). Clauses 5.10.1 and 5.10.2. <https://etsi.org/deliver/etsi_TS/136300_136399/136321/15.09.00_60/ts_136321v150900p.pdf>
- ETSI / 3GPP. *TS 36.211: E-UTRA; Physical channels and modulation* (V15.12.0, Rel-15). Clause 4.1. <https://www.etsi.org/deliver/etsi_ts/136200_136299/136211/15.12.00_60/ts_136211v151200p.pdf>
- ETSI / 3GPP. *TS 38.321: NR; Medium Access Control (MAC) protocol specification* (V16.8.0, Rel-16). Clause 5.8. <https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/16.08.00_60/ts_138321v160800p.pdf>
- IETF. *RFC 3095: RObust Header Compression (ROHC): Framework and four profiles*. Sections 1 and 5.7.1. <https://www.rfc-editor.org/rfc/rfc3095.html>
- IETF. *RFC 3261: SIP: Session Initiation Protocol*. <https://www.rfc-editor.org/rfc/rfc3261.html>
- IETF. *RFC 3264: An Offer/Answer Model with the Session Description Protocol (SDP)*. <https://www.rfc-editor.org/rfc/rfc3264.html>
- IETF. *RFC 3312: Integration of Resource Management and Session Initiation Protocol (SIP)*. <https://www.rfc-editor.org/rfc/rfc3312.html>
- IETF. *RFC 3550: RTP: A Transport Protocol for Real-Time Applications*. <https://www.rfc-editor.org/rfc/rfc3550.html>
- ITU-T. *Recommendation G.114: One-way transmission time* (05/2003). Section 4. <https://www.itu.int/rec/T-REC-G.114-200305-I/en>
