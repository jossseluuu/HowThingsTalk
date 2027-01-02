---
title: "What protects a phone battery if the charger fails or there is a short circuit?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 8
depth: "intermediate"
summary: "Besides the charger, a lithium-ion cell has an independent guard: a small protection chip and two transistors in series with the cell. The chip keeps watching the cell voltage and the current flowing through. If the voltage climbs too high it cuts charging; if it falls too low it cuts discharging; and if the current spikes it cuts in less than a millisecond. The two transistors face opposite ways so that each direction of current can be blocked on its own."
prerequisites:
  - "Current, voltage and Ohm's law (V = I · R)"
  - "How a phone charges its battery in two phases (article 02 in this section)"
translation: "../../ES/08_EnergiaYBaterias/08-QueProtegeLaBateriaSiFallaElCargador.md"
---

# What protects a phone battery if the charger fails or there is a short circuit?

## Question and framing

A phone's charger chip knows when to stop: it raises the voltage to its limit and lets the current taper off, as [article 02](02-WhyFastChargingSlowsDownNearFull.md) explains. But that chip can fail. There can also be a faulty cable, a short circuit on a damaged board, or a battery left in a drawer until it drains. This article asks a concrete question: what cuts the cell's current when everything else fails, and how does it know when to do it?

The path runs from the limits of the chemistry to a six-pin circuit. It covers the three faults that need watching, how current is measured without a dedicated resistor, and why it takes two transistors rather than one. The figures come from the datasheets of two single-cell protection chips, Texas Instruments' BQ2970 and ABLIC's S-8261, from the IEC 62133-2 safety standard, and from two peer-reviewed papers on overcharge and overdischarge. The normal charging algorithm is out of scope; [article 02](02-WhyFastChargingSlowsDownNearFull.md) covers it. So is estimating the percentage, which [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) covers.

Intermediate depth. Ohm's law is enough, plus knowing what a transistor does when used as a switch.

## Short answer

Between the cell and the rest of the phone sits a protection chip with two opposing transistors in series: the chip keeps comparing the cell voltage and the voltage drop across those transistors with thresholds set at the factory, and opens the charge or the discharge transistor as soon as one is crossed, within seconds for overcharge and within a fraction of a millisecond for a short circuit.

### 60-second summary

1. **The cell has a safe window.** Above its maximum voltage, lithium deposits as metal and the cathode becomes unstable. Far below its minimum, the anode's copper starts to dissolve. And a huge current heats it from the inside.
2. **The charger is not enough.** The IEC 62133-2 standard requires protection for voltage, current and temperature, and states that the nominal charging voltage does not count as overcharge protection.
3. **There is a separate guard.** A small chip, independent of the charger, watches the cell. It draws about 4 µA, so it can stay awake all the time.
4. **Two switches, two directions.** Two MOSFET transistors sit in series with the cell. One cuts charging and the other cuts discharging. They face opposite ways because each one contains a diode that lets current through in one direction even when it is off.
5. **Current is measured without an extra resistor.** The chip reads the small voltage drop across the transistors themselves. With about 15 mΩ in total, 7 A produces about 0.1 V.
6. **Each fault has its threshold and its wait.** Overcharge: between 3.85 and 4.6 V depending on the variant, for about 1 s. Overdischarge: between 2.0 and 3.0 V, for about 0.1 s. Short circuit: 0.3 to 0.6 V across the transistors, for about 0.25 ms.

## Mental model

Think of the residual-current device in your home's fuse box. Every appliance has its own protection, but the RCD is there in case those fail. It does not know which appliance broke, nor does it care. It measures one quantity, and if it goes out of range, it trips. Then someone has to reset it.

The analogy breaks in three places. First, the RCD cuts both directions at once; the protection chip can cut only charging and let the cell keep powering the phone, or the other way round. Second, the RCD measures current leaking to earth; the chip measures the cell voltage and the total current. Third, nobody has to reset it: it recovers on its own once the cause is gone, for example when the short is removed or a charger is connected.

## Technical mechanism

### 1. What happens in the system

In normal operation, the sequence is this:

1. **Both transistors are on.** Current flows freely between the cell and the phone in both directions.
2. **The chip measures two things.** The cell voltage, across its supply pins, and the voltage on a sense pin (V− or VM) connected to the outer side of the transistors.
3. **It compares them with the thresholds.** Each threshold and each delay is fixed at the factory by choosing the chip variant.
4. **A timer starts.** Crossing a threshold is not enough: the condition must last for a minimum time. That way short spikes and noise are ignored.
5. **It opens the right transistor.** If the problem is during charging, it opens the charge one. If it is during discharging, it opens the discharge one.
6. **It waits for the cause to go away.** The chip keeps measuring and turns the transistor back on when the voltage or current returns to the safe zone, or when it detects that the load has been removed or a charger connected.

