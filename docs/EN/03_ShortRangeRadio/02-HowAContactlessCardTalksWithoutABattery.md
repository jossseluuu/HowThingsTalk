---
title: "How does a contactless card talk to the reader without a battery?"
section: "03_ShortRangeRadio"
language: "en"
status: "published"
order: 2
depth: "intermediate"
summary: "The card transmits nothing on its own. The reader creates a 13.56 MHz magnetic field that induces a current in the card's coil and powers it. To answer, the card switches a load on and off across its coil, and the reader notices those changes in its own field."
prerequisites:
  - "What a frequency, an antenna and a link are (glossary)"
  - "Why higher frequencies reach less far (article 00·01), recommended"
translation: "../../ES/03_CortoAlcance/02-ComoHablaUnaTarjetaSinBateriaConElLector.md"
---

# How does a contactless card talk to the reader without a battery?

## Question and framing

A contactless bank card, a transit pass or an office access badge has no battery. It is a chip and a copper coil sealed in plastic. Yet when you bring it near a reader, the chip starts up, receives commands and answers in a fraction of a second. The question is how. Where does the card get its energy, and how does it send data when it has nothing to transmit a radio signal with?

This article explains the physical layer of ISO/IEC 14443 proximity cards, the basis of contactless payments and of most NFC uses. It covers magnetic coupling, how the card is powered, how the reader sends it data, and the load modulation the card uses to answer.

- **Depth:** intermediate. There are frequency, field and timing figures, and a single formula explained step by step.
- **Prerequisites:** knowing what a frequency and an antenna are (see the [glossary](../../../guides/TaxonomyAndGlossary.md)). It helps to have read [Why does a higher-frequency radio signal reach a shorter distance?](../00_Foundations/01-WhyHigherFrequenciesReachLess.md).
- **Out of scope:** payment cryptography (the EMV standard and its keys), the protocol that separates several cards at once (anticollision), the NFC message format, and the long-range tags used in warehouses, which work differently.

## Short answer

The card does not transmit: the reader creates a magnetic field that powers it, and the card answers by changing how much of that field it absorbs, like someone tugging on a rope the other person is holding.

### 60-second summary

The reader drives a 13.56 MHz alternating current through a flat coil. That current creates a magnetic field that reverses direction 13.56 million times per second.

The card has a coil of its own. When it enters the field, the changing field induces a voltage in it, just like the secondary winding of a transformer. A capacitor makes the coil resonate at exactly that frequency, which multiplies the voltage. The chip rectifies it and runs on it.

To send data, the reader stops transmitting for very brief instants (type A) or lowers its field slightly (type B). The card reads those gaps as bits.

To answer, the card switches a small load on and off across its coil. With the load connected, it absorbs more energy from the field. Because the two coils are coupled, the reader feels that tug in the current of its own coil. The card does this at 847.5 kHz so that its very weak signal sits apart in frequency from the reader's.

Everything depends on the near magnetic field, which weakens very quickly with distance. That is why it works at a few centimetres, and why payments are designed for 4 cm at most.

## Mental model

Picture two people joined by a taut rope. One of them, the reader, shakes it constantly at a fixed rhythm. The other, the card, has no strength of its own: it just holds its end. The motion that reaches it is enough to turn a small dynamo, and that is how it gets energy.

To send a message, the reader stops shaking for an instant; the card feels the pause. To answer, the card shakes nothing. It simply tightens or loosens its grip in a pattern. When it tightens, the rope gets heavier to move, and the reader feels it in its arm.

**Where the analogy breaks.** A rope carries the full force from one end to the other. Magnetic coupling does not: only a small part of the reader's field passes through the card's coil, and that part plummets as the card moves away. Also, the card's "tug" is tiny compared with the reader's shaking. The reader does not feel it as a big change in force, but as a weak signal at a different frequency that it must pick out with filters.

## Technical mechanism

### 1. What happens in the system

A contactless transaction always follows the same order. The reader leads and the card only answers.

