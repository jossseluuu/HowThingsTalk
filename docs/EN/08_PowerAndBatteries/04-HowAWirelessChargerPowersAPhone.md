---
title: "How does a wireless charger power a phone without any electrical contact?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "A Qi wireless charger is half a transformer: a coil in the pad creates a magnetic field that changes about a hundred thousand times a second, and that field induces a current in another coil inside the phone. Both coils are part of resonant circuits, so more energy gets across despite weak coupling. The phone is in charge: every few hundred milliseconds it sends a message, by modulating its own load, asking for more or less power. And the pad compares what it sends with what the phone reports receiving, to detect metal objects that would heat up."
prerequisites:
  - "Current, voltage, power and Ohm's law (P = V · I, V = I · R)"
  - "Why fast charging slows down near full (article 02 in this section)"
translation: "../../ES/08_EnergiaYBaterias/04-ComoCargaElMovilSinCables.md"
---

# How does a wireless charger power a phone without any electrical contact?

## Question and framing

You put your phone on a pad and it starts charging. There is no connector and no metal contact: between the pad and the battery there is plastic, glass and sometimes a case. Even so, several watts get across. And if you leave a coin on the pad instead of the phone, the pad does not heat it. This article answers one concrete question: how does energy cross without contact, and how does the pad know how much to send, and to whom?

The path runs from the physics of induction to the messages the phone sends back to the pad. The figures come from the Wireless Power Consortium (WPC) Qi specification, in its public version 1.3, and from Texas Instruments datasheets for one Qi receiver and one Qi transmitter. For Qi version 2, only what the WPC itself publishes is described: the new profiles and their dates. Out of scope are wireless charging for electric cars, long-range RF charging and the details of authentication. No chargers are compared or recommended.

Intermediate depth. Knowing what voltage, current and power are is enough. What happens next, inside the battery, is the charging profile from [article 02](02-WhyFastChargingSlowsDownNearFull.md).

## Short answer

The pad and the phone form a transformer split in two: the pad creates an alternating magnetic field, the phone turns it into current and tells the pad, message by message, whether it wants more or less.

### 60-second summary

A changing current in a coil creates a changing magnetic field. If another coil sits inside that field, a voltage appears across it. That is induction, the same principle as a transformer. The difference is that here the two coils are separated by millimetres of plastic and glass. Only part of the pad's field passes through the phone's coil.

To make up for that weak coupling, each coil is paired with a capacitor to form a resonant circuit. In Qi the pad normally operates between 87 and 205 kHz. The phone's circuit is tuned to 100 kHz.

The pad does not decide the power. The phone measures the voltage it receives and sends control messages about four times a second. To talk, it connects and disconnects a small load next to its coil. The pad sees those changes in its own coil current and decodes them at 2 kbit/s. If a message asks for less power, the pad moves away from resonance by raising its frequency. If it asks for more, the pad moves closer.

Before delivering power, the pad sends short pulses and waits for an answer. A coin does not answer, so nothing charges. During charging, the phone reports how much power it is receiving. If the pad is sending noticeably more, about 500 mW more, it assumes a metal object is absorbing energy and shuts off.

## Mental model

Think of pushing a child on a swing. If you push at the swing's natural rhythm, every push adds up, and a little force builds a big motion. If you push faster than that rhythm, the pushes arrive out of step and the swing barely moves. By changing your rhythm you control how much energy goes in.

That is how the two resonant coils behave. The phone's circuit has its "natural rhythm" at 100 kHz. The pad pushes with a magnetic field at a somewhat higher frequency. The closer it gets to resonance, the more energy crosses. The further away, the less.

The analogy breaks in two places. First, a swing does not talk. In Qi, the receiver is in charge: it says at every moment how much energy it wants, and the pad obeys. Second, a swing only responds to the person pushing it. A magnetic field, by contrast, heats any metal it finds, even one with no coil or circuit. That is why the pad has to keep checking that the energy is going where it should.

## Technical mechanism

### 1. What happens in the system

The Qi specification divides a session into phases (Qi v1.2.3, parts 1 and 2, section 5.1.1; Qi v1.3, *Introduction*, section 5):

