---
title: "How does a phone stay connected to WiFi with the screen off without draining the battery?"
section: "01_WiFiNetworks"
language: "en"
status: "published"
order: 2
depth: "intermediate"
summary: "With the screen off, a phone's WiFi radio spends almost all its time asleep. Before dozing off it tells the access point, using one bit in a frame header. From then on, the access point holds anything that arrives for the phone and announces it in its beacons, sent every 102.4 ms. The phone wakes only to read those beacons, and asks for its data if it sees its number flagged. The price is latency: a message can wait at the access point until the next time the phone listens."
prerequisites:
  - "How devices on a WiFi network take turns to transmit (article 01·01)"
  - "What a frame and an acknowledgement are (glossary)"
translation: "../../ES/01_RedesWiFi/02-ComoDuermeElMovilSinSoltarElWiFi.md"
---

# How does a phone stay connected to WiFi with the screen off without draining the battery?

## Question and framing

You leave your phone on the table with the screen off. It stays on your home WiFi: messages and notifications arrive right away, or nearly. Yet a radio that listens to the channel nonstop draws almost as much power as one receiving data. How can the phone stay "connected" without keeping its radio on all the time?

This article explains client-side power saving in the IEEE 802.11 family: classic power save mode with beacons, TIM, DTIM and PS-Poll, its variant for periodic traffic (U-APSD), and the scheduled wake-ups of 802.11ax (TWT).

