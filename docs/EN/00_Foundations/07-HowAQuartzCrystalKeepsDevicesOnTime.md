---
title: "How does a quartz crystal keep a device's clock and radio running at the exact rate?"
section: "00_Foundations"
language: "en"
status: "published"
order: 7
depth: "intermediate"
summary: "A quartz plate vibrates mechanically at a frequency set by its size and cut. Because quartz is piezoelectric, that vibration becomes an electrical signal, and an amplifier keeps it going. The resonance is so narrow (Q of 10⁴ to 10⁶) that the oscillator can only run inside a tiny window of frequencies. The result is a reference with errors of tens of parts per million, which is multiplied up to the gigahertz a radio needs. What quartz cannot do alone, the tenths of a ppm that 5G demands, the phone achieves by correcting itself against the base station's signal."
prerequisites:
  - "What the frequency of a wave is (glossary)"
  - "Local oscillator and PLL synthesizer (article 00·06)"
translation: "../../ES/00_Fundamentos/07-ComoMarcaElRitmoUnCristalDeCuarzo.md"
---

# How does a quartz crystal keep a device's clock and radio running at the exact rate?

## Question and framing

Every digital device needs a beat. The processor executes instructions on clock ticks. The clock on the screen counts seconds. The radio needs something stricter: a 2.4 or 5 GHz carrier that lands on the right channel with an error of only a few parts per million. That beat almost always comes from a tiny piece of quartz. The question is why a sliver of mineral keeps time better than any circuit built only from transistors, resistors and capacitors.

This article explains the piezoelectric effect and the mechanical resonance of the plate. Then it shows how an amplifier turns that resonance into an oscillator and what sets the exact frequency. Finally, it covers how the reference is carried from megahertz to gigahertz, what quartz cannot do alone, and how the phone makes up for it.

