---
title: "How does a phone turn its battery voltage into the voltage each chip needs?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 6
depth: "intermediate"
summary: "The battery delivers somewhere between about 4.2 V and 3.2 V depending on its charge, but the processor wants less than 1 V and other chips ask for 1.8 V or 3.3 V. A power management chip with many regulators produces each voltage. Switching converters open and close a switch millions of times per second and smooth the result with an inductor and a capacitor, so they lose very little energy. Linear regulators, simpler and quieter, burn the difference as heat. Lowering the processor's voltage when it has little to do saves energy with the square of that voltage."
prerequisites:
  - "Current, voltage, power and Ohm's law (P = V · I, V = I · R)"
  - "How a phone estimates its battery percentage (article 01 in this section)"
translation: "../../ES/08_EnergiaYBaterias/06-ComoConvierteElMovilLaTensionDeSuBateria.md"
---

# How does a phone turn its battery voltage into the voltage each chip needs?

## Question and framing

A phone battery does not deliver a fixed voltage. Full, it sits around 4.2 V, and it drops as it empties. Meanwhile, the processor core runs on less than 1 V, memory and sensors need other values, and each one demands a voltage that is stable to the millivolt. This article answers one concrete question: how does a phone get all those different, stable voltages out of a single battery whose voltage keeps changing, and why is most of the energy not lost along the way?

The path runs from the battery to the chips. It goes through the power management IC (PMIC), the two kinds of regulator inside it, and the dynamic adjustment of the processor's voltage. The figures come from Texas Instruments application notes and datasheets and from the Linux kernel documentation. Out of scope: charging the battery, covered in articles [02](02-WhyFastChargingSlowsDownNearFull.md) and [03](03-HowAChargerAndPhoneAgreeOnVoltage.md); the detailed design of a converter; and the display, which has its own high-voltage supplies. No chips or phone models are compared.

The depth is intermediate. You only need to know that power is voltage times current and that a resistor dissipates I² · R. [Article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) explains why battery voltage falls with charge and with load.

## Short answer

A power management chip builds each voltage with its own regulator: switching regulators chop the battery voltage millions of times per second and smooth it with an inductor, losing almost no energy, while linear regulators, cleaner but less efficient, are kept for the circuits that need a ripple-free supply.

### 60-second summary

1. **The battery cannot be used as is.** Its voltage runs from about 4.2 V when full to about 3.2 V when the fuel gauge calls it empty. No modern digital chip runs directly across such a wide range.
2. **A PMIC with many outputs.** The phone carries one or more power management chips. Each one holds many regulators, one per voltage or group of chips.
3. **The switching regulator (buck).** A switch connects and disconnects the battery millions of times per second. An inductor and a capacitor average those pulses. If the switch is closed one fifth of the time, roughly one fifth of the voltage comes out. Since an ideal switch dissipates no energy, efficiency can exceed 90%.
4. **The linear regulator (LDO).** It is a variable resistor that "eats" the voltage difference. The current going in equals the current coming out, so its efficiency is at most the output voltage divided by the input voltage. In return, it adds no ripple. It is used for noise-sensitive or low-power circuits.
5. **Voltage on demand.** The processor asks the PMIC for less voltage when it lowers its frequency. The switching power of a CMOS chip grows with the square of the voltage, so the saving is large.

## Mental model

Imagine you have to fill a glass at an exact rate from a tap that always gushes. One way is to pinch the hose with a clamp: less water comes out, but the extra pressure is wasted at the clamp. Another is to open and close the tap very quickly over a funnel. The funnel collects the water and lets it fall at a steady rate. By opening the tap for more or less of each second, you choose the average flow without wasting pressure.

The clamp is the linear regulator. The pulsed tap with the funnel is the switching regulator. The funnel is the inductor with the capacitor.

