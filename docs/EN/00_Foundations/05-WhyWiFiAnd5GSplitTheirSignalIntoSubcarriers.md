---
title: "Why do WiFi and 5G split their signal into many narrow subcarriers?"
section: "00_Foundations"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "In a wide channel, echoes of the signal arrive hundreds of nanoseconds late and smear each symbol into the next ones. WiFi and 5G avoid this with OFDM: they split the channel into tens or thousands of narrow subcarriers that transmit slowly and in parallel. The subcarriers overlap without disturbing each other because they are orthogonal, they are all generated at once with an FFT, and a cyclic prefix soaks up the echoes. The receiver then corrects the channel with a single multiplication per subcarrier."
prerequisites:
  - "Bandwidth, symbols and modulation (article 00·02)"
  - "Multipath and delay spread (article 00·03)"
translation: "../../ES/00_Fundamentos/05-PorQueWiFiY5GRepartenLaSenalEnSubportadoras.md"
---

# Why do WiFi and 5G split their signal into many narrow subcarriers?

## Question and framing

A 20 MHz WiFi channel could be used as one signal that changes value 20 million times a second. That is not how it is done. WiFi since 802.11a, 4G and 5G split the channel into many narrow signals, called subcarriers, that transmit at the same time. The technique is called OFDM, orthogonal frequency-division multiplexing. The question is why all that extra complexity pays off.

This article explains the problem OFDM solves and the three pieces that make it work: orthogonality, the fast Fourier transform (FFT) and the cyclic prefix. It uses the numbers from 802.11a, 802.11ax and 5G NR.

- **Depth:** intermediate. There are simple divisions with microseconds and kilohertz. You do not need to know how to compute a Fourier transform.
- **Prerequisites:** what bandwidth, a symbol and QAM modulation are, explained in [What decides how many bits per second a radio signal can carry?](02-WhatSetsTheSpeedOfARadioLink.md). What multipath and delay spread are, explained in [Why does signal strength change so much when you move a phone a few centimetres?](03-WhySignalChangesOverAFewCentimetres.md).
- **Out of scope:** how subcarriers are shared among users (OFDMA), MIMO, step-by-step synchronization and filtered OFDM variants.

## Short answer

Radio echoes last hundreds of nanoseconds and ruin short symbols; OFDM sends many long symbols in parallel, on narrow subcarriers that overlap without interfering, and protects each symbol with a margin that absorbs the echoes.

### 60-second summary

The signal reaches the receiver along several paths. The reflected copies arrive late: in a city, the typical spread of those delays is several hundred nanoseconds. If a symbol lasts 50 ns, as it would with a single 20 MHz carrier, each echo smears into many later symbols. Undoing that smear takes a complex equalizer.

OFDM changes the approach. Instead of one fast signal, it sends many slow ones at once. In 802.11a there are 48 data subcarriers, and each useful symbol lasts 3.2 µs. Next to that, an echo of a few hundred nanoseconds is small.

The subcarriers are spaced exactly the inverse of the symbol duration: 312.5 kHz in 802.11a, 15 or 30 kHz in 5G. With that spacing, their spectra overlap but do not get in each other's way. The transmitter generates them all at once with an inverse FFT, and the receiver separates them with an FFT.

Before each symbol, its tail is repeated: the cyclic prefix. As long as the echoes are shorter than that prefix, they do not step on the next symbol. Each subcarrier only sees its amplitude and phase changed, and the receiver fixes that with one multiplication.

## Mental model

Imagine reading a text aloud in a church with a lot of echo. If you speak fast, each syllable blends with the echo of the previous two and nobody understands a thing. The classic fix is to speak more slowly and leave a short pause between words. The echo dies out during the pause.

Speaking slowly cuts what you say per second. To win it back, you bring in a choir: many people read different parts of the text at the same time, each at a different pitch. Each reader is slow, but together they say as much as one fast speaker.

Each reader is a subcarrier. The pause between words is the cyclic prefix. Each reader's pitch is the frequency of their subcarrier.

**Where the analogy breaks down.** In a choir, voices with close pitches blur together, so they have to be well apart. In OFDM the subcarriers overlap in frequency and still do not mix, because their spacing is exact and the receiver measures over a precise interval. Also, the prefix is not silence. It is a copy of the end of the symbol, and that copy does something a pause cannot: it makes the echo of each subcarrier look like the same wave shifted, not a piece of something else.