1. **Selection.** The pad watches its surface while drawing little power. The Texas Instruments bq500511A transmitter quotes less than 30 mW in standby.
2. **Ping.** The pad drives its coil with a power pulse, the *digital ping*, which is enough to wake the receiver's electronics. The specification gives the receiver a 65 to 70 ms window to respond (Qi v1.2.3, section 5.1.2.2 and table 8). If nothing answers, the pad goes back to waiting.
3. **Identification and configuration.** The receiver answers with packets: how strong the signal is, who it is, which version it speaks and what maximum power it needs.
4. **Negotiation.** Only in the Extended Power Profile (EPP). Receiver and transmitter agree on a guaranteed power level and calibrate metal detection.
5. **Power transfer.** The receiver sends control error and received power messages. The pad adjusts its output. Charging continues until the receiver sends an end power transfer packet, for instance with the code "charge complete". If the pad stops receiving control error messages for at most 1.8 s, it must remove power (section 5.1.2.6 and table 14).

### 2. What each component does

**The pad's coil and capacitor.** The pad drives a flat coil through a series capacitor. Together they form a resonant circuit. In the bq500511A the capacitor is four 100 nF parts in parallel, and the input is a fixed 5 V USB supply (datasheet SLUSCN3A, sections 8.2.2.1 and 8.2.2.7). A transistor bridge turns that 5 V DC into an AC voltage.

**Coupling.** In an ordinary transformer, nearly all of one coil's field passes through the other: the coupling coefficient is close to 1. In Qi it is typically 0.5 or less (Qi v1.3, *Introduction*, section 4.4). The reference coils are about 50 mm across in the pad and 40 mm in the phone. A misalignment of a few millimetres should not be a problem (section 4.3). The phone's coil may sit no more than 2.5 mm from its outer surface (Qi v1.3, *Mechanical, Thermal, and User Interface*, section 2). A ferrite sheet behind each coil guides the field and improves coupling.

**The receiver's resonance.** The phone puts a capacitor in series with its coil, tuned to 100 kHz, and another in parallel that creates a second resonance around 1 MHz. The coil must have a quality factor Q above 77 (bq51013A datasheet, SLUSAY6B, resonant capacitor selection section). A high Q means low losses in the coil itself.

**Frequency control.** The pad operates above resonance. There, a lower frequency brings the circuit closer to resonance, the impedance drops and more current flows. A higher frequency does the opposite. The specification sums it up: lower frequency, more power (Qi v1.3, *Introduction*, section 4.2). The bq500511A regulates by moving between 110 and 205 kHz at a 50% duty cycle. Only when it reaches 205 kHz and there is still too much power does it start reducing the duty cycle (SLUSCN3A, section 7.4.1).

**The phone's rectifier and regulator.** The AC voltage on the phone's coil goes through a synchronous rectifier, which turns it into DC (VRECT). A linear regulator then brings it down to 5 V for the battery charger. In the bq51013A receiver, the output is 5 V at up to 1.5 A recommended, and peak AC-to-DC efficiency is 93% (SLUSAY6B).

**The return channel: phone to pad.** The phone has no radio transmitter for this. It uses the power itself. In step with the bits, it switches in and out a 12 to 24 Ω resistor or a capacitor of about 22 nF next to its coil (SLUSAY6B, communication modulator section). Each switch changes what the pad "sees" on the other side of the field. The pad notices it as a change in its coil current or voltage. The specification requires the change to be at least 15 mA or 200 mV with a well-aligned reference transmitter (Qi v1.3, *Communications Physical Layer*, section 2.1). This is amplitude modulation by load variation.

**The forward channel: pad to phone.** In the Extended Power Profile, the pad can also talk. It does so by switching its operating frequency between two nearby values, a frequency-shift keying (FSK) scheme. Each bit lasts 512 cycles of the power signal (section 3.2).

**The pad's controller.** It receives the packets, works out the new coil current and adjusts the frequency. It also tracks the difference between the power it sends and the power the phone reports receiving.

### 3. Key parameters

