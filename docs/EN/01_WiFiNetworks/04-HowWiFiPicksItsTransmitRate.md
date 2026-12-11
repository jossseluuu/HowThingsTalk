---
title: "How does WiFi decide how fast to send each frame?"
section: "01_WiFiNetworks"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "In WiFi, the receiver does not tell the sender how well the signal arrives. The sender picks the modulation and coding of each frame on its own, from a single clue: whether or not the acknowledgement comes back. Algorithms such as Minstrel, the one in Linux, send occasional test frames at other rates, measure what fraction gets through at each, and keep the one that delivers the most data per unit of time, even if it loses some frames. That is why WiFi slows down step by step as you move away from the router instead of cutting out at once."
prerequisites:
  - "Signal-to-noise ratio, modulation and code rate (article 00·02)"
  - "How devices on a WiFi network take turns and what an acknowledgement is (article 01·01)"
  - "What decibels and dBm are (glossary)"
translation: "../../ES/01_RedesWiFi/04-ComoDecideElWiFiAQueVelocidadEnviar.md"
---

# How does WiFi decide how fast to send each frame?

## Question and framing

With the laptop next to the router, a download is fast. Walk two rooms away and it still works, but more slowly. The connection does not cut out at a threshold: it degrades in steps. Behind those steps is a decision that the router and the phone make thousands of times per second: which modulation and code rate to use for each frame. How do they make it, if nobody tells them what the channel is like?

This article explains rate adaptation in IEEE 802.11 networks: what the options are, why the sender has to guess, which algorithms are used and where they fail.

- **Depth:** intermediate. There are figures in dBm, Mbit/s and microseconds, and one simple calculation.
- **Prerequisites:** it helps to know why a link's speed depends on the signal-to-noise ratio, covered in [What decides how many bits per second a radio signal can carry?](../00_Foundations/02-WhatSetsTheSpeedOfARadioLink.md), and how turn-taking and acknowledgements work in WiFi, covered in [How do devices on a WiFi network take turns so they don't transmit at once?](01-HowWiFiDevicesTakeTurnsToTransmit.md).
- **Out of scope:** choosing the channel width and band, beamforming with multiple antennas, serving several users at once (OFDMA, MU-MIMO) and power control. Nor are specific chips or routers compared.

## Short answer

The sender occasionally tries different rates, counts how many of its frames are acknowledged at each one and uses the one that delivers the most data per second, without the receiver ever reporting on the signal.

### 60-second summary

A WiFi link can transmit each frame with many combinations of modulation and coding. They are numbered as MCS. In a 20 MHz channel with one antenna, the most robust gives 6.5 Mbit/s and one of the fastest gives 78 Mbit/s. The fast one needs a signal about 23 dB stronger.

Ideally the receiver would measure the signal and say which MCS suits it. In the cellular network that is what happens: the phone reports the channel quality. In WiFi, in practice, it does not. The standard leaves the algorithm to each vendor, and the only clue the sender has is the acknowledgement: if it arrives, the frame got through; if not, it failed.

With that clue, the first algorithms moved up a rate after ten successes in a row and down after two failures. Current ones, such as Minstrel in Linux, use statistics. They send a small share of frames at other rates as samples. They work out what fraction gets through at each rate and pick the one with the highest useful throughput.

That rate is not the one that never fails. A fast MCS that loses one frame in four is often better than a slow one that loses none.

The method has a weak spot: a loss caused by a collision with another device looks the same as a loss caused by a weak signal. Lowering the rate does not fix a collision and can make the network worse.

## Mental model

Think of a courier who has to deliver parcels along a road they cannot see. They can go by bicycle, by motorbike or by fast van. Nobody tells them what the road is like. They only learn, at the end of each trip, whether the parcel arrived or broke on the way. So they keep a notebook: how many trips with each vehicle and how many went well. Now and then they try a different vehicle to see whether the road has changed. And they choose the one that delivers the most intact parcels per hour, not the one that never breaks any.

The vehicle is the MCS. A delivered parcel is a frame confirmed by an acknowledgement. The notebook is the per-MCS statistics. The test trips are the sample frames.

**Where the analogy breaks.** The courier shares the road with nobody. In WiFi, a frame can be lost because another device transmitted at the same time, even though the channel was good. The notebook cannot tell that case apart from a bad road. Also, the courier makes a few trips a day; a WiFi sender can send thousands of frames per second, and the channel changes within milliseconds when you move a few centimetres.

## Technical mechanism

### 1. What happens in the system

Every data frame a WiFi device sends carries, in its preamble, the MCS it is coded with. The receiver reads it and decodes the rest. Only the sender decides which MCS to use, frame by frame, and each direction of the link is decided separately. The access point picks the downlink rate for each client. Each client picks its own uplink rate.

