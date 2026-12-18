---
title: "How does a smart home sensor last for years on a coin cell while staying connected to the network?"
section: "09_IOT"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "A battery sensor does not listen to the radio all the time: it sleeps almost always and wakes for a few milliseconds to ask its parent whether anything is waiting for it, or at times agreed with that parent. Its always-on parent holds messages in the meantime. To report an event it does not wait: it transmits as soon as the event happens. Battery life depends mostly on how often it asks and how much it draws while asleep."
prerequisites:
  - "How a Thread network is organised into routers and children (article 09·02)"
  - "What average current is and what a mAh measures (explained in the article)"
translation: "../../ES/09_IOT/04-ComoDuraTantoLaPilaDeUnSensorDeCasa.md"
---

# How does a smart home sensor last for years on a coin cell while staying connected to the network?

## Question and framing

A Thread door sensor runs on a CR2032 coin cell. It reports the moment you open the door, and it answers when the home controller asks it something. Even so, the cell lasts far longer than a few days. A radio that listened non-stop would drain it in that time. The question is what the sensor does to stay on the network while almost never listening.

This article explains how battery devices sleep on a Thread network and how Matter tunes that sleep. It focuses on how the radio's time is split and on the energy arithmetic.

- **Depth:** intermediate. There is some microamp arithmetic and a timing diagram.
- **Prerequisites:** it helps to know what a router and a child are in Thread, explained in [How does a message hop from device to device in a home Thread network, and what happens if you unplug one?](02-HowMessagesHopThroughAThreadMesh.md). The WiFi equivalent, for comparison, is in [How does a phone stay connected to WiFi with the screen off without draining the battery?](../01_WiFiNetworks/02-HowPhonesSleepWithoutDroppingWiFi.md). What you need about current and capacity is explained here.
- **Out of scope:** adding the device to the network, explained in [How does a Matter device join your home just by scanning its QR code?](03-HowAMatterDeviceJoinsYourHome.md); battery chemistry; Zigbee and other networks; and product comparisons.

## Short answer

The sensor keeps its radio off almost all the time, transmits as soon as it has something to say because its parent is always listening, and to receive it only wakes for a few milliseconds every so often to collect what its parent has held for it.

### 60-second summary

In Thread, mains-powered devices act as routers and keep their radio always on. A battery sensor attaches to one of them, its "parent", as a sleepy child.

Sending is not the problem. When the door opens, the sensor wakes, transmits and goes back to sleep. Its parent is always listening, so the alert arrives straight away.

Receiving is the problem. If something needs to reach the sensor, the parent holds it. The sensor wakes every so often and asks its parent whether anything is waiting. If nothing is, it goes back to sleep within a few milliseconds. Thread 1.2 adds another option: the sensor and its parent agree on fixed moments when the sensor listens briefly, with no need to ask.

Matter adds a policy on top: the sensor asks rarely while idle and very often for a few seconds after any activity.

The arithmetic shows why it works. In a Nordic Semiconductor measurement, each poll costs about 14 µC and the sleeping chip draws about 2 µA. Polling once a second, the average comes to about 16 µA, and a 225 mAh CR2032 would last around a year and a half. Polling every 30 s, the average drops to about 2.5 µA. At that point the biggest consumer is sleep, not the radio.

## Mental model

Think of someone who lives out in the country and rents a PO box at the village post office. The post office is open all day and receives their letters. They do not wait by the box: they drop by every so often. If there are letters, they take them; if not, they leave at once. When they want to send something, though, they go to the post office right then and hand it in, because the post office is always open.

The post office is the parent. The PO box is the queue where the parent holds messages. The visits are the sensor's polls. Visiting more often gets letters to their destination sooner, but costs more trips.

**Where the analogy breaks.** A post office keeps letters for weeks. A Thread parent only holds messages for a limited time and with little memory. If the sensor takes too long to ask, messages are lost. The Thread 1.2 mode has no postal equivalent either: it is the postman who comes to the house at an agreed time, and the sensor only has to open the door for an instant. For that, both clocks must stay in sync to within microseconds.

