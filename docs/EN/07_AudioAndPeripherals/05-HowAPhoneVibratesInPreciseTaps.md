---
title: "How does a phone produce such short, precise vibration taps?"
section: "07_AudioAndPeripherals"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "Modern phones do not vibrate with a spinning motor but with a spring-mounted mass that a coil pushes back and forth. That system only vibrates strongly in a narrow band around its resonant frequency, close to 150-250 Hz. The chip driving it listens to the voltage the moving mass itself generates, so it can track that resonance cycle by cycle, kick it into motion with extra voltage and stop it by driving in antiphase. That lets a tap last about 20 ms instead of hundreds."
prerequisites:
  - "What the frequency and period of an oscillation are"
  - "What the resonance of a mass-spring system is"
  - "That a current inside a magnetic field produces a force"
translation: "../../ES/07_AudioYPerifericos/05-ComoVibraElMovilConToquesPrecisos.md"
---

# How does a phone produce such short, precise vibration taps?

## Question and framing

Older phones vibrated with a long, mushy buzz. Current ones give crisp taps when you press a virtual key, hit the end of a list or turn a selection wheel. What is inside that allows such a short, clean hit?

This article explains how a phone's vibration actuator works and how its chip controls it. It covers the two main motor types, why one of them has to run right at its resonance, and what the controller does to start and stop it within a few milliseconds.

- **Depth:** intermediate. There are datasheet figures and a few simple calculations of our own, with no differential equations.
- **Prerequisites:** frequency and period, the idea of resonance, and the fact that a current in a magnetic field produces a force. The article [Why does a phone speaker produce so little bass?](03-WhyPhoneSpeakersHaveLittleBass.md) explains the mass-spring system of a speaker, which is almost the same.
- **Out of scope:** haptic effect design from a user-experience point of view, each operating system's programming interfaces, actuators in consoles and game controllers, and comparisons between commercial models.

## Short answer

A linear actuator is a spring-mounted mass that only vibrates strongly at its resonance, and the chip driving it reads the voltage the moving mass generates to hold it at that frequency, give it an extra push at start-up and brake it by pushing in antiphase.

### 60-second summary

There are two common ways to make a phone vibrate. The old one is a DC motor with an off-centre weight on its shaft (ERM). The current one is a linear resonant actuator (LRA): a spring-mounted mass that a coil pushes back and forth.

The LRA is more efficient, but it comes with a condition. It only vibrates strongly in a band a few hertz wide around its resonance, which usually sits between 150 and 250 Hz. Texas Instruments says it must be driven within about ±2 Hz. Outside that band, acceleration drops quickly.

The resonance also moves. It changes with temperature, ageing, mounting, and even with whether the phone is in your hand or on a table.

So the driver chip closes a loop. The moving mass induces a voltage in the coil, the back-EMF. The chip measures it every cycle, works out the real frequency and follows it. With that same measurement it applies a brief overdrive to start and an antiphase signal to brake.

Without braking, the actuator would keep vibrating for hundreds of milliseconds. With braking, it stops in about 20 ms. That is the difference between a buzz and a tap.

## Mental model

Think of a child on a swing. If you always push at the right moment, at the end of each swing, the swing goes high with little effort. If you push out of time, it barely moves.

Getting it going takes several pushes. So does stopping it: let go and it keeps swinging for a good while. To stop it fast you have to push against the motion, and stop pushing exactly when it comes to rest. If you keep pushing, you start it swinging the other way.

The LRA is that swing, but it oscillates about 175 times per second. The driver chip is the one pushing. To push at the right moment, it needs to know where the mass is and where it is heading on every cycle.

**Where the analogy breaks down.** Whoever pushes a swing can see it. The chip has no position sensor: it infers the motion from the voltage the mass itself induces in the coil. And to "see" it, the chip has to stop pushing for a moment on every cycle, because while it applies voltage it cannot measure the voltage the actuator generates. Also, a swing's frequency depends only on the length of the rope, while an LRA's shifts by several hertz with temperature or with how hard you grip it.

## Technical mechanism

### 1. What happens in the system

A haptic tap follows this sequence:

1. **The operating system requests an effect.** It can be a waveform stored in the chip or an amplitude signal sent in real time.
2. **The controller estimates the resonant period.** It starts from an initial value, for example 2.5 ms for half a period of a 200 Hz LRA (TI, DRV2605L).
3. **Start-up with overdrive.** For a few cycles it applies a voltage higher than the rated one so the amplitude builds up sooner.
4. **Steady state.** It holds the requested amplitude and corrects the drive frequency cycle by cycle using the back-EMF.
5. **Braking.** When the effect ends, it drives the actuator 180° out of phase to drain its energy. It stops when the back-EMF shows the mass is barely moving.

### 2. What each component does

**The eccentric rotating mass motor (ERM).** It is a DC motor with an off-centre weight on its shaft. As it spins, the centripetal force displaces the motor and you feel it as vibration (TI, SLOA194). The vibration frequency is the rotation speed: a motor at 12,000 rpm would vibrate at 200 Hz (illustrative example, our own calculation). It runs on DC, from 1 to 5 V, and the voltage changes both frequency and amplitude together (TI, SSZB151). You cannot ask it for "stronger" without also asking for "higher-pitched". It takes about 50 ms to respond (SLOA194).

**The linear resonant actuator (LRA).** It is a mass-spring system. A coil and a magnet interact, and a spring-mounted mass moves back and forth in a straight line (SLOA194). It is driven with AC, around 2 V rms (SSZB151). Its resonant frequency is set by the mass and the spring stiffness, just as in a speaker. It responds in about 30 ms and delivers around 1 to 2 g of acceleration (SLOA194).

**Resonance, virtue and problem.** The LRA has a "high-Q" frequency response (TI, SLOA207): it loses little energy on each oscillation. That makes it efficient at resonance. It also has two costs:

- **Narrow band.** SLOA194 says it must be driven within ±2 Hz of its resonance. Its figure shows 25% less acceleration for a 2.5 Hz drift. SLOA207 says the response drops quickly 3-5 Hz away. At 175 Hz, ±2 Hz is just over 1% (our own calculation).
- **Inertia.** Something that is slow to lose energy is also slow to build it up and let it go. Without active braking, an actuator keeps vibrating for "hundreds of milliseconds" until its own friction stops it (SLOA207).

**Back-EMF.** When the magnet-carrying mass moves relative to the coil, it induces a voltage in it. Its shape follows the velocity of the mass: the DRV2605L datasheet speaks of "the back-EMF (and thus motor velocity)". That voltage is the free sensor the controller uses. It crosses zero twice per cycle, when the mass stops at each end of its travel.

**The haptic driver.** It is a small chip between the processor and the actuator. Texas Instruments' DRV2605L is a well-documented example:

- It runs from 2 to 5.2 V, straight off the battery.
- Its output is differential (OUT+ and OUT−) and switched by pulse-width modulation at about 20.5 kHz. The mass cannot follow that frequency: it only responds to the envelope it forms.
- Its auto-resonance engine tracks the LRA frequency in real time and locks on after half a cycle, with no prior calibration. The recommended LRA range is 125 to 300 Hz; the DRV2625, from the same family, tracks from 45 to 300 Hz (TI, SLOA188).
- To measure, on every cycle it briefly stops driving, waits for the coil current to dissipate and for a blanking time to pass, and then samples the back-EMF to locate its zero crossing.
- If the actuator gives no valid signal, it switches by itself to open loop at a fixed frequency.
- It carries libraries of stored effects: 123 waveforms designed by Immersion (SSZB151).

**Automatic overdrive and braking.** In closed loop, the chip decides how hard to push at start-up and how hard to brake at the end based on what it reads (DRV2605L):

- Start-up uses higher loop gain during transients. Overdrive has a configurable ceiling (OD_CLAMP) so as not to damage the actuator.
- Braking an LRA means driving it 180° out of phase (SLOA207). A configurable factor sets how much harder it brakes than it drives.
- Near the end of braking, the chip lowers the gain so it does not overshoot. If it kept pushing against the mass after it had stopped, it would set it vibrating the other way.
- Braking an ERM requires reversing the motor's polarity, which needs a differential output or an H-bridge (SLOA207).

### 3. Key parameters

**Resonant frequency.** Android says some LRAs resonate between 200 and 300 Hz and others near 150 Hz, which feels softer and fuller (Android Developers). TI's notes use examples at 175 Hz (SLOA194) and 230 Hz (SLOA188). One cycle lasts 5.7 ms at 175 Hz and 4.3 ms at 230 Hz (our own calculation).