| Parameter | Value | Source |
|---|---|---|
| Operating frequency (1.x profiles) | typically 87–205 kHz | Qi v1.3, *Introduction*, 4.2 |
| Frequency in a real transmitter | 110–205 kHz, frequency-regulated | TI bq500511A, 7.4.1 |
| Magnetic profile frequency (Qi 2.0) | 360 kHz | WPC, specification history |
| Receiver resonance | 100 kHz (series) and ~1 MHz (parallel); Q > 77 | TI bq51013A |
| Coupling | 0.5 or less (≈1 in a transformer) | Qi v1.3, *Introduction*, 4.4 |
| Power by profile | BPP up to 5 W · EPP up to 15 W · Qi 2.2 up to 25 W | Qi v1.3, *Introduction*, 4.1; WPC |
| Phone-to-pad rate | 2 kbit/s (2 kHz clock ±4%) | Qi v1.3, *Comms Physical Layer*, 2.2 |
| Byte format | 11 bits: start, 8 data, odd parity, stop | same, 2.3 |
| Preamble | 11 to 25 "1" bits | same, 2.4 |
| Minimum modulation depth | ≥ 15 mA or ≥ 200 mV on the pad coil | same, 2.1 |
| Pad-to-phone (FSK) | 512 power cycles per bit | same, 3.2 |
| Control error messages | every 250 ms; every 32 ms on sudden changes | TI bq51013A |
| Maximum silence before cut-off | 1.8 s without control errors | Qi v1.2.3, table 14 |
| Received power report | at most every 2 s above 5 W | Qi v1.2.3, 5.1.3.6.1 |
| Metal detection threshold | ≈ 500 mW of lost power | Qi v1.3, *FOD*, 5.1 |
| Maximum heating in the thermal test | 12 °C above ambient (5 °C at the surface recommended) | Qi v1.3, *Mech. Thermal*, 4 |

Two calculations for scale. They are this article's own, using those figures. One byte from phone to pad is 11 bits of 0.5 ms: 5.5 ms. One bit from pad to phone, with the pad running at 128 kHz, is 512 cycles of 7.8 µs: 4 ms, about 250 bit/s. The return channel is slow, but it only carries messages a few bytes long.

**The control loop.** Each control error message carries a signed number, c, between −128 and +127 (Qi v1.2.3, section 5.2.3.3). If it is positive, the receiver is asking for more current in the pad's coil. If it is negative, less (Qi v1.3, *Power Delivery*, section 10). The pad computes its new target current with a proportional rule: the previous current multiplied by (1 + c/128) (section 5.2). A c of 64 asks for 50% more; one of −32, 25% less. The pad then reaches that target with a PID controller whose constants live in the reference designs, not in that document.

**What voltage the phone aims for.** The bq51013A receiver does not always ask for the same thing. At light load it aims for 7 V at the rectifier output. Above 40% of its maximum current it aims for 5.1 V (SLUSAY6B, figure 30). The loss arithmetic explains part of this. The linear regulator loses (VRECT − 5 V) × I. At 1 A, that is 2 W at 7 V and 0.1 W at 5.1 V. At light load, the 7 V leaves headroom in case the load jumps. That last reading is the author's, not something stated in the datasheet.

### 4. Diagram or flow

The parts, and the direction of energy and messages:

```text
          PAD (transmitter)                          PHONE (receiver)
  5 V ─► bridge ─► series C ─► coil      ≈≈≈≈≈►  coil ─► series C ─► rectifier ─► regulator ─► charger ─► battery
                     110–205 kHz         magnetic       (resonant at 100 kHz)   VRECT      5 V      (article 02)
                                           field
            ▲                                                                       │
            │  the pad sees changes of ≥15 mA or ≥200 mV                            │
            └──────────── the phone switches an R or a C next to its coil ◄────────┘
                             (packets at 2 kbit/s)
```

The control loop during charging (time runs downwards):

