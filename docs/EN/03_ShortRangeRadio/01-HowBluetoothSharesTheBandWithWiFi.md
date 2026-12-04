---
title: "How does Bluetooth share the 2.4 GHz band with WiFi without clashing?"
section: "03_ShortRangeRadio"
language: "en"
status: "published"
order: 1
depth: "intermediate"
summary: "Bluetooth does not stay on one frequency: it hops hundreds of times per second between narrow channels, following a sequence both ends compute on their own, and it drops the channels where packets keep failing. Inside a single phone that is not enough, so an arbiter shares antenna time between the two radios."
prerequisites:
  - "What a band, a channel and a decibel are (glossary)"
  - "Multipath fading (article 00·03)"
  - "How WiFi devices take turns (article 01·01)"
translation: "../../ES/03_CortoAlcance/01-ComoConviveBluetoothConElWiFi.md"
---

# How does Bluetooth share the 2.4 GHz band with WiFi without clashing?

## Question and framing

Your Bluetooth earbuds and your home WiFi use the same slice of radio: the 2.4 GHz band, from 2400 to 2483.5 MHz. It is unlicensed. Anyone may transmit in it within certain power limits. Routers, mice, watches, game controllers and microwave ovens all live there. Even so, music usually plays without gaps while the laptop downloads at full speed. The question is how. What does Bluetooth do to avoid colliding with WiFi when neither one is in charge of the other?

This article explains Bluetooth frequency hopping in its two flavours: Classic Bluetooth (BR/EDR, the one behind traditional headphones) and Bluetooth Low Energy (LE). It also explains adaptive hopping, which learns which channels are dirty, and the arbiter that shares time when WiFi and Bluetooth live on the same chip.