The IEEE 802.11 standard defines the modulations, the codes and how they are signalled. It does not define how to choose among them: the algorithm is left to each vendor (Wong *et al.*, 2006).

Typical cycle of a statistical algorithm, such as Minstrel-HT in Linux:

1. **Choice.** For each destination, the algorithm keeps a ranked list of MCS: the one with the highest estimated throughput, the second best and the most reliable.
2. **Sending with a retry ladder.** The software hands the frame to the chip together with that list and a number of attempts for each MCS. If the frame fails, the chip itself retries it at the next MCS on the list, without waiting for the software.
3. **Acknowledgement.** The receiver confirms each frame with an ACK or, if frames are aggregated, with a *Block Ack* that says one by one which ones arrived. With no confirmation, the sender counts a failure.
4. **Statistics.** At regular intervals, the algorithm recalculates for each MCS the probability of success and the throughput it would give.
5. **Sampling.** Now and then, a frame goes out at another MCS that is not on the list, to find out whether it would now work better.
6. **Back to step 1** with the new figures.

### 2. What each component does

**The MCS index.** Each MCS sets a modulation and a code rate. With 802.11n and 802.11ac, in a 20 MHz channel with a single spatial stream, there are 52 data subcarriers and one OFDM symbol every 4 µs (3.2 µs of useful time plus a 0.8 µs guard interval). The rate comes from a multiplication: 52 subcarriers × bits per subcarrier × code rate ÷ 4 µs. For MCS 0, BPSK with a 1/2 code: 52 × 1 × 1/2 ÷ 4 µs = 6.5 Mbit/s. For MCS 8, 256-QAM with a 3/4 code: 52 × 8 × 3/4 ÷ 4 µs = 78 Mbit/s. The link between modulation, code and signal-to-noise ratio is the one described in [article 00·02](../00_Foundations/02-WhatSetsTheSpeedOfARadioLink.md).

**The minimum sensitivity.** The standard requires a receiver to decode each MCS above a certain power, with at most 10% of 4096-byte packets lost. In 20 MHz it goes from −82 dBm at MCS 0 to −59 dBm at MCS 8 (IEEE 802.11-2020, Table 21-25, as cited by MathWorks). That is the minimum to comply with the standard: real chips are usually somewhat more sensitive. Those 23 dB of difference are the range the algorithm walks through as you move away from the router.

**The acknowledgement as the only clue.** In the cellular network, the phone measures the channel and sends a channel quality indicator (CQI) so the base station can choose the modulation, as described in [How does a cell tower share its capacity?](../02_CellularNetworks/01-HowACellTowerSharesItsCapacity.md). In WiFi the sender usually decides without that information. It knows how strongly it receives the other end, but that says nothing about how much noise or interference there is at the other side. The 802.11n amendment added an optional mechanism for the receiver to recommend an MCS; there is no public data on how widely it is used (unverified). What is always there is the ACK.

**ARF, the streak-based method.** The first known algorithm, ARF, came with Lucent's WaveLAN-II cards (Kamerman and Monteban, 1997). It moves up one step after 10 successful transmissions in a row or when a timer expires. It moves down after 2 failures in a row. The first frame after moving up is a probe: if it fails, it drops back at once. Its problem is that, on a stable channel, it tries to move up every 10 frames and fails again and again. AARF fixes this by doubling the success threshold each time the probe fails, up to a maximum of 50 (Lacage *et al.*, 2004).

**SampleRate, the transmission-time method.** Bicket (MIT, 2005) changed the question. Instead of "does this MCS fail?", he asked "how much airtime does it cost to deliver one frame with this MCS, counting retries?". It sends 1 frame in 10 at an MCS picked at random among those that might be better. It keeps the results of the last 10 seconds. It drops any MCS that fails 4 times in a row.

**Minstrel-HT, the Linux one.** It is the default algorithm of the Linux WiFi subsystem (mac80211) for chips that leave rate control to software. It builds on the SampleRate idea. It recalculates its statistics every 50 ms and can launch a sample frame every 20 ms. For each MCS it estimates the probability of success with an average that smooths out fluctuations, and divides it by the airtime a frame takes. That gives an estimated throughput. Three rules make it more cautious: it ignores MCS with less than 10% success, caps the probability at 90% so as not to trust lucky streaks, and spends no samples on an MCS that already succeeds more than 95% of the time (Linux source code, `rc80211_minstrel_ht.c`).