```text
 PAD                                                    PHONE
  │  transmits at f = 150 kHz                              │
  │ ─────────────── power ───────────────────────────────► │  measures VRECT = 6.0 V; target 7.0 V
  │                                                        │
  │ ◄────────── control error: c = +20 ─────────────────── │  (asks for more)
  │  target current × (1 + 20/128)                         │
  │  lowers f towards resonance                            │
  │ ─────────────── more power ──────────────────────────► │  VRECT rises towards 7.0 V
  │                                                        │
  │ ◄────────── received power: 2.9 W ──────────────────── │
  │  sending 3.1 W → loss 0.2 W < 0.5 W → carry on         │
  │                                                        │
  │ ◄────────── end power transfer: charge complete ────── │
  │  switches the coil off, goes back to waiting           │
```

The frequency, voltages, value of c and power figures in this second diagram are an invented example to show the order of the messages. They do not come from any specific device.

## Limits, exceptions, and real-world cases

**Metal in between.** A piece of metal in an alternating magnetic field heats up by induction: currents form inside it and dissipate energy. The specification tests the pad with four reference objects: a 15 mm steel disc, an aluminium ring, a 0.1 mm aluminium foil and a 22 mm aluminium disc. None may exceed 60 °C, except the foil, which may reach 80 °C (Qi v1.3, *Foreign Object Detection*, table 4).

**How they are detected.** There are two methods. During charging, the pad computes the difference between the power it sends and the power the phone reports receiving. If it exceeds about 500 mW, the pad must act (section 5.1). The estimate has margins: received power may be off by 350 mW up to 5 W, by 500 mW between 5 and 10 W, and by 750 mW above that (table 6). In the bq500511A the default threshold is 400 mW, adjustable from 0 to 1000 mW (SLUSCN3A, section 7.3.4). Before charging, in the Extended Power Profile, the pad can measure the quality factor and resonant frequency of its coil at 100 kHz. A foreign metal pulls Q below the reference value the phone declares (section 4.1).

**A small object can slip through.** Power-loss detection compares two estimates with errors of hundreds of milliwatts. At 15 W, an error of just 10 mW in calibration can shift the effective threshold by 100 mW (FOD, table 8). That is why the Extended Power Profile has a calibration step and why, since Qi 2.2, there is an extra Q check with the phone already in place (WPC, specification history).

**Alignment.** With the phone off-centre, coupling drops. To deliver the same power, the pad has to move closer to resonance and push more current through its coil, with more losses. The bq51013A datasheet recommends repeating its design calculations at several misalignments for that reason. Qi 2.0 (April 2023) introduced the Magnetic Power Profile (MPP), with magnets that hold and align the phone, and Qi 2.1 (September 2024) added pads that align themselves (WPC).

**Heat comes from both sides.** Energy that does not reach the battery becomes heat in the coils, in the pad's transistors, and in the phone's rectifier and regulator. TI quotes transmitter designs above 75% efficiency with its bq500511A, but the page does not say between which two points it is measured. That figure and the receiver's 93% cannot be multiplied to get a wall-to-battery efficiency: unverified. On top of that, the battery charger reduces current when hot, just as with a cable (see [article 02](02-WhyFastChargingSlowsDownNearFull.md)).

**Not everything works with everything.** Version 2.0 does not require full backward compatibility with 1.x. It also restricted receiver signalling to resistive load modulation, and Qi 2.2 brought capacitive modulation back (WPC, specification history). An EPP phone on a BPP pad must negotiate a lower guaranteed power and keep working at it (Qi v1.3, *Power Delivery*, section 7).

## Practical consequences

**For the person using the phone.** The pad does not "push" power: the phone asks for it, and it may ask for little. Slow charging when the phone is hot, full or off-centre is the system working as designed. A coin or a key between pad and phone is exactly what metal detection is there to catch. A chip card or a case with metal in it can also absorb energy or stop charging.

**Why it gets warmer than with a cable.** With a cable, energy reaches the internal charger through copper with almost no loss. Without one, there are two extra stages: conversion into a magnetic field and conversion back to DC. The losses from those stages show up as heat right next to the battery.

**For the person designing the device.** The receiver coil has to be close to the surface, 2.5 mm at most, with ferrite behind it. Any nearby metal in the phone itself affects Q and coupling. And the receiver does more than receive energy: it has to measure the power it receives accurately, because the pad's safety depends on that number.