## Technical mechanism

### 1. What happens in the system

**The radio.** Thread uses IEEE 802.15.4 in the 2.4 GHz band at 250 kbit/s (Nordic, *nRF52840 Product Specification*, key features). A router keeps its radio always on and forwards traffic. A minimal device attaches to a single router, its parent, and hands everything to it (OpenThread, *Node Roles and Types*).

**Kinds of child.** A minimal child with its radio always on (MED) does not need to ask its parent anything. A sleepy child (SED) keeps its radio off most of the time and wakes now and then to ask (OpenThread, *Node Roles and Types*). Since Thread 1.2 there is also the synchronized sleepy child (SSED), which wakes at agreed moments instead of asking (Nordic, *Sleepy End Device types in Thread*).

**One cycle of a sleepy child (SED):**

1. The sensor sleeps. The radio is off and the processor is in its lowest-power mode, with a low-frequency clock running.
2. Its timer expires. The sensor turns on the radio and sends its parent a MAC-layer data request (Silicon Labs, *Sleepy End Devices*).
3. The parent acknowledges the request. In that acknowledgement, one bit says whether it has data pending for the child (Silicon Labs, *Sleepy End Devices*).
4. If the bit says no, the sensor turns the radio off and goes back to sleep.
5. If it says yes, the sensor keeps its receiver on, receives the frame and then goes back to sleep.

**When an event happens.** If the door opens, the sensor does not wait for its next turn. It wakes, transmits to its parent and goes back to sleep. The parent can receive it at any moment because its radio is always on (Nordic, *Thread device types*).

**One cycle of a synchronized child (SSED).** The child and the parent agree on a period. This is called Coordinated Sampled Listening (CSL). In each period, the child turns its receiver on for a short window. If the parent has something, it transmits right in that window. If there is no activity, the child goes back to sleep without having transmitted anything (Nordic, *Sleepy End Device types in Thread*). If a message does not fit in the window, the first frame arrives in it and the rest is collected with ordinary data requests, as with an SED (Nordic, *Thread device types*).

**Matter's policy.** Matter calls a device that is not always reachable an ICD (*Intermittently Connected Device*), such as a battery device that powers down parts of its hardware (Silicon Labs, *Matter ICD*). An ICD alternates between two modes:

- **Idle.** It polls its parent at a slow interval.
- **Active.** After network activity or an event, it polls at a fast interval for a minimum time. Then it returns to idle (Nordic, *Reducing power consumption in Matter*).

### 2. What each component does

**The parent (a Thread router).** It always listens. It keeps messages addressed to its sleepy children in a queue and delivers them when the child asks. In IEEE 802.15.4, each message held this way expires if it is not collected within a time limit, `macTransactionPersistenceTime`; when it expires, it is discarded (IEEE 802.15.4-2006, 7.1.1.1.3, as reproduced in IEEE 802.15 working document 15-09-0829).

**The sleepy child.** It decides how often to ask. A short period means it receives sooner but uses more power (Silicon Labs, *Sleepy End Devices*). Since Thread 1.2, OpenThread also uses Enhanced Frame Pending: the child can learn that data is waiting when it receives an ordinary message, without polling.

**Supervision.** The child needs to know whether its parent is still there. With OpenThread child supervision, the parent sends an empty frame to the child if it has not transmitted anything to it for a while. If the child does not hear its parent within a time limit, it treats the connection as lost and looks for a new parent. By default those times are 129 s on the parent and 190 s on the child (OpenThread, *Child Supervision*). The feature is disabled out of the box.

**Matter's ICD Management cluster.** It tells the rest of the network how the device sleeps (Silicon Labs, *Matter ICD*; Matter data model, `ICDManagement.xml`):

- `IdleModeDuration`: how long idle mode may last. It ranges from 1 to 64,800 s, that is, up to 18 h.
- `ActiveModeDuration`: the minimum length of active mode, in milliseconds.
- `ActiveModeThreshold`: how long the device stays active, at minimum, after network activity. It defaults to 300 ms.

