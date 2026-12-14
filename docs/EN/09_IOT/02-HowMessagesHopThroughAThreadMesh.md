---
title: "How does a message hop from device to device in a home Thread network, and what happens if you unplug one?"
section: "09_IOT"
language: "en"
status: "published"
order: 2
depth: "intermediate"
summary: "In a Thread network, plugged-in devices act as routers and tell each other, every few seconds, how costly it is to reach each of the others. From those figures each router knows which neighbour to pass each message to. If you unplug one, its neighbours stop hearing it and traffic moves to the next best route they already knew, with nobody configuring anything."
prerequisites:
  - "Why radio signal quality varies from place to place (article 00·03)"
  - "What an IP address and a home router are (the essentials are explained in the article)"
translation: "../../ES/09_IOT/02-ComoSaltanLosMensajesEnUnaRedThread.md"
---

# How does a message hop from device to device in a home Thread network, and what happens if you unplug one?

## Question and framing

A door sensor, a bulb and a smart plug all speak Thread. The sensor is in the garage, and the device that links the network to the home WiFi is in the living room. The sensor's radio does not reach that far. Even so, the "door open" alert gets there: it hops from device to device. The question is how each device knows whom to pass the message to, and what happens when one of the devices doing the forwarding disappears.

This article explains routing inside a Thread network: who forwards, how routes are chosen, and how the network recovers when a device goes missing.

- **Depth:** intermediate. There are hexadecimal addresses, a sum of costs and a diagram.
- **Prerequisites:** it helps to know why radio quality changes from one spot to another, explained in [Why does signal strength change so much when you move a phone a few centimetres?](../00_Foundations/03-WhySignalChangesOverAFewCentimetres.md). What you need about IP addresses is explained here. The role of the border router versus the cloud is covered in [Why does a smart bulb go through a distant server to turn on from the same room?](01-WhySmartBulbsGoThroughTheCloud.md).
- **Out of scope:** how a device is added to the network (commissioning), encryption, Matter's application layer, Zigbee, and comparisons between brands.

## Short answer

The devices that are always on act as routers, announce to each other every few seconds how much it costs to reach each router in the network, and each one passes a message to the neighbour offering the cheapest path; if one disappears, the others stop counting it and use the next route they had already worked out.

### 60-second summary

Thread is a low-power IPv6 network that uses the IEEE 802.15.4 radio, at 250 kbit/s in the 2.4 GHz band. There is no central point that all traffic must cross. Devices with a fixed power supply, such as bulbs and plugs, can act as routers and forward messages. Battery devices, such as sensors, attach to a nearby router, their "parent", and hand everything to it.

Each router measures the radio quality to each neighbour and turns it into a cost: 1 if the link is very good, 2 or 4 if it is worse. Every few seconds it announces to its neighbours a list of what it costs to reach each router in the network. By adding costs, each router knows which neighbour is the best next hop towards any destination.

Each device's short address says which router it is attached to. That is why routers only need to know how to reach at most 32 routers, not every device.

If you unplug a router, its neighbours stop receiving its announcements and drop it from their figures. Routes that went through it are replaced by the next best one, which they already knew. If routers are missing, another capable device steps up. If the one that disappears was the network's coordinator, another router takes over its role.

## Mental model

Picture a village with crossroads. At each crossroads stands a signpost with a table: "to crossroads A, this way, cost 3; to crossroads B, that way, cost 5". Every so often, a messenger from each crossroads visits the neighbouring ones and shows them its table. From that, each crossroads updates its own: "if my neighbour reaches B for 2, and reaching my neighbour costs me 1, I reach B for 3". Houses have no signpost: each house is registered to one crossroads, and its address says which.

If a crossroads is cut off, its neighbours stop seeing its messenger. After a while they cross it off their tables and send traffic along another path they already knew.

The crossroads are Thread routers. The houses are devices that do not forward, such as battery sensors. The tables are routing tables, and the messengers are the periodic announcements.

**Where the analogy breaks.** In a village, the cost of a road depends on its length and does not change. In Thread, the cost of each link comes from the radio quality at that moment: a door closing or a person walking past can change it. Also, a village can have any number of crossroads. Thread has at most 32 active routers, because the full table has to fit in one very small radio frame.

## Technical mechanism

### 1. What happens in the system

