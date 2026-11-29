---
title: "How does a phone manage to talk for the first time to a cell tower that doesn't know it yet?"
section: "02_CellularNetworks"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "To talk to a tower that does not know it, the phone uses random access. It sends a preamble, a sequence picked at random from 64, at a moment reserved for everyone. The tower detects the preamble, measures its delay and replies with a timing correction, an uplink grant and a temporary identity. If two phones picked the same preamble, one last exchange decides which one keeps the turn."
prerequisites:
  - "How a cell tower shares its capacity: base station, PDCCH control channel, RNTI identifiers and timing advance (article 02·01)"
  - "Signal-to-noise ratio and path loss (articles 00·01 and 00·02)"
translation: "../../ES/02_RedesMoviles/04-ComoHablaElMovilPorPrimeraVezConUnaAntena.md"
---

# How does a phone manage to talk for the first time to a cell tower that doesn't know it yet?

## Question and framing

In a mobile cell, nobody transmits to the tower without permission. The base station hands out every slice of time and frequency, and each phone waits for its turn. But there is a bootstrapping problem. To ask for a turn you have to talk to the tower, and to talk you need a turn. On top of that, the tower does not know the phone exists, how far away it is, or how much power it should use.

The question is how that loop gets broken. The mechanism is called random access. A phone uses it when it switches on, when it leaves idle to answer a page, when it arrives at a new tower during a handover, and in several other cases. The earlier articles in this section take it for granted. This one explains it with the 3GPP 5G NR standard. 4G (LTE) uses the same four-message scheme, with different parameters.

- **Depth:** intermediate. There are two simple formulas and several worked numbers.
- **Prerequisites:** the base station, the PDCCH control channel, RNTI identifiers and timing advance, explained in [How does a cell tower share its capacity among all the connected phones at once?](01-HowACellTowerSharesItsCapacity.md). It helps to know what path loss is, from [Why does a higher-frequency radio signal reach a shorter distance?](../00_Foundations/01-WhyHigherFrequenciesReachLess.md).
- **Out of scope:** how the phone detects the cell and reads its system information beforehand, the security and authentication that come afterwards, and beam failure recovery in detail.

## Short answer

The phone shouts a randomly chosen sequence in a slot reserved for everyone, the tower works out from that shout how far away it is and replies with permission to speak, and one last exchange breaks the tie if two phones shouted the same thing.

### 60-second summary

Every cell periodically reserves some slots of time and frequency where anyone may transmit without permission. These are the random access occasions. Each occasion has room for 64 different sequences, called preambles.

The phone picks a preamble at random and sends it. It sets the power from how weak the tower sounds. If nobody answers, it tries again with a bit more power.

The tower detects which preamble arrived and how late. From that delay it works out how much earlier the phone must transmit. It replies with three things: the timing correction, a grant to send a first message, and a temporary identity.

The catch is that the tower does not know who sent the preamble. If two phones chose the same one in the same occasion, both think the reply is theirs. Both send their first message, which includes an identity of their own. The tower echoes back the identity it managed to read. The phone that recognises it keeps the turn. The other one starts over after a random wait.

## Mental model

Picture a conference room with a moderator. Questions go in turns, but every few minutes the moderator opens a "hands up" moment. During it, anyone can call out a number from 1 to 64. The moderator hears "23!" from the back of the room. They cannot see who said it, but they can tell where the voice came from. They reply: "Number 23: speak closer to the microphone and ask your question in turn 5." In turn 5, the person says their name. The moderator repeats the name they understood. If two people said "23", only one hears their own name repeated. The other waits and tries again.

The "hands up" moment is the random access occasion. The number is the preamble. "Speak closer" is the timing correction. Turn 5 is the grant. Repeating the name is contention resolution.

**Where the analogy breaks.** In the room, two voices calling different numbers at once talk over each other. On the radio they do not: the 64 preambles are built so they stay distinguishable even when they arrive on top of each other. The tower can detect several in the same occasion. Also, the moderator corrects distance with volume. The tower corrects it with time: it tells the phone how many microseconds earlier to transmit.

## Technical mechanism

