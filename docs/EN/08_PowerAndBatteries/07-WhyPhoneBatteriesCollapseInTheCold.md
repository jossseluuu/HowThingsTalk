---
title: "Why does a phone battery suddenly run out in the cold and come back when it warms up?"
section: "08_PowerAndBatteries"
language: "en"
status: "published"
order: 7
depth: "intermediate"
summary: "Cold does not drain the battery: it slows down the reactions that get the charge out of it. The cell's internal resistance multiplies, every burst of demand pulls the voltage down further, and the phone reaches the minimum voltage it can run on sooner. With little charge left the margin is small, so the percentage collapses or the phone shuts down. The charge is still inside and becomes available again once the cell warms up."
prerequisites:
  - "Current, voltage and Ohm's law (V = I · R)"
  - "How a phone estimates its battery percentage (article 01 in this section)"
translation: "../../ES/08_EnergiaYBaterias/07-PorQueLaBateriaSeDesplomaConElFrio.md"
---

# Why does a phone battery suddenly run out in the cold and come back when it warms up?

## Question and framing

It is a winter day, several degrees below zero, and the phone reads 30%. You take a photo and the number drops to 10%, or the phone switches off without warning. Back home you turn it on and it reads 25%. Nobody charged it. This article asks a concrete question: what happens inside a lithium-ion cell so that the cold takes its charge away, and why does it give it back when the cell warms up?

The path runs from the chemistry of the cell to the number on the screen. It covers the processes the cold slows down, the voltage drop they cause, and how the fuel gauge turns that drop into a percentage. The figures come from two Sandia National Laboratories reports on commercial cells, two peer-reviewed reviews, technical notes from Texas Instruments and Analog Devices, and Apple's documentation. Charging in the cold is out of scope; [article 02](02-WhyFastChargingSlowsDownNearFull.md) covers it. So is permanent wear, which [article 05](05-WhyABatteryHoldsLessChargeAsItAges.md) covers.

Intermediate depth. Ohm's law is enough, plus knowing that the percentage is an estimate, as [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md) explains.

## Short answer

Cold does not use up the charge; it slows down the processes that get it out of the cell, so the internal resistance multiplies, every burst of demand drags the voltage below the minimum the phone needs, and the charge left inside only becomes usable again when the cell warms up.

### 60-second summary

1. **Discharging means moving ions.** To deliver current, lithium ions leave the graphite of the anode, cross the liquid electrolyte and enter the oxide of the cathode. Each leg of that trip has its own resistance.
2. **Cold slows every leg.** The electrolyte gets more viscous. Above all, the ion's passage through the surface of each electrode becomes much slower. In a commercial cell measured by Sandia, the voltage drop under the same current pulse was 16 times larger at −20 °C than at 25 °C.
3. **Voltage sags further under load.** The voltage the phone sees is the cell's resting voltage minus current times resistance. If the resistance multiplies, a burst of demand from the camera or the radio pulls the voltage down much more than before.
4. **The phone has a floor.** Below a certain voltage, typically between 3.0 V and 3.4 V, the components stop working. The fuel gauge declares 0% there, and the system shuts the phone down to protect them.
5. **With little charge there is no margin.** The resting voltage is lower when little charge is left, and the resistance is higher. That is why the collapse comes at 20 or 30%, not at 80%.
6. **The charge has not gone anywhere.** The lithium is still in the graphite. As the cell warms up, the resistance drops, the voltage holds and the gauge finds that charge again.

## Mental model

Picture a full bottle of honey. Turn it upside down in a warm kitchen and the honey flows out at a decent rate. Put it on the balcony in January and it is still full, but the honey barely moves. If you need a spoonful quickly, you will not get it. There is no shortage of honey: what is missing is the rate at which it can come out. Back in the kitchen, the same bottle works again.