The analogy breaks down in two places. First, what the circuit conserves is energy, not the amount of water. A switching converter that lowers the voltage delivers **more current** at its output than it draws from the battery; a funnel cannot release more water than it receives. Second, the inductor is not a passive reservoir. It resists any sudden change in current, and that inertia is what keeps the current flowing when the switch opens.

## Technical mechanism

### 1. What happens in the system

Energy always follows the same path:

1. **The battery** delivers its voltage, which varies with charge, temperature and the load at that moment.
2. **The PMIC** receives that voltage. Inside are several switching converters and several linear regulators. The Linux kernel documentation defines a PMIC exactly like this: an integrated circuit that contains numerous regulators and often other subsystems.
3. **Each regulator** feeds a power domain: a group of circuits sharing one voltage. Some regulators feed others. A linear regulator hanging off the output of a switching one is common.
4. **The operating system** turns these regulators on and off and adjusts them depending on what is in use. Linux does this through its regulator framework, which, in its own documentation's words, exists to control regulator output dynamically, save power and prolong battery life.

### 2. What each component does

**The step-down (buck) converter.** It has four parts: a high-side switch, a low-side switch, an inductor and an output capacitor. The switches are MOSFET transistors integrated in the chip. Each cycle has two phases (Texas Instruments, SLVA057, section 2.1):

- **High-side switch closed.** The battery pushes current through the inductor towards the output. The inductor sees the input voltage minus the output voltage, and its current ramps up.
- **High-side switch open.** The inductor will not let its current stop abruptly. The current keeps flowing, now through the low-side switch from ground. The inductor sees minus the output voltage, and its current ramps down.

In steady state, whatever the current rises in one phase it must fall in the other. The Texas Instruments note calls this volt-second balance on the inductor and describes it as a physical necessity. That balance gives the ideal relationship:

```text
Vout = D · Vin
D = fraction of the cycle with the high-side switch closed (duty cycle)
```

With losses, the real duty cycle is slightly higher. Note SLVA477 estimates it by dividing by the efficiency: D = Vout / (Vin · η).

The output capacitor absorbs the swing in inductor current. What remains is a small voltage ripple at the switching frequency.

In early converters, the switch-open phase went through a diode. *Synchronous* converters replace it with a second transistor, whose voltage drop is lower than a diode's. That raises efficiency. A short dead time between the two transitions is required: if both transistors conduct at once, they short the input to ground (SLVA057, section 4.1).

**Why it loses so little energy.** An ideal switch dissipates nothing. Closed, it carries current but has no voltage across it. Open, it has voltage across it but carries no current. An ideal inductor and capacitor store energy and give it back without burning it. Real losses come from the imperfections. Note SLVA057 lists them (section 5): the resistance of the transistors while conducting, the energy lost in each transition, the wire and core resistance of the inductor, and heating of the capacitor by ripple current.

**The linear regulator (LDO).** It is a series transistor, controlled so that the output stays constant. The whole voltage difference falls across it. The input current is the output current plus a small current of its own (Iq). Its efficiency is (Texas Instruments, SLVA079):

```text
η = (Iout · Vout) / ((Iout + Iq) · Vin)
```

If Iq is negligible, η ≈ Vout / Vin. It also needs the input to exceed the output by a minimum margin, the dropout voltage. Below that margin it stops regulating.

Its advantage is that it does not switch and adds no ripple. It also attenuates the ripple arriving at its input. That ability is measured as PSRR, the ratio between input ripple and the ripple that survives at the output. Note SLVA079 points out that PSRR matters most when an LDO is fed from the output of a switching converter, whose ripple typically lies between 100 kHz and 1 MHz.

**Dynamic voltage scaling (DVFS).** A CMOS circuit spends energy every time it charges and discharges its internal capacitances. Texas Instruments expresses that power as follows (SCAA035B, equation 4, for a single switching bit):

```text
P = Cpd · V² · f
```

