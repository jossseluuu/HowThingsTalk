---
title: "How does a phone measure the distance to another device to within centimetres using UWB?"
section: "05_Positioning"
language: "en"
status: "published"
order: 6
depth: "intermediate"
summary: "With UWB, a phone does not guess distance from signal strength: it times how long a radio pulse takes to go and come back. Light travels 30 cm in a nanosecond, so the timing must be accurate to tens of picoseconds. Three things make that possible: a signal about 500 MHz wide, a message exchange that cancels the clock offset, and an encrypted sequence that stops anyone faking the arrival time."
prerequisites:
  - "How GPS computes a position from the signal's travel time (article 05·01)"
  - "Why signal changes over a few centimetres: multipath (article 00·03)"
  - "How a quartz crystal keeps time, and what ppm means (article 00·07)"
translation: "../../ES/05_Geolocalizacion/06-ComoMideElMovilLaDistanciaConUWB.md"
---

# How does a phone measure the distance to another device to within centimetres using UWB?

## Question and framing

Some phones tell you your key fob is "1.2 m away, to your left". Others unlock the car as you walk up to it, but not when you pass on the other side of the street. Behind these features there is usually ultra-wideband radio (UWB). The question is how the phone measures that distance with an error of a few centimetres, when Bluetooth can only estimate it roughly.

The article explains UWB ranging as defined by the IEEE 802.15.4z standard. It covers time of flight, the two-way message exchange, the clock problem and the direction of arrival. It does not cover how a finding network locates lost items, or how apps are set up. Nor does it describe how to attack these systems: the boundary is in the [style guide](../../../guides/StyleGuide.md).

It helps to have read how GPS turns travel times into distances ([article 05·01](01-HowGPSComputesYourPosition.md)). The article on multipath ([article 00·03](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md)) and the one on quartz crystals ([article 00·07](../00_Foundations/07-HowAQuartzCrystalKeepsDevicesOnTime.md)) also help. The depth is intermediate. Our own calculations are marked "calculated".

## Short answer

The phone sends a very short radio pulse, the other device answers, and the distance comes from timing the trip with clocks that correct each other; the signal's width, about 500 MHz, is what lets it mark the arrival instant to within picoseconds.

### 60-second summary

Light travels about 30 cm in a nanosecond. If a device knows how long its signal takes to reach the other one, it knows how far away it is. To be right to within 10 cm, that time must be measured with an error of about 330 picoseconds (calculated).

A narrow signal, like Bluetooth's, has no sharp edges in time. UWB uses channels 499.2 MHz wide, with pulses of about 2 ns. Such a short pulse has a sharp leading edge, and the receiver locates it much more finely than its duration.

The two devices do not share a clock. So one sends a message, the other replies, and each records its own times. With two exchanges, the rate errors of the two crystals cancel almost entirely.

So that nobody can make you seem closer, the part being timed is a pseudo-random sequence generated with AES-128. Only the devices sharing the key know it.

On real phones, one study measured mean errors below 20 cm. With several antennas, the phase difference between them also gives the direction.

## Mental model

Imagine shouting at a wall and timing the echo. You know sound travels at about 340 m/s. If the echo takes 0.2 s, the wall is 34 m away: the sound covered 68 m out and back.

UWB does the same, with two differences. The wall is another device that answers on purpose. And the wave is a radio wave, about 880,000 times faster than sound (calculated).

The analogy breaks in two places. First, the wall returns the echo instantly, but the other device takes time to answer: it has to receive, process and transmit. That wait lasts hundreds of microseconds, thousands of times longer than the trip itself, and it must be subtracted exactly. Second, an echo has only one stopwatch. Here there are two, one in each device, and neither runs at exactly the same rate as the other.

## Technical mechanism

### 1. What happens in the system

A typical measurement between a phone and a tag follows these steps:

1. **Setup over another channel.** Before using UWB, the two devices find each other over Bluetooth Low Energy or another channel. There they agree on the session parameters: addresses, channel, who starts, and a session key. Android's documentation calls this an out-of-band exchange and leaves its implementation to each app.
2. **Roles.** One device is the controller, which starts the messages. The other is the controlee, which answers.
3. **First message.** The controller sends a UWB frame and records the exact instant it leaves its antenna.
4. **Reply.** The controlee records when it arrived, waits, and replies. It also records when its reply leaves.
5. **Second exchange.** In the double-sided variant, the controller sends another message and the controlee records its arrival.
6. **Calculation.** With the four or six timestamps, one of the two computes the time of flight. The distance is that time multiplied by the speed of light.
7. **Direction, if there are several antennas.** The receiver compares the phase of the signal at each antenna and computes the angle.

The cycle repeats several times a second. In the tests of a TU Darmstadt study, ten measurements took less than 2 s.

### 2. What each component does

**The wide signal.** A UWB channel occupies 499.2 MHz. Channel 5 is centred on 6489.6 MHz and channel 9 on 7987.2 MHz. Each chip of the signal lasts 1/499.2 µs, about 2 ns. As a general rule, how finely an arrival instant can be marked improves with bandwidth. A Bluetooth LE channel is 2 MHz wide ([article 03·01](../03_ShortRangeRadio/01-HowBluetoothSharesTheBandWithWiFi.md)). It is about 250 times narrower (calculated), and its signal has no such sharp edge.

**The frame.** A UWB frame begins with a synchronisation preamble (SYNC). It is a known sequence that repeats. Next comes a delimiter (SFD), which marks where the preamble ends. After that may come the encrypted sequence (STS), the physical header (PHR) and the data. The instant being timed is a reference point in the frame called the RMARKER.

**The channel response and the first path.** The signal arrives along many paths: a direct one and several reflections off walls and furniture. The receiver correlates the received preamble with the one it expects. The preamble code has perfect periodic autocorrelation. Because of that, the result is directly the channel response: a list of echoes with their delay and strength. The receiver does not look for the strongest echo, but for the first. The first is the shortest path, and it is the one that matches the real distance.

**The clocks.** Each device keeps time with its own quartz crystal. The standard allows an offset of ±20 ppm. The Qorvo DW3000 chip, for example, uses a 38.4 MHz crystal with that tolerance. Between two devices, the relative offset can reach 40 ppm.

**The encrypted sequence (STS).** The preamble is a known, repeating sequence. If timing relied on it alone, a third party could predict what comes next and send an early copy. That would make the other device seem closer. The 802.15.4z amendment added the STS to close that door. It is a ±1 sequence generated with AES-128 in counter mode from a 128-bit session key. The receiver compares the received STS with its own. It only accepts the timestamp if they match. Android asks for a 16-byte key for provisioned STS, the variant in which the key arrives over the earlier secure channel.

**The antennas for direction.** With two antennas a distance d apart, a signal arriving at angle θ travels d·sin θ further to one of them. That difference shows up as a phase shift of 2π·d·sin θ/λ. The wavelength λ is about 4.6 cm on channel 5 and 3.8 cm on channel 9 (calculated). To keep the phase shift unambiguous, the antennas are at most half a wavelength apart: about 2.3 cm on channel 5 (calculated).

### 3. Key parameters

**Time and distance.** Light travels 29.98 cm per nanosecond. One centimetre is about 33 ps. At 10 m, the one-way trip takes about 33 ns (calculated).

**Single-sided two-way ranging (SS-TWR).** The controller measures the total time between its send and the reply. The controlee measures its waiting time. The time of flight is half the difference. The problem is the clock. If the controlee's clock is off, its waiting time is measured wrongly, and that error passes straight into the result. The bias is half the relative offset times the waiting time. With 20 ppm and a 0.35 ms wait, the bias is 3.5 ns: about 1.05 m of error (calculated with the formula of Shalaby and colleagues).

**Double-sided two-way ranging (DS-TWR).** A second exchange is added. Each device then measures two intervals, and the ratio between them reveals how far one clock drifts from the other. The calculation compensates for it. According to the analysis by Shalaby and colleagues, the mean error of this method is zero. In exchange, timestamp noise weighs a little more.

**One chip's accuracy.** The Qorvo DW3000 data sheet gives ±6 cm line-of-sight after calibration, and about ±15 cm without. Its standard deviation is 1.5 cm at −85 dBm with double-sided ranging. For the phase difference between antennas it gives ±10°, and it puts the angle of arrival at about ±5°.