**Length of a tap.** According to Android's guide, a clear click signal typically lasts 10 to 20 ms. At 175 Hz, 20 ms is 3.5 cycles (our own calculation). There is no time for the actuator to reach steady state on its own or to stop on its own: it has to be pushed and braked actively.

**Measured start and brake times** with the DRV2605L at a 3.6 V battery (SLOA207, Table 4-1):

| Actuator | Start | Brake | Maximum acceleration |
|---|---|---|---|
| ERM (NRS2571i) | 47 ms | 37 ms | 0.75 g |
| LRA (AAC1030) | 43 ms | 17 ms | 1.25 g |
| LRA (SEMCO0832) | 93 ms | 24 ms | 1.75 g |
| Brushless motor (BLDC) | 400 ms | 350 ms | 0.95 g |

**Effect of braking.** In SLOA188's test, braking stopped the LRA 75 ms sooner than without it. The brake pulse lasted 4.5 resonant cycles: about 20 ms at 230 Hz (our own calculation).

**Effect of tracking the resonance.** Two TI measurements:

| Test | Without auto-resonance | With auto-resonance |
|---|---|---|
| One LRA, SLOA194 (Table 4-1) | 1.00 g at 185 Hz · 51.8 mA/g | 1.64 g at 175 Hz · 28.4 mA/g |
| Average of 21 LRAs, SLOA188 | 2.2 g rms · 148.0 mW | 3.2 g rms · 117.4 mW |

In SLOA188's average, acceleration rises by 51.8% and power falls by 20.6%.

**Consumption compared with an ERM.** In a mixed scenario of calls, email, messaging and browsing on a 1200 mAh battery, TI attributes 5% of consumption to vibration with an ERM and 2.5% with an LRA (SSZB151). These are figures from the chip maker, without details of the test.

**The skin as a receiver.** In the frequency range of these actuators, vibration is detected mainly by Pacinian corpuscles. Makous *et al.* (1995) place their range between 65 and 400 Hz, with peak sensitivity around 250 Hz. Morioka *et al.* (2008) confirm that this channel sets the fingertip threshold at 63, 125 and 250 Hz. LRA resonances fall right in that zone.

### 4. Diagram or flow

```text
 PROCESSOR ── effect (waveform or real-time amplitude) ──►
 ┌──────────── HAPTIC DRIVER (2-5.2 V, PWM ≈ 20.5 kHz) ───────────────────┐
 │                                                                        │
 │   drive ──► OUT+ / OUT− ───────────────────┐                           │
 │       ▲                                    ▼                           │
 │       │                      ┌──── LRA ─────────────────────┐          │
 │       │                      │ coil + magnet                │          │
 │       │                      │ spring-mounted mass ◄──► ±   │          │
 │       │                      │ resonance f₀ ≈ 150-250 Hz    │          │
 │       │                      └─────────────┬────────────────┘          │
 │       │      brief pause every cycle       │ back-EMF                   │
 │       │      (dissipation + blanking)      ▼ (∝ velocity of the mass)  │
 │   AUTO-RESONANCE ◄── zero crossing ── SAMPLING                         │
 │   adjusts period cycle by cycle                                        │
 └────────────────────────────────────────────────────────────────────────┘

 Amplitude of the mass during a tap:

        overdrive        steady       brake (180°)
        ┌──────────┐┌──────────────┐┌──────────┐
   ~0 ──┘ /\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\/\  └── ~0      ≈ 10-20 ms (click)
          builds fast                 decays fast
   without braking: the mass would keep oscillating for hundreds of ms
```

## Limits, exceptions, and real-world cases

- **The resonance drifts.** SLOA194 cites manufacturing tolerance, ageing, temperature, mechanical mounting, device position and whether it is gripped or lying on a table. SLOA207 adds that many LRAs shift "several hertz" at maximum voltage. A fixed factory value is not enough.
- **Measuring means going quiet.** The chip can only read the back-EMF when it stops driving. That pause takes a little energy away on every cycle. With very weak effects, the signal can be too small: the chip then falls back to open loop and loses tracking (DRV2605L).
- **Effect libraries are generic.** A waveform designed for one actuator does not give the same result on another with a different resonance. Android recommends knowing the frequency response of the specific actuator: its curve of maximum acceleration versus frequency.
- **Abrupt changes cause overshoot.** Android's guide shows that a step in amplitude causes a rebound. When the input drops to zero, the LRA keeps oscillating for at least 50 ms in its example. Smooth ramps reduce both effects.
- **The ERM has not disappeared.** It is still found in cheap devices and some controllers. Its long buzz comes from the rotor's inertia: it takes about 50 ms to start and almost 40 ms to brake even with active braking (SLOA207).
- **Piezoelectric actuators are another family.** They deform when voltage is applied and respond in about 0.5 ms. In exchange, they need high voltages: the DRV2667 reaches 200 V peak-to-peak (SLOA194). They are uncommon in phones.

