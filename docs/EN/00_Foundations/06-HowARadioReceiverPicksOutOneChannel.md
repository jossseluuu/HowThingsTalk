---
title: "How does a radio receiver tune in a single channel among all the signals reaching its antenna?"
section: "00_Foundations"
language: "en"
status: "published"
order: 6
depth: "intermediate"
summary: "The antenna picks up every signal in its band at once, and a fixed filter cannot choose between channels a few megahertz apart. The receiver does not move the filter: it moves the spectrum. A mixer multiplies the signal by that of a local oscillator, which shifts the chosen channel to a fixed frequency where a simple, narrow filter isolates it. Tuning means changing that oscillator's frequency. Heterodyne receivers bring the channel to an intermediate frequency and must deal with the image frequency; today's phones bring it straight down to 0 Hz with two quadrature mixers and digitally correct the flaws that this introduces."
prerequisites:
  - "Decibels and dBm (glossary)"
  - "Bandwidth and signal-to-noise ratio (article 00·02)"
translation: "../../ES/00_Fundamentos/06-ComoAislaElReceptorUnSoloCanalDeRadio.md"
---

# How does a radio receiver tune in a single channel among all the signals reaching its antenna?

## Question and framing

A phone's antenna knows nothing about channels. It picks up its own base station, the neighbouring base stations, WiFi, FM radio and noise, all at once. They add up on the same wire as a single voltage. Even so, the receiver pulls a 10 MHz channel out of that mix and discards a neighbour that may arrive a thousand times stronger. The question is how.

This article explains the chain from the antenna to digital numbers: the band filter, the low-noise amplifier, the mixer, the local oscillator, the channel filter and the analog-to-digital converter. It compares the two main architectures, heterodyne and direct conversion, with figures from the 5G standard and from circuit-design papers.