- **Depth:** intermediate. There is some simple arithmetic with milliseconds and milliwatts.
- **Prerequisites:** it helps to know how devices compete for the channel, covered in [How do devices on a WiFi network take turns so they don't transmit at once?](01-HowWiFiDevicesTakeTurnsToTransmit.md).
- **Out of scope:** what the processor and operating system draw with the screen off, how the system decides which apps may use the network, network scanning and the initial connection. Power saving on the access point itself is not covered either.

## Short answer

The phone tells the access point it is going to sleep, the access point holds its frames and announces them in its periodic beacons, and the phone only wakes its radio to read those beacons and collect what is waiting for it.

### 60-second summary

Every WiFi frame carries a power management bit in its header. When the phone sends a frame with that bit set to 1, the access point knows it is about to sleep. From then on it sends the phone nothing directly: it queues it instead.

The access point sends a beacon roughly every 102.4 ms. Inside is a bit list called the TIM, with one bit per connected device. If something is waiting for a device, its bit is 1.

The phone keeps its clock in step with the beacons and wakes just before each one it needs to read. If its bit is 0, it goes straight back to sleep. If it is 1, it asks for its frames with a short frame called PS-Poll, receives them and sleeps again.

Traffic addressed to everyone (broadcast and multicast) is held separately. It goes out only right after special beacons, the DTIMs, which repeat every few beacons.

So the radio spends most of its time asleep. In exchange, an incoming message can wait at the access point until the next beacon the phone listens to.

## Mental model

Picture a post office box with a notice board at the door. You do not wait at home for the postman: you tell the post office you will be away, and they hold your mail. Every so often the office posts a list of box numbers that have mail. You drop by at fixed times, check whether your number is on the list and, only if it is, go in to collect. Circulars for the whole neighbourhood are handed out at one set time, announced in advance.

Telling the office is the power management bit. The notice board is the beacon with its TIM. Your box number is the association identifier. Going in to collect is the PS-Poll. Circular time is the DTIM.

**Where the analogy breaks.** The office does not hold your mail forever. If you take longer than you promised when you connected, the access point may throw it away. Also, the board is not posted at an exact time: the beacon has to win the channel too, like any frame, and can go out a little late. And the expensive part is not the walk to the office but reading the board: listening with the radio on costs nearly as much as receiving data.

## Technical mechanism

### 1. What happens in the system

Sequence of classic power save mode (IEEE 802.11-2024; Jain, slides 5-23 and 5-26; Linux documentation):

1. **Association.** When it connects, the phone receives an association identifier (AID), a small number that identifies it within that network. It also declares its listen interval: how many beacons it promises to let pass, at most, before waking (Linux).
2. **Announcing sleep.** The phone sends a frame with the power management (PM) bit set to 1. If it has no data to send, it uses an empty data frame (*null data*). The access point acknowledges the frame and from then on marks the phone as asleep (Jain, 5-23 and 5-26; TI, section 3.6.2.1).
3. **Buffering.** Everything that reaches the access point for that phone is queued (Jain, 5-26).
4. **Beacon announcement.** In each beacon, the access point includes the TIM element. Bit number AID of its map is 1 if frames are waiting for that device (Jain, 5-26; Linux).
5. **Waking.** The phone powers its radio just before the beacon's scheduled time, receives it and reads its bit.
6. **Collection.** If the bit is 1, the phone sends a PS-Poll frame with its AID. The access point answers with one frame. If that frame has the *More Data* bit set to 1, more are waiting, and the phone sends another PS-Poll (Jain, 5-26; TI, section 2.10.2.1).
7. **Back to sleep.** When a frame arrives with *More Data* set to 0, or if its bit was 0 to begin with, the phone switches off the radio until the next beacon it needs.
8. **Broadcast and multicast.** If any device on the network is asleep, the access point also holds frames addressed to everyone. It sends them right after each DTIM beacon, and flags this with the bit for AID 0 (Linux).

To return to active mode, the phone sends a frame with the PM bit set to 0. The access point then stops holding its frames and sends them directly.

### 2. What each component does

**The beacon.** A management frame the access point sends periodically. The period is measured in time units (TU) of 1024 µs. The typical value is 100 TU, that is, 102.4 ms (Linux). The beacon carries a timestamp that devices use to align their clocks with the access point's (IEEE 802.11-2024). That shared clock is what lets them sleep and wake right on time.

**The power management (PM) bit.** A bit in the control field of every frame. Set to 1 it means "I am in power save from now on". Set to 0, "I am active" (Jain, 5-23). The client always signals the mode change; the access point cannot put it to sleep.

**The AID.** The device's index into the TIM map. The full map has 2008 bits, 251 bytes: bit 0 for traffic to everyone and the rest for associated devices (Linux).

**The TIM and its partial map.** Sending 251 bytes in every beacon would be wasteful. So the TIM carries a partial map: only the run of bytes that contains some 1, plus an offset saying where it starts. If nothing is waiting, the map is a single zero byte (Linux).

**The DTIM.** A TIM with an extra meaning: right after this beacon, the access point will send all the traffic to everyone that it is holding. The TIM includes two counters. The DTIM period says how many beacons apart DTIMs are. The DTIM count says how many beacons remain until the next one, and is 0 at the DTIM itself (Linux). A sleeping device has to wake at DTIMs if it wants that traffic.

**The listen interval.** The client's commitment, in beacons, declared at association. The access point only guarantees to hold frames for that long. After that, it may discard them (Linux). An access point may even reject the association if the requested interval is too long for its buffers.

**PS-Poll and *More Data*.** PS-Poll is a short control frame that says "I am AID such-and-such; send me one frame". Each PS-Poll releases one frame. The *More Data* bit tells the phone whether anything else is left in its queue (Jain, 5-26). The method spends one request frame per frame received. TI recommends it only for very sparse traffic (TI, section 2.10.2.1).

**U-APSD (WMM Power Save).** An improvement aimed at short, periodic, two-way traffic, such as a voice call sending a packet every 20 ms. Instead of one PS-Poll per frame, any frame the phone sends while in power save acts as a trigger. The access point responds by releasing the held frames of the same traffic category; how many is agreed at connection time. If the phone has nothing to send and the beacon shows data for it, it sends an empty data frame to trigger delivery. It only works if both ends support WMM (TI, section 3.6.1.1; Jain, 5-26).

**TWT (Target Wake Time).** It arrives with 802.11ax and comes from 802.11ah. Client and access point agree on appointments: a wake time, an interval between appointments and a minimum awake duration. Outside those appointments, the client does not even need to listen to beacons. Each client can hold up to 8 agreements. There is also a group variant, where the access point sets the appointments for a group and announces them in its beacons (Nurchis and Bellalta).

**Automatic power save.** Chips do not stay in power save while there is traffic. On the TI CC33xx, when there is activity, the client sends an empty frame with PM set to 0 and becomes active. After a configured time without traffic, it sends another with PM set to 1 and goes back to sleep (TI, section 3.6.2.1). The guide does not give that time's value.

### 3. Key parameters

**Timing.** Starting from the typical beacon value (100 TU = 102.4 ms; Linux), the maximum wait for a held frame depends on how many beacons apart the client listens (calculated):

| The client listens… | Period | Maximum wait for a frame | Average wait (random arrivals) |
|---|---|---|---|
| Every beacon | 102.4 ms | 102.4 ms | 51.2 ms |
| Every 3 beacons (e.g. DTIM 3) | 307.2 ms | 307.2 ms | 153.6 ms |
| Every 10 beacons | 1024 ms | 1024 ms | 512 ms |

On top of that wait comes the time needed to win the channel for the PS-Poll and the reply, explained in [article 01·01](01-HowWiFiDevicesTakeTurnsToTransmit.md).

**Power of the radio states.** Halperin *et al.* measured an Intel WiFi Link 5300 card (802.11n, 3×3) on its 3.3 V supply:

| State | Measured power |
|---|---|
| Asleep (beacon timer still running) | 100 mW |
| Listening to an idle channel, 1 antenna | 820 mW |
| Listening to an idle channel, 3 antennas | 1.45 W |
| Receiving, 1 antenna | 0.94 W |
| Transmitting, 1 chain | 1.28 W |

Source: Halperin *et al.*, HotPower 2010, tables 2 and 3. The key conclusion: listening to a channel where nothing is happening costs about 8 times more than sleeping, and almost as much as receiving. This is a 2010 laptop card; a current phone chip draws much less in every state, but the ratio between sleeping and listening is what explains the design.

**How much is saved.** Illustrative assumption, not measured: with that card's values, the radio wakes for 2 ms at each beacon it reads and there is no traffic (calculated):

| Behaviour | Average power |
|---|---|
| Always listening | 820 mW |
| Wakes at every beacon (2 ms every 102.4 ms) | ≈ 114 mW |
| Wakes every 3 beacons (2 ms every 307.2 ms) | ≈ 105 mW |

Going from always listening to listening at every beacon cuts consumption sevenfold. Skipping beacons saves far less, because the floor is set by the sleep state. So, in this example, lowering sleep power matters as much as spacing out wake-ups.

**Keeping the association alive.** A sleeping client with no traffic still sends something now and then so the access point does not assume it has gone. The TI chip sends an empty frame if it has sent nothing to the access point for 55 s (TI, section 2.4.1).

### 4. Diagram or flow

```text
CLASSIC POWER SAVE (beacon every 102.4 ms, DTIM period = 3; the phone has AID 5)

Phone ──frame with PM=1──→ AP          "from now on, I'm asleep"
Phone ←───────ACK──────── AP           AP: holds everything arriving for AID 5

 t (ms):   0           102.4          204.8          307.2
 AP:      [B DTIM]     [B]            [B]            [B DTIM]
           TIM: —      TIM: AID 5     TIM: —         TIM: AID 0 → traffic to everyone
                       └ a message
                         arrives
 Phone:   wakes        wakes          wakes          wakes
          bit 5 = 0    bit 5 = 1      bit 5 = 0      bit 0 = 1 → stays listening
          → sleeps     │              → sleeps       → receives broadcast → sleeps
                       ├─ PS-Poll (AID 5) ─────→ AP
                       ├←─ frame (More Data = 1) ─ AP
                       ├─ PS-Poll (AID 5) ─────→ AP
                       ├←─ frame (More Data = 0) ─ AP
                       └→ sleeps

U-APSD (voice call, one packet every 20 ms)
 Phone ──voice frame (trigger)──→ AP
 Phone ←── held voice frames ──── AP   → sleeps until the next packet

TWT (802.11ax)
 Phone ⇄ AP: agreement {wake time, interval, minimum duration}
 Phone:  [awake]──────asleep, not reading beacons──────[awake]──────…
```

## Limits, exceptions, and real-world cases

- **Saving power costs latency.** A message that arrives just after a beacon waits until the next one the phone reads. Listening every 102.4 ms, that wait is short for a chat. For an online game or a video call it is too long, and the phone switches to active mode while that traffic lasts.
- **Traffic to everyone wakes everyone.** ARP requests, device discovery announcements and other broadcast packets go out after each DTIM. On a network with a lot of this traffic, the phone keeps listening after every DTIM even though none of it is for it.
- **Skipping DTIMs has a cost.** The TI chip offers a mode that wakes only every n DTIMs. The guide itself warns that broadcast and multicast frames sent between DTIMs can be lost in that mode (TI, section 3.6.2.2). If an ARP request is lost, the device may take longer to answer whoever is looking for it.
- **The beacon is not punctual to the microsecond.** The access point has to win the channel to send it, like any other frame. On a busy channel it can go out a little late, and the phone has to keep listening until it arrives (IEEE 802.11-2024).
- **The access point sets the DTIM period.** The client does not choose it. A short DTIM period gives traffic to everyone less latency and costs clients more battery; a long one does the opposite. The client's listen interval only makes sense within what the access point agrees to hold.
- **TWT needs support at both ends.** It is an 802.11ax feature. With an older access point, the phone falls back to classic power save. In Nurchis and Bellalta's simulations, the average delay with TWT is roughly half the interval between appointments: the saving is paid in latency again.

## Practical consequences

- **Notifications arrive "almost" instantly.** The extra wait added by power saving is tenths of a second, less than what the internet and the app's server add.
- **A "noisy" network drains battery even when you are not using it.** If your network has many devices sending broadcasts, the phone keeps its radio awake longer at each DTIM.
- **Access point settings matter.** The beacon period, the DTIM period and support for U-APSD and TWT are decided by the access point, and they affect the battery of every connected client.
- **For designers:** the goal is not to transmit less but to listen less. Listening to an idle channel costs almost as much as receiving. Every mechanism in this article exists so the radio knows exactly when it needs to be awake.

## Frequently asked questions

### Is this the same as a phone's idle mode on the cellular network?

The idea is the same; the mechanism is not. On the cellular network, an idle phone wakes at instants derived from its identity to listen for pages, and the network does not know which cell it is in, as explained in [How does the network find your phone to tell it about a call when it is idle?](../02_CellularNetworks/03-HowTheNetworkFindsAnIdlePhone.md). On WiFi, the phone stays associated with one specific access point, which holds its frames and announces them in its TIM.

### If the radio is asleep, is it really still connected?

Yes. The association, the encryption keys and the IP address all remain valid. Sleeping is a state of the radio, not a disconnection. The access point knows the phone is there and holds its frames.

### Does the phone decide, or the router?

Each decides part of it. The phone decides when to sleep, with the PM bit, and declares its listen interval. The access point sets the beacon period, the DTIM period and whether it accepts U-APSD or TWT.

### What happens if the phone does not wake up in time?

Frames stay queued as long as the access point has room and the agreed listen interval has not been exceeded. After that, it may discard them. It is then up to higher layers, such as TCP, to retransmit what was lost.

## Sources

- IEEE. *IEEE Std 802.11-2024: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Approved 2024-09-26, published 2025-04-28. <https://standards.ieee.org/standard/802_11-2024.html>
- Linux Wireless. *Power Savings on IEEE-802.11*. Linux kernel wireless subsystem documentation. <https://wireless.docs.kernel.org/en/latest/_sources/en/developers/documentation/ieee80211/power-savings.rst.txt>
- R. Jain. *IEEE 802.11 Wireless LANs, Part I: Basics*. Washington University in St. Louis, course CSE574, 2022. Slides 5-23 and 5-26. <https://research.engineering.wustl.edu/~jain/cse574-22/ftp/j_05lan.pdf>
- Texas Instruments. *CC33xx WLAN Features Guide* (SWRU616B), 2023-2024. Sections 2.4.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-1FEA10D2-1A8D-47CE-B3CD-4B8F9ACFC182>), 2.10.2.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-2D7A8C2A-9B8D-4C1B-B738-FC6226678A15>), 3.6.1.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-956F9DDD-1457-4B2D-B4ED-656E7C900D02>), 3.6.2.1 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-FBD00686-D7A1-4E2D-9510-A4A60806B6D7>) and 3.6.2.2 (<https://www.ti.com/document-viewer/lit/html/SWRU616B/GUID-0F4FB8C4-023B-40EA-9A15-30EA17F6DE42>).
- D. Halperin, B. Greenstein, A. Sheth, D. Wetherall. "Demystifying 802.11n Power Consumption". *USENIX HotPower 2010*, tables 2 and 3. <https://www.usenix.org/event/hotpower10/tech/full_papers/Halperin.pdf>
- M. Nurchis, B. Bellalta. "Target Wake Time: Scheduled access in IEEE 802.11ax WLANs". arXiv:1804.07717, 2018. <https://arxiv.org/abs/1804.07717>
