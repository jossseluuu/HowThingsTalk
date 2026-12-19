---
title: "How does a WiFi router focus its signal on your phone when its antennas don't move?"
section: "01_WiFiNetworks"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "A WiFi router with several antennas can send the same signal from all of them at once, with a small phase offset and a different power on each, so the copies add up in phase right where your phone is. To know which offsets to use, the router first sends a sounding packet with no data. The phone measures how the signal arrived from each antenna and sends back a compressed summary of that measurement. This is called beamforming. The measurement goes stale as soon as the phone or its surroundings move a few centimetres, so sounding is repeated every few tens of milliseconds."
prerequisites:
  - "Why signal changes when you move a phone a few centimetres: echoes and fading (article 00·03)"
  - "What OFDM subcarriers are (article 00·05)"
  - "What an MCS is and how WiFi picks its rate (article 01·04)"
  - "What the decibel and dBm are (glossary)"
translation: "../../ES/01_RedesWiFi/05-ComoConcentraElRouterWiFiSuSenalEnTuMovil.md"
---

# How does a WiFi router focus its signal on your phone when its antennas don't move?

## Question and framing

Many WiFi routers advertise *beamforming*. The word suggests a spotlight turning towards you. But the router's antennas are fixed, and often hidden inside the case. So how can the router concentrate its signal on your phone rather than on your neighbour's? And how does it know where you are?

This article explains explicit beamforming in IEEE 802.11ac (WiFi 5) and 802.11ax (WiFi 6): what the router does with its antennas, how the phone reports what it measured, and why that information expires so quickly.

- **Depth:** intermediate. Matrices appear, but you don't need to work with them. There are figures in decibels, microseconds and bytes.
- **Prerequisites:** it helps to know why signal changes a lot when you move a few centimetres, covered in [Why does signal strength change so much when you move a phone a few centimetres?](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md), and what subcarriers are, covered in [Why do WiFi and 5G split their signal into many narrow subcarriers?](../00_Foundations/05-WhyWiFiAnd5GSplitTheirSignalIntoSubcarriers.md). The link between signal and speed is in [How does WiFi decide how fast to send each frame?](04-HowWiFiPicksItsTransmitRate.md).
- **Out of scope:** sending to several phones at once with the same antennas (MU-MIMO) beyond a mention, sharing subcarriers between users (OFDMA), sector beamforming in 60 GHz WiFi (802.11ad/ay), which works differently, and comparisons between specific routers.

## Short answer

The router doesn't aim anything: it sends the same signal from all its antennas with offsets calculated so the copies add up at the exact spot where your phone is, and those offsets come from a measurement the phone itself sends back.

### 60-second summary

A radio wave leaving two antennas at once reaches every point in space as two copies. If they arrive in phase, they add. If they arrive out of phase, they cancel. With a single antenna, the router controls none of that. With four, it can choose: it delays the signal slightly on some antennas and advances it on others, so that all the copies line up at your phone.

The problem is that the router doesn't know which offsets are needed. The answer depends on the walls, the furniture and how you hold the phone. So it asks. It sends an announcement and, 16 µs later, a sounding packet with no data (NDP). That packet carries known sequences that let the phone measure how the signal arrives from each antenna, subcarrier by subcarrier. The phone summarises the measurement as a few angles per subcarrier and sends them back. From those, the router computes the weights for each antenna and applies them to the following packets.

The ideal gain grows with the number of antennas: about 3 dB every time they double. In a MathWorks simulation with 4 antennas on the router and 2 on the phone, the received power of the main stream went from 0.73 to 2.08 W in the simulation's units: about 4.5 dB more, by our own calculation from its figures.

The measurement expires quickly. If the phone moves a few centimetres, the echoes change and the offsets stop working. That is why sounding is repeated, and every sounding costs airtime.

## Mental model

Picture four fixed loudspeakers in a very echoey hall. You want one person in a particular seat to hear the music as loud as possible. You can't turn the speakers. What you can do is delay the music by a few milliseconds in each one. Get it right and the waves from all four reach that seat together, echoes included, and reinforce each other. To get it right, you play a test beep from each speaker and ask the person to tell you how each one arrived. With that answer you set the delays.

The speakers are the router's antennas. The test beep is the sounding packet. The person's answer is the report the phone sends back.

**Where the analogy breaks.** With sound there is one setting for the whole piece of music. In WiFi the signal is split into hundreds of subcarriers, and each has its own offsets, because echoes affect each frequency differently. The router computes one set of weights per subcarrier or per group of subcarriers. Also, there is no cone-shaped "beam" pointing in a direction. In a home, most of the signal arrives by reflection. What forms is an interference pattern with a peak at the exact spot of your antenna. A few centimetres away, the reinforcement can vanish.