- **Depth:** intermediate. There is one trigonometric identity and some decibel arithmetic. No circuit-design knowledge is needed.
- **Prerequisites:** what bandwidth and signal-to-noise ratio are, explained in [What decides how many bits per second a radio signal can carry?](02-WhatSetsTheSpeedOfARadioLink.md). What decibels and dBm are, in the [glossary](../../../guides/TaxonomyAndGlossary.md#decibelio--decibel).
- **Out of scope:** the internal design of each block, the transmit chain, symbol demodulation (see [Why do WiFi and 5G split their signal into many narrow subcarriers?](05-WhyWiFiAnd5GSplitTheirSignalIntoSubcarriers.md)) and multi-antenna receivers.

## Short answer

The receiver does not chase the channel with a movable filter: it multiplies the antenna signal by a wave it generates itself, and that multiplication shifts the chosen channel to a fixed frequency where a narrow filter separates it from everything else.

### 60-second summary

Separating two neighbouring channels at 2 GHz takes a filter that passes 10 MHz and cuts sharply right next to it. Building that filter at 2 GHz, and making it movable as well, is very hard. Building it at a low, fixed frequency is much easier.

So the receiver shifts the spectrum instead. A mixer multiplies the antenna signal by that of a local oscillator. Multiplying two waves yields their difference and their sum. The wanted channel ends up at the difference, at a frequency that is always the same. To change channel, you only change the oscillator's frequency. A synthesizer locked to a quartz crystal sets that frequency.

In a heterodyne receiver, the channel comes down to an intermediate frequency, such as 71 MHz. The problem is that another frequency, the image, lands in the same place, and a filter must remove it before the mixer.

Today's phones usually bring the channel straight down to 0 Hz. There is no external image then, but two mixers 90° apart are needed, and new problems appear: a stray DC voltage, low-frequency noise and imbalances between the two paths. The chip corrects them digitally.

## Mental model

Picture a fixed window in a station and a very long train passing in front of it. Each carriage is a channel. You cannot move the window, but you can move the train. If you want to see carriage 37, you shift the train until that carriage sits right in front of the window. The window is narrow and well made, so you see only that carriage.

In the receiver, the window is the channel filter, fixed and narrow. Moving the train is what the mixer does. The knob that decides how far it moves is the local oscillator's frequency.

**Where the analogy breaks.** A train moves in one direction only. The mixer, by contrast, produces two copies of the spectrum: one shifted down and one shifted up. It also brings two carriages to the window at once, one on each side of the oscillator. One is the carriage you want and the other is the image. The window cannot tell them apart. The image must be removed beforehand with another filter, or cancelled with two quadrature mixers. No real train behaves like that.

## Technical mechanism

### 1. What happens in the system

This is the signal's path through a phone's receiver, for the downlink of 5G band n1 (2110–2170 MHz, TS 38.101-1):

1. **The antenna delivers everything.** All the signals that reach it add up into a single voltage.
2. **A band filter passes only the band.** It removes anything outside the band's 60 MHz, including the phone's own transmission at 1920–1980 MHz. It cannot separate channels within the band.
3. **The low-noise amplifier (LNA) raises the level.** It adds about 20 dB while contributing little noise of its own.
4. **The mixer shifts the spectrum.** It multiplies the signal by the local oscillator's. The chosen channel comes down to a fixed frequency: an intermediate frequency (IF) or 0 Hz.
5. **The channel filter isolates the channel.** Because it works at a low, fixed frequency, it can be narrow and cut sharply.
6. **A variable-gain amplifier sets the level.** It scales the signal to suit the converter.
7. **The analog-to-digital converter (ADC) turns it into numbers.** Digital filters finish cleaning up the channel and correct the analog flaws.

### 2. What each component does

**The mixer.** It is a multiplier. The trigonometric identity behind it is:

cos(a) · cos(b) = ½ cos(a − b) + ½ cos(a + b)

If the signal is at f_RF and the oscillator at f_LO, the output contains f_RF − f_LO and f_RF + f_LO. The sum is very high and easy to filter out. The difference is the useful frequency. Changing f_LO changes which part of the spectrum lands on the useful frequency. That is tuning.

**The local oscillator and the synthesizer.** The local oscillator must sit at exactly the right frequency and move when told to. It comes from a phase-locked loop (PLL) synthesizer: a voltage-controlled oscillator whose frequency, divided down, is constantly compared with that of a quartz crystal. Analog Devices' 1999 GSM chipset used a 26 MHz reference and changed channel in under 250 µs. The AD9361 transceiver integrates fractional-N synthesizers and specifies a maximum step of 2.4 Hz.

**The heterodyne architecture.** Edwin Armstrong invented it in 1918. The channel comes down to a fixed intermediate frequency, where a surface acoustic wave (SAW) or ceramic filter does the fine selection. The underlying advantage is that every amplifier and filter after the mixer always works at the same frequency, whatever the channel.

**The image frequency.** The mixer cannot tell whether the signal is above or below the oscillator. Both f_LO + f_IF and f_LO − f_IF land on f_IF. One of them is the channel; the other is the image, separated from the channel by twice the IF. A Lucent GSM receiver brought 900 MHz down to a 71 MHz IF, so its image sat 142 MHz from the channel. A Philips design used a 400 MHz IF and its image fell at 1.7 GHz. The image is removed by a filter before the mixer. A high IF pushes the image farther away and eases that filter, but makes the channel filter harder. A low IF does the opposite. This is the central trade-off of heterodyne design.

**Direct conversion (zero IF).** If the oscillator is placed right at the centre of the channel, the channel comes down to 0 Hz. The external image disappears, and so do the image filter and the IF filter. An Analog Devices dual-band GSM design went from about 225 components to about 90 this way. But another problem appears: the half of the channel above the centre and the half below it land on the same low frequencies. A single mixer adds them together with no way to separate them.

**The two quadrature (I/Q) mixers.** The solution is two mixers fed by the same oscillator, one of them shifted by 90°. Out come two signals, I and Q, which together form a complex signal. In it, positive and negative frequencies can be told apart, and the two halves of the channel stay separate. The AD9361, for instance, is described in its datasheet as a direct-conversion receiver with amplifiers, mixers and filters for I and Q.

**The channel filter and the ADC.** In direct conversion, the channel filter is a low-pass filter, which is easier to integrate on the chip. Its job is not to leave the channel perfect, but to keep a strong neighbour from saturating the converter. Digital filtering does the rest.

### 3. Key parameters

**The noise floor.** Any receiver at room temperature picks up thermal noise of about −174 dBm per hertz of bandwidth (kT at 290 K; illustrative calculation). In a 10 MHz channel that is about −104 dBm. Everything the receiver adds piles on top of that floor.

**Sensitivity.** The 5G standard requires a phone in band n1, with a 10 MHz channel and 15 kHz subcarriers, to receive a signal of about −96.8 dBm per antenna correctly (REFSENS, TS 38.101-1, clause 7.3). That is only a few decibels above the channel's thermal noise. This is why the first amplifier must add very little noise: a 1997 Razavi design achieved about 20 dB of gain with a noise figure below 2 dB. The AD9361 specifies a 2 dB noise figure at 800 MHz.

**Selectivity against the neighbouring channel.** The 5G standard requires 33 dB of adjacent channel selectivity (ACS) for 5 and 10 MHz channels below 2.7 GHz, and for 10 to 100 MHz channels above 3.3 GHz. In one of its tests, the wanted channel arrives at −56.5 dBm and the neighbour at −25 dBm: 31.5 dB stronger, or about 1,400 times more power. The phone must still deliver at least 95% of the throughput.

**Total dynamic range.** In GSM, the receiver must work with interfering signals of 0 dBm, while its sensitivity is around −102 dBm. That is about 100 dB between the weakest and the strongest thing reaching the antenna. Razavi puts the total gain from the antenna to the output at about 100 dB, with about 25–30 dB in the amplifier and mixer and the rest afterwards.

**Image rejection with I/Q.** Cancelling an image with two quadrature paths requires them to be identical. With a 5% gain imbalance and a 5° phase error, rejection stays at about 26 dB. For 60 dB, the phase error would have to be below 0.1°. In practice, such receivers reach 30–40 dB (Razavi). This is why image-reject receivers do not rely on quadrature alone, and why current chips add digital correction.

**The converter.** An ideal 12-bit ADC gives at most about 74 dB of signal-to-noise ratio (6.02 · N + 1.76 dB; illustrative calculation). That falls short of the 100 dB dynamic range. This is why the analog channel filter and gain control are needed before the converter.

### 4. Diagram or flow

```text
HETERODYNE RECEIVER

antenna ─► band filter ─► LNA ─► image filter ─► (×) ─► IF filter ─► (×) ─► ADC
                                                  ▲     (SAW, fixed)   ▲
                                             LO1 (variable)        LO2 (fixed)

DIRECT-CONVERSION (ZERO-IF) RECEIVER

                               ┌─► (×) ─► low-pass ─► gain ─► ADC ─► I ─┐
antenna ─► band filter ─► LNA ─┤    ▲ cos                               ├─► digital correction ─► channel
                               └─► (×) ─► low-pass ─► gain ─► ADC ─► Q ─┘   (DC, I/Q, fine filter)
                                    ▲ sin (90°)
                               LO = channel centre (PLL + crystal)

WHERE THE IMAGE FALLS (heterodyne, IF = 71 MHz)

  image           LO          channel
    │◄── 71 MHz ──►│◄── 71 MHz ──►│        both come down to 71 MHz:
  ──┴──────────────┴──────────────┴──► f   the image must be removed before the mixer
```

## Limits, exceptions, and real-world cases

- **Direct conversion brings a stray DC voltage.** Part of the oscillator signal leaks back to the amplifier's input and re-enters the mixer. Multiplied by itself, it gives a DC voltage right at 0 Hz, which is now where the channel's centre sits. In Razavi's example, a 0 dBm oscillator attenuated by 60 dB and amplified by 30 dB leaves about 10 mV of offset at the mixer output. That is far more than the wanted signal at that point, and it would saturate the following stages. The AD9361 includes DC offset correction and tracking in each channel.
- **Low-frequency noise hurts more at 0 Hz.** Transistors produce noise that grows as frequency falls, called flicker or 1/f noise. In a zero-IF receiver it lands on top of the channel. Razavi puts its corner near 1 MHz for minimum-length transistors. This is why a lot of gain is applied before the mixer, so the signal is already large when it gets there.
- **Two strong interferers can create a third inside the channel.** The mixer's even-order nonlinearities make two strong signals produce a low-frequency beat. In direct conversion that beat falls in baseband, right where the channel is.
- **I/Q imbalance mixes the channel with itself.** In direct conversion the image is the other half of the channel itself. A mismatch does not let a strong neighbour in, but it mixes each frequency in the channel with its mirror. In Razavi's example, a 5° phase imbalance costs about 1 dB of signal-to-noise ratio. Dense modulations are more sensitive, and chips correct it with quadrature error correction algorithms.
- **The oscillator also leaks outward.** If the oscillator sits at the channel centre, its leakage radiates from the antenna inside the band. Analog Devices' GSM design avoided this by placing the oscillator near 1350 MHz, between the 900 and 1800 MHz bands, where the filters attenuate it.
- **Heterodyne is not a thing of the past.** Heterodyne receivers are still used where their selectivity is worth their size. Analog Devices describes both IF-sampling heterodyne and zero-IF architectures in highly integrated forms.
- **Digitising straight at the antenna is not yet the norm.** Converting the signal to numbers without bringing it down first requires a very fast ADC with an enormous dynamic range. Analog Devices presents it as a future option, not as common practice.

## Practical consequences

- **Changing channel is fast because no filter moves.** The synthesizer changes frequency in microseconds. That is how a phone can measure neighbouring cells on other channels or follow Bluetooth's frequency hops (see [How does Bluetooth share the 2.4 GHz band with WiFi without clashing?](../03_ShortRangeRadio/01-HowBluetoothSharesTheBandWithWiFi.md)).
- **A strong nearby signal can cost you coverage even if it is not on your channel.** If it saturates the amplifier or the converter, the wanted channel is lost, even though the filters would separate it in theory. This is why the standard tests receivers with strong neighbours and blockers, not just with weak signals.
- **The phone's own transmission is the strongest neighbour.** In FDD bands, the phone transmits and receives at the same time on different frequencies. In n1 it transmits at 1920–1980 MHz up to about 23 dBm while receiving signals of about −97 dBm at 2110–2170 MHz. That is a difference of about 120 dB. The filter that separates the two directions, the duplexer, is one of the critical parts of the radio front end.
- **A poorly filtered heterodyne radio can hear a station where it does not belong.** If its front filter lets the image through, a station twice the IF away shows up at another point on the dial.
- **For the chip designer, the analog part has shrunk to a minimum.** Direct conversion cuts components and moves into silicon and software what external filters used to do. The price is a dependence on digital calibration: DC offset, quadrature and oscillator-leakage correction.

## Frequently asked questions

### Is tuning the same as filtering?

Not quite. Filtering means passing some frequencies and attenuating others. Tuning means choosing which part of the spectrum reaches the filter. In current receivers the channel filter does not move: what moves is the local oscillator's frequency.

### Is the intermediate frequency always the same?

No. It is a design decision. The examples in this article use 71 MHz and 400 MHz for GSM, and around 200 MHz for a DECT receiver. A direct-conversion receiver uses an IF of zero.

### Why not digitise whatever reaches the antenna directly?

Because it would take a converter sampling at several gigahertz with a dynamic range of about 100 dB, and today that uses too much power for a phone. Bringing the channel down and filtering it first allows a much slower, more modest converter.

### Does the receiver listen to all channels at once?

Up to the band filter, yes: the whole band passes there. After the mixer and the channel filter, only the chosen channel remains. To receive several channels at once, as in carrier aggregation, the receiver needs a wider analog channel or more receive chains.

## Sources

- E. H. Armstrong. *Method of receiving high frequency oscillations*. US Patent 1,342,885, filed 1919-02-08, granted 1920-06-08. <https://reach.ieee.org/primary-sources/edwin-h-armstrong-of-paris-france-method-of-receiving-high-frequency-oscillations-patent-1342885-application-filed-feb-8-1919-patented-june-8-1920/>
- Analog Devices. *A Selected History on Receiver Innovations over the Last 100 Years*. Analog Dialogue. <https://www.analog.com/en/resources/analog-dialogue/articles/a-selected-history-on-receiver-innovations-over-the-last-100-years.html>
- B. Razavi. "Design Considerations for Direct-Conversion Receivers". *IEEE Transactions on Circuits and Systems II*, vol. 44, no. 6, pp. 428–435, June 1997. <https://scispace.com/pdf/design-considerations-for-direct-conversion-receivers-mhrbpb7onw.pdf>
- B. Razavi. "A 900-MHz CMOS Direct Conversion Receiver". *1997 Symposium on VLSI Circuits, Digest of Technical Papers*. <https://www.seas.ucla.edu/brweb/papers/Conferences/RVLSI97.pdf>
- B. Razavi. "Recent Advances in RF Integrated Circuits". *IEEE Communications Magazine*, vol. 35, no. 12, December 1997. <https://www.seas.ucla.edu/brweb/papers/Journals/BRMag97.pdf>
- D. E. Fague. "Othello: A New Direct-Conversion Radio Chip Set Eliminates IF Stages". *Analog Dialogue*, vol. 33, no. 1, November 1999. <https://www.analog.com/en/resources/analog-dialogue/articles/direct-conversion-radio-chip-eliminates-if-stages.html>
- Analog Devices. *Complex RF Mixers, Zero-IF Architecture, and Advanced Algorithms: The Black Magic in Next-Generation SDR Transceivers*. Analog Dialogue. <https://www.analog.com/en/resources/analog-dialogue/articles/complex-mixers-zif-architecture-advanced-algorithms-black-magic-next-generation-sdr-transceivers.html>
- Analog Devices. *AD9361: RF Agile Transceiver*, product page and datasheet. <https://www.analog.com/en/products/ad9361.html>
- 3GPP. *TS 38.101-1: NR; User Equipment (UE) radio transmission and reception; Part 1: Range 1 Standalone*. Table 5.2-1 (bands), clauses 7.3 (reference sensitivity) and 7.5 (adjacent channel selectivity). <https://www.3gpp.org/FTP/Specs/PDF/2026-09/Rel-16/38_series/38101-1-gs0.pdf>
- Reference copies of TS 38.101-1, clauses 7.3 and 7.5. <https://itecspec.com/spec/3gpp-38-101-1-7-3-reference-sensitivity> · <https://itecspec.com/spec/3gpp-38-101-1-7-5-adjacent-channel-selectivity>