1. **The reader emits a continuous field.** A 13.56 MHz current flows through its coil. That frequency is in a band set aside for industrial, scientific and medical use (ISM). Its tolerance is ±7 kHz.
2. **The card wakes up.** On entering the field, its coil picks up a voltage. Once that rectified voltage reaches the required level, the chip starts. There is no button or switch: being inside the field means being on.
3. **The reader asks.** It modulates the amplitude of its own field to send a command. The field never disappears completely for more than an instant, because it is also the card's power supply.
4. **The card answers.** When the reader finishes, the card modulates its load. The reader detects those variations in its coil and decodes them.
5. **Repeat.** The exchange takes turns (half duplex). Throughout, the reader keeps the field on.

All of this happens in the **near field**. At 13.56 MHz the wavelength is about 22.1 m. The near-field boundary lies roughly at λ/2π, about 3.5 m. Cards work at a few centimetres, deep inside that zone. There the energy does not travel away as a wave: it stays stored in the magnetic field around the reader's coil. That is why a nearby coil can take some of that energy and why, when it does, the reader notices.

### 2. What each component does

**The reader coil.** A flat copper loop, often palm-sized or smaller. Its current creates the field. The same coil powers, transmits and receives.

**The reader's matching circuit.** Capacitors tune the coil to resonate at 13.56 MHz and let the amplifier deliver maximum current. A filter removes harmonics. The quality factor (Q) measures how sharp the resonance is. A high Q gives more field but stretches transitions and distorts pulses. A low Q is more robust. NXP suggests starting values from 20 to 30, depending on the bit rate to support.

**The card coil.** A few turns of copper running around the edge of the card. By Faraday's law, the changing field passing through it induces a voltage across its ends. That voltage grows with frequency, coil area, number of turns and field strength.

**The resonance capacitor.** Together with the coil it forms a resonant circuit. Near resonance, the voltage at the chip is several times higher than without it. The card's own frequency usually sits a little above 13.56 MHz. For example, Texas Instruments recommends about 13.7 MHz for one of its tag chips.

**The rectifier and regulator.** They turn the alternating voltage into direct voltage and stabilise it for the chip. An internal capacitor stores some charge, just enough to ride through the reader's brief pauses.

**The load modulator.** A switch that connects a resistor or a capacitor across the coil. When it closes, the card absorbs more energy from the field, or shifts its resonance. That variation is the answer.

**The reader's receiver.** It measures the current or voltage on its coil and looks for the sidebands the card produces. It separates them from the much stronger carrier with filters.

### 3. Key parameters

**The frequency: 13.56 MHz ±7 kHz.** Everything else is derived by dividing it. Calling this frequency fc:

| Quantity | Relation | Value |
|---|---|---|
| Response subcarrier | fc/16 | 847.5 kHz |
| Basic bit rate | fc/128 | 106 kbit/s (one bit lasts about 9.4 µs) |
| Other ISO bit rates | fc/64, fc/32, fc/16 | 212, 424 and 848 kbit/s |

At 106 kbit/s each bit lasts 8 subcarrier periods. EMV payments stay at 106 kbit/s, which allows antennas with a somewhat higher Q.

**The field: between 1.5 and 7.5 A/m.** ISO/IEC 14443-2 requires the card to work in a field of at least 1.5 A/m. It also caps the reader at 7.5 A/m. The margin between them is a factor of 5. The range follows from that factor.

**How it falls with distance.** On the axis of a circular loop of radius r, the field at distance x is proportional to:

```text
H(x) ∝ r² / (r² + x²)^(3/2)
```

Close to the coil (x much smaller than r) the field is almost constant. Far away (x much larger than r) it falls as 1/x³: double the distance and the field drops by 8. At x = r it is already 35 % of the maximum; at x = 2r, 9 %; at x = 3r, 3 %. The voltage induced in the card is proportional to the field, so the power it can collect falls even faster.

**A worked example.** Take a reader that gives 7.5 A/m at 2 mm from its surface, the maximum allowed. The card works as long as the field stays at or above 1.5 A/m, that is, until it drops to one fifth. Using the formula above, on the axis:

- a 4 cm diameter coil (r = 2 cm) reaches about 2.8 cm;
- a 10 cm diameter coil (r = 5 cm) reaches about 6.9 cm.

These match the figures in NXP's antenna design guide for its PN5180 reader: "almost 3 cm" and "almost 7 cm". The guide also notes that the best range comes with a radius close to the target distance. A bigger coil does not always help: it also spreads the field thinner near its surface.