**Accuracy measured on phones.** The study by Heinrich and colleagues compared three UWB phones and a reference chip. Root-mean-square errors were between 15 and 18 cm. The mean absolute error stayed below 20 cm.

**Power.** In the US, a handheld UWB device must emit within 3.1 to 10.6 GHz, with a limit of −41.3 dBm measured in each megahertz. Over 499.2 MHz, that adds up to about −14.3 dBm, about 37 µW (calculated). The FCC also requires the device to stop transmitting within 10 s if the receiver does not acknowledge.

**Chip consumption.** At 3.0 V, the DW3000 draws about 14 mA to transmit a frame and 16 mA to receive one on channel 5. In deep sleep it drops to 260 nA.

### 4. Diagram or flow

```text
Controller (A)                           Controlee (B)
     |                                          |
  t1 |---- frame 1 (SYNC·SFD·STS) ------------->| t2
     |                                          |   wait Rb = t3 − t2
  t4 |<--- frame 2 -----------------------------| t3
     |   round Ra = t4 − t1                     |
     |                                          |
  t5 |---- frame 3 ---------------------------->| t6
     |   wait Da = t5 − t4                      |   round Db = t6 − t3

SS-TWR:  flight ≈ (Ra − Rb) / 2         → carries the clock offset
DS-TWR:  combines Ra, Rb, Da and Db     → offset cancels to first order
Distance = flight × 299,792,458 m/s

Direction (with two antennas at the receiver):
  signal --->  antenna 1 ·
                          \ d ≤ λ/2 (≈ 2.3 cm on channel 5)
  signal --->  antenna 2 ·
  phase shift Δφ = 2π · d · sin θ / λ   → angle θ
```

## Limits, exceptions, and real-world cases

**The body and the phone's own casing block the signal.** In the TU Darmstadt study, the phone's own battery, board and display acted as a shield. The user's arm also affected the failures. At 5 m outdoors, measurements failed when the other device was behind the phone, between 90° and 270°. One phone failed at 37.8% of the positions in that test. At 0.5 m the effect was not visible.

**Without line of sight, the error goes towards longer distances.** If the direct path is heavily attenuated, the receiver may take a reflection as the first path. A reflection always travels further than the straight line. So the error tends to lengthen the distance, not shorten it.

**Direction is more fragile than distance.** It needs at least two antennas and the signal arriving from in front of the phone. Apple's documentation expects the session to deliver empty distance or direction when it cannot compute them. Android also offers estimates that combine UWB with the camera and motion sensors.

**The values the user sees are filtered.** The authors of the TU Darmstadt study used internal iPhone logs. The distances the system shows pass through a machine-learning model. How each manufacturer does this is not public.

**Calibration matters.** The delay of the antenna and circuits adds to every timestamp. The DW3000 goes from about ±15 cm to ±6 cm when calibrated. A badly calibrated device measures with a fixed error.

**Interoperability is not automatic.** The TU Darmstadt study could only range between phones of different brands in some cases. Android recommends that accessories comply with the FiRa consortium's MAC 1.3 specification.

**Rules vary by country.** The −41.3 dBm/MHz limit and the 3.1 to 10.6 GHz band are from the US FCC. The exact bands and conditions in other regions have not been verified for this article.

## Practical consequences

For the user, the difference from Bluetooth is one of kind. The strength of a Bluetooth signal changes with your hand, your pocket or a reflection, so it only says "near" or "far". UWB measures a time, and a time does not change because the signal arrives weaker. That is why it can say "1.2 m" and point with an arrow.

For a digital key, the STS is the important part. With a measurement based on signal strength, a repeater could make the car believe the key is close. With the STS, the timestamp only counts if the sequence matches the one generated by the shared key. Making the distance seem shorter than it is becomes much harder.

For the device designer, antenna placement rules. The antennas must be less than half a wavelength apart and face where the other device is expected. The user's body and the phone's own battery are the main obstacle.

In energy terms, UWB is cheap per measurement but not free. That is why systems use Bluetooth Low Energy to discover each other and only switch UWB on when precision is needed.

## Frequently asked questions