## Technical mechanism

### 1. What happens in the system

An OFDM symbol goes through eight steps:

1. **The bits are encoded and spread.** An error-correcting code adds redundancy and an interleaver spreads the bits across subcarriers (see [How does a receiver fix bits that arrive wrong?](04-HowReceiversFixCorruptedBits.md)).
2. **Each group of bits becomes a QAM point.** In 802.11a, each data subcarrier carries 1, 2, 4 or 6 bits per symbol, with BPSK, QPSK, 16-QAM or 64-QAM (IEEE, document 99/727).
3. **Each subcarrier gets one point.** Some subcarriers carry known pilots and some are left empty.
4. **An inverse FFT builds the signal.** It turns the list of points, one per subcarrier, into a time waveform that contains all the subcarriers added together.
5. **The cyclic prefix is added.** The last samples of the symbol are copied and placed in front.
6. **The signal crosses the channel.** The direct copy and the echoes arrive, each with its own delay.
7. **The receiver discards the prefix and applies an FFT.** For each subcarrier, it gets back the point that was sent, multiplied by the channel response at that frequency.
8. **The receiver corrects each subcarrier.** It divides by the channel response it estimated from the pilots and training sequences. Then it decides which QAM point was sent and decodes.

### 2. What each component does

**The problem: intersymbol interference.** A symbol is the interval during which the signal holds a value that stands for some bits. With a single carrier, the symbol duration is on the order of the inverse of the bandwidth: about 50 ns in 20 MHz. Echoes are spread out in time. At 2 GHz, 3GPP TR 38.901 gives an r.m.s. delay spread of 39 ns for a typical indoor office and 363 ns for a typical urban macro cell, with 1148 ns in the long profile (Table 7.7.3-2). An echo 500 ns late on a 50 ns carrier blends with about 10 later symbols. The receiver would have to subtract that blend with a filter that adapts to the channel all the time.

**The subcarrier: a long, narrow symbol.** If the data is split across N subcarriers, each can run N times slower. Its symbol lasts N times longer, and the same echo takes up a small fraction of it. In frequency, each subcarrier is so narrow that the channel barely changes across it. The fading dips that [article 00·03](03-WhySignalChangesOverAFewCentimetres.md) describes inside a wide channel hit some subcarriers and not others. Each one sees a flat channel: just a gain and a phase rotation.

**Orthogonality: overlapping without interfering.** Older multichannel systems separated their channels with guard bands, which wasted spectrum. Chang (Bell Labs, patent filed in 1966) described how to shape the channels so that neighbours could overlap and still remain orthogonal, that is, separable without interference (US 3,488,445). In OFDM the condition is simple. If the receiver measures over a time T_u, two waves whose frequencies differ by an exact multiple of 1/T_u give zero when multiplied together and integrated over that interval. Each completes a whole number of cycles more than the other. That is why the subcarrier spacing is Δf = 1/T_u: 1/3.2 µs = 312.5 kHz in 802.11a and 1/66.7 µs = 15 kHz in 5G with numerology 0. Each subcarrier's spectrum peaks exactly where all the others are zero.

**The FFT: every subcarrier in one computation.** Building hundreds of separate oscillators and filters would be expensive. Weinstein and Ebert (Bell Labs, 1971) showed that the sum of orthogonal subcarriers is exactly an inverse discrete Fourier transform. They proposed a fully digital modem built around the FFT, the fast algorithm to compute it. The transmitter applies an N-point inverse FFT and the receiver a forward FFT. In 802.11a the FFT has 64 points and the sampling rate is 20 MHz, so 64 × 312.5 kHz = 20 MHz (Keysight). A direct 64-point transform needs 64² = 4096 complex multiplications; the FFT needs about (64/2)·log₂64 = 192. At 2048 points, the largest size in 802.11ax, the gap is 4.2 million versus about 11,000. According to the Eduard Rhein Foundation, fast and cheap FFT hardware took about another 20 years to arrive. Until then, OFDM was an elegant idea without mass use.