The analogy breaks down in two places. First, what slows down most in the cell is not the liquid. The electrolyte does lose fluidity, but the main brake sits at the boundary between the liquid and each electrode, where the ion has to shed the molecules around it and enter the solid. Second, the bottle does not switch itself off. The phone does: it does not wait for the honey to trickle out, it watches the voltage, and if it falls below its floor it disconnects even with plenty of charge left inside.

## Technical mechanism

### 1. What happens in the system

The sequence, from chemistry to screen, is:

1. **The cell cools down.** What matters is the temperature of the cell, not of the air. A phone in an inside pocket cools more slowly than one held in the hand.
2. **The internal resistance rises.** Every process that moves the ions needs energy to get going. With less thermal energy available, all of them slow down, some far more than others.
3. **A burst of demand arrives.** The camera, the flash, the processor or the radio draw current for milliseconds or seconds.
4. **The voltage sags.** The voltage at the terminals is the open-circuit voltage (OCV) minus current times resistance: V = OCV − I · R. With R multiplied, the I · R drop multiplies too.
5. **The floor is crossed.** If V falls below the system's minimum voltage, the fuel gauge calculates that no usable charge is left and the power management system shuts the phone down to protect the components.
6. **As it warms up, everything reverses.** The resistance drops, the I · R drop shrinks and the gauge recalculates. The lithium that did not come out is still in the anode.

### 2. What each component does

**The electrolyte.** It is an organic solvent with a lithium salt dissolved in it. The usual solvent mixes ethylene carbonate (EC) with linear carbonates. Pure EC melts at 36 °C, so it only stays liquid thanks to the blend (Shanbedi et al., section 4.2.1.1). In the cold, viscosity rises and the ions move less easily (section 3.1). Even so, this leg is not usually the one that slows down most. In commercial cells, Sandia found that the electrolyte resistance stayed nearly constant between 35 °C and −20 °C, and only rose by 2 to 3 times at −40 °C (SAND98-2844C).

**The anode surface layer (SEI).** It is a thin film that forms on the graphite during the first cycles. The ion crosses it on every charge and discharge. In EC-based electrolytes, its resistance can dominate between −15 °C and 25 °C (Shanbedi et al., section 3.4).

**Charge transfer.** At the boundary between the electrolyte and the electrode, the ion sheds the solvent molecules around it and enters the solid. That step, desolvation, has an activation energy of about 50 kJ/mol in carbonate electrolytes, compared with about 20 kJ/mol for crossing the SEI (Shanbedi et al., section 3.2, citing Xu and co-authors). Below −20 °C, this resistance becomes nearly all of the cell's resistance.

**Diffusion inside the electrodes.** Once inside, the lithium has to move through the interior of each particle. That slows down in the cold as well. The review by Luo and co-authors notes that the kinetics of lithium entering and leaving the anode govern much of the low-temperature behaviour (Luo et al.).

**The fuel gauge.** It is the chip from [article 01](01-HowYourPhoneKnowsItsBatteryPercentage.md). It does not measure the chemical charge but the charge that can be drawn before reaching the minimum voltage at the current load and temperature. Texas Instruments says so explicitly: usable capacity is lower at high currents and low temperatures because of the I · R drop, which makes the cell reach the terminate voltage sooner (SLUA364, section 1).

**The power management system.** It watches the voltage. Apple explains that electronic components need a minimum voltage to operate. When the system can no longer sustain it, it shuts the device down to protect them (Apple, 101575).

### 3. Key parameters