**The payment operating volume: 0 to 4 cm.** EMV level 1 tests use reference cards to check that the reader delivers enough energy throughout that volume. They do it by measuring the DC voltage each reference card obtains. The minimums range between about 3.2 and 4.6 V depending on the card and the distance.

**Reader-to-card modulation.**

- **Type A:** the reader switches the field off completely for very short pauses (100 % ASK). The position of each pause within the bit encodes a 0 or a 1 (modified Miller code). The card rides through the pause on the charge in its capacitor.
- **Type B:** the reader lowers the field by about 10 % instead of switching it off (10 % ASK, NRZ coding). The card never loses power, but the signal is harder to distinguish. EMV accepts a modulation index of 10 to 14 %.
- **Type F (FeliCa):** also uses shallow ASK (grouped with type B's), but with Manchester coding.

**Card-to-reader response.**

- The card switches its load at 847.5 kHz. That creates two sidebands around the carrier, at 12.7125 MHz and 14.4075 MHz.
- **Type A at 106 kbit/s:** the subcarrier is switched on and off (OOK) with Manchester coding.
- **Type B, and type A at higher rates:** the subcarrier changes phase (BPSK) with NRZ-L coding.
- **Type F:** no subcarrier; it modulates the load directly with Manchester coding.

The amplitude of this response is much smaller than the reader's own modulation. An Analog Devices note warns that it can be hard to see on an oscilloscope. The standard sets a minimum amplitude that depends on the field, and the reader must detect that minimum.

**The energy available.** It is scarce but not zero. ST states that some of its NFC tags can supply about 3 mA to external components from the field.

### 4. Diagram or flow

```text
 READER (powered)                                  CARD (no battery)
 ────────────────                                  ─────────────────

 13.56 MHz amplifier                               Coil + capacitor
        │                                          (resonates near 13.56 MHz)
        ▼                                                 │
 Reader coil ═══════ near magnetic field ═══════▶  induced voltage
        ▲            (falls ~1/x³ far from the coil)      │
        │                                                 ▼
        │                                          Rectifier + regulator
        │                                                 │
        │                                                 ▼
        │                                             Chip running
        │                                                 │
 1) COMMAND: pauses (type A) or 10 % dip (type B) ──────▶ chip decodes
        │                                                 │
        │                                                 ▼
 2) ANSWER: reader coil current                    Load switch
    varies ◀──────────── coupling ─────────────── toggles at 847.5 kHz
        │
        ▼
 Filter: separates the sidebands
 (13.56 MHz ± 847.5 kHz) from the carrier
        │
        ▼
 Card's bits
```

## Limits, exceptions, and real-world cases

**Orientation matters.** The card collects energy from the field passing through its coil. Held parallel to the reader, it gets the most. Held edge-on, almost no flux passes through it. NXP's guide also shows zones near the edge of the reader antenna where no useful field can be measured. A card there does not start up even when very close.

**Metal detunes.** A metal plate near either coil absorbs part of the field and shifts its resonance. A card stuck to a phone's metal case, or a reader mounted on a metal surface, can lose almost all of its range. NXP's guide puts the worst case of metal loading at about 2 cm.

**Two cards at once.** If you present a wallet with two cards, both absorb energy and detune each other. Both also answer. The standard's anticollision protocol is designed to separate several cards, but in a payment the usual outcome is that the transaction fails or you are asked to present only one.

**Too much field is a problem too.** With the card pressed against the reader, the field can be very strong. The chip has to limit its voltage to avoid damage, and the resonance gets distorted. That is why the standard caps the maximum at 7.5 A/m.

**A phone as a card.** A phone emulating a card has a battery, but its antenna is small and surrounded by metal. With passive load modulation its answer would be too weak. Many phones therefore use active load modulation: instead of only absorbing, they transmit bursts of their own at the same frequency. To the reader, the result looks like an ordinary card's answer.

**Longer-range tags are a different family.** There are 13.56 MHz vicinity tags (ISO/IEC 15693) that reach about 20 cm at much lower rates, between 6 and 53 kbit/s according to ST. Warehouse tags, in UHF, do not use magnetic coupling: they work in the far field and are outside this article.

## Practical consequences

- **For the user.** You have to bring the card almost to touching the reader, and hold it flat. That is not a software limit: it is the physics of a field that falls as 1/x³. If a payment fails, taking the card out of a metal case or away from other cards usually fixes it.
- **For the phone battery.** Reading a card or a tag requires the phone to generate the field, which costs energy. Emulating a card, by contrast, costs little, because the reader supplies the field.
- **For reader designers.** The coil size is chosen for the distance to cover. The antenna's Q is chosen for the bit rate to support. Where nearby metal sits matters as much as the electronics.
- **For card designers.** The whole chip has to run on the energy collected a few centimetres away. That limits the available computing power and forces the chip to survive the reader's pauses without losing its state.

## Frequently asked questions

### Is the short range a security measure?

That is not its purpose. It is a consequence of using the near field. It helps keep a card in your pocket from activating by accident, but it does not protect the data. Payment security comes from the cryptography in the card and in the EMV protocol, which are outside this article.

### Are NFC and RFID the same thing?

RFID is the general name for any system that identifies objects by radio, across many bands and with different mechanisms. NFC is a specific family at 13.56 MHz. It brings together the proximity technologies (types A, B and F) and adds modes of its own, such as exchanges between two phones. A contactless bank card is both an ISO/IEC 14443 card and something an NFC phone can read.

### Why isn't Bluetooth used for payments?

Bluetooth works in the far field, at 2.4 GHz, and needs a battery at each end. Its range of metres means presence has to be proven some other way. A contactless card solves both energy and proximity with a single coil.

### If the card absorbs energy, does the reader "see" it even before it talks?

Yes, to some extent. A nearby card loads the reader coil and changes its tuning. Some readers use that effect to save energy. For example, the low-power card detection mode of NXP readers switches the field off and turns it on only in short pulses. In each pulse it checks whether the field has changed from a reference value. If the change exceeds a threshold, something is nearby and the reader starts asking. To read data, however, the card has to modulate its load.

## Sources

- ISO/IEC 14443-2:2016. *Cards and security devices for personal identification — Contactless proximity objects — Part 2: Radio frequency power and signal interface*. Preview with table of contents: <https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+14443-2-2016.pdf>
- Rohde & Schwarz. *Measurements on RFID Components according to ISO/IEC 14443* (application note 1MA113). Frequency, minimum and maximum field, modulations, subcarrier and bit rates. <https://scdn.rohde-schwarz.com/ur/pws/dl_downloads/dl_application/application_notes/1ma113/1MA113_3e_meas_on_RFID_components.pdf>
- NXP Semiconductors. *AN11740 – PN5180 Antenna design*, rev. 1.0, sections 3.1, 4.2 and 4.6. Coupling, quality factor, 3 and 7 cm ranges, field-free zones and metal loading. <https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/nfc/1564/1/PN5180%20Antenna%20design%20guide.pdf>
- STMicroelectronics. *TN1216 – ST25 NFC guide*, rev. 2. Inductive coupling, load modulation, NFC types, distances and modes. <https://www.st.com/resource/ja/technical_note/dm00190233-st25-nfc-guide-stmicroelectronics.pdf>
- Analog Devices. *Secure Microcontrollers NFC Overview*. Near field and the λ/2π boundary, card powering, ASK and load modulation. <https://www.analog.com/en/app-notes/secure-microcontrollers-nfc-overview.html>
- Analog Devices. *MAX32560 Contactless PCD Application Note — EMV 3.0 Level 1 Analog*. The 0 to 4 cm volume, reference card voltages and type B modulation index. <https://www.analog.com/en/resources/app-notes/max32560-contactless-pcd-application-noteemv-30-level-1-analog.html>
- NXP Semiconductors. *AN11785 – PN7462AU LPCD and Standby mode*, rev. 1.0. Card detection through detuning of the reader antenna. <https://www.nxp.jp/docs/en/application-note/AN11785.pdf>
- Texas Instruments. *RF430FRL15xH NFC and ISO/IEC 15693 Sensor Transponder Practical Antenna Design* (SLOA217A). Tag resonance, quality factor and measured distances. <https://ti.com/lit/pdf/sloa217>