**The cyclic prefix: the margin against echoes.** The final stretch of each symbol is copied in front of it. In 802.11a that is 0.8 µs, the last 16 of the symbol's 64 samples of 50 ns each (IEEE 99/727; Keysight). The 802.11a presentation to the FCC justifies it as a guard interval "for ISI rejection". Filling the guard interval with a cyclic extension is usually credited to Peled and Ruiz (ICASSP 1980).

**Why a copy and not silence.** The receiver throws the prefix away and keeps the next 3.2 µs. If the latest echo arrives before the prefix ends, that window holds only samples of the current symbol, never of the previous one. And because the prefix copies the tail, each delayed echo still shows a continuous slice of the same periodic wave inside the window. Mathematically, the channel turns from a linear convolution into a circular one. The FFT turns a circular convolution into a product: the output on each subcarrier is the point that was sent multiplied by the channel response at that frequency (MathWorks shows this with a numerical example). Fixing it takes one complex multiplication per subcarrier, the so-called one-tap equalization.

**Pilots and training.** To divide by the channel response, the receiver has to know it. In 802.11a, every frame starts with a 16 µs preamble: two 8 µs training sequences, one short and one long (Keysight). The long one lets the receiver measure each subcarrier's response. During the data, 4 pilot subcarriers with known values let it track phase drift. The centre subcarrier is left empty, because leakage from the quadrature modulator would corrupt it (IEEE 99/727).

### 3. Key parameters

**Three numerologies.** T_u is the useful symbol and T_CP the cyclic prefix. Sources: IEEE 99/727 and Keysight for 802.11a; NI for 802.11ax; TS 38.211 for 5G NR (normal prefix, values computed from its formulas).

| System | Spacing Δf | T_u = 1/Δf | T_CP | Prefix cost T_CP/(T_u+T_CP) | Longest echo absorbed, as path difference |
|---|---|---|---|---|---|
| 802.11a/g (20 MHz) | 312.5 kHz | 3.2 µs | 0.8 µs | 20% | 240 m |
| 802.11ax | 78.125 kHz | 12.8 µs | 0.8 / 1.6 / 3.2 µs | 5.9% to 20% | 240 m to 960 m |
| 5G NR, 15 kHz | 15 kHz | 66.7 µs | 4.69 µs | 6.6% | 1.4 km |
| 5G NR, 30 kHz | 30 kHz | 33.3 µs | 2.34 µs | 6.6% | 700 m |

The last column is T_CP × 3 × 10⁸ m/s. It is the extra distance, compared with the direct path, of the longest echo the prefix can absorb.

**The prefix trade-off.** The prefix carries no new data. In 802.11a it eats 20% of the time. To make it weigh less, the useful symbol has to get longer, and that forces the subcarriers closer together. That is what 802.11ax did: subcarriers four times closer and symbols four times longer than in 802.11ac. NI presents this as better robustness in multipath and outdoors. The 3.2 µs prefix covers much longer echoes at the same relative cost as 802.11a's 0.8 µs.

**Checking with 802.11a.** 48 data subcarriers × 6 bits (64-QAM) × 3/4 (code rate) ÷ 4 µs per symbol = 54 Mbit/s. That is the standard's top rate (IEEE 99/727). With BPSK and rate 1/2 it gives 48 × 1 × 1/2 ÷ 4 µs = 6 Mbit/s, the lowest.

**The r.m.s. value is not the full echo length.** The r.m.s. delay spread is a weighted average. The latest echoes arrive well after it. That is why prefixes are sized with a generous margin over the 39 ns of an office or the 363 ns of an urban macro cell.

**Occupied bandwidth.** 802.11a uses 52 of the 64 FFT positions. The signal occupies 16.6 MHz within channels spaced 20 MHz apart (IEEE 99/727). The empty positions at the edges act as a guard band against neighbouring channels.

### 4. Diagram or flow