## Technical mechanism

### 1. What happens in the system

In explicit beamforming, the transmitter is called the *beamformer* (usually the router) and the receiver the *beamformee* (usually the phone). The 802.11ac sequence is as follows (Cisco, 2012; iFOR, 2022):

1. **Announcement (NDPA).** The router sends a *Null Data Packet Announcement* frame. It carries the address of the phone or phones that should measure and the kind of report requested.
2. **Sounding (NDP).** One SIFS later, 16 µs, the router sends a packet with no data. It carries only the preamble. That includes training fields (VHT-LTF in 802.11ac, HE-LTF in 802.11ax) sent from each antenna with a known pattern.
3. **Measurement.** The phone compares what it receives with what it knows was sent. For each subcarrier, it obtains how the signal from each router antenna reached each of its own antennas: amplitude and phase. This is the channel matrix **H**.
4. **Compression.** The phone does not send back the whole of **H**. From it, the phone computes the matrix **V**, which says which combination of antennas is best to use, and describes it with a few quantised angles.
5. **Report.** One SIFS after the NDP, the phone replies with a *Compressed Beamforming* frame. It contains the angles and the average signal-to-noise ratio of each stream. If the announcement named several phones, the router asks the others for their reports one at a time with a poll frame.
6. **Use.** The router turns the angles back into a matrix and applies it as a *steering matrix* to every subcarrier of the following data packets.
7. **Repeat.** When the measurement gets old, the router goes back to step 1.

In 802.11ax the procedure is the same for one phone. For several, the router can request all the reports at once with a *trigger* frame, and the phones reply in parallel (iFOR, 2022).

### 2. What each component does

**The antennas and their weights.** Each router antenna sends the same signal multiplied by a different complex number: an amplitude factor and a phase rotation. That number is called a weight. With 4 antennas and one subcarrier there are 4 weights. If the weights exactly cancel the phase shifts that the radio path introduces on the way to the phone, the four copies arrive in phase and add up. No antenna moves; it all happens in digital processing before the converter.

**Array gain.** Adding copies in phase increases the useful power without increasing the total transmitted power. Tse and Viswanath call this a power gain, or array gain, and put it at 3 dB each time the number of antennas doubles (Tse and Viswanath, 2005, section 3.3.1, for combining at the receiver; with the channel known at the transmitter, the arithmetic is the same). With 4 antennas, the ideal limit against a single one is about 6 dB. In free space, 6 dB is the same as doubling the distance, as [article 00·01](../00_Foundations/01-WhyHigherFrequenciesReachLess.md) explains. In practice the gain is smaller, because the measurement is never perfect.

**The V matrix and streams.** If the phone has several antennas, the router can send several data streams at once (MIMO). The phone decomposes **H** with the singular value decomposition, a standard linear-algebra operation. The result splits the channel into independent "paths" ranked from strongest to weakest. The first columns of **V** say which weights to feed the antennas with to use those paths (MathWorks, *802.11ac Transmit Beamforming*). That is why, in the MathWorks simulation, the first stream gains a lot and the second almost nothing: the channel's second path is weaker.

**Compression with angles.** **V** has a handy property: its columns are perpendicular to each other and have length 1. A matrix like that can be described with angles alone, using Givens rotations. The standard defines two kinds of angle, φ and ψ. The number of angles per subcarrier is Nc × (2Nr − Nc − 1), where Nr is the number of router antennas and Nc the number of streams (iFOR, 2022). With 4 antennas and 1 stream that is 6 angles. With 4 antennas and 2 streams, 10.

**Quantisation.** Each angle is sent with a few bits. For a single user, 802.11ax allows two resolutions: 4 bits for φ and 2 for ψ, or 6 bits for φ and 4 for ψ (MathWorks, *802.11ax Compressed Beamforming*, citing table 9-29a of IEEE 802.11ax-2021). For MU-MIMO the report carries more detail (Cisco, 2012), because there a phase error lets interference through to the other user.

**Subcarrier grouping.** Neighbouring subcarriers see similar channels. The phone can report only one in every Ng and the router interpolates the rest. 802.11 provides for Ng = 1, 2, 4 and 16; 802.11ax uses 4 or 16 (iFOR, 2022; MathWorks, citing clause 9.4.1.65 of IEEE 802.11ax-2021).