Cpd is the circuit's equivalent capacitance, V the supply voltage and f the switching frequency. Power grows with the square of the voltage. But a transistor supplied with less voltage switches more slowly, so each frequency needs a minimum voltage. Linux calls each supported pair an operating performance point (OPP). Its documentation gives an example: 300 MHz at a minimum of 1.0 V, 800 MHz at 1.2 V and 1 GHz at 1.3 V. When the system changes OPP, it asks the corresponding PMIC regulator for the new voltage.

### 3. Key parameters

| Parameter | Value | Context and source |
|---|---|---|
| Battery voltage | ≈ 4.2 V full · 3.2 V default cutoff | 4.2 V typical end-of-charge for a lithium-ion cell (SLYT365); default terminate voltage of the BQ27427 fuel gauge, adjustable from 2.5 to 3.7 V (SLUUCD5) |
| Input of a buck for phones | 2.4 to 5.5 V | TPS62088, which lists smartphones among its applications (SLVSD94F) |
| Output of that buck | 0.6 to 4.0 V · up to 3 A | adjustable TPS62088 versions (SLVSD94F) |
| Switching frequency | 4 MHz | TPS62088 in PWM mode (SLVSD94F) |
| Inductor | 0.24 µH, 0603 size (1.6 × 0.8 mm) | recommended for the TPS62088 (SLVSD94F) |
| Chip size | 0.8 × 1.2 mm, 6 balls | TPS62088 DSBGA package (SLVSD94F) |
| Buck efficiency | up to 95% | TPS62088 front-page figure (SLVSD94F) |
| No-load quiescent current | 4 µA typical | TPS62088 with no load and not switching (SLVSD94F) |
| Design ripple current | 20 to 40% of maximum current | usual estimate for choosing the inductor (SLVA477) |
| LDO efficiency | ≈ Vout / Vin | when quiescent current is negligible (SLVA079) |
| Voltage-frequency pair | 300 MHz at 1.0 V · 1 GHz at 1.3 V | example in the Linux OPP documentation |

**A calculation with those numbers.** The example is this article's own and uses ideal formulas. To get 0.8 V from a battery at 3.8 V, the duty cycle is D = 0.8 / 3.8 ≈ 0.21. At 4 MHz each cycle lasts 250 ns, so the high-side switch is closed for about 53 ns. With the 0.24 µH inductor, the current rises and falls by about 0.66 A each cycle, from ΔI = (Vin − Vout) · D / (L · f) in note SLVA477. As the battery goes from 4.2 V to 3.2 V, the control loop raises D from 0.19 to 0.25 to hold 0.8 V.

**Switching versus linear, in numbers.** Also this article's own example. Suppose a processor draws 2 A at 0.8 V, that is 1.6 W, from a battery at 3.8 V:

- With a buck at 90% efficiency, the battery delivers 1.6 / 0.9 ≈ 1.78 W. That is about 0.47 A. About 0.18 W is lost.
- With an LDO, the battery delivers the same 2 A, that is 7.6 W. 6 W is lost as heat. Efficiency is 21%.

**The DVFS saving.** Using P = Cpd · V² · f and the pairs from the Linux example, going from 1 GHz at 1.3 V to 300 MHz at 1.0 V cuts dynamic power to (1.0 / 1.3)² · 0.3 ≈ 0.18, less than a fifth. Each clock cycle also costs 41% less energy, because (1.0 / 1.3)² ≈ 0.59. The calculation is this article's own and ignores leakage.

### 4. Diagram or flow