- **Depth:** intermediate. There are multiplications with parts per million and a simple equivalent circuit. No oscillator design knowledge is needed.
- **Prerequisites:** what frequency is, in the [glossary](../../../guides/TaxonomyAndGlossary.md#frecuencia--frequency). What a local oscillator is and how a PLL synthesizer generates it, in [How does a radio receiver tune in a single channel among all the signals reaching its antenna?](06-HowARadioReceiverPicksOutOneChannel.md).
- **Out of scope:** detailed oscillator circuit design, phase noise, the inside of atomic clocks and time synchronization over the internet.

## Short answer

Quartz is a mechanical resonator that, thanks to the piezoelectric effect, the circuit sees as an electrical component with a resonance far narrower than that of a coil and a capacitor: the oscillator around it can only run at that frequency.

### 60-second summary

Quartz is piezoelectric: apply a voltage and it deforms; deform it and it produces a voltage. A quartz plate with two electrodes can therefore be driven electrically, and its vibration can be read electrically too.

Like any rigid object, the plate has a natural frequency. In the most common cut (AT), it depends mainly on thickness: about 0.166 mm gives 10 MHz. Internal losses in quartz are so low that the resonance is very sharp. Its quality factor Q ranges from 10⁴ to 10⁶.

An amplifier connected to the crystal forms a loop that starts from noise and grows. Only the component that comes back in phase grows, and that happens only in a very narrow band around the resonance. The result is a stable wave.

The exact frequency drifts with manufacturing, temperature and age: typically tens of parts per million (ppm). A PLL synthesizer multiplies the reference up to gigahertz and keeps that relative error. WiFi tolerates ±20 ppm. 5G requires the phone to be within ±0.1 ppm, and no cheap crystal manages that alone across the full temperature range. The phone gets there by measuring the base station's carrier and correcting itself against it.

## Mental model

Think of a wine glass. Tap it gently and it always rings at the same note, because the note is set by its shape, not by how hard you tap. Run a wet finger around the rim and the glass sings continuously: on every lap the finger adds a little energy at just the right moment, and the glass decides the pitch.

The quartz crystal is the glass. The amplifier is the finger. The note is the reference frequency.

**Where the analogy breaks down.** A glass rings for a few seconds, and its pitch changes a lot with the water inside. Quartz resonates far more purely: at 10 MHz, a resonance with a Q of 100,000 spans only about 100 Hz, one ten-thousandth of the frequency. Also, in the glass the sound is the end product. Nobody hears the quartz vibrate. What matters is its electrical effect: through piezoelectricity, the circuit sees the plate as an electronic component with a sharp resonance, not as an object that rings.

## Technical mechanism

### 1. What happens in the system

This is the path from a quartz plate to a radio carrier:

1. **A plate is cut at a precise angle.** The quartz is synthetic, grown in an autoclave. A plate is cut from the bar at an angle relative to the crystal axes; the AT cut, from 1934, is the most common. Metal electrodes are deposited on both faces and the plate is sealed in a hermetic package.
2. **Piezoelectricity couples the mechanical and the electrical.** A voltage across the electrodes deforms the plate. In the AT cut, the deformation is thickness shear: the two faces slide in opposite directions.
3. **The plate has a natural frequency.** A mechanical wave bounces between the two faces. The frequency at which half a wavelength fits in the thickness is the resonance.
4. **An amplifier forms a loop with the crystal.** At power-on there is only noise. The component that goes round the loop with the right phase is amplified on every pass, and the rest are not.
5. **The amplitude grows until the amplifier saturates.** At that point the gain around the full loop is exactly 1 and the oscillation is stable.
6. **A PLL synthesizer multiplies the reference.** A gigahertz oscillator is divided and constantly compared with the quartz, as explained in [article 00·06](06-HowARadioReceiverPicksOutOneChannel.md). The carrier inherits the quartz's relative accuracy.
7. **When needed, the device corrects the quartz with an external signal.** A phone measures the base station's carrier and adjusts its reference until they match.

### 2. What each component does

**The plate and its thickness.** In the AT cut, the fundamental frequency is inversely proportional to thickness. The constant is about 1660 kHz·mm: 10 MHz needs about 0.166 mm, and 20 MHz about 0.083 mm (Corning/Tele Quarz). For higher frequencies the plate would be too fragile. An overtone is used instead: the same plate vibrates at an odd multiple of its fundamental (3rd, 5th…). A 10 MHz plate runs at 30 MHz on its third overtone (CTS).

**The 32,768 Hz tuning fork.** Clocks and low-power modes use a different shape: a tiny quartz tuning fork that vibrates in flexure. Its frequency is 32,768 Hz = 2¹⁵. A 15-stage counter that halves the frequency at each stage delivers exactly 1 Hz, the pulse that drives a wristwatch's stepping motor (Vig). Such a low frequency also costs little energy to count.

**The equivalent circuit.** Seen from the electrodes, the crystal behaves like a series branch of an inductor L₁, a capacitor C₁ and a resistor R₁, which stand for the plate's mass, elasticity and losses. In parallel sits a capacitor C₀, formed by the electrodes with the quartz between them. The values are unusual for an ordinary circuit: C₁ is 5 to 30 fF and L₁ ranges from millihenries to several henries, while C₀ is 1 to 7 pF (CTS). That combination of a huge inductor and a tiny capacitor is what makes the resonance so sharp.

**The quality factor Q.** It measures how many cycles the vibration lasts before losing its energy. It also measures how narrow the resonance is: its width is roughly f/Q. In quartz crystals, Q ranges from tens of thousands to hundreds of thousands in common packages (CTS), and above a million for high-grade overtone units (Corning/Tele Quarz). For the AT cut, the product Q·f is about 1.6 × 10¹³ Hz: around 3.2 million at 5 MHz (Vig). For comparison, an inductor-capacitor circuit integrated on a chip has a Q of a few tens (not verified against a primary source for this article).

**The oscillator.** The most common arrangement on chips is the Pierce oscillator: an inverter with the crystal between its input and output and two capacitors to ground, one at each end. Near resonance, the crystal behaves like an inductor and, together with those capacitors, provides the phase shift the loop needs. Vig sums up the condition: the total loop phase must be a multiple of 2π, and the gain must exceed 1 at start-up and equal 1 in steady state. Because the crystal's phase changes very quickly with frequency, any drift in the amplifier barely moves the oscillation point.

**The load capacitance.** The capacitors the crystal sees (the "load capacitance", C_L, typically 18 or 20 pF) shift the frequency slightly. In Vig's example, with C₀ = 5 pF, C₁ = 14 fF and C_L = 20 pF, a 10 fF change in load moves the frequency by 0.1 ppm. Sensitivity grows as the load shrinks: CTS gives 48 ppm/pF at 10 pF and 16 ppm/pF at 20 pF. It is a flaw if the capacitors drift, and a tool if they are controlled. Radio chips integrate switchable capacitor banks to trim the crystal's frequency by up to ±20 ppm (Nordic).

**Temperature.** Quartz changes in size and stiffness with temperature, and the frequency moves. The cut angle decides by how much:

- The AT cut has a cubic curve with an inflection point between 25 and 35 °C (Corning/Tele Quarz). An uncompensated oscillator (XO) varies by about ±10 ppm between −45 and +100 °C (Vig).
- The 32,768 Hz tuning fork has a parabolic curve peaking around 25 °C with a coefficient of about −0.035 ppm/°C² (Microchip, Vig). It always runs slower away from 25 °C, in both cold and heat.
- A temperature-compensated crystal oscillator (TCXO) measures temperature and corrects the frequency. It improves on the crystal's curve by about 20 times and ends up around ±1 ppm (Vig).
- An oven-controlled oscillator (OCXO) keeps the crystal at a constant temperature. It improves on the curve by more than 1000 times, but it uses a lot of power and takes up space (Vig).

**Ageing.** The frequency drifts slowly over the years. The causes are contamination settling on the plate (about 1 ppm per layer one molecule thick, according to Vig), stress relief in the mount and electrodes, and changes inside the package. Less than 2 ppm per year is normal in a metal package (Corning/Tele Quarz). The drift is logarithmic: ±1 ppm in the first year becomes about ±3 ppm after ten years (CTS).

### 3. Key parameters

One part per million (1 ppm) is a relative error of 10⁻⁶. At 10 MHz that is 10 Hz. At 5 GHz it is 5 kHz. Over a day of 86,400 s it is 0.086 s.

| Crystal or oscillator | Typical frequency | Typical stability | Source |
|---|---|---|---|
| Watch tuning fork | 32,768 Hz | −0.035 ppm/°C² around 25 °C | Microchip, Vig |
| AT crystal, factory tolerance at 25 °C | 1 to tens of MHz | ±10 to ±100 ppm (±5 ppm possible) | CTS |
| XO (uncompensated) | MHz | ±10 ppm from −45 to +100 °C | Vig |
| TCXO | MHz | ~±1 ppm | Vig |
| OCXO | MHz | ~10⁻⁸ | Vig |
| Ageing of a crystal in a metal package | — | < 2 ppm/year | Corning/Tele Quarz |

And these are the requirements of some radios. The error figures in hertz are illustrative calculations (ppm × frequency):

| System | Requirement | What it means |
|---|---|---|
| WiFi at 5 GHz | Carrier within ±20 ppm (IEEE 802.11, as cited by Nordic) | Up to ±100 kHz at 5 GHz |
| Bluetooth LE | Carrier within ±40 ppm; sleep clock within ±500 ppm (TI) | ±98 kHz at 2.44 GHz |
| 5G phone | ±0.1 ppm relative to the carrier received from the base station, measured over 1 ms (TS 38.101-1, 6.4.1) | ±350 Hz at 3.5 GHz |
| Wide-area 5G base station | ±0.05 ppm, measured over 1 ms (TS 38.104, 6.5.1) | ±175 Hz at 3.5 GHz |

To see why this matters: in 802.11ax the subcarriers are 78.125 kHz apart, and in 5G often 30 kHz ([article 00·05](05-WhyWiFiAnd5GSplitTheirSignalIntoSubcarriers.md)). A 20 ppm error at 5 GHz is more than one WiFi 6 subcarrier spacing. A crystal with a 10 ppm error at 3.5 GHz would be off by 35 kHz, more than 5G's 30 kHz spacing. That is why receivers estimate and correct the frequency offset, and why a phone cannot simply trust its crystal.

For a clock, the arithmetic is direct. A 20 ppm error is 1.7 s per day, about 52 s per month. A tuning fork at 0 °C sits 25 °C away from its optimum: −0.035 × 25² ≈ −22 ppm, about 1.9 s per day slow (illustrative calculation).

### 4. Diagram or flow

```text
                 ┌──────── oscillator loop (total phase = 2π·n) ────────────┐
                 │                                                          │
   noise ──► [amplifier] ──► [crystal: L₁ C₁ R₁ ∥ C₀] ──► [C_L] ─────────────┘
                 │                 Q ≈ 10⁴…10⁶
                 ▼
     quartz reference, e.g. 26 MHz (error of tens of ppm)
                 │
                 ▼
     [PLL: GHz VCO ÷ N, compared with the reference]
                 │   relative error is preserved: 10 ppm at 26 MHz = 10 ppm at 3.5 GHz
                 ▼
     radio carrier (WiFi, Bluetooth, 5G)
                 ▲
                 │ frequency correction
     [the phone measures the base station's carrier (±0.05 ppm)]
                 └─► trims the crystal load or compensates digitally ─► ±0.1 ppm
```

## Limits, exceptions, and real-world cases

- **Quartz is stable, not exact.** Its strength is short-term stability and repeatability. The absolute frequency leaves the factory with a tolerance of tens of ppm (CTS) and then changes with temperature and age. Accuracy needs an external reference: the base station, GPS satellites or a time server.
- **The phone corrects its crystal against the network.** The 5G ±0.1 ppm requirement is defined relative to the carrier received from the base station (TS 38.101-1). The phone does not need a 0.1 ppm crystal. It needs to measure the incoming frequency well and adjust its own. The base station, in turn, has a ±0.05 ppm reference (TS 38.104).
- **GPS treats the crystal as an unknown.** The receiver does not trust its quartz clock: it solves for its offset together with the position, as explained in [How does a GPS receiver work out its position?](../05_Positioning/01-HowGPSComputesYourPosition.md).
- **The sleep clock is deliberately imprecise.** The 32,768 Hz tuning fork uses very little power, but away from 25 °C it drifts by tens of ppm. Bluetooth LE allows up to ±500 ppm on that clock. The trade-off is that a device with a worse sleep clock must wake up earlier so it does not miss a message, and that costs energy (TI).
- **The circuit matters too.** The capacitance of the board traces is part of the crystal's load. A load different from the specified one shifts the frequency by several ppm (CTS, Vig). Driving the crystal too hard makes it non-linear and worsens its noise (Vig).
- **Shock and vibration.** Quartz is sensitive to acceleration: a knock or vibration slightly modulates its frequency (Vig). In a phone this rarely matters, but in navigation equipment it does.
- **There are alternatives.** There are silicon MEMS resonators with electronic compensation and, at the other extreme, rubidium or caesium atomic clocks with Q of 10⁷ to 10⁸ (Vig). This article does not compare them: quartz remains the most common reference in consumer devices, although that claim has not been checked against market data.

## Practical consequences

- **A quartz clock gains or loses a few seconds a month.** At 20 ppm that is about 52 s a month. That is why a phone's clock sets itself from the network or the internet, and an oven's does not.
- **Cold and heat throw tuning-fork clocks off.** They always make them slow, because the parabola falls on both sides. A clock that lives near 25 °C keeps better time than one outdoors in winter.
- **WiFi and Bluetooth work between devices with different crystals.** The standards leave a margin of tens of ppm, and receivers correct the frequency offset on every frame. Without that correction, subcarriers 78.125 kHz or 30 kHz apart would blur into each other.
- **A phone that has just been switched on can take longer to connect in extreme conditions.** If its reference is far from the nominal frequency, it has to search for the base station's signal over a wider range. This link follows from the mechanism; it has not been measured in a primary source for this article.
- **Designers choose the reference according to what the radio demands.** A Bluetooth sensor can use a cheap crystal and a tuning fork. A 5G radio needs an adjustable reference, temperature-compensated or digitally corrected, plus continuous correction against the network.

## Frequently asked questions

### Are accuracy and stability the same thing?

No. Accuracy (or tolerance) says how close the frequency is to its nominal value, for example ±20 ppm at 25 °C. Stability says how much it changes with temperature, time or voltage. A crystal can be 15 ppm off and hold that offset almost constant for hours. For many tasks that is more useful than high accuracy that fluctuates, because a constant offset can be measured and corrected.

### What is a TCXO and why do some devices use one?

It is a quartz oscillator with a temperature sensor and a circuit that corrects the frequency according to the crystal's curve. It keeps the variation around ±1 ppm (Vig), compared with about ±10 ppm uncompensated. Some chips achieve something similar with an ordinary crystal: they measure temperature and digitally adjust the load capacitors.

### Does an atomic clock work the same way?

The idea is the same: a very narrow resonator that forces the oscillator to stay at one frequency. What changes is the resonator. Instead of a mechanical plate, it uses an energy transition in rubidium or caesium atoms. Its Q is much higher, 10⁷ to 10⁸ in commercial units (Vig). Its frequency is set by atomic physics, not by how a part was cut. Even so, these clocks use a quartz oscillator that is corrected by the atoms.

### Why 32,768 Hz and not a round number?

Because it is a power of two: 2¹⁵. A binary counter halves it fifteen times and gets exactly one pulse per second (Vig). Also, a low frequency costs little to count, and a tuning fork of that size fits in a package a few millimetres long.

## Sources

- J. R. Vig. *Quartz Crystal Resonators and Oscillators for Frequency Control and Timing Applications: A Tutorial*. IEEE Ultrasonics, Ferroelectrics, and Frequency Control Society. Slides 2-2, 2-6 to 2-8, 2-12, 3-28, 3-35 to 3-37, 4-6, 4-40, 5-19, 6-2 and 7-1. Copy consulted: <https://www.pletronics.com/wp-content/uploads/2025/08/Vig_tutorial.pdf> · Record: <https://iol.unh.edu/knowledge/quartz-crystal-resonators-and-oscillators-frequency-control-and-timing-applications>
- Corning Frequency Control and Tele Quarz. *Technical Introduction: Crystals*. Worldwide Data Book, 2001. <https://oliverbetz.de/cms/files/Artikel/Quarzoszillator/technicalintro_crystals_e.pdf>
- CTS. *Crystal Basics*. Application note. <https://www.mouser.com/pdfDocs/ctsappnote-crystal-basics.pdf>
- Microchip. *32.768 kHz Crystal Oscillator Temperature Drift*. <https://onlinedocs.microchip.com/pr/GUID-7084EBB9-C955-4749-8739-6C52B858DEEB-en-US-3/GUID-99D73706-A33D-4F55-80C9-BBEA97A1FA4D.html>
- Texas Instruments. *Crystal Oscillator and Crystal Selection for the CC13xx, CC26xx, CC23xx, and CC27xx Family of Wireless MCUs* (SWRA495), sections 3.2.1 and 3.2.2. <https://www.ti.com/document-viewer/lit/html/SWRA495K/GUID-5E702B0C-9F78-4D7A-8B7B-22D5C86CAEBC>
- Nordic Semiconductor. *nRF7002 Product Specification: Clock accuracy considerations*. <https://docs.nordicsemi.com/r/bundle/ps_nrf7002/page/chapters/functional/doc/clock_accuracy.html>
- 3GPP. *TS 38.101-1: NR; User Equipment (UE) radio transmission and reception; Part 1: Range 1 Standalone*. Clause 6.4.1 (frequency error). <https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-15/38_series/38101-1-fv0.pdf> · Reference copy: <https://itecspec.com/spec/3gpp-38-101-1-6-4-transmit-signal-quality>
- 3GPP / ETSI. *TS 38.104: NR; Base Station (BS) radio transmission and reception*, V18.5.0. Clause 6.5.1, table 6.5.1.2-1. <https://www.etsi.org/deliver/etsi_TS/138100_138199/138104/18.05.00_60/ts_138104v180500p.pdf>