### Can't Bluetooth measure distance just as well?

Not with the same technique. The usual way to estimate distance with Bluetooth is received signal strength. That strength changes a lot with obstacles and reflections, as [article 00·03](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md) explains. Also, a Bluetooth LE channel is 2 MHz wide, about 250 times narrower than a UWB one. Its signal cannot mark the arrival instant as finely. The most recent Bluetooth versions add other distance-measurement techniques, which are not covered here.

### Is this the same as GPS?

The starting idea is the same: travel time multiplied by the speed of light. But GPS listens to satellites that already carry synchronised atomic clocks, and it only receives. UWB measures between two devices that do not share a clock, which is why it needs the two-way exchange.

### Does it need an internet connection?

No. The measurement happens over radio between the two devices. It only needs a prior channel, usually Bluetooth Low Energy, to agree on the session parameters and key.

### Can UWB give you a position on a map?

With a single device, no: it gives distance and direction relative to that device. With several fixed beacons at known positions, the receiver can combine several distances and compute its position, just as GPS combines several satellites.

## Sources

- [X. Luo, C. Kalkanli, H. Zhou, P. Zhan and M. Cohen (Apple), "Secure Ranging with IEEE 802.15.4z HRP UWB", arXiv:2312.03964 (2024)](https://arxiv.org/abs/2312.03964). Frame structure (SYNC, SFD, PHR, STS, RMARKER); 1/499.2 µs chip period; STS generated with AES-128 in counter mode and a 128-bit key; ±20 ppm clock offset; double-sided ranging.
- [I. Domuta, T. P. Palade, E. Puschita and A. Pastrav, "Timestamp Estimation in P802.15.4z Amendment", Sensors 20(18), 5422 (2020)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7571033/). Reason for the STS given attacks on the 2015 version; channel-response estimation by correlating with the perfect-autocorrelation preamble; timestamping on the STS; 499.2 MHz channel.
- [M. A. Shalaby, C. C. Cossette, J. R. Forbes and J. Le Ny, "Reducing Two-Way Ranging Variance by Signal-Timing Optimization", IEEE (2023), arXiv:2211.00538](https://arxiv.org/abs/2211.00538). Single- and double-sided ranging formulas; single-sided bias proportional to offset and waiting time; zero mean error for double-sided; offsets up to 40 ppm; 0.35 ms waits in the experiments.
- [A. Heinrich, S. Krollmann, F. Putz and M. Hollick (TU Darmstadt), "Smartphones with UWB: Evaluating the Accuracy and Reliability of UWB Ranging", arXiv:2303.11220 (2023)](https://arxiv.org/abs/2303.11220). Errors measured on three phones and a reference chip; effect of the body and orientation; failures at 37.8% of positions for one phone; channel 9; values filtered by machine learning.
- [Qorvo — DW3000 Data Sheet](https://www.mouser.com/datasheet/2/412/DW3000_Data_Sheet-3532945.pdf). Channels 5 (6489.6 MHz) and 9 (7987.2 MHz), 499.2 MHz wide; ±6 cm accuracy calibrated and ±15 cm uncalibrated; 1.5 cm standard deviation; phase difference ±10° and angle ±5°; 38.4 MHz, ±20 ppm crystal; current draw.
- [eCFR — 47 CFR Part 15, Subpart F (Ultra-Wideband Operation), §§ 15.503 and 15.519](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-A/part-15/subpart-F). UWB definition (500 MHz or 0.20 fractional bandwidth); handheld devices between 3100 and 10,600 MHz; −41.3 dBm EIRP in 1 MHz; 0 dBm peak in 50 MHz; transmission stops within 10 s without acknowledgement.
- [Android Developers — Ultra-wideband (UWB) communication](https://developer.android.com/develop/connectivity/uwb). Controller and controlee roles; out-of-band exchange over Bluetooth Low Energy; 16-byte session key; estimates combined with visual odometry; FiRa MAC 1.3 recommendation; 10 cm accuracy.
- [Apple Developer — NINearbyObject (Nearby Interaction)](https://developer.apple.com/documentation/nearbyinteraction/ninearbyobject). Distance in metres, direction vector and horizontal angle; empty values when they cannot be computed.