**How much the resistance multiplies.** Sandia applied 1 s, 100 mA pulses to a commercial Panasonic cylindrical cell in the 17500 format, rated at 780 mAh (SAND98-2844C, table 1). The voltage drop was 16 mV at 25 °C, 258 mV at −20 °C and 674 mV at −40 °C. Dividing by the current, the apparent resistance goes from 0.16 Ω to 2.58 Ω and then to 6.74 Ω: about 16 and 42 times more (this article's calculation). In the same cells, the resistance of the interface between the anode and the electrolyte rose tenfold between room temperature and −20 °C.

**Why it grows so fast.** A process with an activation energy slows down according to the Arrhenius law. At 50 kJ/mol, the figure for desolvation, the process runs about 6 times slower at 0 °C than at 25 °C, and about 36 times slower at −20 °C. At 20 kJ/mol, the figure for crossing the SEI, the factors are about 2 and 4. The calculation is this article's own and it is idealised: a real cell combines several processes with different energies. But it explains why cold does not add resistance linearly but multiplies it, and why the leg with the highest activation energy ends up in charge.

**The system's minimum voltage.** Analog Devices recommends setting the empty voltage at the value where the system's components stop working. The typical range is 3.0 V to 3.4 V. It adds that lithium discharge curves turn sharply down near empty, so going below 3.0 V gains little (Analog Devices, "How should I choose VEmpty"). The MAX17055 gauge starts with 3.3 V by default (user guide, section 1.9.1.1).

**The margin depends on the charge.** Apple states that impedance rises temporarily at a low state of charge and in the cold, and that unexpected shutdowns are more likely in those conditions (Apple, 101575). The two effects add up: with little charge, the OCV is closer to the floor and the resistance is higher.

**An example with round numbers.** The example is this article's own, not a measurement of any phone. Suppose that at 25 °C a burst of demand pulls the voltage down by 0.1 V, and that the cold multiplies that drop by 6 at 0 °C, as in the Arrhenius calculation above. With a fairly full cell, OCV = 4.0 V, the voltage falls to 3.4 V and stays above the 3.3 V floor. With a low cell, OCV = 3.7 V, the voltage falls to 3.1 V and the phone shuts down. The low cell still had charge. What it lacked was voltage margin.

| Parameter | Value | Scenario and source |
|---|---|---|
| Drop under a 100 mA pulse | 16 mV at 25 °C · 258 mV at −20 °C · 674 mV at −40 °C | Panasonic 17500 cell, 780 mAh, 1 s pulses (Sandia, SAND98-2844C) |
| Electrolyte resistance | nearly constant from 35 to −20 °C · ×2 to ×3 at −40 °C | Small commercial cells (Sandia, SAND98-2844C) |
| Anode interface resistance | ×10 between room temperature and −20 °C | Same study (Sandia, SAND98-2844C) |
| Activation energy | ≈ 50 kJ/mol desolvation · ≈ 20 kJ/mol crossing the SEI | Binary carbonate electrolytes (Shanbedi et al., section 3.2) |
| EC melting point | 36 °C | Pure solvent (Shanbedi et al., section 4.2.1.1) |
| Empty voltage | typically 3.0-3.4 V · 3.3 V default on the MAX17055 | Analog Devices, VEmpty note and MAX17055 user guide |
| Ambient operating temperature | 0 to 35 °C · storage from −20 to 45 °C | iPhone and iPad (Apple, 118431) |

### 4. Diagram or flow

```text
  cold in the cell
        │
        ▼
  more viscous electrolyte ─┐
  slower passage through SEI├──► internal resistance R multiplies
  slower desolvation       ─┤
  diffusion in electrodes  ─┘
        │
        ▼
  burst of demand I  ──►  V = OCV − I · R  drops much further
        │
        ├── high OCV (plenty of charge):  V stays above the floor ──► keeps working
        │
        └── low OCV (little charge):      V crosses the floor (≈ 3.0-3.4 V)
                    │
                    ▼
        gauge: usable charge ≈ 0%   ──►  power management shuts the phone down
                    │
                    ▼
        the cell warms up ──► R drops ──► V holds ──► the percentage comes back
        (the lithium never left the anode: the charge was still inside)
```

## Limits, exceptions, and real-world cases

**The cell's temperature is not the air's.** Apple's 0 to 35 °C range refers to ambient temperature (Apple, 118431). The cell takes time to cool down, and while discharging it warms itself a little, because the current dissipates I² · R inside it. A phone in use inside a pocket can sit well above ambient. One left in the car overnight cannot.

**There is no single culprit.** Studies disagree on which interface dominates. Sandia's 1998 report attributes the increase mainly to the anode interface and its SEI (SAND98-2844C). Another Sandia report from 1999, with 18650 cells from three manufacturers, concludes that the main cause was the impedance between the cathode and the electrolyte (SAND99-2048J). The 2025 review places the SEI as dominant above about −20 °C and charge transfer below (Shanbedi et al., section 3.4). It depends on the chemistry, the electrolyte and the design of each cell.

**Sandia's figures are not from a phone.** They come from cylindrical cells of the late 1990s. A current phone cell has another chemistry, another electrolyte and more capacity, so its resistance in absolute terms is different. What carries over is the order of magnitude of the effect: interfacial resistance multiplies, it does not add.

**The gauge makes larger errors in the cold.** Texas Instruments notes that at low temperature the cell takes longer to relax after a load, and that its algorithm does not update the chemical capacity below 10 °C (SLUA364, section 2.3). In addition, at very low temperatures with a varying load, Impedance Track gauges can jump from "several or tens of percent" to zero near the end of discharge, which shuts the system down abruptly (Texas Instruments, SLUAA45). That is exactly the jump the user sees.

**Age makes it worse.** Apple explains that the impedance rise from cold or low charge is more pronounced the higher the battery's chemical age (Apple, 101575). An aged battery, which starts out with more resistance (see [article 05](05-WhyABatteryHoldsLessChargeAsItAges.md)), crosses the floor sooner in the same cold.

**Discharging in the cold is not the same as charging in the cold.** When discharging, lithium leaves the graphite and the cold only slows it down. When charging, it has to get into the graphite, and if it cannot do so in time it can deposit as metal. In 18650 cells at −2 °C, deposited lithium was already seen at currents above 0.5C (Shanbedi et al., section 3.3, citing von Lüders and co-authors). That is why chargers cut back or stop the current in the cold, as [article 02](02-WhyFastChargingSlowsDownNearFull.md) explains.

## Practical consequences

**For the person using the phone.** The percentage in the cold is the charge that can be drawn under those conditions, not the charge inside. A sudden drop when opening the camera, or a shutdown at 20%, does not mean the battery is faulty. Apple describes it as temporary: battery life returns to normal when the device is back at higher ambient temperatures (Apple, 118431). What can cause permanent damage is charging a cold cell, not using it.

**Why the charge level matters.** With a high battery, the resting voltage leaves room to absorb the extra drop. With a low battery, the same cold and the same burst of demand are enough to cross the floor. Cold hits the last stretch of the discharge hardest.

**For the person designing the device.** The voltage shutdown is a protection, not a failure. But it can be postponed. Reducing current peaks while the cell is cold, for example by limiting the flash or the processor's power, reduces the I · R drop. The gauge also needs a resistance model that depends on temperature. Texas Instruments stores a temperature coefficient for each depth of discharge and corrects the resistance with an exponential, R = Ra · exp(Rb · T) (SLUA364, section 2.5). And the MAX17055 reports a filtered version of the percentage to avoid jumps caused by abrupt changes in load or temperature (user guide, section 1.9.4.8).

## Frequently asked questions

### Does the cold use up the battery's charge?

No. The charge stays in the anode. What the cold reduces is the part that can be drawn before the voltage falls below the floor. Once the cell warms up, that charge becomes available again. That is why the percentage can go up without the phone being charged.

### Is this the same as capacity loss from ageing?

No. Ageing is permanent: lithium gets trapped in side reactions and does not come back. The effect of cold is temporary and disappears when the temperature recovers. They resemble each other in that both raise the resistance, which is why they add up. The difference is covered in [article 05](05-WhyABatteryHoldsLessChargeAsItAges.md).

### Why does the percentage drop to zero suddenly instead of falling gradually?

Because the gauge predicts how much charge can be drawn before reaching the minimum voltage at the present load and temperature. Near empty, the resting voltage falls quickly and the resistance is high. A burst of demand in the cold can send the prediction straight to zero. Texas Instruments documents jumps from several tens of percent to zero in those conditions (SLUAA45).

### If cold is bad, is heat good?

Only in the short term. In the heat, the resistance drops and the cell delivers its charge easily. But heat speeds up the side reactions that age the cell, and that damage does not recover. Apple places use above 35 °C as capable of damaging the battery permanently, as [article 05](05-WhyABatteryHoldsLessChargeAsItAges.md) records.

## Sources

- [Nagasubramanian, G., Roth, E. P. and Ingersoll, D. *Electrical and Electrochemical Performance Characteristics of Small Commercial Li-ion Cells*. Sandia National Laboratories, SAND98-2844C, December 1998](https://www.osti.gov/biblio/2821). Voltage drop under 100 mA pulses at 25, −20 and −40 °C, electrolyte resistance versus temperature, and the rise in anode interface resistance. [Full text at the University of North Texas library](https://digital.library.unt.edu/ark:/67531/metadc673367/m2/1/high_res_d/2821.pdf).
- [Sandia National Laboratories. *Electrical Characteristics of 18650 Li-Ion Cells at Low Temperatures*. SAND99-2048J, August 1999](https://www.osti.gov/biblio/9500-electrical-characteristics-li-ion-cells-low-temperatures). 18650 cells from three manufacturers between 25 and −40 °C; attributes the main cause to the cathode/electrolyte interfacial impedance.
- [Shanbedi, M., Shahali, H., Polycarpou, A. A. and Amiri, A. *Advances and future prospects of low-temperature electrolytes for lithium-ion batteries*. EES Batteries 1 (3), 385-426 (2025). DOI: 10.1039/D5EB00013K. Open access](https://pubs.rsc.org/en/content/articlehtml/2025/eb/d5eb00013k). Viscosity and conductivity, activation energies for desolvation and the SEI, which resistance dominates at each temperature, lithium deposition when charging in the cold, and the melting point of EC.
- [Luo, H. et al. *Lithium-Ion Batteries under Low-Temperature Environment: Challenges and Prospects*. Materials 15 (22), 8166 (2022). DOI: 10.3390/ma15228166. Open access](https://pmc.ncbi.nlm.nih.gov/articles/PMC9698970/). Role of anode and electrolyte kinetics at low temperature; graphite's working potential and the risk of deposition.
- [Texas Instruments — Theory and Implementation of Impedance Track Battery Fuel-Gauging Algorithm in bq20zxx Product Family. Application report SLUA364B](https://ti.com/lit/SLUA364). Lower usable capacity in the cold due to the I · R drop, exponential model of resistance versus temperature, slower relaxation and temperature limits on learning.
- [Texas Instruments — End of Discharge SOC Jump Elimination. Application report SLUAA45, April 2020](https://ti.com/document-viewer/lit/html/sluaa45). Percentage jumps to zero at the end of discharge at very low temperature with a varying load.
- [Analog Devices — How should I choose VEmpty for ModelGauge m5 fuel gauges?](https://ez.analog.com/power/battery-management-system/w/documents/27220/how-should-i-choose-vempty-for-modelgauge-m5-fuel-gauges). How to set the empty voltage and its typical 3.0 to 3.4 V range.
- [Analog Devices — MAX17055 User Guide](https://wcm-cce.cldnet.analog.com/media/en/technical-documentation/user-guides/max17055-user-guide.pdf). VEmpty register (3.3 V default), empty compensation for temperature and load, and the filtered percentage.
- [Apple — iPhone battery and performance (101575), June 2026](https://support.apple.com/en-us/101575). Temporary impedance rise in the cold and at low charge, minimum voltage for the components, and shutdowns to protect them.
- [Apple — If your iPhone or iPad gets too hot or too cold (118431), May 2026](https://support.apple.com/118431). Operating and storage temperature ranges, and battery life recovering at higher temperatures.