### 1. What happens in the system

**When it is used.** The standard lists the events that trigger random access (TS 38.300, clause 9.2.6):

- initial access from idle (RRC_IDLE);
- re-establishment of a lost connection;
- resuming from the inactive state (RRC_INACTIVE);
- data arriving while connected but without uplink synchronisation;
- uplink data arriving with no resources for a scheduling request (SR), or failure of that request;
- handover to another cell;
- on-demand request for system information;
- recovery after losing the beam;
- two more specific cases: aligning the timing of a secondary group of carriers, and listen-before-talk failures in shared spectrum.

**Before it starts.** The phone has already detected the cell through its synchronisation blocks (SSB) and read its system information. That information tells it where the random access occasions are, which preambles it may use, and which occasions belong to each beam (TS 38.300, clause 5.3.4).

**The four-message sequence, contention-based** (TS 38.300, clause 9.2.6; TS 38.321, clauses 5.1.1 to 5.1.5):

1. **Message 1: preamble.** The phone picks a beam, a random preamble and the next occasion for that beam. It sends it on the random access channel (PRACH).
2. **Message 2: response (RAR).** The base station answers on the downlink data channel, announced on the control channel. The response carries the number of the detected preamble, the timing correction, an uplink grant and a temporary identity.
3. **Message 3: first scheduled transmission.** The phone uses that grant to send a message that identifies it. In initial access, it is the radio connection (RRC) request, which carries an identity of the phone.
4. **Message 4: contention resolution.** The base station echoes back the identity it received. The phone that recognises it has won. Its temporary identity becomes its identifier in the cell, the C-RNTI.

### 2. What each component does

**The preambles.** Each random access occasion has 64 preambles (TS 38.211, clause 6.3.3.1). They are generated from Zadoff-Chu sequences: sequences of complex numbers with a useful property. A time-shifted copy of the same sequence barely resembles the original. So shifting one root sequence gives several distinct preambles. If one root is not enough for 64, more consecutive roots are used (TS 38.211, clause 6.3.3.1). The sequence is 839 samples long in the long formats and 139 in the short ones. Release 16 adds 571 and 1151 (TS 38.211, clause 6.3.3.1).

**Why they can measure distance.** The base station compares what it receives against every possible preamble. When one matches, a peak appears. Where that peak falls in time shows how long the signal took to arrive. That is the basis of timing advance. The standard does not specify how the base station performs this detection: it is each vendor's design.

**Choosing the beam.** The phone measures the received power of each synchronisation block (SS-RSRP). If any exceeds a threshold set by the network (rsrp-ThresholdSSB), it picks one of those. If none does, it picks any (TS 38.321, clause 5.1.2). Each beam has its own associated occasions and its own set of preambles (TS 38.300, clause 5.3.4). So the moment and the preamble that arrive tell the base station which beam to answer on.

**Choosing the preamble.** Within the beam's preambles, the network can define two groups, A and B. Group B signals that the phone wants to send a larger message 3 and has the power headroom to do so (TS 38.321, clause 5.1.2). Within the group, the phone picks a preamble with equal probability for all (TS 38.321, clause 5.1.2).

**Preamble power.** The phone knows nothing about the base station yet, so it estimates the path loss. It subtracts the power it measures on the synchronisation block from the power the cell says it transmits it at (TS 38.213, clause 7.4):

```text
PL       = SSB transmit power (announced) − measured RSRP        [dB]
P_PRACH  = min( P_CMAX ,  P_target + PL )                        [dBm]
P_target = preambleReceivedTargetPower + DELTA_PREAMBLE
           + (ramping_counter − 1) · ramping_step
```

- **P_CMAX:** the maximum power the phone may transmit on that carrier.
- **preambleReceivedTargetPower:** the power at which the base station wants to receive the preamble.
- **DELTA_PREAMBLE:** a correction depending on the preamble format. It is 0 dB for format 0 (TS 38.321, clause 7.3).
- **ramping counter and step:** if there is no answer, the phone tries again with more power. The counter only goes up if the phone retries on the same beam. If it switches beam, it retries at the same power (TS 38.321, clause 5.1.3).