```text
                         ┌──────────────── PMIC ─────────────────┐
                         │                                       │
 Battery                 │  Buck 1 ──► ~0.6-1.3 V ──► CPU cores (variable voltage, DVFS)
 4.2 V ─► 3.2 V ─────────┼─► Buck 2 ──► ~0.8 V ─────► GPU, modem
 (varies with charge,    │  Buck 3 ──► 1.8 V ───┬──► memory, I/O
  temperature and load)  │                      └──► LDO ──► clean 1.2 V ──► radio, audio
                         │  LDO ────► 3.3 V ─────────► sensors, low power
                         └───────────────────────────────────────┘
                                         ▲
                     operating system: turns each output on, off and adjusts it

 One buck cycle (≈ 250 ns at 4 MHz):

  high-side switch  ┌──┐              ┌──┐
                    │  │              │  │
                  ──┘  └──────────────┘  └──────   closed D · T  ≈ 53 ns (0.8 V from 3.8 V)
  inductor current   ╱╲              ╱╲
                    ╱  ╲            ╱  ╲          rises with (Vin − Vout) / L
                   ╱    ╲__________╱    ╲         falls with Vout / L  · ΔI ≈ 0.66 A
  output voltage    ─────────────────────────     0.8 V with a small ripple
```

The rail voltages in the diagram are illustrative: each manufacturer splits its rails differently and does not publish them in detail. The cycle figures are those of the calculation above.

## Limits, exceptions, and real-world cases

**At light load, switching is expensive.** Switching losses are paid on every cycle, whether or not the output draws current. With the phone idle, many outputs supply almost no current, and at 4 MHz those losses would dominate. That is why converters change mode. When the inductor current reaches zero within a cycle, the TPS62088 moves to a power-save mode with a fixed on-time and lowers its switching frequency. In return, the output voltage rises slightly. The forced-PWM versions never enter that mode and keep a fixed frequency (SLVSD94F). A fixed frequency is easier to filter, which helps near radio circuits.

**The current can stop being continuous.** In converters that do not let the inductor current reverse, if the load falls below half the inductor ripple, the current touches zero for part of the cycle. This is discontinuous mode. In it, the output no longer depends only on D and the input. It also depends on the inductor, the period and the load, so the control loop has to compensate (SLVA057, sections 2.2 and 2.3).

**A buck can only step down.** When the battery approaches the voltage to be produced, the duty cycle reaches 100%: the high-side switch stays closed and the output follows the input minus the internal drops. The TPS62088 cannot enter its power-save mode in that situation, when the input exceeds the output by less than about 10% (SLVSD94F). A 3.3 V rail with the battery at 3.2 V can no longer come from a step-down converter. It needs a boost or buck-boost converter, or the rail has to accept sagging slightly.

**Load spikes.** A processor's demand can change a lot and very quickly. The converter takes a few cycles to react, and in the meantime the output capacitor supplies the difference. If the battery is cold or aged, its own voltage sags under the spike, as [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) explains. If it falls below what the PMIC needs, the system shuts down to protect the components.

**Size rules.** A higher frequency allows smaller inductors and capacitors, because ripple is proportional to 1 / (L · f). But every cycle costs switching energy. The TPS62088, at 4 MHz, uses a 0.24 µH inductor that fits in 1.6 × 0.8 mm (SLVSD94F). The balance point each phone maker chooses is not published and remains **unverified**.

**DVFS is not free.** Changing voltage takes time, and the processor must wait for the new voltage to settle before raising its frequency. Also, the formula P = C · V² · f covers only switching power. Transistor leakage draws current even without switching, which is why it sometimes pays to finish quickly at high frequency and switch off the whole domain.

## Practical consequences

**The heat in your hand is the missing efficiency.** At 90% efficiency, one in every ten watts leaving the battery turns into heat in the PMIC and its inductors. That is why the area around the processor warms up during a demanding game even if the processor itself is efficient.

**The battery supplies less current than the processor uses.** A step-down converter delivers more current than it draws: in the example, 2 A at 0.8 V costs about 0.47 A from the battery. Comparing amperes at different points in the circuit without accounting for voltage leads to mistakes. The quantity that is conserved, minus losses, is power.

**Standby life depends on microamps.** A converter drawing 4 µA at no load, across dozens of rails, adds up to little. One drawing milliamps would drain the battery on standby. Light-load power-save modes and switching off whole domains are what make days of standby possible.

**The operating system is part of the power supply.** The processor's voltage is not set by a component: software chooses it according to the workload at each moment. That is why a software update can change battery life without touching the hardware.