```text
TRANSMITTER
 bits ─► error-correcting code ─► interleaver ─► QAM ─► [X0 X1 X2 ... XN-1]  one point per subcarrier
                                                            │
                                                            ▼
                                                     inverse FFT (N points)
                                                            │
                                      useful symbol T_u  [ a b c ... x y z ]
                                                            │
                                            copy the tail  ▼
                                 [ x y z | a b c ... x y z ]   prefix T_CP + symbol T_u

CHANNEL
   direct   ──[CP|symbol n  ]──[CP|symbol n+1]──
   echo τ    ──[CP|symbol n  ]──[CP|symbol n+1]──   (τ < T_CP)
                ▲
                the echo of symbol n-1 ends inside the prefix

RECEIVER
   drop T_CP ─► FFT (N points) ─► Yk = Hk · Xk ─► Xk ≈ Yk / Hk ─► QAM ─► decoder
                                     ▲
                 Hk estimated from training and pilots (one coefficient per subcarrier)

FREQUENCY (orthogonal subcarriers, spaced Δf = 1/T_u)
     ╱╲  ╱╲  ╱╲  ╱╲
    ╱  ╲╱  ╲╱  ╲╱  ╲      each peak falls where all the others are zero
   ─┴───┴───┴───┴───┴─►  f
```

## Limits, exceptions, and real-world cases

- **Orthogonality is fragile in frequency.** It depends on the subcarriers sitting exactly where the receiver expects them. An oscillator frequency error, phase noise or the Doppler effect shifts them, and each one leaks into its neighbours. The survey by Sahin, Guvenc and Arslan lists strict synchronization requirements and sensitivity to frequency dispersion among OFDM's weaknesses. The prefix offers no protection against this.
- **That is why subcarriers cannot be made arbitrarily narrow.** A phone at 120 km/h on a 3.5 GHz carrier sees a maximum Doppler shift of about 390 Hz (v/λ, illustrative calculation). That is 1.3% of a 30 kHz spacing and 2.6% of a 15 kHz one. With 78.125 kHz, as in 802.11ax, the margin can be squeezed further because WiFi is almost always used at walking speed. 5G also defines spacings of 60, 120 kHz and more (TS 38.211, Table 4.2-1). The wider ones are usually said to suit high bands because oscillator phase noise grows with frequency; that rationale is unverified here against a primary source.
- **If the echo is longer than the prefix, the problem returns.** The part of the echo that sticks out lands in the next symbol. That is why 802.11ax offers three prefixes and why 5G NR has longer prefixes in its lower numerologies, meant for large cells.
- **Power peaks.** Adding many subcarriers with independent phases occasionally produces peaks far above the average power. The amplifier has to leave headroom so it does not clip them and distort the signal. The 5G uplink can use a DFT-spread variant that smooths those peaks (TS 38.300, clause 5.1; see [How does a cell tower share its capacity?](../02_CellularNetworks/01-HowACellTowerSharesItsCapacity.md)).
- **Sidelobes.** Each subcarrier, cut into a rectangular symbol, has a spectrum that decays slowly. Sahin, Guvenc and Arslan point to this as a source of out-of-band emission. Standards control it with empty subcarriers at the edges and spectral masks.
- **A subcarrier in a dip loses its data.** OFDM does not make fading dips disappear. It confines them to a few subcarriers. The real protection comes from the error-correcting code and the interleaver, which spread each piece of data across different subcarriers.

## Practical consequences

- **Home WiFi copes with reflections without a complex equalizer.** With a 0.8 µs prefix, any echo whose path is up to 240 m longer than the direct one is absorbed. Paths inside a home are much shorter.
- **5G can cover large cells and also go very fast.** Spacings of 15 or 30 kHz give prefixes of several microseconds for wide cells. Wider spacings give shorter symbols and slots for low latency. This is the "numerology" in the [article on how a tower shares its capacity](../02_CellularNetworks/01-HowACellTowerSharesItsCapacity.md).
- **Sharing the channel among users comes naturally.** Since each subcarrier is independent, the base station or access point can assign groups of subcarriers to different users in the same symbol. That is OFDMA, the basis of the 4G and 5G scheduler and of 802.11ax's resource sharing.
- **For the chip designer.** Almost all physical-layer processing comes down to FFTs and per-subcarrier multiplications. It scales well with bandwidth: a wider channel only asks for a bigger FFT.
- **The phone's amplifier is the delicate part.** It has to reproduce OFDM's peaks without distorting them. That is why the 5G uplink allows the DFT-spread variant, which is gentler on the amplifier.

## Frequently asked questions

### Is OFDM the same as OFDMA?