**The response identity (RA-RNTI).** The base station does not know who sent the preamble. So it addresses the response not to a phone but to the occasion in which it arrived (TS 38.321, clause 5.1.3):

```text
RA-RNTI = 1 + s_id + 14·t_id + 14·80·f_id + 14·80·8·ul_carrier_id
```

- **s_id:** first symbol of the occasion (0 to 13).
- **t_id:** first slot of the occasion within the frame (0 to 79).
- **f_id:** position of the occasion in frequency (0 to 7).
- **ul_carrier_id:** 0 for the normal carrier, 1 for the supplementary uplink carrier.

Every phone that transmitted in the same occasion watches the same RA-RNTI. Inside the response, each looks for the number of its own preamble.

**The response (RAR).** Each random access response takes a fixed 7 octets (TS 38.321, clause 6.2.3):

| Field | Size | Purpose |
|---|---|---|
| Timing advance command | 12 bits | How much earlier to transmit |
| Uplink grant | 27 bits | Where and how to send message 3 |
| Temporary identity (TC-RNTI) | 16 bits | How to address the phone until contention is resolved |
| Reserved bit | 1 bit | — |

In front of it goes a header with the number of the detected preamble (RAPID), 6 bits long (TS 38.321, clause 6.2.2). The 27 grant bits split as: frequency hopping (1), frequency resources (14), time resources (4), modulation and coding (4), power command for message 3 (3) and one reserved bit (1) (TS 38.213, table 8.2-1). The power command ranges from −6 dB to +8 dB in 2 dB steps (TS 38.213, table 8.2-2).

**Contention resolution.** After sending message 3, the phone starts a timer and watches the control channel (TS 38.321, clause 5.1.5). There are two cases:

- **A phone that already had a C-RNTI** (for example, connected but out of sync). It sends its C-RNTI in message 3. It wins if it receives an order addressed to that C-RNTI.
- **A phone without a C-RNTI** (initial access). It sends a radio control message on the common channel (CCCH). It wins if it receives a message addressed to its temporary identity that contains a "contention resolution identity" equal to what it sent. The temporary identity then becomes its C-RNTI (TS 38.321, clause 5.1.5).

If the timer expires or the identity does not match, the phone discards the temporary identity and goes back to message 1 after a wait (TS 38.321, clause 5.1.5).

### 3. Key parameters

**The initial timing advance.** The command in the response has 12 bits, but only uses values 0 to 3846. Each unit is worth 16·64·T_c / 2^μ, where T_c = 1/(480,000 · 4,096) s and the subcarrier spacing is 15·2^μ kHz (TS 38.213, clause 4.2; TS 38.211, clause 4.1). At 15 kHz (μ = 0), the numbers come out as follows (own calculation from those definitions):

```text
unit          = 1024 · T_c          ≈ 0.52 µs round trip  ≈ 78 m of distance
maximum value = 3846 · 0.52 µs      ≈ 2003 µs round trip  ≈ 300 km of distance
```

The standard does not set a cell radius. The 300 km is only the ceiling of the field. Later, once connected, the base station corrects the advance with 6-bit commands relative to the previous value (TS 38.213, clause 4.2).

**Preamble formats.** The preamble is sent before there is any timing advance, so it arrives late. To keep that delay from spoiling detection, the preamble carries a long cyclic prefix. Some formats (TS 38.211, table 6.3.3.1-1; durations calculated from its values):

| Format | Subcarrier | Sequence | Cyclic prefix | Total |
|---|---|---|---|---|
| 0 (long) | 1.25 kHz | 800 µs | 103.1 µs | 903.1 µs |
| 1 (long) | 1.25 kHz | 1600 µs | 684.4 µs | 2284.4 µs |
| 3 (long) | 5 kHz | 800 µs | 103.1 µs | 903.1 µs |
| B4 (short, μ = 0) | 15 kHz | 800 µs | 30.5 µs | 830.5 µs |

A 103.1 µs prefix absorbs a round-trip delay equivalent to about 15 km of distance (103.1 µs × 3·10⁸ m/s ÷ 2). This is an own, rough calculation: the real reach also depends on the guard time and on how the sequence shifts are configured. Formats with a longer prefix, such as format 1, serve larger cells.

