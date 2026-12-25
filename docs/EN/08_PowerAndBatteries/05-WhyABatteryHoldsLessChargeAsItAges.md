---
title: "Why does a phone battery hold less charge as it ages?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "A lithium-ion battery loses capacity because the lithium that should shuttle between the electrodes gradually gets trapped, and because the electrodes themselves lose usable material. The main cause is a layer that grows on the graphite anode and consumes lithium and electrolyte. It grows faster with heat, with the battery kept very full for long periods, and with deep cycles. Internal resistance also rises, which cuts the charge that can actually be drawn even further."
prerequisites:
  - "What a milliamp-hour (mAh) is"
  - "How a phone estimates its battery percentage (article 01 in this section)"
  - "Why fast charging slows down near full (article 02 in this section)"
translation: "../../ES/08_EnergiaYBaterias/05-PorQueLaBateriaPierdeCapacidadConLosAnos.md"
---

# Why does a phone battery hold less charge as it ages?

## Question and framing

A new phone gets through the day with room to spare. Two or three years later, with the same use, it barely makes it. The "battery health" setting reads 85% or 80%. Nothing is broken, and the battery still charges to 100%. This article asks a concrete question: what changes inside a lithium-ion cell so that it holds less charge, and why do some conditions wear it out more than others?

The path runs from the chemistry of the electrodes to what the user sees on screen. The explanations come from three peer-reviewed papers: a review of degradation from Imperial College and other centres (Edge et al., 2021), a paper on diagnosing degradation (Birkl et al., 2017), and a study of ageing in storage (Keil et al., 2016). The cycle figures come from a test of commercial cells at Sandia National Laboratories (Preger et al., 2020) and from Apple's documentation. Safety (fires, thermal runaway), recycling and solid-state battery chemistry are out of scope. This is not a guide to extending battery life, and it does not compare models.

Intermediate depth. It helps to know what a milliamp-hour is and how a phone computes its percentage, which is covered in [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md). Metallic lithium deposition during fast charging is explained in [article 02](02-WhyFastChargingSlowsDownNearFull.md); here it appears only as one more cause of wear.

## Short answer

A battery loses capacity because, with every hour and every cycle, some of the lithium that carries the charge gets trapped in side reactions and some of the electrode material stops working; heat, time spent very full and deep cycles speed up both.

### 60-second summary

A lithium-ion cell stores energy by moving lithium ions between two electrodes. When charging, lithium leaves the cathode, a metal oxide, and enters the anode, which is graphite. When discharging, it goes back. Capacity is how much lithium can make that trip.

The problem is that charged graphite operates at a potential where the electrolyte is not stable. The electrolyte reacts on the graphite surface and forms a solid film called the SEI (solid electrolyte interphase). That film is necessary: it protects the graphite. But it is built from lithium that will never carry charge again. It forms during the first cycle, costing around 10% of capacity, and then keeps growing slowly for the whole life of the cell.

That growth depends on time, not just on use. That is why a battery ages even when it sits in a drawer. It goes faster with heat and with the battery full, because then the graphite holds more lithium and its potential is lower.

Other damage adds to this. Electrode particles swell and shrink on every cycle, and eventually crack. The cathode loses structure and metals. And internal resistance rises. With more resistance, the voltage drops sooner under load, and the phone runs out of usable charge before the charge inside is exhausted.

## Mental model

Picture two warehouses joined by a road, and a fixed number of boxes travelling back and forth between them. The boxes are the lithium. Moving every box from one warehouse to the other is charging or discharging the battery.

In one of the warehouses, the floor is damp and sticky. Every box that passes through leaves part of itself stuck to the floor for good. Over time the floor gets covered by a dry layer that protects it, and less sticks. But it never stops sticking completely. On top of that, every trip shakes the shelves a little, and some break. Whatever was stored on them can no longer be used.

The analogy breaks down in two places. First, boxes are not lost only when they move. They are lost even when they sit still, and more so the longer they stay in the sticky warehouse. In the cell, that warehouse is the graphite: a full battery stored at 40 °C ages without doing a single cycle. Second, in the warehouses, losing boxes does not make the remaining ones harder to move. In the cell, the layers and cracks also raise internal resistance. That does not just remove capacity: it makes what is left harder to draw at high load or in the cold.

## Technical mechanism

### 1. What happens in the system

Birkl and co-authors group wear into three **modes**. They are a way of sorting what can be measured from outside (Birkl et al.):