### 2. What each component does

**The cell and its window.** IEC 62133-2 defines the upper limit charging voltage as the highest charging voltage in the cell's operating region, as specified by the cell manufacturer (clause 3.19). Outside that region, damage begins. At the top, lithium deposits as metal on the anode and grows dendrites that can cause internal micro-short circuits (Zhang et al., 2024). At the bottom, the anode's potential rises until its copper current collector dissolves (Guo et al., 2016).

**The protection chip.** It is a six-pin circuit in a package a few millimetres across. It is powered directly by the cell. The BQ2970 draws 4 µA typical in normal operation (TI, BQ2970). The S-8261 draws 3.5 µA typical (ABLIC, S-8261). It has no processor and no software: just comparators, a voltage reference and timers.

**The two MOSFET transistors.** They sit on the negative side of the cell, in series and facing opposite ways. Both are N-channel. The chip drives the gate of each with its own pin: CO or COUT for the charge one, DO or DOUT for the discharge one (ABLIC, S-8261; TI, BQ2970).

**The diode inside each transistor.** Because of how it is built, a power MOSFET has an internal diode between its terminals. Even with the transistor off, that diode passes current in one direction. With a single transistor, current could not be cut in both directions. With two facing opposite ways, each blocks one direction. And the other's diode has a benefit: after an overcharge, with the charge transistor open, discharge current still flows through its diode. The phone can keep running and bring the cell voltage down (ABLIC, S-8261).

**Measuring current.** There is no sense resistor. The chip reads the voltage between its V− pin and the cell's negative terminal, which is the drop across the two transistors: current times resistance. The resistance of the switched-on transistors acts as the sensor. In the BQ2970 design example, a 100 mV threshold to trip at 7 A calls for about 14.3 mΩ in total. The example uses two transistors of 7.5 mΩ each (TI, BQ2970).

**The passive parts.** A 470 Ω resistor and a 0.1 µF capacitor filter the chip's supply. Another resistor, around 2 kΩ, protects the sense pin if a charger is connected backwards (ABLIC, S-8261; TI, BQ2970).

**Where all this goes.** The datasheets present these chips for single-cell battery packs (ABLIC, S-8261). IEC 62133-2 allows the protection to sit inside the battery or outside it, in the charger or the end device, as long as the battery maker passes on the safety information (clause 5.6.1). Which option each phone model uses is not verified in this article.

### 3. Key parameters

**Overcharge.** The BQ2970 is made with thresholds between 3.85 V and 4.60 V, in 50 mV steps, with ±10 mV accuracy at 25 °C. It waits 0.25, 1, 1.25 or 4.5 s depending on the variant. It releases once the voltage drops 100 mV (TI, BQ2970). The S-8261 offers 3.9 V to 4.5 V, with ±25 mV at 25 °C, and a typical delay of 1.2 s (ABLIC, S-8261). The threshold is chosen above the end-of-charge voltage, so the chip only acts if the charger fails.

**Overdischarge.** The BQ2970 offers 2.00 V to 2.80 V, with ±50 mV, and waits 20 to 144 ms (TI, BQ2970). The S-8261 offers 2.0 V to 3.0 V, with a typical delay of 144 ms (ABLIC, S-8261). The phone usually shuts down earlier in software, at a higher voltage, as [article 07](07-WhyPhoneBatteriesCollapseInTheCold.md) explains. This threshold is the safety net in case something keeps drawing current with the phone off.

**Overcurrent.** It is measured as the voltage across the transistors. During discharge, the BQ2970 trips between 90 and 200 mV for 8 to 48 ms. During charge, between 45 and 155 mV for 4 to 16 ms (TI, BQ2970). The S-8261 has two discharge steps: 0.05 to 0.3 V with about 9 ms, and a fixed 0.5 V with about 2.24 ms (ABLIC, S-8261).

**Short circuit.** The BQ2970 trips at 300, 400, 500 or 600 mV in 250 µs (TI, BQ2970). The S-8261 does so in about 320 µs (ABLIC, S-8261). With the 15 mΩ of the example, 300 mV corresponds to about 20 A and 600 mV to about 40 A. The calculation is this article's own and ignores tolerances. A MOSFET's resistance rises with temperature, so the real threshold in amperes shifts.

