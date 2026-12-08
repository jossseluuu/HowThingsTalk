---
title: "How does a phone decide when to switch from one WiFi access point to another?"
section: "01_WiFiNetworks"
language: "en"
status: "published"
order: 3
depth: "intermediate"
summary: "In WiFi it is the phone, not the network, that decides when to change access point. It stays with the current one until the signal drops below a threshold, around −70 dBm on an iPhone. Then it looks for other access points on the same network and only moves to one that is clearly better, 8 to 12 dB stronger. Searching is the slow part of the switch. The 802.11k, 802.11v and 802.11r extensions shorten the search, let the network suggest a target and cut the handshake with the new access point down to four frames."
prerequisites:
  - "How devices on a WiFi network take turns to transmit (article 01·01)"
  - "What a WiFi beacon is (article 01·02)"
  - "What decibels, dBm and a BSSID are (glossary)"
translation: "../../ES/01_RedesWiFi/03-ComoDecideElMovilCuandoCambiarDePuntoDeAcceso.md"
---

# How does a phone decide when to switch from one WiFi access point to another?

## Question and framing

In a home with a mesh system, in an office or on a campus, the same WiFi network is broadcast by several access points. You walk with your phone from one end to the other and, at some point, it stops talking to the access point that was nearby and moves to another. Sometimes the switch goes unnoticed. Other times the phone stays "stuck" to a distant access point even though another one is right next to you. Who decides the switch, by what criterion, and why does it sometimes take a while?

This article explains roaming between access points of the same IEEE 802.11 network: when it is triggered, how candidates are found, how one is chosen and what the 802.11k, 802.11v and 802.11r extensions add.

