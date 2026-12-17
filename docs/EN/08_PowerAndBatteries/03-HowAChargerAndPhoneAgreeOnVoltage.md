---
title: "How do a USB-C charger and a phone agree on what voltage to use?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 3
depth: "intermediate"
summary: "A USB-C charger gives no more than 5 V until the phone asks for more. First, two resistors on the CC pin detect the connection and advertise how much current the charger allows at 5 V. Then, if both speak USB Power Delivery, the charger sends a list of voltages and currents over that same pin, the phone picks one, the charger accepts it and signals when the new voltage is ready. A higher voltage allows more power with the same current through the cable."
prerequisites:
  - "Current, voltage, power and Ohm's law (P = V · I, V = I · R)"
  - "Why fast charging slows down near full (article 02 in this section)"
translation: "../../ES/08_EnergiaYBaterias/03-ComoAcuerdanElCargadorYElMovilLaTension.md"
---

# How do a USB-C charger and a phone agree on what voltage to use?

## Question and framing

The same 65 W USB-C charger can charge a laptop at 20 V, a phone at 9 V and a pair of earbuds at 5 V. If it gave the earbuds 20 V, it would damage them. Something has to settle the voltage before any energy flows. This article asks one concrete question: how do the charger and the phone agree on voltage and current, and who decides?

The path runs from the electrical detection on the connector's CC pin to the messages of the USB Power Delivery (USB PD) protocol, including its adjustable-voltage variant (PPS). The figures come from application notes by STMicroelectronics, Texas Instruments and Power Integrations, which summarize the USB-IF specifications. The current USB PD specification is Revision 3.2, Version 1.1 (October 2024), also published as IEC 62680-1-2, Edition 8.0. Out of scope: proprietary fast-charging protocols, detection of pre-USB-C chargers, data transfer over the cable and wireless charging. No chargers or cables are recommended.

The depth is intermediate. You only need to know that power is voltage times current and that a resistor dissipates I² · R. [Article 02](02-WhyFastChargingSlowsDownNearFull.md) explains what happens next, inside the phone, between the charger chip and the cell.

## Short answer

The charger always starts at 5 V and only changes voltage when the phone picks one of the options the charger has offered over the CC pin; the charger offers, the phone chooses, and nothing changes until both confirm.

### 60-second summary

Besides its power pins (VBUS and ground), a USB-C connector has two configuration pins: CC1 and CC2. The cable connects only one of them end to end. The whole agreement happens over that wire.

1. **Detection.** The charger puts a pull-up resistor (Rp) on CC. The phone puts a pull-down (Rd). Together they form a voltage divider. The charger sees the CC voltage drop and knows something is attached. Only then does it turn on 5 V.
2. **Current advertisement.** The value of Rp sets the divider voltage. The phone measures it and knows whether it may draw default USB current, 1.5 A or 3 A at 5 V. This works without any message.
3. **PD negotiation.** If both speak USB PD, the charger sends a message over CC with its list of offers: for example 5 V, 9 V, 15 V and 20 V, each with a maximum current. The phone picks one and requests it. The charger accepts, changes the voltage and signals when it is stable. Every message is confirmed with an acknowledgement.

Why raise the voltage? The cable and connector limit the current, usually to 3 A. At 3 A, only 15 W gets through at 5 V; at 20 V, 60 W does. And cable losses depend on current, not voltage.

## Mental model

Think of a restaurant with a fixed menu. When you sit down, the waiter brings water: always, to everyone. Then he brings the menu with the dishes the kitchen can make today. You pick one. The waiter confirms the order, the kitchen cooks it and tells you when it is on the table. You cannot order something that is not on the menu, and the kitchen serves nothing you did not order.

The water is the 5 V. The menu is the charger's list of offers. Your order is the phone's request.

The analogy breaks in three places. First, the table exists before the waiter: in USB-C, "noticing someone is there" is electrical, done with two resistors, not a conversation. Second, every line of the dialogue is confirmed by an automatic acknowledgement; if it is missing, the message is retried or dropped. Third, the cable has a say too: if it does not declare that it carries more than 3 A, the charger cannot offer more, even if the "kitchen" could.

