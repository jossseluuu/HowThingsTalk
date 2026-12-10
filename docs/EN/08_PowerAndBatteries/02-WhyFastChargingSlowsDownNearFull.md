---
title: "Why does a phone's fast charging slow down as it nears 100%?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 2
depth: "intermediate"
summary: "A phone charges its lithium-ion battery in two phases: first at constant current, which fills most of it quickly, then at constant voltage, where the current falls on its own to a minimum. The switch happens when the cell voltage reaches its limit, around 4.2 V. The higher the current, the sooner it gets there, because the internal resistance adds voltage. Slowing down at the end keeps lithium from depositing as metal on the anode, limits heat and respects the maximum voltage."
prerequisites:
  - "Current, voltage and Ohm's law (V = I · R)"
  - "What a milliamp-hour (mAh) is"
  - "How a phone estimates its battery percentage (article 01 in this section)"
translation: "../../ES/08_EnergiaYBaterias/02-PorQueLaCargaRapidaSeFrenaAlFinal.md"
---

# Why does a phone's fast charging slow down as it nears 100%?

## Question and framing

You plug your phone into a fast charger. In half an hour it goes from 10% to over 60%. Then something changes: the last stretch to 100% takes almost as long as everything before it. This is not a charger fault or an arbitrary commercial choice. The question here is specific: what happens inside the battery and the charging circuit that makes the speed drop at the end?

The article goes from the charge profile applied by the charger chip to the cell chemistry that forces it. The parameters come from the datasheet of a single-cell charger documented by Texas Instruments (BQ25895), a Texas Instruments note on the JEITA temperature guidelines, and a scientific review of fast charging. Out of scope: voltage negotiation over USB-C (USB Power Delivery), the internal converters some phones use to charge at higher power, and wireless charging. This is not a guide to extending battery life, and it does not compare models.

The depth is intermediate. You need Ohm's law, what a milliamp-hour is, and one idea explained in the [article on battery percentage](01-HowYourPhoneKnowsItsBatteryPercentage.md): a cell's voltage depends on its state of charge and shifts with current because of its internal resistance.

## Short answer

The charger pushes a fixed current until the cell voltage reaches its maximum, about 4.2 V; from then on it holds that voltage and lets the current fall on its own, because pushing hard any longer would deposit metallic lithium on the anode, heat the cell and exceed the safe voltage.

### 60-second summary

Charging a lithium-ion cell means moving lithium ions from the cathode to the graphite anode, where they settle between its layers. The charger chip does this in two phases.

1. **Constant current.** It sets a high current and holds it. The cell voltage climbs slowly. This phase fills most of the battery.
2. **Constant voltage.** When the voltage reaches the limit, the charger stops setting the current and sets the voltage instead. The current falls by itself, because the cell "pushes back" harder and harder. Charging ends when the current drops below a minimum.

One detail explains the slowdown. The voltage the charger sees is the cell's own voltage plus the drop across its internal resistance. With more current, that drop is larger and the limit arrives sooner, with the battery less full. That is why a fast charger switches to the slow phase earlier. The review by Tomaszewska and co-authors puts it this way: fast charging is typically only possible up to about 80% state of charge.

The limit is not only an electrical number. At the anode, a high current with the graphite nearly full can make lithium deposit as metal on the surface instead of entering the graphite. That lithium is lost and degrades the cell. Heat, which grows with the square of the current, and cold, which slows lithium entry, make the problem worse.

## Mental model

Picture a theatre that fills through a single door. At first there are free seats near the entrance and the ushers let people in quickly. As the hall fills, the free seats are further back and each person takes longer to reach theirs. Keep letting people in at the same rate and they pile up in the lobby. So the ushers slow the entry at the end.

The lithium ions are the audience, the graphite anode is the hall, and the charger is the usher.

The analogy breaks in three places. First, a theatre usher counts seats; the charger counts nothing, it only watches a voltage and slows down when it reaches the limit. Second, that voltage includes the drop across the internal resistance: the faster people come in, the sooner the hall "looks" full. Third, people who pile up in a theatre lobby eventually get in. In the cell they do not: part of the lithium that deposits as metal on the anode surface never moves again, and the battery loses capacity for good.

## Technical mechanism

### 1. What happens in the system