## Frequently asked questions

### Is it the same as a transformer?

The principle is the same: induction between two coils. The difference is coupling. In a transformer the coils share a core and nearly all the field passes from one to the other. In Qi there is air, plastic and glass, and coupling is 0.5 or less. That is why resonant circuits and a control loop are needed.

### Who decides the power, the pad or the phone?

The phone. The pad offers a ceiling according to its profile. Within that ceiling, the phone sends control errors that raise or lower the power. If the phone stays silent for more than 1.8 s, the pad shuts off.

### Does wireless charging use USB Power Delivery?

Not between the pad and the phone. That conversation happens through the magnetic field itself. USB PD can be involved earlier, between the wall adapter and the pad, if the pad is powered over USB-C (see [article 03](03-HowAChargerAndPhoneAgreeOnVoltage.md)). Qi 2.2 added power modes for USB-C adapters (WPC, specification history).

### Is it the same as the NFC in a contactless card?

They share induction and talking by varying the load. But NFC runs at 13.56 MHz and mainly carries data, with just enough energy for a chip. Qi runs below 205 kHz, or at 360 kHz in the magnetic profile, and its goal is to move watts. The card's mechanism is in the article [How does a contactless card talk to the reader without a battery?](../03_ShortRangeRadio/02-HowAContactlessCardTalksWithoutABattery.md).

## Sources

- Wireless Power Consortium. *Qi Specification, Introduction*, version 1.3, January 2021. Sections 3.1, 4.1 to 4.5 and 5. <https://www.wirelesspowerconsortium.com/media/cd4ljryt/qi-v13-introduction.pdf>
- Wireless Power Consortium. *Qi Specification, Communications Physical Layer*, version 1.3, January 2021. Sections 2.1 to 2.4 and 3.1 to 3.3. <https://www.wirelesspowerconsortium.com/media/mxdjdezs/qi-v13-comms-physical.pdf>
- Wireless Power Consortium. *Qi Specification, Power Delivery*, version 1.3, January 2021. Sections 1, 5.2, 7, 10 and 12. <https://www.wirelesspowerconsortium.com/media/o3wi4bug/qi-v13-power-delivery.pdf>
- Wireless Power Consortium. *Qi Specification, Foreign Object Detection*, version 1.3, January 2021. Sections 4.1, 5.1 and 5.2; tables 4, 6 and 8. <https://www.wirelesspowerconsortium.com/media/klfjiwfh/qi-v13-fod.pdf>
- Wireless Power Consortium. *Qi Specification, Mechanical, Thermal, and User Interface*, version 1.3, January 2021. Sections 2 and 4. <https://www.wirelesspowerconsortium.com/media/mulpwedm/qi-v13-mech-therm.pdf>
- Wireless Power Consortium. *The Qi Wireless Power Transfer System, Power Class 0 Specification, Parts 1 and 2*, version 1.2.3, February 2017. Sections 1.3, 3.1.1, 5.1.1, 5.1.2, 5.1.3.6 and 5.2.3.3; tables 8 and 14. Copy hosted by the Milwaukee School of Engineering: <https://faculty-web.msoe.edu/johnsontimoj/EE4980/files4980/Qi-PC0-part1&2-v1.2.3a.pdf>
- Wireless Power Consortium. *History of the Qi Specifications* (knowledge base): versions 1.0 to 2.3, with dates and changes. <https://www.wirelesspowerconsortium.com/knowledge-base/specifications/history-of-the-qi-specifications/>
- Texas Instruments. *bq51013A, bq51014 Integrated Wireless Power Supply Receiver, Qi (WPC) Compliant* (SLUSAY6B), datasheet, March 2012, revised October 2013. <https://www.ti.com/lit/pdf/slusay6>
- Texas Instruments. *bq500511A Low Cost 5-V Wireless Power Transmitter Controller for WPC v1.2 A11 Transmitters* (SLUSCN3A), datasheet, August 2016. Sections 7.3.4, 7.4.1, 7.4.2, 8.2.2.1 and 8.2.2.7. <https://www.ti.com/lit/gpn/bq500511a>