**The radio.** Thread runs over IEEE 802.15.4 at 250 kbit/s in 2.4 GHz (Silicon Labs, *Thread Technology Overview*). A frame on this radio is at most 127 octets at the physical layer (RFC 4944, section 4). Sending those 127 octets at 250 kbit/s takes about 4.1 ms of air time, not counting the preamble or the acknowledgement.

**IPv6 packets in small frames.** IPv6 requires a link to carry packets of 1,280 octets. That does not fit in 127. The 6LoWPAN adaptation layer compresses the headers and splits large packets into fragments (RFC 4944, sections 4 and 5.3; RFC 6282).

**On joining.** Every device first joins as a child of a router. It sends a multicast parent request. Nearby routers reply with, among other things, the link margin at which they hear it. The device chooses a parent and asks it for a child identifier (OpenThread, *Network Discovery and Formation*).

**Sharing out roles.** There is one Leader per network partition. It is a router chosen automatically that hands out router identifiers and the shared configuration (OpenThread, *Node Roles and Types*). If the network has fewer than 16 routers, a device able to be one asks the Leader for an identifier and steps up. If there are 24 or more, routers without children may go back to being children (OpenThread, *Node Roles and Types* and *Router Selection*).

**Sending a message.** When the garage sensor sends its alert:

1. The sensor hands the frame to its parent. A minimal device sends everything to its parent (OpenThread, *Node Roles and Types*).
2. The parent looks at the destination's short address. Its top 6 bits say which router it belongs to.
3. It looks up in its table which neighbour is the cheapest next hop towards that router.
4. It passes the frame on. Each hop acknowledges receipt at the link layer and, if the acknowledgement does not arrive, the frame is retried (Silicon Labs, *Routing and Network Connectivity*).
5. Each intermediate router repeats steps 2 to 4 and decrements the hop counter in the mesh header (RFC 4944, section 5.2).
6. The destination's router delivers the frame to its child or, if the destination is the router itself, processes it.

### 2. What each component does

**Router (in current OpenThread documentation, *Mesh Extender*).** Keeps its radio always on, forwards traffic and serves its children (OpenThread, *Node Roles and Types*).

**Router-eligible device (REED; in current documentation, *Extender-Capable Device*).** Works as a child, but can step up to router when the network needs it.

**Children that do not forward.** A full end device (FED) keeps its radio on. A minimal end device (MED) does too, but delegates everything to its parent. A sleepy end device (SED) turns its radio off most of the time and asks its parent now and then whether anything is waiting for it (OpenThread, *Node Roles and Types*). A router can have up to 511 children according to OpenThread's table. How many each device really accepts depends on its memory and firmware.

**Leader.** Assigns router identifiers and distributes network data. The other routers also hold its information. If the Leader fails, another router replaces it without user intervention (Silicon Labs, *Thread Technology Overview*).

**Border Router.** Connects the Thread network to other IP networks, such as the home WiFi or Ethernet. There can be several (OpenThread, *Node Roles and Types*). It advertises its prefixes to the Leader, which includes them in the network data (Silicon Labs, *Routing and Network Connectivity*).

**The short address (RLOC16).** It is 16 bits. The top 6 bits are the router identifier and the bottom 9 the child identifier; the bit left between them is 0 (OpenThread, `mle_types.hpp`: router identifier offset of 10 bits; children 1 to 511). A router uses child identifier 0. An example:

```text
Router 5            → 000101 0 000000000 → 0x1400
Child 3 of router 5 → 000101 0 000000011 → 0x1403
```

The short address changes if the device changes parent. That is why applications use another, stable IPv6 address, the ML-EID, which does not depend on topology (OpenThread, *IPv6 Addressing*). Routers keep the mapping between the two.

### 3. Key parameters

**From link margin to cost.** Link margin is how far the received signal stands above the background noise. OpenThread turns it into a quality from 0 to 3, with 2 dB of hysteresis, and each quality into a cost (OpenThread, `link_quality.hpp` and `mle_constants.hpp`):

| Link margin | Quality | Link cost |
|---|---|---|
| > 20 dB | 3 | 1 |
| > 10 dB | 2 | 2 |
| > 2 dB | 1 | 4 |
| ≤ 2 dB | 0 | maximum (unusable) |

The cost of a route is the sum of the costs of its links. The maximum cost is 16 in OpenThread's normal configuration (`MAX_ROUTE_COST`). A route that reaches it is useless. Each link's cost takes the quality in both directions into account (Silicon Labs, *Routing and Network Connectivity*).