No. OFDM is the way the signal is built from orthogonal subcarriers. OFDMA is sharing those subcarriers among several users at the same time. 802.11a/g/n/ac use OFDM but do not share subcarriers among users. 802.11ax, 4G and 5G add OFDMA.

### Do more subcarriers mean more speed?

Not by themselves. With the same bandwidth, more subcarriers mean narrower subcarriers and longer symbols. The raw bits per second barely change. What improves is the share of time lost to the prefix. 802.11ax gains a little there, and gains more from denser modulations such as 1024-QAM.

### Is the cyclic prefix the same as timing advance?

No. The prefix absorbs the echoes of a single transmission. Timing advance makes signals from phones at different distances arrive aligned at the tower. They complement each other: if a distant phone did not transmit early, its delay would exceed the prefix.

### Wouldn't a single carrier with a good equalizer be enough?

It is possible, and it has been done. But the filter that undoes the echoes has to span their whole duration, measured in symbols. If the channel gets wider, symbols get shorter and the same echo spans more of them: the equalizer grows with bandwidth. In OFDM, a wider channel just adds subcarriers, each with its own multiplication, and the FFT grows much more slowly.

## Sources

- R. W. Chang. *Orthogonal frequency multiplex data transmission system*. US Patent 3,488,445, filed 1966-11-14, granted 1970-01-06. Bell Telephone Laboratories. <https://patents.google.com/patent/US3488445A>
- S. B. Weinstein, P. M. Ebert. "Data Transmission by Frequency-Division Multiplexing Using the Discrete Fourier Transform". *IEEE Transactions on Communication Technology*, vol. 19, no. 5, pp. 628-634, October 1971. <https://doi.org/10.1109/TCOM.1971.1090705>
- Eduard Rhein Foundation. *OFDM: A vision that became reality* (2006 Basic Research Award to S. B. Weinstein). <https://www.eduard-rhein-stiftung.de/en/?p=1711>
- A. Peled, A. Ruiz. "Frequency domain data transmission using reduced computational complexity algorithms". *IEEE ICASSP '80*, pp. 964-967, 1980. <https://doi.org/10.1109/ICASSP.1980.1171076>
- IEEE 802.11. *Introduction of 802.11a PHY to FCC* (document 99/727). 1999. <https://www.ieee802.org/11/Documents/DocumentArchives/1999_docs/90727A-Intro%20of%2080211a%20PHY%20to%20FCC.pdf>
- Keysight Technologies. *802.11 OFDM Overview*, 89600 VSA help. <https://helpfiles.keysight.com/csg/89600b/webhelp/Subsystems/wlan-ofdm/Content/ofdm_80211-overview.htm>
- NI. *Introduction to 802.11ax High-Efficiency Wireless*. <https://www.ni.com/en/solutions/semiconductor/wireless-connectivity-test/introduction-to-802-11ax-high-efficiency-wireless.html>
- ETSI / 3GPP. *TS 38.211: NR; Physical channels and modulation* (V17.8.0, Rel-17). Table 4.2-1 and clause 5.3.1. <https://etsi.org/deliver/etsi_TS/138200_138299/138211/17.08.00_60/ts_138211v170800p.pdf>
- 3GPP. *TS 38.300: NR; NR and NG-RAN Overall description; Stage-2* (V18.11.0, Rel-18). Clause 5.1. <https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-18/38_series/38300-ib0.pdf>
- ETSI / 3GPP. *TR 38.901: Study on channel model for frequencies from 0.5 to 100 GHz* (V16.1.0, 2020-11). Tables 7.7.3-1 and 7.7.3-2. <https://www.etsi.org/deliver/etsi_tr/138900_138999/138901/16.01.00_60/tr_138901v160100p.pdf>
- A. Sahin, I. Guvenc, H. Arslan. "A Survey on Multicarrier Communications: Prototype Filters, Lattice Structures, and Implementation Aspects". *IEEE Communications Surveys & Tutorials*, vol. 16, no. 3, 2014. Open version: <https://arxiv.org/abs/1212.3374>
- MathWorks. *Equalization, Convolution, and Cyclic Prefix Addition*. Communications Toolbox documentation. <https://www.mathworks.com/help/comm/gs/equalization-convolution-and-cyclic-prefix-addition.html>