1. **Loss of lithium inventory (LLI).** Lithium is consumed by side reactions, mainly SEI growth, or gets trapped in isolated particles. It can no longer travel between the electrodes.
2. **Loss of active material at the anode (LAM of the negative electrode).** Some of the graphite can no longer host lithium: it has cracked, lost electrical contact, or is covered by non-conducting layers.
3. **Loss of active material at the cathode (LAM of the positive electrode).** The metal oxide loses structural order, cracks, or loses contact.

All three reduce capacity. Internal resistance also rises, which reduces the power the cell can deliver. Edge and co-authors treat that impedance increase as one more mode (Edge et al., "Mechanisms of battery degradation").

Behind each mode are specific physical and chemical **mechanisms**. One mechanism can feed several modes. A crack, for example, disconnects material and at the same time exposes fresh surface where more SEI grows.

### 2. What each component does

**The graphite anode and the SEI.** Charged graphite operates below the electrochemical stability window of the electrolyte (Edge et al., "SEI layer growth"). The electrolyte is reduced on its surface and forms the SEI. The first layer forms during the first cycle and costs around 10% of capacity. After that the layer keeps growing. Its rate is roughly proportional to the square root of time: the thicker it is, the slower it grows. High temperature speeds it up, because it speeds up diffusion (Edge et al.). Every new piece of SEI contains lithium taken out of the usable inventory. That is the LLI mode.

**State of charge matters because of the anode.** Keil and co-authors stored three types of commercial 18650 cells with graphite anodes for 9 to 10 months. They used 16 states of charge between 0% and 100% and three temperatures: 25, 40 and 50 °C (Keil et al.). Capacity loss did not rise smoothly with state of charge. It formed steps, with plateaus more than 20 or 30% wide. The sharpest step appeared at around 60% charge in the NCA and NMC cells, and above 70% in the LFP cells. That step coincides with the point at which the graphite becomes more than half full of lithium, when its potential drops another step. The authors conclude that a low anode potential is the main driver of capacity loss at rest, because it favours electrolyte reduction and SEI growth. The loss was mostly cyclable lithium, with little or no damage to the electrodes.

**Lithium plating.** In the cold, with high charging current, or with the graphite nearly full, some lithium deposits as metal on the anode instead of entering it. This is the mechanism from [article 02](02-WhyFastChargingSlowsDownNearFull.md). Part of it is recovered in the next discharge. Another part gets isolated by SEI growing on top of it and becomes "dead lithium", which never comes back (Edge et al., "Lithium plating"). Birkl and co-authors count it as loss of lithium inventory.

**Cracking particles.** Electrodes are powders of micrometre-sized particles. When lithium enters, the crystal lattice expands. In fully charged graphite (LiC₆) the volume change is 12% (Edge et al., Table 1). Cycle after cycle, that breathing breaks particles. A fragment that loses electrical contact stops counting: that is loss of active material. And the freshly opened surface is exposed to the electrolyte, where more SEI forms. Cracking gets worse above about 45 °C, at 0 °C or below, with high currents and with deep discharges (Edge et al., "Particle fracture").

**The cathode.** In layered-oxide cathodes, the structure slowly rearranges into phases that no longer host lithium, and releases oxygen. That oxygen oxidises the electrolyte and produces CO₂ and CO. In addition, traces of hydrofluoric acid, formed when the electrolyte salt meets moisture, dissolve metals from the cathode. Those metals travel to the anode and catalyse a thicker SEI. Dissolution gets worse at high temperature and high voltage, that is, with the battery very full (Edge et al., "Positive electrode structural change and decomposition"). Keil and co-authors only saw a clear role for high voltage above 90% charge in NCA and at 100% in NMC.

**Internal resistance.** Thicker SEI, disconnected particles and consumed electrolyte all make it harder for ions and electrons to pass. Resistance rises. Apple puts it this way: a battery's impedance can increase with its chemical age (Apple, "iPhone battery and performance").

### 3. Key parameters