**The retry ladder.** With each frame, the chip receives a list of up to four MCS with their attempts. In Minstrel-HT, the first step is the highest-throughput MCS, the next ones are the next best and the last is the most reliable, always with a single spatial stream. Below 20% success, each step gets only 2 attempts. The fallback steps are preceded by RTS/CTS, a short exchange that reserves the channel before sending (Linux).

### 3. Key parameters

| MCS (20 MHz, 1 stream) | Modulation and code | Rate (Mbit/s, 0.8 µs guard) | Minimum sensitivity (dBm) |
|---|---|---|---|
| 0 | BPSK 1/2 | 6.5 | −82 |
| 1 | QPSK 1/2 | 13 | −79 |
| 2 | QPSK 3/4 | 19.5 | −77 |
| 3 | 16-QAM 1/2 | 26 | −74 |
| 4 | 16-QAM 3/4 | 39 | −70 |
| 5 | 64-QAM 2/3 | 52 | −66 |
| 6 | 64-QAM 3/4 | 58.5 | −65 |
| 7 | 64-QAM 5/6 | 65 | −64 |
| 8 | 256-QAM 3/4 | 78 | −59 |

The rates come from the formula in the previous section. The sensitivities are those in Table 21-25 of IEEE 802.11-2020. Wider channels and more spatial streams multiply the rates.

- **Airtime per frame.** 1500 bytes are 12,000 bits. At 78 Mbit/s they take about 154 µs; at 6.5 Mbit/s, about 1846 µs. These figures leave out the preamble, the waits and the ACK, which add a fixed cost per frame.
- **Algorithm pace.** Minstrel-HT updates every 50 ms; SampleRate averages over 10 s; ARF reacts in 2 frames to move down and in 10 to move up.
- **Expected throughput, not error rate.** The figure being compared is "data delivered per unit of time". An example with round numbers and no fixed cost: at MCS 8 a 1500-byte frame costs 154 µs; at MCS 5, 231 µs. If MCS 8 delivers 70% and MCS 5 delivers 95%, the average time per delivered frame is 154 / 0.70 = 220 µs against 231 / 0.95 = 243 µs. MCS 8 wins, even though it loses almost one frame in three. If MCS 8 dropped to 60%, it would be 257 µs, and MCS 5 would win.

### 4. Diagram or flow

```text
          ┌────────────────────── per-MCS statistics ─────────────────────┐
          │  successes / attempts → smoothed probability → throughput     │
          │                         (90% cap)                = p / time   │
          └───────────────▲─────────────────────────────┬─────────────────┘
                          │ ACK / Block Ack (or nothing) │ every 50 ms
                          │                              ▼
 Sender ── frame ── MCS 7 ──fails──→ MCS 6 ──fails──→ MCS 4 (1 stream) ──→ Receiver
           (retry ladder run by the chip without waiting for software)

           every ~20 ms: one sample frame at another MCS ─────────────→ Receiver
```

```text
Received power (20 MHz)       MCS the receiver can decode according to the standard
   −59 dBm or more             up to MCS 8   (78 Mbit/s)
   −64 dBm                     up to MCS 7   (65 Mbit/s)
   −70 dBm                     up to MCS 4   (39 Mbit/s)
   −77 dBm                     up to MCS 2   (19.5 Mbit/s)
   −82 dBm                     MCS 0 only    (6.5 Mbit/s)
   less                        none: the connection is lost
```

## Limits, exceptions, and real-world cases

- **Signal-to-noise ratio is a poor predictor of the best MCS.** Bicket measured a real network in a building and found that the SNR reported by the card barely helps predict the loss rate. Above 30 dB almost every rate worked without loss. But at 10 dB, delivery at 1 Mbit/s ranged from 2% to 100% depending on the link (Bicket, 2005). Echoes, interference and the type of receiver change the relationship. That is why practical algorithms measure outcomes instead of trusting an SNR table.
- **A slower MCS is not always more reliable.** In the same measurements, some links worked at 1 Mbit/s but not at 6 Mbit/s, and others the other way round (Bicket, 2005).
- **Collisions fool the algorithm.** If two devices that cannot hear each other transmit at once, the frame is lost even though the signal is good. An algorithm that only looks at failures lowers the rate. Each frame then holds the channel longer, there are more collisions and things get worse. In an experiment with a hidden access point, ARF, AARF and SampleRate fell to 1 Mbit/s and achieved between 0.56 and 0.65 Mbit/s; a fixed 11 Mbit/s rate achieved 1.46 Mbit/s (Wong *et al.*, 2006). Their algorithm, RRAA, turns on RTS/CTS selectively to separate collision losses from channel losses.
- **The channel changes faster than the statistics.** Moving half a wavelength, about 6 cm at 2.4 GHz, can sink the signal by 20 or 30 dB, as explained in [article 00·03](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md). A 50 ms statistic smooths over those dips. It is the retry ladder that saves the frame in the moment.
- **Many chips do not use Minstrel.** When the chip carries its own rate control in firmware, the operating system does not decide. Those algorithms are not usually published, so this article describes the public ones.
- **Not every frame is adapted.** Broadcast frames, such as beacons, go to many receivers at once and nobody acknowledges them. They are sent at one of the basic rates the network advertises, usually one of the lowest (IEEE 802.11-2024).