- **Depth:** intermediate. There are figures for frequency, time and power, but no hard equations.
- **Prerequisites:** knowing what a channel and a decibel are (both in the [glossary](../../../guides/TaxonomyAndGlossary.md)). It helps to have read [Why does signal strength change so much when you move a phone a few centimetres?](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md) and [How do devices on a WiFi network take turns so they don't transmit at once?](../01_WiFiNetworks/01-HowWiFiDevicesTakeTurnsToTransmit.md).
- **Out of scope:** how two devices pair, audio profiles and their codecs, Bluetooth encryption, distance measurement (Channel Sounding) and other radios in the same band, such as Zigbee or Thread.

## Short answer

Bluetooth never sits on one frequency: it keeps hopping between narrow channels along a sequence both devices compute separately, and it stops using the channels where its packets fail, which are usually the ones WiFi occupies.

### 60-second summary

WiFi takes a wide channel, about 20 MHz, and stays there. Bluetooth does the opposite. It splits the band into narrow channels: 79 of 1 MHz in Classic and 40 of 2 MHz in LE. It changes channel on every packet or at every appointment between the two devices. Classic can hop up to 1600 times per second.

The two ends do not tell each other which channel comes next. Both know a shared clock and address, and from them they compute the same pseudo-random sequence.

If a packet lands on a channel WiFi is using, it is lost and resent on the next hop. But losing one packet in four is expensive. That is why adaptive frequency hopping (AFH) exists: the device running the connection keeps track of failing channels and strikes them off the list. From then on the sequence only uses clean channels.

Hopping cannot solve one case: WiFi and Bluetooth inside the same phone. The antennas are a few centimetres apart. When WiFi transmits, it deafens the Bluetooth receiver even on a different channel. There a hardware arbiter steps in and decides, moment by moment, which radio may use the antenna.

## Mental model

Picture a couple talking at a fair full of stalls with loudspeakers. Instead of staying in one corner, they change tables every few seconds. They don't need to warn each other: both carry the same list of tables and the same watch. If they can't hear each other at a table, they cross it off, and next time that table comes up they go to one of the others.

WiFi would be a large group that has taken over a whole area of the fair and won't move. The couple ends up avoiding that area without ever speaking to the group.

**Where the analogy breaks.** The couple hears the noise before sitting down. Bluetooth does not listen to the channel before transmitting: it sends and finds out the channel was dirty because the packet does not arrive. It learns from its own errors, with a delay of seconds. And inside a phone there is a problem the fair does not have. The WiFi radio and the Bluetooth radio share almost the same mouth. When one shouts, the other hears nothing, however far away its table is. Changing tables does not fix that. Taking turns does.

## Technical mechanism

### 1. What happens in the system

Coexistence is solved in three layers. Each tackles a different problem.

1. **Narrow channels.** Bluetooth cuts the band into pieces much finer than a WiFi channel. A 20 MHz WiFi channel covers about 21 Classic channels or about 10 LE channels. The rest stays free.
2. **Frequency hopping.** The connection changes channel all the time. If a hop lands on a busy channel, only that packet is lost. Error correction and retransmission cover the loss (see [How does a receiver fix bits that arrive wrong?](../00_Foundations/04-HowReceiversFixCorruptedBits.md)). Hopping also protects against multipath fading, which sinks some frequencies and not others.
3. **Adaptive frequency hopping (AFH).** The device running the connection classifies channels as good, bad or unknown. It then sends the other side a channel map listing the usable ones. The hop sequence is recomputed so it only lands on those.

A fourth piece lives outside the Bluetooth specification: traffic arbitration inside the device, when WiFi and Bluetooth share a chip or an antenna.

### 2. What each component does

**The channel plan.** Classic Bluetooth uses 79 channels of 1 MHz. Their centre frequencies are 2402 + k MHz, with k from 0 to 78. That is, from 2402 to 2480 MHz (Rohde & Schwarz, note 1C108). Bluetooth LE uses 40 channels spaced 2 MHz apart, also between 2402 and 2480 MHz (Bluetooth SIG, *LE Regulatory Aspects*, section 6.1). Of these, 37 carry connections. The other 3 (numbered 37, 38 and 39) are the advertising channels, where a device announces that it exists.

**The advertising channels are placed on purpose.** They sit at 2402, 2426 and 2480 MHz. The three most used WiFi channels at 2.4 GHz are 1, 6 and 11, centred on 2412, 2437 and 2462 MHz. With a nominal width of 20 MHz, they occupy roughly 2402-2422, 2427-2447 and 2452-2472 MHz. Channel 38 falls in the gap between WiFi 1 and 6. Channel 39 sits above 11. Channel 37 is at the lower edge of channel 1. Texas Instruments sums up the intent: these channels were chosen not to collide with the three most common WiFi channels (note SWRA475A).

**The clock and the address.** In Classic, the device running the connection (the central) imposes its clock and its address. Each 625 µs interval is a time slot. The hop sequence is derived from those two values. The cycle is so long that it takes about 23.3 hours to repeat at 1600 hops per second (Rohde & Schwarz). In LE, the central sets an access address for the connection. Each time they are due to talk, both count one more event and compute the next channel from that address and that counter.

**When it hops.** In Classic there is one hop per packet. A packet takes 1, 3 or 5 slots, and there is one hop regardless of its length. With single-slot packets that gives 1600 hops per second. In LE, the central and the peripheral agree to meet at a fixed period, the connection interval. At each meeting (a connection event) they exchange one or more packets on the same channel. The next meeting will be on another channel (Bluetooth SIG, *LE Primer*, section 7.8.1).

**How LE picks the channel.** There are two algorithms. The first adds a fixed hop each time, chosen at random between 5 and 16, and takes the remainder after dividing by 37. The second, introduced in Bluetooth 5.0, mixes the access address with the event counter. It yields a sequence that is harder to predict and repeats every 65,536 selections (Bluetooth SIG, *LE Regulatory Aspects*, 7.4.2; Core Specification, vol. 6, part B, 4.5.8). With all 37 channels in use, each channel is used on average 2.7% of the time. With only 15, it rises to 6.7%.

**The channel map.** It is a list marking each channel as used or unused: 79 entries in Classic and 37 in LE. The central maintains it. The peripheral may send it reports rating each channel as good, bad or unknown (Bluetooth SIG, *LE Primer*, 7.4). When the algorithm lands on an unused channel, it does not transmit there: it replaces it with one of the used channels, by a rule both sides know. A new map is sent with a procedure that fixes the exact event from which it applies. That way both switch at the same moment.

**How a channel is judged bad.** The specification defines the three categories but leaves the method to each manufacturer. In Classic, a channel is bad if a threshold of packet failures or measured interference is exceeded (Rohde & Schwarz, quoting specification 4.2). For example, a Rohde & Schwarz test instrument marks a channel bad after six consecutive errors on it.

**The arbiter inside the device (PTA).** In a phone, the WiFi and Bluetooth antennas are a few centimetres apart, or are the same antenna. Silicon Labs gives numbers: in small devices, isolation between antennas is often limited to 15-20 dB. To receive Bluetooth at −92 dBm while WiFi transmits at +20 dBm, even on distant frequencies, about 50 dB would be needed. That is not achievable. The solution is to share time. The mechanism is called packet traffic arbitration (PTA), described in the IEEE 802.15.2 recommended practice of 2003, clause 6. In its three-wire form, the Bluetooth radio raises a request line (REQUEST) and a priority line (PRIORITY). The WiFi radio answers with a grant line (GRANT). If the grant arrives, Bluetooth transmits. If not, it waits (Silicon Labs, AN1128 and coexistence guide).

### 3. Key parameters

| Parameter | Classic Bluetooth (BR/EDR) | Bluetooth LE |
|---|---|---|
| Channels | 79 of 1 MHz | 40 of 2 MHz (37 data and 3 advertising) |
| Centre frequencies | 2402 to 2480 MHz | 2402 to 2480 MHz |
| Hop rate | Up to 1600 hops/s, one per packet | One per connection event |
| Time slot | 625 µs | Not applicable: the connection interval rules |
| Minimum channels with AFH | 20 | 2 per the specification |
| Sequence cycle | 2²⁷ hops (about 23.3 h) | 65,536 selections (algorithm #2) |

Table sources: Rohde & Schwarz (Classic), Bluetooth SIG *LE Primer* and *LE Regulatory Aspects* (LE), and Core Specification, vol. 6, part B (minimum of 2 channels in LE).

Other useful figures:

- **How much a WiFi channel covers.** A 20 MHz channel covers about 21 of the 79 Classic channels. Without adaptive hopping, around 27% of hops would land in it (21/79, own calculation using the nominal width).
- **Three WiFi networks at once.** If channels 1, 6 and 11 are all active and nearby, about 16 Classic channels and about 6 of the 37 LE data channels remain free (own calculation using nominal 20 MHz widths). In Classic that falls short of the minimum of 20. The device has to keep some bad channels on the list.
- **What the rules require.** The European standard EN 300 328 requires adaptivity from equipment transmitting 10 dBm EIRP or more. An adaptive frequency-hopping device must also use at least 15 frequencies. In LE, the specification allows maps with far fewer channels. A device that drops below 15 has to meet the rules for another equipment type (Bluetooth SIG, *LE Regulatory Aspects*, 8.2).
- **How long it takes to adapt.** The specification does not fix it. In Rohde & Schwarz tests with a real device, striking a channel usually takes under 5 s. Bringing it back is slower, and the map can take 30 s or more to change.
- **How long Bluetooth may wait for WiFi.** Without forced pre-emption, a long WiFi transmission (MCS0, 20 MHz, large aggregated packets) can hold the antenna for up to 16 ms (Silicon Labs).

### 4. Diagram or flow

This is the band with a WiFi network on channel 6 and a Bluetooth LE connection using adaptive hopping. Each character is 2 MHz:

```text
MHz                 2402        2426       2448            2480
                    |           |          |               |
WiFi channel 6                  [==========]
LE data              *********** xxxxxxxxxx****************
LE advertising      A           A                          A

*  data channel in the map: used
x  channel marked bad: the algorithm replaces it with one of the *
A  advertising channels 37, 38 and 39 (2402, 2426 and 2480 MHz)
```

And this is how the phone decides who uses the antenna:

```text
Bluetooth radio                    Arbiter (in the WiFi radio)
     |                                       |
     |-- REQUEST + PRIORITY (high) --------->|  Is WiFi mid-transmission?
     |                                       |  Which priority wins?
     |<-------------------- GRANT -----------|  WiFi defers its transmission
     |========== Bluetooth packet ==========>|
     |-- releases REQUEST ------------------>|  WiFi resumes transmitting
```

## Limits, exceptions, and real-world cases

**Bluetooth does almost all the work.** WiFi listens before transmitting, but it tells signals apart. For a WiFi frame it backs off at very low levels. For energy without WiFi format it needs about 20 dB more before reacting (see [article 01·01](../01_WiFiNetworks/01-HowWiFiDevicesTakeTurnsToTransmit.md)). A weak Bluetooth signal barely makes it wait. It is Bluetooth that steps aside.

**Adaptive hopping learns late.** It classifies from errors already made, on a scale of seconds. Interference that comes and goes quickly, such as a download burst or a microwave switching on, causes losses before the map changes.

**There isn't room for everyone.** With three nearby WiFi networks on 1, 6 and 11, the band is nearly full. Classic must keep at least 20 channels and ends up using some dirty ones. 40 MHz WiFi networks at 2.4 GHz make the count worse.

**Advertising does not hop across the whole band.** Legacy advertising only uses channels 37, 38 and 39. Each round adds a random delay of 0 to 10 ms so it does not always coincide with others (Bluetooth SIG, *LE Primer*, 7.8.2.2.2). If those three channels are dirty, discovering devices is harder. Since Bluetooth 5, extended advertising leaves only a short pointer on those three channels. The rest of the content travels on the data channels.

**Inside the phone, the arbiter decides who loses.** If WiFi downloads flat out at 2.4 GHz and the arbiter favours audio, the download slows. If it favours WiFi, the audio needs more retransmissions. Silicon Labs measures an example with Bluetooth mesh: to push message loss below 1%, WiFi throughput fell by about 50%. The exact split depends on each manufacturer.

**Many Bluetooth devices together also collide with each other.** Each connection hops along its own sequence, without coordinating with the others. In a train carriage full of earbuds, two connections sometimes land on the same channel at the same time. Hopping turns those coincidences into isolated losses instead of long dropouts.

## Practical consequences

- **For the person using the device.** If Bluetooth audio stutters during a large download, the most likely cause is the 2.4 GHz WiFi network. A WiFi network on 5 or 6 GHz does not share a band with Bluetooth. It removes both over-the-air interference and the contest for the antenna at 2.4 GHz.
- **Why dropouts are short.** Hopping spreads losses over many packets. An audio buffer in the earbuds absorbs them almost always. You hear a gap when many losses in a row drain that buffer.
- **Why the mouse keeps working when the microwave is on.** Interference that covers part of the band only affects the hops that land there. The rest get through.
- **For the person designing devices.** Separating antennas, wiring the two radios to an arbiter and choosing the priorities matter as much as the protocol itself. The Bluetooth specification only handles coexistence between separate devices, not within one.

## Frequently asked questions

### Is frequency hopping there to stop eavesdropping?

That is not its job. The sequence is pseudo-random and hard to follow without the clock and the address, but it is not a cryptographic secret. Confidentiality comes from encryption. Hopping exists to coexist with other signals and to dodge fading.

### Does Bluetooth listen to the channel before talking, like WiFi?

No. The specification does not include that prior listening. Bluetooth transmits at low power in short packets and relies on hopping. European rules only require adaptivity mechanisms above 10 dBm EIRP.

### Is AFH the same as a router changing channel?

No. A WiFi router picks a channel and stays on it for hours. AFH changes the list of channels a Bluetooth connection hops across, and the sequence still changes channel hundreds of times per second.

### What if my WiFi is on 5 GHz?

Then there is no frequency overlap with Bluetooth, which only uses 2.4 GHz. Some contention may remain inside the phone if the two share an antenna or radio circuitry, but the over-the-air clash disappears.

## Sources

- Bluetooth SIG. *Bluetooth Core Specification 6.0*, vol. 2, parts A and B (Classic radio and baseband) and vol. 6, part B, section 4.5.8 (LE channel selection algorithms). <https://www.bluetooth.com/specifications/specs/core-specification-6-0/>
- Bluetooth SIG. *Bluetooth LE Regulatory Aspects* (informational document, v1.01), sections 6.1, 7.4 and 8.2. <https://www.bluetooth.com/wp-content/uploads/2023/03/bluetooth-le-regulatory-aspects-document.pdf>
- M. Woolley, Bluetooth SIG. *The Bluetooth Low Energy Primer*, sections 6.1, 7.4 and 7.8. <https://www.bluetooth.com/bluetooth-le-primer/>
- Rohde & Schwarz. *Bluetooth Adaptive Frequency Hopping on R&S CMW*, application note 1C108. <https://scdn.rohde-schwarz.com/ur/pws/dl_downloads/dl_application/application_notes/1c108/1C108_0e_Bluetooth_BR_EDR_AFH.pdf>
- Texas Instruments. *Bluetooth low energy Beacons* (SWRA475A), coexistence section. <https://www.ti.com/document-viewer/lit/html/SWRA475A/coexistence-swra4755506>
- Silicon Labs. *AN1128: Bluetooth Coexistence with Wi-Fi*. <https://www.silabs.com/documents/public/application-notes/an1128-bluetooth-coexistence-with-wifi.pdf>
- Silicon Labs. *Multiprotocol Wi-Fi Coexistence Fundamentals: Managed Coexistence* (cites IEEE 802.15.2-2003, clause 6). <https://docs.silabs.com/coexistence/latest/multiprotocol-wifi-coexistence-fundamentals/04-managed-coexistence>
- MathWorks. *WLAN Radio Frequency Channels* (2.4 GHz channels spaced 5 MHz; non-overlapping channels 1, 6 and 11). <https://www.mathworks.com/help/wlan/gs/wlan-radio-frequency-channels.html>