| Parameter | Value | Scenario and source |
|---|---|---|
| Loss when the SEI forms | ≈ 10% of capacity | first cycle of the cell (Edge et al.) |
| SEI growth rate | ∝ √t, faster with heat | review by Edge et al.; confirmed in storage by Keil et al. |
| Graphite volume change | 12% | fully lithiated graphite, LiC₆ (Edge et al., Table 1) |
| Ageing step at rest | ≈ 60% charge (NCA, NMC) · > 70% (LFP) | commercial 18650 cells stored at 25, 40 and 50 °C for 9-10 months (Keil et al.) |
| Loss at rest, LFP | ≈ 0.2 points/month at 25 °C · ≈ 0.5 points/month at 50 °C | same study (Keil et al.) |
| Equivalent full cycles to 80% | NMC 200-2500 · NCA 250-1500 · LFP 2500-9000 | commercial 18650 cells, 15 to 35 °C, 0-100%, 20-80% and 40-60% windows, 0.5C to 3C discharge (Preger et al.) |
| Effect of cycle depth | cycling 0-100% leaves 5-10% less capacity than narrower windows | NCA and NMC after 200 equivalent cycles (Preger et al., Fig. 5f) |
| Phone design target | 80% of original capacity at 500 cycles (iPhone 14 and earlier) · at 1000 cycles (iPhone 15 and later) | "under ideal conditions" (Apple, "Battery Service and Recycling") |
| Ambient temperature | ideal 16-22 °C · above 35 °C can permanently shorten battery life | using and charging an iPhone (Apple, "Charge and maintain your iPhone battery") |

A **complete cycle** is not plugging in and unplugging. It means having used 100% of the capacity in total, even across several sessions: 60% one day and 40% the next add up to one cycle (Apple, "About the battery and performance of iPhone 11 and later"). Lab tests use the same idea under the name equivalent full cycles.

The letters NMC, NCA and LFP are cathode families: nickel-manganese-cobalt, nickel-cobalt-aluminium and lithium iron phosphate. All three used graphite anodes in these studies.

### 4. Diagram or flow

```text
 CONDITIONS                 MECHANISMS                       MODES              WHAT THE USER SEES
 ──────────                 ──────────                       ─────              ──────────────────
 time ───────────────┐
 heat ───────────────┼──►  SEI growth ────────────────────►  loss of        ─┐
 battery very full ──┘      (consumes lithium and             lithium (LLI)  │
                             electrolyte)                                    ├─► less capacity
 cold + fast charge ─────►  lithium plating ─► dead lithium ──► LLI          │    (lower "maximum
                                                                             │     capacity")
 deep cycles ────────┐                                                       │
 high current ───────┼──►  particle cracking ──────────────►  loss of      ─┤
 extreme temperatures ┘     (and fresh surface ─► more SEI)    active        │
                                                               material (LAM)│
 high voltage ───────┐                                                       │
 heat ───────────────┴──►  cathode changes,       ─────────►  cathode LAM  ─┘
                            metal dissolution,
                            gas (CO₂, CO)

           thicker SEI + isolated particles ──► internal resistance ↑ ──► voltage sags,
                                                                          shutdowns at low charge
```

## Limits, exceptions, and real-world cases

**There is no single rule for every chemistry.** The Sandia test says so explicitly: across the three chemistries there is no universal dependence on temperature, depth of discharge or current (Preger et al.). Between 15 and 35 °C, LFP cells aged more at higher temperature, NMC cells less, and NCA cells showed no clear trend. Outside that range, the review by Edge and co-authors treats temperature as the most significant stress factor: moving away from 25 °C, up or down, speeds up failure through different mechanisms.

**The loss is not linear.** Many cells lose capacity almost linearly for a long phase and then drop faster. This is the so-called knee point. There is no single accepted cause. One proposed explanation is that the SEI eventually clogs the pores of the anode, which triggers lithium plating (Edge et al., Conclusions). That is why extrapolating in a straight line from the first months can give an overly optimistic lifetime.

**Lab figures are not phone figures.** The studies cited use cylindrical 18650 cells with controlled cycles. A phone uses a different cell, with its own chemistry, and subjects it to variable loads, processor heat and partial charges. The figures in the table explain trends; they do not predict how long a particular battery will last. Apple's figure is a design target "under ideal conditions", and the text itself warns that the real percentage depends on how the device is used and charged.

**Cold is not ageing.** In the cold, impedance rises and the phone gives less runtime, but Apple makes clear that this is temporary: once the battery returns to its normal temperature, performance recovers. Charging in the cold, however, can cause permanent damage through lithium plating.

**Gas and swelling.** Side reactions at the cathode and in the electrolyte produce gases such as CO₂ and CO (Edge et al.). In a sealed cell, that gas takes up space. The relationship between how much gas is produced and how much a pouch cell swells is not quantified in the sources for this article.

## Practical consequences

**For the person using the phone.** The three conditions that weigh most are heat, time spent very full and deep cycles. That is why features such as optimized charging, which delays the last stretch until shortly before you unplug, or a charge limit below 100% exist (see [article 02](02-WhyFastChargingSlowsDownNearFull.md)). Both reduce the time the graphite spends nearly full of lithium. Draining the battery completely "to calibrate it" does not preserve it: in the Sandia test, the deeper the cycle, the faster every cell lost capacity (Preger et al.). What the fuel gauge does need is occasions to relearn capacity, as explained in [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md).