The charger chip sits between the USB input and the cell. It regulates current and voltage at once, and decides which phase it is in from the battery voltage. The BQ25895 datasheet describes this cycle (sections 8.2.7.1 to 8.2.7.6):

1. **Pre-check.** It measures the cell temperature with a thermistor. If it is outside the allowed window, it does not charge or charges with less current.
2. **Precharge.** If the cell voltage is below 3 V, the cell is deeply discharged. The chip applies a small current (128 mA by default) until it crosses that threshold. Below 2 V it uses an even smaller current (table 8-5).
3. **Constant current.** Above 3 V it applies the programmed charge current. The default is 2.048 A, and the chip supports up to 5 A. Meanwhile the cell voltage rises.
4. **Constant voltage.** When the voltage reaches the regulation voltage (4.208 V by default, with ±0.5% accuracy), the chip holds it fixed. The current starts to fall.
5. **End of charge.** When the current drops below the termination current (256 mA by default) and the voltage is above the recharge threshold, the chip stops charging. It keeps powering the phone from the outlet (section 8.2.7.3).
6. **Supervision.** A safety timer, 12 hours by default, stops charging if it runs too long (table 8-4).

These are the BQ25895's unprogrammed defaults. A given phone adjusts them in software to suit its cell, and those settings are rarely published.

### 2. What each component does

**The cell and its voltage.** The terminal voltage while charging is the open-circuit voltage (OCV) plus an extra drop caused by the current itself:

```text
V_terminal = OCV(state of charge) + I · R
```

The OCV rises as the cell fills. R lumps together the internal resistance and the electrode polarization. It is a simplification: real polarization is not a fixed resistance and changes with time, temperature and state of charge. It is enough to understand the shape of the curve.

**Why the limit arrives sooner with more current.** The charger switches to constant voltage when V_terminal reaches the regulation voltage. Rearranging, that happens when the OCV is:

```text
OCV_switch = V_regulation − I · R
```

An example with round numbers, not taken from any measured cell. With R = 100 mΩ and a regulation voltage of 4.208 V:

- at 1 A, the drop is 0.1 V and the phase change comes at an OCV of 4.108 V;
- at 3 A, the drop is 0.3 V and the change comes at an OCV of 3.908 V.

The cell charged at 3 A enters the slow phase at an OCV 0.2 V lower, that is, less full. Which percentage matches each OCV depends on the cell chemistry, and this article does not give it. It is the same I · R drop that, during discharge, makes the percentage change with load (see [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md)).

**Why the current falls on its own in the constant-voltage phase.** With V_terminal fixed, the current that can flow is:

```text
I = (V_regulation − OCV) / R
```

As charge goes in, the OCV rises and the gap narrows. With the same example numbers: at an OCV of 4.15 V, 0.58 A flows; charging ends at 0.256 A, when the OCV is around 4.18 V. In reality the decay is not this clean. The constant-voltage phase also gives the lithium concentration differences inside the electrode particles time to even out. Without it, the capacity could not be used without exceeding the maximum voltage (Tomaszewska et al., section 5.1).

**The graphite anode and lithium plating.** During charging, lithium ions must enter the graphite. Graphite works at a potential very close to that of metallic lithium. That gives it high energy density but leaves little margin (Tomaszewska et al., section 2.1). If the current is high, the anode surface can fall to the potential of metallic lithium or below. Then some of the ions do not enter the graphite: they deposit as metallic lithium on the surface. This is called lithium plating (section 3.2). Anything that slows lithium entry favours it: cold, high current and little spare capacity in the anode. Many authors observe it below 25 °C, although it also appears at higher temperatures with high currents or high-energy-density cells (sections 2 and 3.2). Models that aim to charge without plating do exactly this: they limit the current so the anode potential stays positive (section 5).

**Heat.** The resistive part of the heat grows with the square of the current, Q = I² · R (section 3.1). Doubling the current quadruples that heat. And temperature speeds up ageing: according to NREL ageing models cited in the review, cell life roughly doubles when the average temperature drops from 35 °C to 20 °C (section 3.1).