## Technical mechanism

### 1. What happens in the system

In USB PD terms, the charger is the source and the phone is the sink. The full sequence, from the moment you plug in the cable, is:

1. **No connection, no voltage.** The charger keeps VBUS off. It only watches its CC1 and CC2 pins, each with its Rp pull-up (AN5225, section 4).
2. **Connection.** The phone has an Rd to ground on both its CC pins. The cable joins one of the charger's CC pins to one of the phone's. That CC pin drops in voltage. The charger detects the connection and which pin it came through, which tells it the plug orientation (SLYY109B; AN5225, section 4.1).
3. **5 V.** The charger puts 5 V on VBUS (TN1536, section 1.2).
4. **Reading the advertised current.** The phone measures its CC voltage and works out how much current it may draw at 5 V, with no further talk (AN5225, table 7).
5. **Offer.** If the charger speaks USB PD, it sends a *Source_Capabilities* message with its power offers (TN1536, section 1.2; SLVA842, section 4).
6. **Request.** The phone answers with a *Request* message that says which offer it wants and how much current it intends to use (SLVA842, section 2.2).
7. **Acceptance.** The charger replies *Accept*. While the voltage changes, the phone cuts its draw to under 500 mA (SLVA842, section 4).
8. **Ready.** Once the new voltage is stable, the charger sends *PS_RDY*. From that point the new agreement holds.

Each message in steps 5 to 8 gets a *GoodCRC* from the other side, confirming it arrived intact. The basic negotiation is therefore eight messages (SLVA842, sections 4.1 and 4.2).

### 2. What each component does

**Rp and Rd: detection without software.** Rp runs from the charger's CC pin to a fixed voltage. Rd runs from the phone's CC pin to ground and is 5.1 kΩ (AN5225, table 6). The CC voltage is that of a divider:

```text
V_CC = V_pull-up · Rd / (Rp + Rd)
```

The charger picks Rp according to the current it wants to advertise. With a 5 V pull-up, the values are 56 kΩ (default USB current), 22 kΩ (1.5 A) and 10 kΩ (3 A) (AN5225, table 5). Working it out with Rd = 5.1 kΩ:

- 56 kΩ gives 5 · 5.1 / 61.1 ≈ 0.42 V;
- 22 kΩ gives 5 · 5.1 / 27.1 ≈ 0.94 V;
- 10 kΩ gives 5 · 5.1 / 15.1 ≈ 1.69 V.

The phone compares that voltage with three bands: 0.25 to 0.61 V is default current; 0.70 to 1.16 V, 1.5 A; 1.31 to 2.04 V, 3 A (AN5225, table 7). Each result lands in its own band. The arithmetic is ours; the inputs are from the ST note. A Texas Instruments chip that uses current sources instead of resistors holds CC at 0.918 V or 1.68 V to advertise 1.5 A or 3 A (TPS25741, section 8.3.3), inside the same bands.

This part alone delivers up to 15 W (5 V · 3 A) with no protocol at all (SLVA842, section 1).

**The CC pin as a data line.** Once connected, the same CC wire carries the USB PD messages. Communication is half-duplex at 300 kbit/s (AN5225, section 6.1). Bits are encoded in biphase mark code (BMC): there is always a level change at the end of each bit, and a "1" adds another in the middle of the bit (TPS25741, section 8.3.3). That lets the receiver recover the clock from the signal itself. Before encoding, each group of 4 bits becomes a 5-bit symbol (4b5b encoding). Each packet starts with a 64-bit alternating preamble, followed by a start-of-packet marker (SOP), a header, the data, a CRC check code and an end marker (AN5225, section 6.1). The specification uses a 32-bit CRC (IEC 62680-1-2, section 5.6.2).

During communication the CC pin sits at a DC level between 0.9 and 1.7 V, depending on the advertised current (TPS25741, section 8.3.3). The messages ride on that level and never touch VBUS.