## Practical consequences

- **WiFi slows down before it cuts out.** As you move away, the algorithm steps down through the MCS. Between the fastest and the slowest MCS there are about 23 dB of margin in 20 MHz. In free space, 23 dB is equivalent to multiplying the distance by about 14; with walls, much less ([article 00·01](../00_Foundations/01-WhyHigherFrequenciesReachLess.md)).
- **The "link speed" the system shows is a snapshot.** It is usually the last MCS used or the preferred one at that moment. It changes from one second to the next and is not the real throughput, which is always lower because of the fixed cost of each frame and the shared turn-taking.
- **A distant device slows down the others.** If a client can only use MCS 0, each of its frames holds the channel up to 12 times longer than one at MCS 8. The others cannot use that time, as explained in [article 01·01](01-HowWiFiDevicesTakeTurnsToTransmit.md).
- **Uplink and downlink can run at different rates.** The router and the phone each choose on their own side. If the router transmits with more power than the phone, the downlink can use a higher MCS than the uplink.
- **For designers:** sampling has a cost. Every test frame at a bad MCS wastes airtime. Sampling too little means the algorithm is slow to discover that the channel has improved.

## Frequently asked questions

### Is this the same as TCP congestion control?

No. TCP decides how much data to send without overloading the whole path to the server, as described in [How does TCP know how fast it can send without overloading the network?](../04_DataTransfer/02-HowTCPDecidesHowFastToSend.md). Rate adaptation decides how to code each frame over a single radio hop. Both use confirmations as their clue, but they work at different layers and on different timescales.

### Why doesn't WiFi ask the receiver how well the signal arrives, as the cellular network does?

In the cellular network, the base station hands out every turn and needs to know how each phone receives in order to schedule. In WiFi each device competes for the channel on its own, and there is no central scheduler in classic channel access. Also, measured power or SNR is a poor predictor of which MCS will work. Counting acknowledgements measures directly what matters: whether the frame arrived.

### Does losing frames mean the chosen rate is bad?

Not necessarily. If the fast MCS loses a few frames but each one takes much less time, it delivers more data per second than a slow MCS with no loss. Lost frames are resent straight away at the link layer, so TCP and the application barely notice them.

## Sources

- IEEE. *IEEE Std 802.11-2024: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Defines the MCS, acknowledgements, *Block Ack* and basic rates. <https://standards.ieee.org/standard/802_11-2024.html>
- MathWorks. *802.11ac Receiver Minimum Input Sensitivity Test*. Reproduces the minimum sensitivity values in Table 21-25 of IEEE 802.11-2020 (clause 21.3.18.1). <https://www.mathworks.com/help/wlan/ug/802-11ac-receiver-minimum-input-sensitivity-test.html>
- A. Kamerman, L. Monteban. "WaveLAN-II: A High-performance Wireless LAN for the Unlicensed Band". *Bell Labs Technical Journal*, pp. 118-133, Summer 1997. Cited and described in Lacage *et al.*, 2004.
- M. Lacage, M. H. Manshaei, T. Turletti. "IEEE 802.11 Rate Adaptation: A Practical Approach". *ACM MSWiM '04*, Venice, 2004. <https://cs.uwaterloo.ca/~brecht/courses/856-802.11-Network-Performance-2014/readings/rate-adaptation/aarf.pdf>
- J. Bicket. *Bit-rate Selection in Wireless Networks*. Master's thesis, MIT, 2005. <https://dspace.mit.edu/handle/1721.1/34116>
- S. H. Y. Wong, H. Yang, S. Lu, V. Bharghavan. "Robust Rate Adaptation for 802.11 Wireless Networks". *ACM MobiCom '06*, Los Angeles, 2006. <https://www.cs.princeton.edu/courses/archive/spring21/cos563/papers/rraa.pdf>
- Linux kernel, mac80211 subsystem. Minstrel-HT source code: `net/mac80211/rc80211_minstrel_ht.c` and `rc80211_minstrel_ht.h`. <https://android-kvm.googlesource.com/linux/+/refs/heads/master/net/mac80211/rc80211_minstrel_ht.c>