**SIT and LIT.** Matter distinguishes two classes of ICD. A Short Idle Time (SIT) ICD polls at a slow interval of 15 s or less, so it can always be reached quickly; the typical example is a door lock. A Long Idle Time (LIT) ICD polls at an interval longer than 15 s. It needs to synchronize with whoever talks to it; the typical example is a sensor (Nordic, *Reducing power consumption in Matter*; Silicon Labs, *Matter ICD*). A LIT must support the Check-In protocol and stay active for at least 5 s after any activity (Silicon Labs, *Matter ICD*).

**Check-In.** If a LIT loses its clients' subscriptions, for example after a battery change, it sends a sessionless Check-In message to the registered client. It protects it with a secret shared at registration. That way the client knows the device is reachable again (Silicon Labs, *Matter ICD*).

### 3. Key parameters

**The cell.** A Duracell CR2032 has a nominal capacity of 225 mAh. It is measured with a continuous discharge into 15 kΩ down to 2.0 V. Its maximum continuous current is 3 mA, and it accepts 10 mA pulses for 1 s. Its self-discharge is under 2% per year at 20 °C (Duracell, CR2032 datasheet). 225 mAh equals 810 C of charge.

**Listening non-stop.** A typical chip for these networks, the nRF52840, draws 4.6 mA peak when receiving and 4.8 mA when transmitting at 0 dBm (Nordic, *nRF52840 Product Specification*). At a continuous 4.6 mA, a 225 mAh CR2032 would last about 49 h. That estimate ignores everything else, but it shows the scale: about two days.

**Sleeping.** The same chip draws 1.5 µA at 3 V with the real-time clock running to wake it, without RAM retention (Nordic, *nRF52840 Product Specification*). That is about 3,000 times less than listening.

**A real measurement.** Nordic measures a Thread 1.4 sleepy child on development boards at 3.0 V, with 0 dBm and one poll per second, with no pending data. With the nRF54L15 chip, each poll costs 14.3 µC, the average sleep current is 1.98 µA and the total is 980 µC per minute (Nordic, *OpenThread power consumption*). 14.3 µC is roughly 3 ms of receiver on-time at 4.6 mA; this equivalence is approximate, because the two figures come from different chips.

**The arithmetic.** Using that measurement and the 225 mAh cell, ignoring events, the sensor itself and self-discharge:

| Poll every | Charge per minute | Average current | Share spent asleep | Theoretical life |
|---|---|---|---|---|
| 1 s | 980 µC | 16.3 µA | 12% | ~1.6 years |
| 5 s | 290 µC | 4.8 µA | 41% | ~5.3 years |
| 30 s | 147 µC | 2.5 µA | 81% | ~10 years |

The 1 s row is Nordic's measurement. The other two are calculated with the same cost per poll and the same sleep current. Average current is the charge per minute divided by 60 s. Life is the capacity divided by the average current.

**What the arithmetic says.** As polls get further apart, the radio stops being the main consumer. Beyond a few seconds, the sleep current dominates. At 10 years, self-discharge of up to 2% a year also takes a noticeable share of the cell.

**CSL clocks.** In synchronized mode, the child must wake exactly when the parent transmits. IEEE 802.15.4-2015 requires oscillators accurate to 40 ppm (Nordic, *Sleepy End Device types in Thread*). At 40 ppm, a clock can drift up to 40 µs for every second that passes, or 400 µs in 10 s. That is why the listening window widens the longer it goes without resynchronizing. CSL scheduling uncertainty is expressed in units of 10 µs; Nordic's documentation gives 20 units, 200 µs, as the requirement. A smaller margin saves energy but raises the risk of missing the parent's transmission (Nordic, *Sleepy End Device types in Thread*).