**The offer: power data objects (PDOs).** *Source_Capabilities* carries a list of 32-bit PDOs. The two top bits give the type: fixed supply, battery or variable (SLVA842, table 1). A fixed PDO encodes voltage in 50 mV units and maximum current in 10 mA units (SLVA842, table 2). For example, 9 V is 180 units of 50 mV and 3 A is 300 units of 10 mA. The first PDO is always the 5 V one (SLVA842, section 2.2).

**The request: the request data object (RDO).** The phone's *Request* carries an RDO. It gives the position of the chosen offer in the list (1 is the 5 V one), the operating current and the maximum current, both in 10 mA units (SLVA842, tables 8 and 9). A "capability mismatch" bit lets the phone say that no offer fully meets its needs (SLVA842, section 2.2). So the phone decides the voltage, but only among those the charger has offered.

**The electronically marked cable.** To the protocol, a cable is more than a pair of wires. Up to 60 W (20 V and 3 A), any USB-C cable will do. Above 3 A or above 20 V, the cable needs an electronic marker (e-marker): a small chip that declares the current it can carry (TN1536, section 1.1). That chip is powered from the other CC pin, which the charger turns into a 5 V output called VCONN (SLYY109B). The charger can talk to the cable's chip using its own start markers (SOP' and SOP''), distinct from the SOP it uses with the phone (AN5225, section 6.1). If the cable does not confirm 5 A, the charger stays at 3 A.

**PPS: adjustable voltage.** Besides fixed voltages, the charger can offer an adjustable range, called a programmable power supply (PPS). The phone then requests a specific voltage within the range, in 20 mV steps, and a current limit in 50 mA steps (Power Integrations, "How to Design Small USB-C PD and PPS Adapters"). Typical ranges are, for example, 3.3 to 11 V or 3.3 to 21 V (AN5225, table 8).

PPS exists so the wall charger can take over part of the work of the phone's internal charger. With a 2:1 switched-capacitor converter inside the phone, the battery voltage is half the input voltage and its current is double. That puts 6 A into the battery with only 3 A in the cable. Texas Instruments measures up to 97% efficiency at 6 A and under 800 mW dissipated in the phone, versus more than 2 W with a conventional internal charger (SLYT743). For this to work, the phone keeps adjusting the charger's voltage in 20 mV steps while charging (SLYT743). In other words, the negotiation does not happen once; it runs for the whole charge.

### 3. Key parameters

| Parameter | Value | Scenario and source |
|---|---|---|
| Initial voltage | 5 V, only after detecting the connection | TN1536, section 1.2 |
| Rd in the phone | 5.1 kΩ | AN5225, table 6 |
| Rp with a 5 V pull-up | 56 kΩ (default) · 22 kΩ (1.5 A) · 10 kΩ (3 A) | AN5225, table 5 |
| V_CC bands in the phone | 0.25–0.61 V · 0.70–1.16 V · 1.31–2.04 V | AN5225, table 7 |
| Power without USB PD | up to 15 W (5 V · 3 A) | SLVA842, section 1 |
| Message rate | 300 kbit/s, half-duplex, BMC with 4b5b | AN5225, section 6.1 |
| Preamble | 64 alternating bits | AN5225, section 6.1 |
| Fixed PDO resolution | 50 mV and 10 mA | SLVA842, table 2 |
| Fixed voltages (SPR) | 5, 9, 15 and 20 V; up to 5 A and 100 W | TN1536, section 1.1 |
| Fixed voltages (EPR) | 28, 36 and 48 V; up to 240 W | TN1536, section 1.1 |
| Maximum VBUS | 22 V (SPR) · 55 V (EPR), including tolerance | TN1536, section 1.3.2 |
| Cable without e-marker | up to 3 A and 20 V (60 W) | TN1536, section 1.1 |
| PPS steps | 20 mV voltage · 50 mA current | Power Integrations; SLYT743 |
| Phone draw during the change | under 500 mA | SLVA842, section 4 |
| VBUS discharge on detach | within 650 ms | SLYY109B |