**The temperature window.** The JEITA guidelines for single-cell batteries in handheld devices split temperature into bands (SLYT365, figure 3). Between 10 °C and 45 °C, full current is allowed, up to 1C, with a maximum of 4.25 V, which already includes the charger tolerance (4.2 V typical). Between 0 °C and 10 °C the current is halved. Below 0 °C there is no charging. Above 45 °C, and up to 60 °C, charging continues with a lower maximum voltage. The Texas Instruments note gives different figures for that reduced voltage in the text (4.06 V) and in the figure (4.10 and 4.15 V), so none is fixed here.

"C" expresses current relative to capacity: 1C is the current that would fill the cell in one hour. For a 4000 mAh cell, chosen as an example, 1C is 4 A and 0.5C is 2 A.

### 3. Key parameters

| Parameter | Value | Scenario and source |
|---|---|---|
| Precharge threshold | 3 V (128 mA below it) | BQ25895 defaults (table 8-5) |
| Charge current | 2.048 A default · up to 5 A | BQ25895 (table 8-4 and section 1) |
| Regulation voltage | 4.208 V default · ±0.5% | BQ25895 (table 8-4 and section 1) |
| Termination current | 256 mA default | BQ25895 (table 8-4) |
| Safety timer | 12 h default | BQ25895 (table 8-4) |
| Maximum charge voltage | 4.25 V with tolerance (4.2 V typical) | JEITA, single-cell devices (SLYT365) |
| Maximum current by temperature | 1C from 10 to 45 °C · 0.5C from 0 to 10 °C · none below 0 °C | JEITA, single-cell devices (SLYT365, figure 3) |
| Practical fast-charge limit | up to about 80% state of charge | Tomaszewska et al., section 1 |
| Resistive heat | Q = I² · R | Tomaszewska et al., section 3.1 |
| Life versus temperature | roughly ×2 going from 35 to 20 °C average | NREL models cited in Tomaszewska et al., section 3.1 |

### 4. Diagram or flow

Profile of a typical charge, qualitative (not to scale):

```text
 cell voltage                            charge current
 4.2 V ┤            ┌───────────────── ┐ ICHG ┤──────────────┐
       │          ╱                    │      │              │╲
       │        ╱                      │      │              │  ╲
       │      ╱                        │      │              │    ╲___
       │    ╱                          │      │              │        ╲____
 3.0 V ┤  ╱                            │ ITERM┤..............│.............╲── end
       │╱                              │      │              │
       └──────────────┬──────────────► │      └──────────────┬──────────────►
         constant     │  constant      │        constant     │  constant
         current      │  voltage       │        current      │  voltage
                      ▲                                      ▲
            V_terminal = OCV + I·R reaches 4.2 V: phase change
```

The charger chip's logic, step by step:

```text
           ┌──────────────────────────┐
           │ temperature in window?   │── no ──► no charge, or reduced current/voltage
           └────────────┬─────────────┘
                        │ yes
                        ▼
           ┌──────────────────────────┐
           │ V_cell < 3 V ?           │── yes ─► precharge (128 mA)
           └────────────┬─────────────┘
                        │ no
                        ▼
           ┌──────────────────────────┐
           │ constant current ICHG    │  V_terminal = OCV + I·R rises
           └────────────┬─────────────┘
                        │ V_terminal = 4.208 V
                        ▼
           ┌──────────────────────────┐
           │ constant voltage         │  I = (4.208 V − OCV) / R falls
           └────────────┬─────────────┘
                        │ I < 256 mA
                        ▼
                  end of charge
```

## Limits, exceptions, and real-world cases

**80% is not a physical constant.** It is a practical order of magnitude for fast charging reported in the review by Tomaszewska and co-authors (section 1). The real switch point depends on current, temperature, cell resistance and ageing. An old cell has higher internal resistance, so at the same current it enters the slow phase sooner.

**More power does not shorten the end.** The constant-voltage phase is set by the cell, not the charger. The review cites a study on lithium cobalt oxide/graphite cells: raising the first-phase current stopped reducing total time beyond a certain point, because the constant-voltage phase grew longer (Zhang et al., cited in section 5.1).

**Constant voltage does not protect against everything.** In an experiment cited in the review, a cell charged with constant current and constant voltage for five cycles, at a comparable rate of 1.15C, showed lithium deposited on the anode. Another one charged with a profile that watches the anode potential did not (Han et al., cited in section 5). That is why some chargers lower the current in several steps during the first phase instead of holding it fixed. The exact profile each phone uses is rarely published.