**Typical Matter values.** Silicon Labs recommends an idle time of 3600 s and an activity threshold of 5000 ms for a LIT. For a SIT it recommends an idle time of 600 s and a threshold of 1000 ms. In its examples, the slow interval of a SIT on OpenThread is 5000 ms and the fast one 500 ms (Silicon Labs, *Matter ICD*). These are one vendor's recommendations, not mandatory values.

### 4. Diagram or flow

```text
 SLEEPY CHILD (SED) AND ITS PARENT
 time ─────────────────────────────────────────────────────────────►

 Parent   always listening ══════════════════════════════════════════
              ▲  │            ▲  │       ▲          ▲  │
 data     ────┘  │ ACK        │  │ ACK   │ door     │  │ ACK (+ data)
 request         ▼ nothing    │  ▼ none  │ alert    │  ▼
 Sensor   ─zzz─█─zzzzzzzzzzz─█─zzzzzzzz─█─zzzzzzzz─███─zzzzzzzzzzzzz
              ~ms            ~ms        event       receives the message
                                        (no wait)   held by the parent

 SYNCHRONIZED CHILD (SSED, CSL)
 Sensor   ─zzz─▌─zzzzzzzz─▌─zzzzzzzz─▌█─zzzzzzzz─▌─zzzz
               short windows at a fixed period; ▌█ = the parent transmits
               right in the window and the sensor receives without asking

 MATTER ICD POLICY
   idle:   sparse polls (slow interval)
   event or activity ──► active: frequent polls (fast interval)
                         for at least ActiveModeThreshold
   ──► back to idle
```

## Limits, exceptions, and real-world cases

- **Latency towards the sensor is the price.** A command to the sensor, such as a configuration change, may wait until the next poll. On a LIT, that can be minutes. That is why Matter has active mode and, on LITs, the User Active Mode Trigger: pressing a button on the device puts it in active mode so it can be reconfigured (Silicon Labs, *Matter ICD*).
- **The parent matters.** The parent's queue is limited. If it fills up, new messages are discarded (IEEE 802.15.4-2006, 7.1.1.1.3). In synchronized mode, reliability and power use depend heavily on the accuracy of the parent's clock. Nordic warns that optimal behaviour cannot be guaranteed in every installation, because the parent can be any Thread router (Nordic, *Thread device types*).
- **Supervision times must fit.** If the child polls less often than the parent expects to hear from it, the parent may give it up as lost. Nordic recommends that the child's timeouts be longer than its slow interval (Nordic, *Reducing power consumption in Matter*).
- **Changing parent costs energy.** If the parent disappears, the child has to rejoin the network. That process keeps the radio on for longer than a normal poll. How much energy it costs in a specific product has not been measured here: **unverified**.
- **The rest of the device also draws current.** The figures above are for the radio chip on development boards. A real product adds the sensor, voltage regulators, LEDs and leakage in its circuit. Real battery life is usually shorter than the theoretical one.
- **Current peaks.** The radio needs about 5 mA when transmitting or receiving. That is more than the 3 mA maximum continuous current in the CR2032 datasheet, though less than the 10 mA pulses for 1 s it accepts (Duracell; Nordic). How each product handles that depends on its electrical design.
- **On WiFi, the access point sets the policy.** A Matter ICD on WiFi does not set its own polling rate: it depends on the beacon interval and DTIM the access point is configured with (Silicon Labs, *Matter ICD*; Nordic, *Reducing power consumption in Matter*).

## Practical consequences

- **A sensor's alerts arrive instantly.** Opening a door does not wait for any turn: the sensor transmits and its parent hears it.
- **Talking to a sensor is the slow part.** If the app takes a while to apply a configuration change, it may be because the sensor has not polled yet. Pressing a button on the device usually wakes it.
- **Battery sensors depend on mains-powered devices.** Without a nearby router that always listens and holds its messages, a sleepy child has no one to ask.
- **The designer trades latency for years of battery.** The slow interval is the main lever. Going from 1 s to 30 s multiplies the theoretical life by more than six in the figures above.
- **Past a certain point, sleeping well is what counts.** Once polls are sparse, saving more means cutting the idle current: powering down unused RAM, removing LEDs and disabling peripherals (Nordic, *Reducing power consumption in Matter*).