**The response window.** The phone waits for the response within a window (ra-ResponseWindow). It starts at the first control channel occasion after the end of the preamble (TS 38.321, clause 5.1.4; TS 38.213, clause 8.2). Its length is set by the network.

**The number of attempts.** Every time no response arrives, or contention is lost, the transmission counter goes up. When it passes the maximum set by the network (preambleTransMax), the phone reports a random access problem to the upper layers (TS 38.321, clauses 5.1.4 and 5.1.5). A failed random access is one of the causes of radio link failure (TS 38.300, clause 9.2.7).

**The wait between attempts (backoff).** The response may carry a 4-bit backoff indicator. It maps to values from 5 to 1920 ms (TS 38.321, table 7.2-1). The phone waits a random time between 0 and that value before retrying (TS 38.321, clause 5.1.4). This lets the base station spread out retries when too many phones arrive at once.

**A power example.** Illustrative values, not from a specific operator. The network wants to receive the preamble at −100 dBm, with a 2 dB ramping step. The phone measures 115 dB of path loss and its maximum is 23 dBm:

```text
attempt 1:  −100 + 115 + 0 · 2 = 15 dBm
attempt 2:  −100 + 115 + 1 · 2 = 17 dBm
attempt 3:                       19 dBm
attempt 4:                       21 dBm
attempt 5:                       23 dBm  (now at the maximum)
attempt 6:  min(23, 25)        = 23 dBm
```

**A collision example.** If two phones choose at random in the same occasion, among the same N preambles, the probability that they match is 1/N. With N = 64, that is 1/64, or 1.6%. With more phones at once, or fewer free preambles, the probability grows.

### 4. Diagram or flow

```text
 Phone (not connected)                                        Base station (gNB)
   │ already knows: SSB, system information, PRACH occasions         │
   │ measures RSRP of each beam → picks beam → picks random preamble  │
   │                                                                  │
   │ ── Msg1: preamble #23 in beam 2's occasion (no TA) ────────────►│ detects #23
   │       power = min(P_CMAX, target + estimated path loss)          │ and measures its delay
   │                                                                  │
   │ ◄── Msg2 (RAR), addressed to that occasion's RA-RNTI ───────────│
   │       RAPID = 23 · TA (12 bits) · grant (27 bits) · TC-RNTI      │
   │ no response in the window? → random wait, more power, Msg1       │
   │                                                                  │
   │ ── Msg3, now with timing advance: RRC request + identity ──────►│
   │                                                                  │
   │ ◄── Msg4 to the TC-RNTI: contention resolution identity ────────│
   │ does it match what I sent?                                       │
   │    ├─ yes → TC-RNTI becomes my C-RNTI: I'm in                    │
   │    └─ no  → discard and go back to Msg1 after a wait             │
```

## Limits, exceptions, and real-world cases

- **Contention-free access.** If the network already knows the phone is coming, for example in a handover, it reserves a dedicated preamble for it. There is then no possible tie and the procedure ends with the response: messages 3 and 4 are not needed (TS 38.300, clause 9.2.6; TS 38.321, clause 5.1.4).
- **Two-step access.** Since Release 16, the phone can send the preamble and the first message together, in a message A. The network answers with a message B (TS 38.300, clause 9.2.6). The phone picks this mode if the network offers it and the measured signal exceeds a threshold (TS 38.321, clause 5.1.1). If the network cannot decode the message, it can tell the phone to carry on as in four steps. After several failed attempts, the phone can switch to four-step mode (TS 38.300, clause 9.2.6).
- **The path loss estimate is imperfect.** The phone measures the downlink and assumes the uplink loses the same. If the two use different frequencies, or the signal fluctuates, the first attempt may fall short or overshoot. Gradual power ramping fixes the first case. The second creates interference for others.
- **Many phones at once.** After a power cut or at the end of a concert, thousands of devices try to access almost at the same time. Collisions multiply. The backoff indicator exists to spread the retries out in time.
- **Fast movement.** A high-speed train shifts the received frequency through the Doppler effect. That shift can make one preamble look like another. For those cases there are restricted preamble sets, type A and type B, in the long formats (TS 38.211, clause 6.3.3.1).
- **The detection algorithm is not in the standard.** How the base station tells a real preamble from noise, and with what threshold, is up to the vendor. The detection rates required by the conformance test standard were not reviewed here: they remain **unverified**.