- **Depth:** intermediate. There are figures in dBm and milliseconds, and simple arithmetic.
- **Prerequisites:** it helps to know how devices compete for the channel, covered in [How do devices on a WiFi network take turns so they don't transmit at once?](01-HowWiFiDevicesTakeTurnsToTransmit.md), and what a beacon is, covered in [How does a phone stay connected to WiFi with the screen off without draining the battery?](02-HowPhonesSleepWithoutDroppingWiFi.md).
- **Out of scope:** choosing a network (which SSID to use) on arriving somewhere new, switching from WiFi to the cellular network, how to set up a mesh system and the cryptographic details of the key exchange. Nor does it cover how access points move traffic between themselves over cable or radio.

## Short answer

The phone stays with its access point while the signal is acceptable; when it drops below a threshold, it looks for others on the same network, switches only if it finds one that is clearly better, and authenticates again with it.

### 60-second summary

In a cellular network, the network orders the change of tower. Not in WiFi: each device decides on its own when and where to switch.

The phone watches the power at which it receives its access point. As long as it stays above a threshold, it does nothing. Apple publishes its own: −70 dBm on iPhone and iPad, −75 dBm on Mac.

Once it crosses the threshold, the phone looks for other access points with the same network name. To do so it has to go through channels and listen on each one. That search takes up most of the time a switch needs.

It does not jump to the first one it finds. It demands a margin: on an iPhone, the candidate has to be heard 8 dB louder if the phone is transmitting data, and 12 dB if it is idle. That margin stops the phone from bouncing between two similar access points.

Once it picks one, the phone associates with it and renews the encryption keys. Without help, this can cost anything from a few tenths of a second to several seconds.

Three extensions speed it up. With 802.11k, the access point gives the phone a list of neighbours, and the phone only checks those channels. With 802.11v, the network can suggest a target. With 802.11r, the keys are prepared before the jump, and the switch shrinks to four frames.

## Mental model

Think of the car radio on a long trip. You are listening to a station. While it sounds fine, you leave it alone. When it starts to hiss, you search the dial for another frequency carrying the same programme. You do not switch to one that sounds just as bad: you wait for one that is clearly better. Some stations send, alongside the audio, the list of their frequencies in other areas; that way the radio tries only those instead of sweeping the whole dial.

The station is the network (the SSID). Each frequency carrying it is an access point. Sweeping the dial is scanning. The list of alternative frequencies is the 802.11k neighbour report.

**Where the analogy breaks down.** The car radio only listens. The phone, by contrast, has to introduce itself to the new access point, associate and agree on new keys before it can send a single byte. That part does not exist in the radio, and it is the part 802.11r speeds up. Also, in WiFi the "transmitter" can talk to the receiver: with 802.11v, the network can suggest which access point the phone should move to. A radio station does not know who is listening.

## Technical mechanism

### 1. What happens in the system

Sequence of a typical roam between two access points of the same network:

1. **Monitoring.** While connected, the phone measures the power at which it receives frames and beacons from its access point. Android, with the screen on, polls power and link statistics every 3 s (Android, *Wi-Fi network selection*).
2. **Trigger.** The power falls below the roaming threshold. On Apple devices the threshold is −70 dBm on iPhone and iPad and −75 dBm on Mac (Apple, *Wi-Fi roaming support*). Other possible triggers are losing the access point entirely or receiving a suggestion from the network via 802.11v (Microsoft, *Roaming operations*; Microsoft, *Fast Roaming*).
3. **Search.** The phone scans for other access points (other BSSIDs) with the same SSID. If it has an 802.11k neighbour report, it starts with those channels (Apple).
4. **Choice.** It compares the candidates with the current one. It only accepts one that beats the current access point by a fixed margin, and it also scores candidates by channel utilisation, number of clients and WiFi generation (Apple).
5. **Authentication and reassociation.** The phone introduces itself to the new access point with an authentication frame and a reassociation frame. Each one gets a response.
6. **New keys.** Each link between a device and an access point uses its own encryption keys. Without 802.11r, after reassociating the four-message handshake that derives those keys must be repeated and, on enterprise networks, sometimes the full 802.1X authentication with the server as well (Cisco, *802.11r/k/v fast roams*).
7. **Traffic.** With the keys installed, the phone resumes sending and receiving data through the new access point.

The switch is initiated by the client device. In Windows, for example, roaming is carried out by the adapter's driver when it loses the access point or detects another one offering a better connection (Microsoft, *Roaming operations*). This is the opposite of the cellular network, where the base station decides, as explained in [How does your phone switch from one cell tower to another without dropping the connection?](../02_CellularNetworks/02-HowYourPhoneHandsOverBetweenCellTowers.md).

### 2. What each component does

**The roaming threshold.** This is the signal level below which the client starts searching. The standard does not set it: each vendor chooses it. A high threshold, such as −65 dBm, makes the device search earlier and switch more often. A low one, such as −75 dBm, keeps it with the current access point longer. Apple uses −70 dBm on iPhone and iPad and −75 dBm on Mac (Apple). Android does not publish a roaming threshold as such. It does publish the level it considers "good" for the current connection: −73 dBm at 2.4 GHz and −70 dBm at 5 and 6 GHz (Android).

**The hysteresis margin.** This is how much the candidate has to beat the current access point by. Without a margin, a phone sitting still between two similar access points would jump back and forth with every fluctuation of the signal, which already varies a lot over a few centimetres (see [Why does signal strength change so much when you move a phone a few centimetres?](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md)). On iPhone and iPad the margin is 8 dB if the device is transmitting data and 12 dB if it is idle. On Mac it is 12 dB in both cases (Apple).

**Scanning.** There are two ways to look for access points on a channel. In passive scanning, the client listens on the channel until it hears a beacon; since beacons typically go out every 102.4 ms, it has to stay at least that long to be sure. In active scanning, the client sends a probe request and waits for replies. The standard defines two timers for that wait: *MinChannelTime*, the minimum it waits on a channel, and *MaxChannelTime*, the maximum if there is activity. Mishra, Shin and Arbaugh measured about 17 ms per channel with no replies and about 38 ms with replies on a Cisco card (Mishra *et al.*, 2003). While it scans another channel, the phone cannot receive data on its own.

**The neighbour report (802.11k).** 802.11k adds radio measurements to WiFi. One of them is the neighbour report: the client requests it from the access point and receives a list of nearby access points on the same network, with their channel. Windows uses it to shorten the list of channels it scans (Microsoft, *Fast Roaming*). Apple devices use the first six entries to decide which channels to scan first (Apple). A client only requests the report from access points that advertise this capability in their beacons (Cisco).

**Transition management (802.11v).** 802.11v lets the access point send the client a BSS Transition Management request listing candidate access points. It can do so because the client asked, to balance load, or because it sees the client would be better off elsewhere. The request can warn that the access point is about to disassociate the client (Cisco). It is a suggestion: the client replies and decides. Windows accepts and responds to these frames (Microsoft, *Fast Roaming*).

**Fast transition (802.11r).** On a normal network, every new access point means deriving new keys from scratch, and on enterprise networks it may mean repeating authentication with the server. 802.11r (Fast BSS Transition, FT) groups access points into a mobility domain. Within it, the master key obtained at the first connection is used to derive keys for each access point in the domain (IEEE 802.11-2024). So client and access point compute the session key before the jump or during the authentication exchange itself (Cisco, *802.11r design guide*). The switch comes down to four frames: FT authentication request and response, and reassociation request and response (H3C). There are two variants. In the over-the-air variant, the client talks directly to the target access point. In the over-the-DS variant, it does the first part through the current access point (H3C; Cisco).

**Key caches.** Without 802.11r there are more limited shortcuts. With PMK caching, a client returning to an access point it has used before reuses the master key from then and skips authentication with the server (Apple). Opportunistic key caching (OKC) extends that key to other access points on the same network; Windows uses it when 802.11r is not available (Microsoft, *Fast Roaming*). In both cases the four-message handshake is still needed.

### 3. Key parameters

**Published thresholds and margins.**

| Device | Threshold to start searching | Margin required of the candidate | Source |
|---|---|---|---|
| iPhone, iPad | −70 dBm | 8 dB transmitting, 12 dB idle | Apple |
| Mac | −75 dBm | 12 dB | Apple |
| Android (screen on) | Not published; "good" level: −73 dBm (2.4 GHz), −70 dBm (5/6 GHz) | Not published | Android |

Apple's example: an iPhone on a WiFi call at −75 dBm only accepts candidates at −67 dBm or better. A Mac at −75 dBm only accepts candidates at −63 dBm or better (Apple).

**How much 12 dB is.** According to the glossary, +10 dB is ten times the power. 12 dB is about 16 times more received power (calculated: 10^1.2 ≈ 15.8). The candidate does not have to be "a bit better", but much better.

**How long searching takes.** Mishra *et al.* measured roaming with three WiFi cards of the time on three real networks. In all nine combinations, the search accounted for more than 90% of the total switch time. The Cisco card took 399.8 ms on average just to search (Mishra *et al.*, 2003). These are 2003 cards, with no modern encryption, but the proportion explains why 802.11k exists.

**What the neighbour report saves.** Illustrative scenario, not measured: using the per-channel times of the Cisco card from Mishra *et al.* (calculated):

| Search | Channels | Search time |
|---|---|---|
| All channels, none replying | 30 | 30 × 17 ms ≈ 510 ms |
| All channels, all replying | 30 | 30 × 38 ms ≈ 1140 ms |
| Only the neighbour report channels | 3 | 3 × 38 ms ≈ 114 ms |

The number of available channels depends on the country and on the bands the device supports; 30 is just a round figure for the example. Apple sums up the effect: without 802.11k, scanning every channel on each band "can add several seconds" (Apple).

**Frames needed to switch.** Counting only the frames of the switch, without the search:

| Network type | Exchange after choosing the target | Frames |
|---|---|---|
| WPA2 personal (password), no 802.11r | Authentication (2) + reassociation (2) + four-message handshake (4) | 8 |
| Enterprise (802.1X), no 802.11r or cache | The above + full EAP authentication with the server | 8 + dozens, depending on the EAP method |
| Any, with 802.11r over the air | FT authentication (2) + reassociation (2) | 4 |

Sources: IEEE 802.11-2024; H3C; Cisco. In a sample Cisco log, full EAP authentication plus the four-message handshake took about 240 ms between the first and last line (calculated from the log timestamps: 21:44:47.425 to 21:44:47.666). Apple warns that with 802.1X this full exchange "might take several seconds" (Apple).

**What a gap means for a call.** A voice call sends one packet every 20 ms. A 400 ms search equals about 20 voice packets that cannot be received on the device's own channel (calculated), unless the device interleaves the search with traffic.

### 4. Diagram or flow

```text
AN iPHONE ROAMING BETWEEN TWO ACCESS POINTS OF THE SAME NETWORK

Power received from AP1 (dBm), walking from AP1 towards AP2
  −55 ─●
  −62 ──●
  −70 ─────●─────────── roaming threshold (iPhone) → starts searching
  −75 ──────────●
                │
                ├─ 1. (with 802.11k) asks AP1 for the neighbour report
                │      AP1 → list: AP2 (channel 36), AP3 (channel 100), AP4 (channel 6)
                ├─ 2. scans only those channels
                │      AP2: −64 dBm   AP3: −81 dBm   AP4: −78 dBm
                ├─ 3. chooses: AP2 beats AP1 (−75) by 11 dB
                │      transmitting → needs +8 dB  → OK
                │      idle         → would need +12 dB → would wait
                │
                ├─ 4a. WITHOUT 802.11r                 4b. WITH 802.11r (over the air)
                │   Phone ⇄ AP2  authentication (2)      Phone ⇄ AP2  FT authentication (2)
                │   Phone ⇄ AP2  reassociation (2)       Phone ⇄ AP2  reassociation (2)
                │   Phone ⇄ AP2  4-message handshake     → keys already derived
                │   [802.1X: + EAP with the server]
                │
                └─ 5. data through AP2

802.11v (suggestion from the network)
 AP1 ──transition request: "try AP2"──→ Phone
 Phone ──response (accept or reject)──→ AP1      → the phone still decides
```

## Limits, exceptions, and real-world cases

- **The "sticky" client.** Because the client sets the threshold, a device can stay with a distant access point at −68 dBm even with another one next to it at −45 dBm. Above its threshold, it simply does not search. For the network this is a problem: a distant client transmits at a lower rate and takes up more channel time.
- **Every vendor decides differently.** Apple's thresholds and margins are public; those of most chips and operating systems are not. Two phones at the same spot in the same home can behave very differently.
- **802.11r is not everywhere.** Windows 10 only uses 802.11r on 802.1X networks, not on password or open networks (Microsoft, *Fast Roaming*). Intel states that its adapters support neither 802.11r nor 802.11v on personal networks (Intel). Apple supports it on password and 802.1X networks depending on the network vendor, although Intel-based Macs do not support it (Apple). In a home with a password-protected mesh, many laptops perform the full roam.
- **Everything depends on the network enabling it.** All three extensions need support on the access points and in the client's driver. If they are not enabled on the network, they do not work (Microsoft, *Fast Roaming*).
- **The network can insist, not force.** An 802.11v request is a suggestion. To force the switch, the access point has to disassociate the client, which then loses the connection and searches from scratch. Some controllers also reject a client's association with an "AP busy" status code to balance load (Cisco).
- **Security limits.** 802.11r lets a client prepare keys with several access points. Cisco controllers limit FT exchanges with different access points to three to prevent denial-of-service attacks (Cisco, *802.11r design guide*).
- **Screen off changes who decides.** On Android, with the screen off, the WiFi chip's firmware performs the roaming scans; the operating system does not launch scans (Android).

## Practical consequences

- **The phone does not switch "as soon as there is a better one".** It switches when the current one is poor and the other is much better. That is why it can be slow to move to the access point in the room you just walked into.
- **WiFi calls feel roaming.** A switch without 802.11k or 802.11r can cut the audio for tenths of a second or more. With both extensions, the gap is usually imperceptible.
- **A mesh with more access points does not always help.** If the access points are very close together, the phone rarely crosses its threshold and margin, and stays with the first one it joined.
- **For network designers:** each access point's transmit power affects where clients cross their thresholds. Lowering it slightly makes each client search earlier and pick the nearest access point.
- **For client designers:** the threshold is a trade-off. If it is high, the device searches often and spends battery and channel time. If it is low, it puts up with slow links.

## Frequently asked questions

### Is this the same as handover between cell towers?

No. In the cellular network, the base station asks the phone for measurements, prepares the target tower and orders the phone to switch. In WiFi, the client decides when and where to go and associates on its own. 802.11v brings the two models a little closer, because the network can suggest, but the final word still belongs to the client.

### Why doesn't the phone just switch to the strongest access point?

Because switching has a cost: search, reassociation and new keys, with a possible gap. Also, the signal fluctuates by several decibels when you move the phone a few centimetres. Without a threshold and a margin, the phone would switch constantly.

### Does roaming change my IP address?

Usually not. If the access points form a single local network, with the same SSID and the same subnet, the phone keeps its IP address and open connections stay alive. Roaming happens underneath, at the link layer.

### Does 802.11r make the search faster?

No. 802.11r speeds up what happens after the target is chosen: the key exchange. What shortens the search is 802.11k, with its neighbour list. That is why they are usually enabled together.

## Sources

- IEEE. *IEEE Std 802.11-2024: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*. Approved 2024-09-26, published 2025-04-28. Incorporates the 802.11k, 802.11r and 802.11v amendments. <https://standards.ieee.org/standard/802_11-2024.html>
- Apple. *Wi-Fi roaming support in Apple devices*. Apple Platform Deployment guide. <https://support.apple.com/en-gb/guide/deployment/dep98f116c0f>
- Microsoft. *Fast Roaming with 802.11k, 802.11v, and 802.11r*. Windows driver documentation. <https://learn.microsoft.com/en-us/windows-hardware/drivers/network/fast-roaming-with-802-11k--802-11v--and-802-11r>
- Microsoft. *Roaming Operations*. Windows driver documentation. <https://learn.microsoft.com/windows-hardware/drivers/network/roaming-operations>
- Android Open Source Project. *Wi-Fi network selection*. <https://source.android.com/docs/core/connect/wifi-network-selection>
- Cisco. *Understand 802.11r/11k/11v Fast Roams on 9800 WLCs*. Technical document 221671. <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/221671-understand-802-11r-11k-11v-fast-roams-on.html>
- Cisco. 802.11r (BSS Fast Transition) deployment guide for wireless controllers. <https://www.cisco.com/c/en/us/td/docs/wireless/controller/technotes/80211r-ft/b-80211r-dg.html>
- H3C. *WLAN Roaming Configuration Guide*, section on 802.11r (FT). <https://www.h3c.com/en/d_202104/1399907_294551_0.htm>
- Intel. Support article 000102258 on fast roaming (802.11k, 802.11v and 802.11r) with its wireless adapters. <https://www.intel.com/content/www/us/en/support/articles/000102258.html>
- A. Mishra, M. Shin, W. Arbaugh. "An Empirical Analysis of the IEEE 802.11 MAC Layer Handoff Process". *ACM SIGCOMM Computer Communication Review*, vol. 33, no. 2, pp. 93-102, 2003. <https://cs.uwaterloo.ca/~brecht/courses/856/readings/handoff/empirical-analysis-of-handoff.pdf>