## Practical consequences

- **That is why the virtual keyboard "clicks".** A 10-20 ms tap is only possible if the chip actively starts and brakes the mass. With an ERM, the same effect would be a short, smeared buzz.
- **Vibration can feel different on a table than in your hand.** The resonance changes with how the phone is held. If the controller tracks it well, the force holds. If not, it drops.
- **Vibrating costs battery, but not much.** TI's figures put vibration at 2.5-5% of consumption in mixed use. Tracking the resonance helps most: up to 20% less power for the same job (SLOA188).
- **For designers.** The actuator, its mounting and the driver are one system. How it is fixed changes its resonance. Choosing a resonance around 200-250 Hz takes advantage of the skin's most sensitive zone. And effects should be designed for the real actuator, not a generic one.

## Frequently asked questions

### Is the vibration motor the same thing as a speaker?

They are very similar. Both are a mass-spring system moved by a coil in a magnetic field. The difference is the goal. A speaker wants a flat response over many frequencies to move air. An LRA wants to move a mass with maximum force at a single frequency, its resonance, to move the whole phone.

### Does more voltage make an LRA vibrate at a lower pitch?

No. In an ERM it does, because voltage changes the motor's speed. In an LRA, the frequency is imposed by the mechanical resonance and the driver follows it. Voltage mainly changes the amplitude. That is why an LRA makes it easy to modulate the force (SSZB151).

### Why not just set the frequency at the factory?

Because the resonance moves by several hertz with temperature, ageing, mounting and how the phone is gripped (SLOA194, SLOA207). With a useful band of about ±2 Hz, a 2.5 Hz error already costs around 25% of the acceleration.

### Does the chip know where the mass is?

Not exactly. It has no position sensor. What it measures is the voltage induced in the coil, which follows the velocity of the mass. From its zero crossings it knows when the mass changes direction. That is enough to push at the right moment and to know when to stop braking.

## Sources

- Texas Instruments. *DRV2605L 2- to 5.2-V Haptic Driver for LRA and ERM With Effect Library and Smart-Loop Architecture* (SLOS854D), datasheet, March 2018 revision. <https://ti.com/lit/gpn/drv2605l>
- Texas Instruments. *SLOA194A: Haptic Energy Consumption*. Application note, May 2014, revised January 2022. <https://ti.com/lit/SLOA194>
- Texas Instruments. *SLOA207A: Haptic Implementation Considerations for Mobile and Wearable Devices*. Application note, November 2014, revised November 2021. <https://ti.com/lit/pdf/sloa207>
- Texas Instruments. *SLOA188A: Benefits of Auto-Resonance Tracking*. Application note, October 2013, revised November 2021. <https://ti.com/lit/SLOA188>
- Texas Instruments. *SSZB151: Haptics: Solutions for ERM and LRA Actuators*. Technical brochure, 2013. <https://ti.com/lit/pdf/sszb151>
- Android Developers. "Analyze vibration waveforms" (haptic actuators). <https://developer.android.com/develop/ui/views/haptics/actuators>
- J. C. Makous, R. M. Friedman and C. J. Vierck Jr. "A critical band filter in touch". *Journal of Neuroscience*, vol. 15, no. 4, pp. 2808-2818, 1995. DOI: [10.1523/JNEUROSCI.15-04-02808.1995](https://doi.org/10.1523/JNEUROSCI.15-04-02808.1995). <https://pmc.ncbi.nlm.nih.gov/articles/PMC6577777>
- M. Morioka, D. J. Whitehouse and M. J. Griffin. "Vibrotactile thresholds at the fingertip, volar forearm, large toe and heel". *Somatosensory & Motor Research*, vol. 25, no. 2, pp. 101-112, 2008. <https://eprints.soton.ac.uk/58637/1/14594_DJW_MM_MJG_2008_Vibrotactile_thresholds_at_finger_forearm_toe_and_heel.pdf>