**Capabilities.** Sounding is optional in the standard (Cisco, 2012). Each device advertises in its capabilities field (VHT Capabilities in IEEE 802.11-2020) whether it can act as a *beamformer*, a *beamformee* or both. If the phone can't answer a sounding, the router gets no report and can't use this method with it.

### 3. Key parameters

| Parameter | Value | Source |
|---|---|---|
| Gap between NDPA, NDP and report | SIFS = 16 µs | iFOR, 2022 |
| NDPA duration (paper's model) | 28 µs | iFOR, 2022 |
| Time to sound one single-antenna client at 80 MHz | about 250 µs | Cisco, 2012 |
| Report size, 4-antenna router | 180 to 1800 bytes, depending on client antennas and compression | Cisco, 2012 |
| Bits per angle (φ, ψ), single user | (4, 2) or (6, 4) | IEEE 802.11ax-2021, via MathWorks |
| Subcarrier grouping in 802.11ax | Ng = 4 or 16 | IEEE 802.11ax-2021, via MathWorks |
| Ideal array gain | about 3 dB per doubling of antennas | Tse and Viswanath, 2005 |
| Sounding interval that maximises throughput (MU-MIMO, lab) | 10–20 ms with people moving; 50–100 ms in a still environment | Ma *et al.*, 2017 |

**A size calculation.** Case: 4-antenna router, phone with 2 streams, resolution (6, 4) and an 80 MHz channel. That is 10 angles per subcarrier: 5 of type φ at 6 bits and 5 of type ψ at 4 bits, 50 bits in total. With Ng = 4 and about 60 reported subcarriers, that comes to about 3000 bits, close to 380 bytes. Without grouping, with about 250, roughly 1500 bytes. This is our own order-of-magnitude calculation, and it fits the range Cisco gives.

**The cost in time.** Cisco estimates that the 250 µs of one sounding could have carried about 13,000 more bytes at 433 Mbit/s. If a sounding is repeated every 10 ms, it takes on the order of 2.5% of the airtime for a single phone. This is our own calculation; the real cost depends on the number of phones, their antennas and the channel width.

### 4. Diagram or flow

```text
 Router (4 antennas)                                   Phone (2 antennas)
        │                                                      │
        │── NDPA: "phone X, measure and reply" ───────────────→│
        │                    16 µs (SIFS)                      │
        │── NDP: preamble only, LTF fields per antenna ───────→│  measures H
        │                    16 µs (SIFS)                      │  per subcarrier
        │←───── Compressed Beamforming: angles φ, ψ + SNR ─────│  computes V
        │                                                      │  and compresses it
 rebuilds V,                                                   │
 weights per subcarrier                                        │
        │== weighted data: the copies add up at the phone ====→│
        │== weighted data ====================================→│
        │          … tens of milliseconds later …              │
        │── NDPA ─────────────────────────────────────────────→│  (new sounding)
```

```text
 No weights (all antennas the same)        With calculated weights
   antenna 1 ──┐                             antenna 1 ·w1 ──┐
   antenna 2 ──┼── echoes ──→ copies with    antenna 2 ·w2 ──┼── echoes ──→ copies
   antenna 3 ──┤          random phases:     antenna 3 ·w3 ──┤          in phase:
   antenna 4 ──┘          sometimes cancel   antenna 4 ·w4 ──┘          they add
```

## Limits, exceptions, and real-world cases

- **The measurement expires.** Moving the phone half a wavelength, about 3 cm at 5 GHz, is enough to change the echo pattern noticeably, as [article 00·03](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md) explains. A person crossing the room changes it too. In the lab experiments of Ma *et al.*, with people moving, MU-MIMO signal quality dropped much faster than in a still environment. The sounding interval that gave the most throughput was 10 to 20 ms with movement and 50 to 100 ms without.
- **More sounding is not always better.** Each sounding occupies the channel without carrying data. A router that sounds too often loses what it gains. One that sounds too rarely uses stale weights, which can be worse than none. How often each commercial router sounds is not public (unverified).
- **The gain depends on the phone.** With a single-antenna phone and one stream, the router can put all the gain into that stream. With two streams, the power is shared and the second stream may gain little, as in the MathWorks simulation.
- **802.11n never worked across brands.** 802.11n (WiFi 4) defined several incompatible forms of client-assisted beamforming. According to Cisco, the industry did not adopt any of them. 802.11ac kept just one, NDP sounding with a compressed report, which is the one this article describes. 802.11ac sounding is not compatible with 802.11n sounding (Cisco, 2012).
- **Implicit beamforming.** A router can try to estimate the channel from the frames the phone sends it, without asking for anything. It relies on the outbound and return channels being similar. But each radio chain adds its own phase offsets, which would need calibrating. 802.11ac did not standardise this method, and the versions that exist are vendor-specific (Cisco, 2012).
- **The report is not encrypted.** Report frames travel unencrypted. Anyone nearby can read the angles. A 2026 preprint, not yet peer reviewed, uses them to detect people's movement (arXiv 2611.16185). The report describes the radio channel, not the content of your data.
- **It doesn't work for broadcast frames.** Beacons and other frames addressed to everyone can't carry weights meant for a single receiver.

## Practical consequences

- **The antennas don't need to "aim".** Turning a router's external antennas changes their polarisation and individual pattern, but that is not what beamforming does. That part is done by digital processing.
- **More useful signal, more speed.** A few extra decibels at the receiver let the algorithm from [article 01·04](04-HowWiFiPicksItsTransmitRate.md) move up an MCS. The effect shows more at the edge of coverage than next to the router.
- **It works better with devices that stay put.** A laptop on a desk gets more out of a sounding than a phone you carry around the house, because its weights stay valid for longer.
- **It is the basis of MU-MIMO.** To send to two phones at once with the same antennas, the router needs to know each one's channel very precisely. That lets it boost the signal at one and null it at the other. No sounding, no MU-MIMO (Cisco, 2012).
- **For designers:** the trade-off is between a fresh measurement and airtime. Grouping subcarriers and quantising with fewer bits make the report cheaper, at the cost of less exact weights.

## Frequently asked questions

### Is this the same as MIMO?

Not exactly. MIMO means using several antennas at both ends to send several streams at once. Beamforming is one way of feeding those antennas, with weights calculated from the channel. You can beamform with a single stream, and you can do MIMO without beamforming, for example by spreading the signal across the antennas without knowing the channel.

### Does the router know which direction I'm in?

It doesn't need to and, in general, it doesn't. What it knows is a matrix of complex numbers per subcarrier. In a home, that matrix mixes the direct path with many bounces. The signal peak falls where your antenna is, but there needn't be a cone pointing at you.

### Is it like what a 5G antenna does?

The principle is the same: several antennas with different weights. What changes is how the channel is measured and reported. Mobile networks have their own reference signals and reports, defined by 3GPP, and at millimetre-wave frequencies they use beam sweeps. This article is limited to WiFi.

## Sources

- IEEE. *IEEE Std 802.11ax-2021: Enhancements for High-Efficiency WLAN*. Defines HE sounding, angle quantisation (table 9-29a) and subcarrier grouping (clause 9.4.1.65). <https://standards.ieee.org/standard/802_11ax-2021/>
- IEEE. *IEEE Std 802.11-2020: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Includes 802.11ac VHT sounding and the *Compressed Beamforming* report. <https://standards.ieee.org/ieee/802.11/7028/>
- Cisco. *802.11ac: The Fifth Generation of Wi-Fi*. Technical white paper, August 2012, sections 2.3.3 and 2.3.9 and appendix. Copy consulted: <https://dmdc.unimap.edu.my/images/pdf/802.11ac-Cisco-White-Paper.pdf>
- MathWorks. *802.11ac Transmit Beamforming*. 4×2 simulation at 20 MHz with a TGac Model-B channel: per-stream power and EVM with and without beamforming. <https://www.mathworks.com/help/wlan/ug/802-11ac-transmit-beamforming.html>
- MathWorks. *802.11ax Compressed Beamforming Packet Error Rate Simulation*. Angle resolutions and subcarrier grouping in 802.11ax. <https://www.mathworks.com/help/wlan/ug/802-11ax-compressed-beamforming-packet-error-rate-simulation.html>
- D. Tse, P. Viswanath. *Fundamentals of Wireless Communication*. Cambridge University Press, 2005. Chapter 3, section 3.3.1 (array gain). <https://web.stanford.edu/~dntse/Chapters_PDF/Fundamentals_Wireless_Communication_chapter3.pdf>
- X. Ma, Q. Gao, J. Wang, V. Marojevic, J. H. Reed. "Dynamic Sounding for Multi-User MIMO in Wireless LANs". 2017. <https://arxiv.org/abs/1812.01234>
- iFOR. "Intelligent Feedback Overhead Reduction (iFOR) in Wi-Fi 7 and Beyond". 2022. Sounding sequence, number of angles and timing parameters (table I). <https://arxiv.org/abs/2203.04493>
- "Enabling Versatile Human Sensing through Wi-Fi Beamforming Feedback". Preprint, 2026. Sounding steps and unencrypted transmission of the report. <https://arxiv.org/abs/2611.16185>