**For designers.** Sensitive circuits, such as the reference oscillator or the radio chain, are usually fed by an LDO behind a buck. The buck does most of the step-down efficiently and the LDO cleans up the ripple. It is a common trade-off between efficiency and noise.

## Frequently asked questions

### Is this the same as the charger chip?

No. The charger, described in [article 02](02-WhyFastChargingSlowsDownNearFull.md), carries energy from the USB connector into the battery and controls its current and voltage. The regulators in this article go the other way: they carry energy from the battery to the chips. They often live in the same PMIC or in neighbouring chips, but they do different jobs.

### Why not build the battery directly at 1 V?

Because a cell's voltage is set by its chemistry, not by the device's design. A lithium-ion cell works at around 3 to 4 V. Besides, each chip needs a different voltage, and the processor's changes from moment to moment. A regulator is needed either way.

### Is this the same as the fuel gauge?

No. The fuel gauge in [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) only measures: the battery's voltage, current and temperature, in order to estimate the percentage. It converts no energy. The PMIC's regulators do convert it, and their consumption is one of the currents the gauge counts.

### Is an LDO always worse?

No. When the input is close to the output, its efficiency approaches that of a switcher: 1.2 V from 1.8 V gives 67%, and 3.3 V from 3.5 V gives 94%. For microamp loads, simplicity and the absence of ripple matter more than efficiency. The figures come from η ≈ Vout / Vin.

## Sources

- [Texas Instruments — E. Rogers, *Understanding Buck Power Stages in Switchmode Power Supplies*. Application report SLVA057, March 1999](https://www.ti.com/jp/lit/an/slva057/slva057.pdf). How a buck works, volt-second balance, Vout = D · Vin, continuous and discontinuous modes, synchronous rectification and loss sources.
- [Texas Instruments — B. Hauke, *Basic Calculation of a Buck Converter's Power Stage*. Application report SLVA477, revision C](https://ti.com/lit/pdf/SLVA477). Duty cycle with efficiency, inductor ripple current and the 20 to 40% guideline.
- [Texas Instruments — B. S. Lee, *Understanding the Terms and Definitions of LDO Voltage Regulators*. Application report SLVA079, October 1999](https://edgeworker.ti.com/lit/pdf/slva079). Dropout voltage, LDO efficiency and PSRR.
- [Texas Instruments — *TPS62088, TPS62088A, TPS62089A*. Datasheet SLVSD94F, November 2024](https://ti.com/lit/pdf/SLVSD94). Input and output range, 4 MHz, 0.24 µH inductor, package, quiescent current and power-save mode.
- [Texas Instruments — A. Sarwar, *CMOS Power Consumption and Cpd Calculation*. Application report SCAA035B, June 1997](https://www.ti.com/jp/lit/an/scaa035b/scaa035b.pdf). Dynamic power proportional to Cpd · V² · f.
- [Texas Instruments — *BQ27427 Technical Reference Manual*. User guide SLUUCD5B](https://ti.com/document-viewer/lit/html/SLUUCD5/GUID-8570DDFC-CB0F-4279-BFDA-EB6CBA4645B7). Default terminate voltage of 3200 mV, adjustable from 2500 to 3700 mV.
- [Texas Instruments — J. Qian, *Li-ion battery-charger solutions for JEITA compliance* (SLYT365). Analog Applications Journal, 1Q 2010](https://ti.com/lit/pdf/slyt365). Typical 4.2 V end-of-charge voltage.
- [Linux kernel documentation — *Linux voltage and current regulator framework*](https://docs.kernel.org/power/regulator/overview.html). Definitions of regulator, PMIC, consumer and power domain, and the purpose of dynamic control.
- [Linux kernel documentation — *Operating Performance Points (OPP) Library*](https://docs.kernel.org/power/opp.html). Frequency-voltage pairs and the 300 MHz to 1 GHz example.