## Practical consequences

- **Why a call takes a moment to connect.** After the page, an idle phone has to complete a full random access before it can talk. Each retry adds a response window and, possibly, a random wait.
- **Why the first transmission costs battery in poor coverage.** With a lot of path loss, the phone starts at higher power and may need several attempts.
- **Why the tower knows how far away you are.** The timing advance set by this response is a measure of the round-trip delay. It is one of the inputs to positioning without GPS, explained in [How does your phone know where it is with GPS off and without joining any WiFi network?](../05_Positioning/02-HowYourPhoneFindsItselfWithoutGPS.md).
- **For network designers, occasions are a resource.** More occasions and more preambles mean fewer collisions, but they take resources away from normal traffic. The network chooses that balance through its configuration.

## Frequently asked questions

### Is this the same as a scheduling request (SR)?

No. A scheduling request is a short signal from a phone that is already connected and synchronised, sent on a resource the network has reserved for it. Random access is for when the phone has no such resource, is not synchronised, or has no identity in the cell yet. If the scheduling request fails, the phone falls back to random access (TS 38.321, clause 5.4.4).

### Is this the same as paging?

No. Paging goes from the network to the phone: it tells it someone is looking for it. Random access goes from the phone to the network: it is how the phone asks to speak. They usually come one after the other: paging wakes the phone up and random access connects it. Paging is explained in [How does the network find your phone to tell it about a call when it is idle?](03-HowTheNetworkFindsAnIdlePhone.md).

### Why not just listen before talking, as WiFi does?

Because a phone cannot hear other phones well: it may be kilometres away from them. What it hears is the base station. That is why the base station does the sharing, and random access only handles the first contact. WiFi takes another approach, explained in [How do devices on a WiFi network take turns so they don't transmit at once?](../01_WiFiNetworks/01-HowWiFiDevicesTakeTurnsToTransmit.md).

### Does the preamble identify the phone?

No. It is one of 64 sequences, picked at random on each attempt. The base station only knows that someone, in that occasion and on that beam, sent that number. The phone's identity arrives in message 3.

## Sources

- ETSI / 3GPP. *TS 38.300: NR; NR and NG-RAN Overall description; Stage-2* (V16.14.0, Rel-16). Clauses 5.3.4, 9.2.6 and 9.2.7: events that trigger random access, four-step and two-step types, contention-based and contention-free, and the association between SSBs and access resources. <https://etsi.org/deliver/etsi_TS/138300_138399/138300/16.14.00_60/ts_138300v161400p.pdf>
- ETSI / 3GPP. *TS 38.321: NR; Medium Access Control (MAC) protocol specification* (V16.8.0, Rel-16). Clauses 5.1.1 to 5.1.6, 5.4.4, 6.2.2, 6.2.3, 7.2 and 7.3: beam and preamble selection, target power and ramping, RA-RNTI, response window, backoff, response format and contention resolution. <https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/16.08.00_60/ts_138321v160800p.pdf>
- ETSI / 3GPP. *TS 38.211: NR; Physical channels and modulation* (V16.6.0, Rel-16). Clauses 4.1, 4.3.1 and 6.3.3: time unit T_c, 64 preambles per occasion, Zadoff-Chu sequences and preamble formats. <https://etsi.org/deliver/etsi_TS/138200_138299/138211/16.06.00_60/ts_138211v160600p.pdf>
- ETSI / 3GPP. *TS 38.213: NR; Physical layer procedures for control* (V16.14.0, Rel-16). Clauses 4.2, 7.4 and 8.2: timing advance, PRACH power and contents of the response grant. <https://www.etsi.org/deliver/etsi_ts/138200_138299/138213/16.14.00_60/ts_138213v161400p.pdf>