**Battery health is an estimate.** The "maximum capacity" a phone shows compares the capacity the fuel gauge has learned with what the cell had when new. A battery at 80% still fills to its 100%, but that 100% is smaller.

**Resistance explains the shutdowns.** With an aged cell, a load spike makes the voltage drop more than before. If it falls below the minimum the components need, the phone shuts down to protect them, even while showing charge left. Apple notes this is more likely at low charge, in the cold and with a higher chemical age (Apple, "iPhone battery and performance").

**For the person designing the device.** The anode's capacity margin, the charging voltage window and thermal management decide service life as much as the chosen chemistry. Edge and co-authors recommend giving the anode 10-20% spare capacity relative to the cathode, to reduce the risk of lithium plating (Edge et al., "Lithium plating").

## Frequently asked questions

### Is this the same as the battery lasting less in the cold?

No. Cold raises resistance temporarily and cuts the charge that can be drawn at that moment. Once it warms up, it comes back. Ageing is permanent: lithium trapped in the SEI and cracked material do not recover.

### Do I use up a cycle every time I plug the phone in?

No. A complete cycle means having used 100% of the capacity in total, even across several partial charges. Charging from 70% to 100% three times adds up to slightly less than one cycle. What does count, besides cycles, is time: the SEI grows even when the battery is not used.

### Should I let the battery run completely flat from time to time?

Not to preserve capacity. The mechanisms in this article are not undone by a full discharge, and deep cycles sped up wear in every cell in the Sandia test. Some fuel gauges do use a wide discharge and charge to relearn capacity, but that changes the number shown, not the chemistry.

### Why does a battery lose capacity when stored unused?

Because the SEI grows with time, not just with use. Keil and co-authors measured losses in cells that did no cycling for months. They were larger at higher temperature and with the state of charge above the graphite step, around 60% for NCA and NMC.

## Sources

- [Edge, J. S. et al. *Lithium ion battery degradation: what you need to know*. Physical Chemistry Chemical Physics 23, 8200-8221 (2021). DOI: 10.1039/D1CP00359C. Open access](https://pubs.rsc.org/en/content/articlehtml/2021/cp/d1cp00359c). Degradation modes, SEI (10% initial loss, √t growth, temperature effect), lithium plating and dead lithium, cracking and Table 1 of volume changes, cathode changes and gases, ageing knee, stress factors and anode margin.
- [Birkl, C. R., Roberts, M. R., McTurk, E., Bruce, P. G. and Howey, D. A. *Degradation diagnostics for lithium ion cells*. Journal of Power Sources 341, 373-386 (2017). DOI: 10.1016/j.jpowsour.2016.12.011. Open-access copy on CORE](https://core.ac.uk/download/346472389.pdf). Definition of the LLI, anode LAM and cathode LAM modes, and which mechanisms feed each one.
- [Keil, P. et al. *Calendar Aging of Lithium-Ion Batteries: I. Impact of the Graphite Anode on Capacity Fade*. Journal of The Electrochemical Society 163 (9), A1872 (2016). DOI: 10.1149/2.0411609jes](https://iopscience.iop.org/article/10.1149/2.0411609jes). NCA, NMC and LFP cells stored at 16 states of charge and three temperatures; steps linked to graphite potential; loss dominated by cyclable lithium.
- [Preger, Y. et al. *Degradation of Commercial Lithium-Ion Cells as a Function of Chemistry and Cycling Conditions*. Journal of The Electrochemical Society 167, 120532 (2020). DOI: 10.1149/1945-7111/abae37. Copy on OSTI](https://www.osti.gov/pages/biblio/1650174). Equivalent cycles to 80% by chemistry, effect of depth of discharge, temperature and current.
- [Apple — Battery Service and Recycling](https://www.apple.com/batteries/service-and-recycling/). Capacity design targets at 500 and 1000 complete cycles under ideal conditions.
- [Apple — About the battery and performance of iPhone 11 and later (106348), October 2026](https://support.apple.com/en-sa/106348). Definition of a complete cycle and maximum capacity.
- [Apple — iPhone battery and performance (101575)](https://support.apple.com/en-sa/101575). Chemical age, impedance, temporary effect of cold, and shutdowns to protect components.
- [Apple — Charge and maintain your iPhone battery (HT213868)](https://support.apple.com/en-gb/HT213868). Ideal temperature range, 35 °C limit and optimized charging.