### 4. Diagram or flow

The CC divider with the cable attached:

```text
   CHARGER (source)                          PHONE (sink)
   5 V ──┐
         Rp  (56 k / 22 k / 10 k)
         │
   CC ───┴──────────── cable CC wire ───────────────┬─── CC
                                                     Rd  5.1 k
                                                     │
   GND ──────────────── cable ground ────────────────┴─── GND

   V_CC ≈ 0.42 V → default current
   V_CC ≈ 0.94 V → 1.5 A at 5 V
   V_CC ≈ 1.69 V → 3 A at 5 V
```

The USB PD negotiation, in order (time runs downward):

```text
 CHARGER                                         PHONE
    │  sees Rd on CC, puts 5 V on VBUS             │
    │ ───────────────────────────────────────────► │
    │  Source_Capabilities [5 V 3 A | 9 V 3 A |    │
    │                       15 V 3 A | 20 V 3 A]   │
    │ ───────────────────────────────────────────► │
    │                                     GoodCRC  │
    │ ◄─────────────────────────────────────────── │
    │                 Request [offer 2: 9 V, 3 A]  │
    │ ◄─────────────────────────────────────────── │
    │  GoodCRC                                     │
    │ ───────────────────────────────────────────► │
    │  Accept                                      │
    │ ───────────────────────────────────────────► │
    │                    GoodCRC · drops to <500 mA│
    │ ◄─────────────────────────────────────────── │
    │  VBUS rises from 5 V to 9 V                  │
    │  PS_RDY                                      │
    │ ───────────────────────────────────────────► │
    │                                     GoodCRC  │
    │ ◄─────────────────────────────────────────── │
    │  contract: 9 V, up to 3 A (27 W)             │
```

The list of offers is a made-up example for the diagram, not that of a particular charger.

## Limits, exceptions, and real-world cases

**If either side does not speak USB PD, it stays at 5 V.** The resistor-based agreement still works and gives up to 3 A. An accessory that needs no more power can do without the protocol.

**The phone may ask for less than is offered.** The charger's list is a ceiling. The phone chooses based on what its internal charger and battery accept at that moment: temperature, state of charge and charging phase (see [article 02](02-WhyFastChargingSlowsDownNearFull.md)). A 100 W charger connected to a phone that requests 9 V and 2 A delivers 18 W.

**The cable can be the bottleneck.** Without an e-marker, the limit is 3 A. A charger able to deliver 100 W (20 V and 5 A) stays at 60 W with an unmarked cable (TN1536, section 1.1).

**Cable losses rule.** An example with round numbers, not based on any measured cable: assume 0.2 Ω of total resistance, there and back. To deliver 27 W:

- at 9 V you need 3 A; the cable dissipates 3² · 0.2 = 1.8 W and the voltage drops by 0.6 V;
- at 5 V you would need 5.4 A, more than an unmarked cable allows; even a 5 A cable would be exceeded.

At 20 V, the same 27 W needs only 1.35 A, and the cable dissipates about 0.36 W. That is why high power arrives at high voltage.

**Errors are recovered.** If a message gets no *GoodCRC*, it is retried a limited number of times (IEC 62680-1-2, section 6.7.2). If the conversation breaks down entirely, there is a hard reset signal (*Hard Reset*), encoded with special symbols (AN5225, section 6.1.2; IEC 62680-1-2, sections 5.6.4 and 6.8.3). Exactly what the voltage does during that reset has not been verified in this article's sources.

**Proprietary protocols exist.** Some manufacturers also use their own fast-charging methods. This article does not cover them. What is described here is the standard's common mechanism.

## Practical consequences

**For the person using the phone.** Plugging a powerful charger into a small device is not dangerous in itself: the charger does not go above 5 V until the device asks. The real power is set by the smallest of three limits: what the charger offers, what the cable allows and what the phone requests. If a laptop charges slowly from a powerful charger, a cable without an e-marker is a reasonable suspect.