**Cold changes everything.** Below 10 °C the JEITA guidelines already halve the current, and below 0 °C they forbid charging (SLYT365). That is exactly where lithium enters graphite worst and the plating risk is highest.

**Software can slow things more than chemistry.** Apple explains that its iPhones fast-charge to 80% and then switch to slower charging. It adds that software may limit charging above 80% if the battery exceeds recommended temperatures ("Why Lithium-ion?"). The Optimized Battery Charging feature can even hold the charge at 80% for hours and finish just before the time you usually unplug (Apple support, 108055).

**Percentage and voltage do not move together.** The number on screen is computed by the fuel gauge, not the charger (see [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md)). During the constant-voltage phase, the cell may already be very close to its maximum voltage while the percentage still climbs slowly.

## Practical consequences

**For the person using the phone.** The first minutes of charging yield far more than the last ones. A short charge with a low battery recovers more percentage than the same charge with the battery already high. The final slowdown does not mean the charger or cable is failing: it is the intended behaviour. And a phone sitting at 80% for a while on the charger may be a software decision, not a fault.

**For battery life.** What wears the cell is not only fast charging. According to Apple, spending a long time at 100% also ages it, and optimized charging exists to reduce that time (Apple support, 108055). On iPhone 15 and later you can set a charge limit between 80% and 100%, in 5% steps.

**For the device designer.** Useful charging speed is set not by the charger's power but by the cell: its internal resistance, the anode's margin against lithium plating, and temperature. A more powerful charger only shortens the first phase. That is why manufacturers work on the cell (thinner electrodes, anodes with more margin) and on thermal management as much as on the charger (Tomaszewska et al., sections 4.1 and 4.2).

## Frequently asked questions

### Is the slow final phase the same as trickle charging?

Not quite. Apple calls it trickle charging in its consumer explanation. In charger datasheets, the small current at the start, for deeply discharged cells, is called precharge. What happens at the end is the constant-voltage phase: the current is not set to a small value, it falls on its own while the voltage is held.

### Does a more powerful charger fill the last 20% faster?

In practice, little or not at all. The current in the constant-voltage phase is set by the gap between the regulation voltage and the OCV, divided by the internal resistance. The charger cannot raise it without exceeding the maximum voltage.

### Does the phone keep charging the battery if I leave it plugged in overnight?

Not continuously. When the current falls below the termination current, the chip stops charging and powers the phone from the outlet. It only charges again if the voltage drops below the recharge threshold (BQ25895, section 8.2.7.3). What does happen is that the cell spends hours close to its maximum voltage. That is what optimized charging tries to shorten.

### Why does the phone charge more slowly when it is cold or hot?

Because of the temperature window. In the cold, lithium enters the graphite more slowly and the risk of metallic deposition rises. In the heat, ageing speeds up. That is why the charger reduces current or voltage outside the 10 to 45 °C band (SLYT365).

## Sources

- Texas Instruments. *BQ25895 I2C Controlled Single Cell 5-A Fast Charger with MaxCharge Technology for High Input Voltage and Adjustable Voltage 3.1-A Boost Operation* (SLUSC88C), datasheet, October 2022 revision. Sections 1, 8.2.7.1 (table 8-4), 8.2.7.2 (table 8-5) and 8.2.7.3. <https://www.ti.com/document-viewer/BQ25895/datasheet>
- J. Qian (Texas Instruments). *Li-ion battery-charger solutions for JEITA compliance* (SLYT365). Analog Applications Journal, 1Q 2010. <https://ti.com/lit/pdf/slyt365>
- A. Tomaszewska, Z. Chu, X. Feng et al. "Lithium-ion battery fast charging: A review". *eTransportation*, vol. 1, 100011, 2019. DOI: [10.1016/j.etran.2019.100011](https://doi.org/10.1016/j.etran.2019.100011). <https://spiral.imperial.ac.uk/bitstream/10044/1/72827/9/1-s2.0-S2590116819300116-main.pdf>
- Apple. "Why Lithium-ion?". Battery technical page. <https://www.apple.com/uk/batteries/why-lithium-ion/>
- Apple. "About Charge Limit and Optimized Battery Charging on iPhone" (support article 108055). <https://support.apple.com/108055>