**The cost of having the guard.** At 4 µA, the chip would need 1,000,000 hours, over a century, to drain a 4000 mAh cell (this article's calculation). The transistors do cost something: with 15 mΩ and a 2 A load, they dissipate I² · R = 60 mW.

**Sleep mode.** After an overdischarge, the chip turns off the discharge transistor and enters a low-power mode: 0.1 µA on both chips. It wakes up when it detects a charger (TI, BQ2970; ABLIC, S-8261). At 0.1 µA, 1 mAh of remaining charge lasts about 10,000 hours, over a year (this article's calculation).

**Charging a cell at zero.** Some variants allow charging a nearly empty cell and others forbid it. The BQ2970 blocks charging if the cell is at 0.75 V or less. The S-8261, with the option disabled, at 0.5 V or less. Both datasheets warn that some cell makers do not recommend charging deeply discharged cells (TI, BQ2970; ABLIC, S-8261).

| Fault | Threshold | Delay | Scenario and source |
|---|---|---|---|
| Overcharge | 3.85-4.60 V (±10 mV) · 3.9-4.5 V (±25 mV) | 0.25-4.5 s · ≈ 1.2 s | BQ2970 · S-8261, by variant |
| Overdischarge | 2.00-2.80 V · 2.0-3.0 V (±50 mV) | 20-144 ms · ≈ 144 ms | BQ2970 · S-8261 |
| Discharge overcurrent | 90-200 mV · 0.05-0.3 V | 8-48 ms · ≈ 9 ms | Drop across the transistors; BQ2970 · S-8261 |
| Charge overcurrent | −45 to −155 mV | 4-16 ms | BQ2970 |
| Short circuit | 300-600 mV (±100 mV) · not stated | 250 µs · ≈ 320 µs | BQ2970 · S-8261 |
| Chip current draw | 4 µA · 3.5 µA typical | — | Normal operation |
| Sleep current | 0.1 µA | — | After an overdischarge |

### 4. Diagram or flow

```text
  cell +  ──────────────────────────────────────────────►  P+  (phone or charger)
    │
  [protection chip]  measures VBAT  and  V− (drop across the transistors)
    │           │ DO                │ CO
    │           ▼                   ▼
  cell −  ──[ discharge MOSFET ]──[ charge MOSFET ]────────►  P−
                 ◄─diode              diode─►
           (lets charging through    (lets discharging through
            while it is open)         while it is open)

  chip decision:
    VBAT > overcharge threshold for ~1 s          ──► opens charge MOSFET
    VBAT < overdischarge threshold for ~0.1 s     ──► opens discharge MOSFET
                                                      and goes to sleep (0.1 µA)
    V− > overcurrent threshold for ms             ──► opens discharge MOSFET
    V− > short-circuit threshold for ~0.25 ms     ──► opens discharge MOSFET
    cause gone or charger connected               ──► turns back on
```

## Limits, exceptions, and real-world cases

**It does not protect against everything.** The chip watches voltage and current at the terminals. An internal short inside the cell, for example from a dendrite or an impact, does not pass through the transistors. The chip cannot see it or cut it. That is why IEC 62133-2 also tests cells with a forced internal short circuit, crushing and heat (clauses 7.3.4, 7.3.5 and 7.3.9).

**A second level, not always.** In packs with several cells in series, such as a laptop's, it is common to add a second chip that blows a fuse and cuts the battery for good if a cell exceeds its maximum voltage. Texas Instruments' BQ2947 does this with thresholds from 3.85 to 4.6 V and a delay of about 1.5 s (TI, BQ2947). Whether a single-cell phone has a second level is not verified in this article.

**The thresholds are the manufacturer's choice.** The figures in the table are the ranges of the variants, not those of a specific phone. The pack maker picks the variant to suit its cell chemistry and maximum charging voltage.

**The current measurement depends on temperature.** Since the sensor is the transistors' resistance, and that resistance changes with heat, the threshold in amperes is not exact. The BQ2970 states ±10 mV accuracy for the overcurrent threshold at 25 °C and ±100 mV for the short-circuit one (TI, BQ2970). That is enough to tell a short from normal load, not to measure consumption accurately; the fuel gauge in [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) does that.

**How much damage overdischarge protection prevents.** Guo and co-authors took 25 Ah NCM pouch cells below 0%. Copper started to dissolve when the anode potential rose to about 3.4-3.5 V. Cells stopped before −12% state of charge recharged without trouble. Below that point, deposited copper created internal short circuits, and cells below −14.5% could no longer reach 4.2 V (Guo et al., 2016). These are large automotive cells, not phone cells, but they show why the cut has to come earlier.

**How much damage overcharge protection prevents.** Zhang and co-authors cycled 18650 NCA cells with a slight overcharge, up to 4.3 V. In fresh cells, the calorimeter recorded self-heating starting at about 107 °C and thermal runaway at about 175 °C. In already degraded cells, self-heating began at about 56 °C (Zhang et al., 2024). They also cite work showing that thermal stability drops sharply above 4.4 V.

## Practical consequences

**For the person using the phone.** A phone that will not turn on after months in a drawer may have its cell in protected sleep. The chip has cut discharging so that the voltage stops falling. When the charger is connected, the chip detects it and lets charge in. If the cell has dropped below the zero-volt charging threshold, the variant may refuse to charge it: that is a safety decision, not a faulty charger.

**Why leaving it plugged in overnight does not overcharge the cell.** The first barrier is the charger. The second is this chip, which cuts charging if the voltage stays above its threshold for more than a second. The chip has no software: it is comparators and timers, so an operating system fault does not disable it.

**For the person designing the device.** The transistors are chosen for their resistance, because it sets both the energy loss and the current threshold in amperes. Lowering the resistance reduces heat, but forces lower millivolt thresholds to trip at the same current. TI's example starts from exactly that sum: 100 mV divided by 7 A gives the 14.3 mΩ budget (TI, BQ2970). And the overcharge threshold is chosen with margin above the end-of-charge voltage, because IEC 62133-2 does not accept the charger's nominal voltage as protection (clause 5.6.2).

## Frequently asked questions

### Is this the same as the charger chip?

No. The charger regulates: it decides how much current goes in and when to stop, as [article 02](02-WhyFastChargingSlowsDownNearFull.md) explains. The protection chip regulates nothing. It only opens or closes two switches when a measurement goes out of range. It is independent on purpose: if the charger fails, the guard is still there.

### Is this the same as the fuel gauge?

No. The fuel gauge in [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) counts coulombs accurately and estimates the percentage. The protection chip counts nothing and keeps no history. It compares against fixed thresholds and acts.

### Why not use a fuse instead of transistors?

Because a fuse works only once and cannot tell directions apart. The transistors cut and turn back on as many times as needed, and they cut charging and discharging separately. Where a permanent cut is wanted, as in the second level of multi-cell packs, a fuse is indeed used (TI, BQ2947).

### Why does the phone shut down before the overdischarge protection acts?

Because the system sets its own, higher minimum, so that the components keep working and the cell keeps some margin. The chip's protection sits lower, around 2.0-3.0 V, and only acts if something keeps drawing current with the phone off, or if the software shutdown fails.

## Sources

- [Texas Instruments — BQ2970, BQ2971, BQ2972, BQ2973: single-cell Li-ion and Li-polymer battery protector. Datasheet SLUSBU9I, August 2024](https://www.ti.com/lit/gpn/bq2970). Overcharge, overdischarge, overcurrent and short-circuit thresholds and delays; current sensing across the transistors; normal and sleep current; zero-volt charging; design example with 7 A and 14.3 mΩ.
- [ABLIC — S-8261 Series: single-cell lithium-ion battery protection IC. Datasheet, September 2023](https://www.ablic.com/en/doc/datasheet/battery_protection/S8261_E.pdf). Standard circuit with two N-channel transistors, typical delays, the internal diode after an overcharge, zero-volt charging options and current draw. [Product page](https://www.ablic.com/en/semicon/datasheets/power-management-ic/lithium-ion-battery-protection-ic/s-8261/).
- [Texas Instruments — BQ2947: second-level overvoltage protection for 2- to 4-series-cell packs. Datasheet SLUSB15J, May 2021](https://ti.com/lit/gpn/bq2947). Second-level protection that blows a fuse in multi-cell packs.
- [IEC 62133-2:2017 — Safety requirements for portable sealed secondary lithium cells and batteries. Part 2: Lithium systems. Text sample](https://cdn.standards.iteh.ai/samples/21479/64165776fdae47ef8668043df988b073/IEC-62133-2-2017.pdf). Definition of upper limit charging voltage, requirements for voltage, current and temperature protection, and list of tests. [IECEE entry](https://www.iecee.org/certification/iec-standards/iec-62133-22017).
- [Guo, R. et al. *Mechanism of the entire overdischarge process and overdischarge-induced internal short circuit in lithium-ion batteries*. Scientific Reports 6, 30248 (2016). Open access](https://www.nature.com/articles/srep30248). Dissolution of the anode's copper, deposition on the electrodes and internal short circuit by depth of overdischarge.
- [Zhang, Z., Ji, C. and Wang, Y. *Failure Mechanism and Thermal Runaway in Batteries during Micro-Overcharge Aging at Different Temperatures*. Materials 17 (9), 2125 (2024). DOI: 10.3390/ma17092125. Open access](https://pmc.ncbi.nlm.nih.gov/articles/PMC11084451). Lithium deposition and dendrites under slight overcharge, and thermal runaway onset temperatures in fresh and degraded cells.