**For battery life.** With PPS, part of the voltage conversion moves out of the phone and into the charger. Less heat inside the phone helps, because heat speeds up cell ageing (see [article 02](02-WhyFastChargingSlowsDownNearFull.md)).

**For the device designer.** One port serves any power up to 240 W, but the design must withstand the highest voltage it might agree to, not just the usual one. The specification allows up to 22 V on VBUS in the standard range and 55 V in the extended range, tolerance included (TN1536, section 1.3.2).

## Frequently asked questions

### Is USB-C the same as USB Power Delivery?

No. USB-C is the connector and its cable, with resistor-based detection that gives up to 3 A at 5 V. USB PD is the message protocol that runs over the CC pin and enables other voltages. A device can have a USB-C connector and not implement USB PD.

### Who is in charge, the charger or the phone?

Both, in turns. The charger decides what to offer and the cable limits the current. The phone decides what to request within that offer. Neither can force a voltage on the other outside the agreement.

### Is PPS the same as "normal" USB PD fast charging?

No. With fixed voltages, the phone requests 9 V, for example, and its internal charger converts that to the battery voltage. With PPS, the phone adjusts the charger's voltage in 20 mV steps and can use a simpler, more efficient internal converter. The negotiation is the same; what is requested, and how often, changes.

### Why not raise the current instead of the voltage?

Because the heat in the cable and connector grows with the square of the current. Doubling the voltage doubles the power with the same losses. Doubling the current doubles the power and quadruples the losses.

## Sources

- USB Implementers Forum. *USB Power Delivery Specification*, Revision 3.2, Version 1.1, October 2024. Published as IEC 62680-1-2, Edition 8.0 (February 2026); preview with contents and structure: sections 5.3, 5.6.2, 5.6.4, 5.8, 6.3.1, 6.7.2 and 6.8.3. <https://assets.vde-verlag.de/iec-normen/preview-pdf/info_iec62680-1-2%7Bed8.0%7Den.pdf>
- STMicroelectronics. *USB Type-C and Power Delivery using STM32 MCUs and MPUs* (AN5225), application note, revision 7, June 2023. Sections 4.1, 4.2, 5 and 6.1; tables 5 to 8. <https://www.st.com/resource/en/application_note/an5225-usb-typec-power-delivery-using-stm32-mcus-and-mpus-stmicroelectronics.pdf>
- STMicroelectronics. *The basics of USB Type-C Power Delivery* (TN1536), technical note, revision 1, July 2024. Sections 1.1, 1.2 and 1.3.2. <https://www.st.com/resource/en/technical_note/tn1536-the-basics-of-usb-typec-power-delivery-stmicroelectronics.pdf>
- Texas Instruments. *USB PD Power Negotiations* (SLVA842), application report, November 2016. Sections 1, 2, 4 and 6; tables 1, 2, 8 and 9. <https://ti.com/lit/pdf/slva842>
- Texas Instruments. *A Primer on USB Type-C and USB Power Delivery Applications and Requirements* (SLYY109B), March 2022. <https://ti.com/lit/SLYY109>
- Texas Instruments. *TPS25741, TPS25741A USB Type-C and USB PD Source Controller* (SLVSDJ5D), datasheet, January 2018. Section 8.3.3. <https://ti.com/document-viewer/TPS25741A/datasheet/usb-power-delivery-bmc-transmission-cc1-cc2-vtx-slvsdg87724>
- S. Schnier, Y. Cui (Texas Instruments). "The architecture of a switched-capacitor charger with fast charging and high efficiency" (SLYT743). *Analog Design Journal*, 2Q 2018. <https://ti.com/lit/an/slyt743/slyt743.pdf>
- A. Kulkarni (Power Integrations). *How to Design Small USB-C PD and PPS Adapters*, 2022. <https://www.power.com/sites/default/files/documents/How_to_Design_Small_USB-C_PD_and_PPS_Adapters_A1221-13.pdf>