## Frequently asked questions

### Is this the same as a phone's WiFi power saving?

The idea is similar: an access point or a parent holds data while the device sleeps. The details differ. On WiFi, the phone wakes to listen to beacons that the access point sends at fixed intervals. In a Thread SED, it is the child that decides when to ask. With CSL, the child and its parent agree on the windows between them.

### Is the sensor disconnected while it sleeps?

Not as far as the network is concerned. It stays listed as a child in its parent's table and keeps its address. Only its radio is off. For Matter, an ICD is reachable, just with a delay.

### Why don't battery sensors act as routers?

A router has to listen all the time to forward everyone else's traffic. At about 4.6 mA of continuous reception, a CR2032 would last about two days.

### Is a LIT sensor less secure because it is heard less often?

No. Sleeping longer does not change the encryption or authentication of its messages. A LIT's Check-In is protected with a secret shared with the registered client (Silicon Labs, *Matter ICD*).

## Sources

- OpenThread (Google). *Thread Primer*: "Node Roles and Types". <https://openthread.io/guides/thread-primer/node-roles-and-types>
- OpenThread (Google). *Child Supervision*. Child supervision, 129 s interval and 190 s check timeout. <https://openthread.io/guides/build/features/child-supervision>
- Silicon Labs. *OpenThread Sleepy Devices* (OpenThread 2.7.0): "Sleepy End Devices (SEDs)". Data request, frame pending bit and Enhanced Frame Pending. <https://docs.silabs.com/openthread/2.7.0/openthread-sleepy-devices/02-sleepy-end-devices-seds>
- Nordic Semiconductor. *nRF Connect SDK*: "Sleepy End Device types in Thread". SED versus SSED, CSL, clock uncertainty and accuracy. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/thread/sed_ssed.html>
- Nordic Semiconductor. *nRF Connect SDK*: "Thread device types". Parent queue and CSL windows. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/thread/device_types.html>
- Nordic Semiconductor. *nRF Connect SDK*: "OpenThread power consumption". Measurements of a Thread 1.4 sleepy child polling every 1000 ms. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/protocols/thread/overview/power_consumption.html>
- Nordic Semiconductor. *nRF Connect SDK*: "Reducing power consumption in Matter". Slow and fast intervals, the 15 s SIT/LIT limit and timeouts. <https://nrfconnectdocs.nordicsemi.com/addons/ncs-matter/latest/_sources/matter/getting_started/low_power_configuration.rst.txt>
- Nordic Semiconductor. *nRF52840 Product Specification*: key features. Receive, transmit and sleep currents. <https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/keyfeatures_html5.html>
- Silicon Labs. *Matter Intermittently Connected Devices (ICD)* (Matter 2.8.0). SIT, LIT, Check-In, user trigger and recommended values. <https://docs.silabs.com/matter/2.8.0/matter-overview-guides/matter-icd>
- Project CHIP (Connectivity Standards Alliance). Matter data model: `data_model/clusters/ICDManagement.xml`. Attributes and limits of the ICD Management cluster. <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/32401adc182f9c09a7b3c2336026f5927fc88a22/data_model/clusters/ICDManagement.xml>
- IEEE 802.15 TG4e. Document 15-09-0829-00-004e, which reproduces with edits the text of IEEE 802.15.4-2006. Clause 7.1.1.1.3: pending transactions and `macTransactionPersistenceTime`. <https://mentor.ieee.org/802.15/dcn/09/15-09-0829-00-004e-pdf-version-edits-streamlined-security-and-efficiency-enhancements-to-ieee-802-15-4-2006.pdf>
- Duracell. CR2032 datasheet (225 mAh). Capacity, maximum currents and self-discharge. <https://www.duracell.com/wp-content/uploads/2021/06/CR2032CH_225mAh.pdf>