**Distance-vector routing.** Each router knows the cost to every other router, not the whole map. It learns this from its neighbours' announcements, in a way similar to RIP (OpenThread, *Network Discovery and Formation*). The announcements are single-hop MLE messages (Silicon Labs, *Routing and Network Connectivity*).

**Router limit.** There are 63 valid identifiers, from 0 to 62 (OpenThread, `mle_types.hpp`). Only 32 routers can be active at once: that is how much routing and cost information fits in one 802.15.4 frame (Silicon Labs, *Routing and Network Connectivity*). The gap between 63 and 32 leaves time so that a released identifier is not reused straight away (Silicon Labs, *Network Topology*). OpenThread sets that delay at 100 s (`ID_REUSE_DELAY`).

**Announcement rate.** Announcements follow a Trickle timer: the interval starts at 1 s and doubles while everything stays consistent, up to a maximum. In the specification constant that OpenThread carries, that maximum is 32 s (`ADVERTISEMENT_I_MAX`). Recent OpenThread versions adjust it between 12 s and 32 s depending on how many router neighbours with a good link the device has (OpenThread commit #9307).

**Reaction times.** Specification constants as OpenThread defines them (`mle_constants.hpp`):

| Constant | Value | What it is for |
|---|---|---|
| `MAX_NEIGHBOR_AGE` | 100 s | Maximum age of a neighbour that has gone silent |
| `ROUTER_SELECTION_JITTER` | 120 s | Maximum random wait before stepping up or down |
| `NETWORK_ID_TIMEOUT` | 120 s | Time without news from the Leader |
| `ROUTER_UPGRADE_THRESHOLD` | 16 routers | Below this, a capable device steps up |
| `ROUTER_DOWNGRADE_THRESHOLD` | 23 routers | Above this, a router without children may step down |

The random wait keeps several devices from stepping up at the same moment. OpenThread draws it in seconds, with that value as the ceiling (`mle_router.cpp`).

**Hops.** The hop counter in the mesh header is 4 bits. The value 0xF means an extended 8-bit counter follows (RFC 4944, section 5.2).

### 4. Diagram or flow

```text
 EXAMPLE NETWORK (link costs in brackets)

   Sensor ·· R2 ──[1]── R3 ──[1]── BR ══ home WiFi
   (child)   │                     │
             └──[2]── R4 ──[2]─────┘

 R2'S TABLE TOWARDS BR
   via R3: 1 + 1 = 2   ← chosen
   via R4: 2 + 2 = 4   (known, in reserve)

 NORMAL SENDING
   Sensor ─► R2 ─► R3 ─► BR ─► WiFi

 R3 IS UNPLUGGED
   t = 0         R3 stops transmitting
   afterwards    R2 and BR stop hearing R3's announcements
   ≤ 100 s       R3 exceeds MAX_NEIGHBOR_AGE: removed as a neighbour
   right away    R2 already knows the route via R4 (cost 4): uses it
   Sensor ─► R2 ─► R4 ─► BR ─► WiFi
   if < 16 routers: a REED may step up after a random wait of up to ~120 s
```

## Limits, exceptions, and real-world cases

- **The route change is not instantaneous.** Until R3 is given up for lost, messages sent to it fail and the link layer retries them. Whether implementations detect a lost neighbour sooner through missing acknowledgements is something this article has not checked: **unverified**.
- **There is no on-demand route discovery.** If a route stops working, routers pick the next most suitable one among those they already know (Silicon Labs, *Routing and Network Connectivity*). Recovery does not require asking the whole network.
- **If the Leader goes down.** Another router takes over without intervention (Silicon Labs, *Thread Technology Overview*). That the wait before giving it up for lost is exactly `NETWORK_ID_TIMEOUT`, 120 s, has not been checked here against the specification: **unverified**.
- **If a parent goes down.** A sleepy child can choose another parent if its own becomes unavailable (Silicon Labs, *Thread Technology Overview*). Its short address changes; its ML-EID does not.
- **Partitions.** If the network splits into two groups with no radio between them, each group keeps working with its own Leader. When they hear each other again, they merge on their own (OpenThread, *Node Roles and Types*).
- **A single border router is a weak point towards the outside.** Inside the mesh there is no single point of failure, but with only one border router there is no backup for reaching the home network (Silicon Labs, *Thread Technology Overview*).
- **The wall switch.** A Thread bulb switched off at the wall ceases to exist for the network. If it was a router, the mesh loses a node, and if it was a sensor's parent, the sensor has to find another.
- **Extensions.** OpenThread has a long-routes option that raises the maximum cost to 127 and sets the maximum announcement interval to 5 s. It is a proposal, not the normal configuration (OpenThread, `mle_constants.hpp`).

## Practical consequences

- **Plugged-in devices hold the network up.** Bulbs, plugs and devices on a fixed supply can be routers. Battery sensors do not forward. A home with only battery devices does not form a mesh.
- **Adding plugged-in devices usually extends the reach.** Each new router is one more path. Above about 23 routers, the network itself starts stepping the surplus ones down.
- **Unplugging a device does not break the network, but it shows for a while.** For tens of seconds, up to the 100 s of `MAX_NEIGHBOR_AGE`, some messages may take longer or be retried.
- **There are no routes to configure.** Costs come from the radio and are recalculated on their own. That is also why moving a device changes the routes.
- **For whoever designs the device,** the figures of 32 routers, 127 octets and 250 kbit/s set the budget: short messages, few hops and well-spaced announcements.

## Frequently asked questions

### Is this the same as a mesh WiFi network?

No. In mesh WiFi, a few dedicated access points forward traffic to each other, and phones and laptops forward nothing. In Thread, any plugged-in capable device can act as a router, and the network decides on its own which ones do.

### Does every device know the path to all the others?

No. Each router knows the cost to the other routers, 32 at most, and the next hop towards each. Children do not appear in the table: their short address already says which router they belong to.

### Is the Leader a central point all traffic goes through?

No. The Leader hands out router identifiers and the shared configuration, but traffic follows the lowest-cost routes. If it fails, another router takes over its role.

### Are Thread and Matter the same thing?

No. Thread is the network: how IPv6 packets travel by radio from device to device. Matter is an application layer that can run over Thread, WiFi or Ethernet. Matter is outside this article.

## Sources

- OpenThread (Google). *Thread Primer*: "Node Roles and Types", "Router Selection", "IPv6 Addressing", and "Network Discovery and Formation". <https://openthread.io/guides/thread-primer/node-roles-and-types> · <https://openthread.io/guides/thread-primer/router-selection> · <https://openthread.io/guides/thread-primer/ipv6-addressing> · <https://openthread.io/guides/thread-primer/network-discovery>
- OpenThread. Source code: `src/core/thread/mle_types.hpp` and `src/core/thread/link_quality.hpp` (main branch); `src/core/thread/mle_constants.hpp` and `src/core/thread/mle_router.cpp` (earlier versions, carrying the specification constants). <https://github.com/openthread/openthread/blob/main/src/core/thread/mle_types.hpp> · <https://github.com/openthread/openthread/blob/main/src/core/thread/link_quality.hpp> · <https://fuchsia.googlesource.com/third_party/openthread/+/1626cc4013ae272e962b163aaa46cbf1fd4833e7/src/core/thread/mle_constants.hpp> · <https://android.googlesource.com/platform/external/openthread/+/4dc58da92/src/core/thread/mle_router.cpp>
- OpenThread. Commit "[mle] update Avd trickle timer interval based on router neighbor count (#9307)". <https://android.googlesource.com/platform/external/openthread/+/650e30f81%5E%21/>
- Silicon Labs. *Thread Fundamentals* (OpenThread 2.7.1): "Thread Technology Overview", "IP Stack Fundamentals", "Network Topology", and "Routing and Network Connectivity". <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/02-thread-technology-overview> · <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/03-ip-stack-fundamentals> · <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/04-network-topology> · <https://docs.silabs.com/openthread/2.7.1/thread-fundamentals/05-routing-and-network-connectivity>
- IETF. Montenegro, Kushalnagar, Hui, and Culler. *RFC 4944: Transmission of IPv6 Packets over IEEE 802.15.4 Networks* (September 2007). Sections 4, 5.2, and 5.3. <https://www.rfc-editor.org/rfc/rfc4944>
- IETF. Hui and Thubert. *RFC 6282: Compression Format for IPv6 Datagrams over IEEE 802.15.4-Based Networks* (September 2011). <https://www.rfc-editor.org/rfc/rfc6282>
