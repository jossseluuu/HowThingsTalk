---
title: "How does a phone know which way you have turned it, so it can rotate the screen?"
section: "07_AudioAndPeripherals"
language: "en"
status: "published"
order: 6
depth: "intermediate"
summary: "Inside the phone there is an accelerometer: a piece of silicon hanging from microscopic springs between capacitor plates. Gravity shifts it by a tiny distance, and the chip measures that shift along three axes. The system works out which way gravity points relative to the screen, filters out jolts, and only rotates when the angle clearly crosses a threshold and stays steady. Because the accelerometer cannot tell gravity from a push, the phone waits until you stop moving it."
prerequisites:
  - "What a capacitor is and what its capacitance depends on"
  - "What a vector is and how it splits into three axes"
  - "The idea of a filter that smooths a signal"
translation: "../../ES/07_AudioYPerifericos/06-ComoSabeElMovilCuandoGirarLaPantalla.md"
---

# How does a phone know which way you have turned it, so it can rotate the screen?

## Question and framing

You turn your phone sideways to watch a video and, a moment later, the picture rotates. Lay it flat on a table and it does not rotate. Lie on your side in bed and it sometimes rotates when you do not want it to. What does the phone measure to know where the ground is, and how does it decide when to rotate?

This article explains the sensor that detects gravity, what exactly it measures, and the algorithm that turns that measurement into a decision to rotate the screen. It uses Android's open-source code as the example, since it is the only algorithm of this kind published in full.

- **Depth:** intermediate. There are datasheet figures, constants from Android's code and a few simple calculations of our own.
- **Prerequisites:** what a capacitor is, how a vector splits into axes and the idea of smoothing a signal. The article [How does a phone's touchscreen know exactly where you are touching it?](04-HowATouchscreenKnowsWhereYouTouch.md) explains capacitance sensing, and [How does a phone produce such short, precise vibration taps?](05-HowAPhoneVibratesInPreciseTaps.md) covers the mass-spring system.
- **Out of scope:** how to lock or configure rotation, inertial navigation, the compass and positioning, and comparisons between commercial models.

## Short answer

An accelerometer measures, along three axes, how hard microscopic springs hold a silicon mass up against gravity; the system works out from that where the ground is relative to the screen, and only rotates when that angle crosses a threshold with margin and the phone stops moving.

### 60-second summary

The sensor is a MEMS accelerometer: a silicon structure a few millimetres across with a moving mass hanging from springs. Between the mass and some fixed plates there are capacitors. When the mass moves, the capacitance changes and the chip measures it.

At rest, gravity pulls the mass towards the ground. The chip measures how hard the springs push along each of its three axes. Those three numbers are the projection of gravity onto the phone. A little trigonometry turns them into two angles: how far the screen is tilted from vertical, and which edge the ground is towards.

The catch is that the accelerometer cannot tell gravity from any other acceleration. A jolt, hard braking or a bend in a car all look like tilt. So Android's algorithm smooths the signal with a 200 ms filter, discards readings whose magnitude strays more than 4 m/s² from gravity, and waits half a second of calm before rotating.

To avoid flipping back and forth, Android leaves a 45° dead zone between orientations. From portrait, the screen only switches to landscape once the bottom edge has turned more than 67.5°. To go back, it has to drop below 22.5°. And if the screen faces almost straight up, tilted more than 80°, it decides nothing: gravity gives hardly any clue about the rotation.

## Mental model

Picture a plumb line hanging inside a cardboard box. If you tilt the box, the string keeps pointing at the floor and moves closer to one of the walls. By seeing which wall it approaches, you know which side of the box is down.

The plumb line is also fooled the same way as the sensor. If the box rides in a bus that brakes, the plumb swings forward although nobody tilted anything. And if you lay the box flat on a table, the string hangs straight down the middle: it tells you nothing about which way the box is turned on the table.

**Where the analogy breaks.** The plumb line gives you an angle you can see. The accelerometer sees no angle at all: it gives three numbers, the force along each axis, and the angle comes out of a calculation. Its mass also does not swing by centimetres, but by a tiny fraction of the gap of a few microns that separates it from the plates, and what is measured is a change in capacitance. Finally, the plumb hangs because of gravity, but the sensor measures the force of the springs holding the mass. That is why it reads zero in free fall, and 1 g upwards, not downwards, when lying on a table.

## Technical mechanism

### 1. What happens in the system

This is how Android decides to rotate the screen when it uses its own algorithm, the `WindowOrientationListener` class in its open-source code:

1. **Sampling.** The accelerometer delivers a three-axis reading at regular intervals. The guide to Android's debugging tool expects about 60 ms between samples.
2. **Filter.** Each sample is blended with the previous one in a low-pass filter with a 200 ms time constant. This damps vibrations and short knocks.
3. **Magnitude check.** If the filtered vector is below 1 m/s², the phone is in free fall and nothing is decided. If it strays more than 4 m/s² from standard gravity (9.81 m/s²), external acceleration is flagged.
4. **Tilt.** It computes the angle between the vector and the plane of the screen. It is 0° with the screen vertical, +90° facing the ceiling and −90° facing the floor.
5. **Orientation.** If the tilt allows it, it works out which edge gravity points to within the plane of the screen, from 0° to 360°, and picks the nearest of the four possible orientations.
6. **Hysteresis and tolerances.** It checks that the angle is not in the dead zone between orientations and that the tilt is within the range allowed for that orientation.
7. **Waiting.** The prediction must hold for 40 ms. On top of that, half a second must have passed since the last external acceleration, since the phone stopped lying flat and since you let go of the screen, and 300 ms since the last swing.
8. **Proposal.** Only then does the system propose the new rotation. If auto-rotate is on and the app allows it, the screen rotates.

If the manufacturer provides its own "device orientation" sensor, Android uses its verdict instead of steps 2 to 7. The code does not dictate how that sensor computes it.

### 2. What each component does

**The MEMS accelerometer.** The datasheet of Analog Devices' ADXL345 describes it like this: a surface-micromachined polysilicon structure built on a silicon wafer. Polysilicon springs suspend it over the surface. Its deflection is measured with differential capacitors: some plates are fixed and others are attached to the moving mass. Acceleration unbalances the capacitor, and phase-sensitive demodulation gives the size and sign of the signal.

"Differential" means each moving finger sits between two fixed ones. If the mass moves closer to one, it moves away from the other: one capacitance rises and the other falls. Subtracting them doubles the signal and cancels whatever changes equally in both, such as temperature.

**How far the mass moves.** The sensor is a mass-spring system with its own resonant frequency. Well below that frequency, the displacement is the acceleration divided by the square of the angular resonant frequency. The review by Wang *et al.* (2020) gives that model and finger gaps of 2 to 5 µm in published devices. If the structure resonated at 3 kHz, 1 g would move it about 28 nm, roughly 1% of a 2.2 µm gap (illustrative resonance value; our own calculation). The same review shows that sensitivity rises with mass and falls with stiffness and with the square of the gap.

**What it actually measures.** Android defines the accelerometer reading as the device's acceleration minus that of gravity, in m/s². With the phone flat on a table, the z axis reads about +9.81. In free fall, the magnitude gets close to 0. This is what physics says: the springs do not feel gravity, which pulls equally on the mass and the chip. They feel the force they must apply so the mass keeps up with the chip while the table holds it.

**Three axes.** The chip has sensing structures in three perpendicular directions, aligned with the phone: x to the right of the screen, y towards the top and z out of the glass. At rest, each axis measures the projection of gravity onto it. Analog Devices' note AN-1057 puts it simply: the output of one axis is the sine of the angle between that axis and the horizon. It also warns that a single axis loses sensitivity near ±90°, and that combining two or three axes keeps it almost constant.

**The gyroscope.** It measures rotation rate, in rad/s, not the direction of the ground. Analog Dialogue describes the principle in a MEMS gyroscope: a mass vibrates at its resonant frequency. If the chip turns, the Coriolis force, equal to 2·m·Ω·v, pushes the mass at right angles to its vibration. Capacitive fingers measure that push. In the ADXRS gyroscopes it describes, the mass weighs 4 µg, the chip resolves 12 zF (12 × 10⁻²¹ F) and the smallest detectable deflection is 16 fm. It uses two resonators in antiphase: a rotation pushes them in opposite directions and a linear jolt in the same one. Subtracting their outputs keeps the rotation and rejects shocks of up to 1,000 g.

**Sensor fusion.** Android defines "composite" sensors that do not exist as a physical part. The gravity sensor gives the direction of gravity in the phone's axes: it computes it from the accelerometer and the gyroscope if there is one, or from the accelerometer and the compass. Linear acceleration is the accelerometer minus gravity. Apple offers the same in Core Motion: the gravity vector and the user acceleration separately, combining several sensors. The gyroscope tracks fast turns well and the accelerometer corrects the gyroscope's drift over the long run.

**The rotation algorithm.** The Android one described here uses only the accelerometer. It computes tilt as the arcsine of z over the vector's magnitude. It computes orientation from the arctangent of x and y. And it rounds to the nearest multiple of 90°.

### 3. Key parameters

**Constants of Android's algorithm** (`WindowOrientationListener.java`, Android open-source code):

| Parameter | Value | What it does |
|---|---|---|
| Filter time constant | 200 ms | Cut-off at 1/(2π·0.2 s) ≈ 0.8 Hz (formula from the code itself; our own calculation) |
| Free fall | < 1 m/s² | Decides nothing without gravity to measure |
| Acceleration tolerance | ±4 m/s² | Outside 5.81-13.81 m/s², external acceleration is flagged |
| Maximum tilt | 80° | Tilted further, orientation is ignored |
| "Flat" | > 80° for 1 s | The phone is lying on a table |
| Swing | +20° within 300 ms | The phone is being put down or away |
| "Overhead" mode | enters at −40°, exits at −15° | Reading lying on your back: no rotation |
| Dead zone between orientations | 45° | No proposal between 22.5° and 67.5° from portrait |
| Prediction settle time | 40 ms | Quick confirmation after the filter |
| Wait after acceleration, after leaving flat and after touch | 500 ms each | Avoids rotating while you move |
| Wait after swing | 300 ms | Same |

**Tilt tolerance per orientation.** The code ships default values, which each manufacturer can override in its configuration. Normal portrait accepts −25° to 70°. Both landscapes accept −25° to 65°. Upside-down portrait accepts −25° to 60°. Less natural orientations must be closer to vertical so they do not trigger by accident.

**A typical phone sensor.** Bosch Sensortec's BMI270, an inertial unit combining accelerometer and gyroscope, is an example with a public datasheet:

- 16-bit accelerometer with ranges of ±2, ±4, ±8 or ±16 g. At ±2 g, each step is worth about 0.061 mg (our own calculation).
- Accelerometer noise: 0.16 mg/√Hz. Zero-g offset: ±20 mg over its lifetime.
- Gyroscope from ±125 to ±2,000 °/s, with a zero-rate offset of ±0.5 °/s.
- Typical current at 1.8 V: 685 µA with both sensors in normal mode, 420 µA in low-power mode at 25 Hz and 3.5 µA in suspend.
- Package of 2.5 × 3.0 × 0.83 mm.

**How much the zero offset matters.** AN-1057 works out that a 50 mg error on one axis gives about 2.9° of angle error. The BMI270's ±20 mg amount to just over 1° (our own calculation). Against a 45° dead zone, that error is irrelevant for rotating the screen.

### 4. Diagram or flow

```text
 ACCELEROMETER (3 axes)                                ┌─ < 1 m/s²: free fall → nothing
   mass + springs + capacitors        low-pass filter   │
   x, y, z every ~60 ms  ──────────►  τ = 200 ms  ──────┼─ outside 9.81 ± 4: "accelerating"
                                     (≈ 0.8 Hz)         │
                                                        ▼
                      tilt = asin(z / |a|)              |tilt| > 80° → nothing (flat)
                      orientation = angle of (x, y) in the plane of the screen
                                                        │
                                                        ▼
   outside the dead zone? tilt within tolerance?
                                                        │ yes
                                                        ▼
   steady for 40 ms? 500 ms with no acceleration, no "flat" and no touch? 300 ms with no swing?
                                                        │ yes
                                                        ▼
                                          ROTATION PROPOSAL → the screen rotates

 Dead zone seen from portrait (0°), turning the phone to the right:

   0°           22.5°                67.5°            90°
   ├─ portrait ──┼──── dead zone ──────┼─ landscape ────┤
                 └ to return to portrait you must drop below this
                                       └ to switch to landscape you must go past this
```

## Limits, exceptions, and real-world cases

- **Flat on a table, the sensor is blind to rotation.** Gravity falls entirely on the z axis. If you spin the phone on the table, x and y stay close to zero. Android stops deciding above 80° of tilt and keeps the previous orientation.
- **Lying on your side in bed.** Your head is turned 90°, but the phone only sees gravity. If you hold the phone upright relative to your eyes, to the phone it is sideways and it rotates. The algorithm does not know where your eyes are. That is why rotation lock exists. "Overhead" mode only covers reading on your back with the screen facing down.
- **In a car on a bend.** A bend that adds 0.3 g of sideways acceleration tilts the vector by about 17°. Its magnitude only rises to about 10.24 m/s², within the ±4 m/s² tolerance (illustrative example; our own calculation). The magnitude check does not catch it. If the phone was already near the threshold, it may rotate. AN-1057 warns about this: filtering tolerates accelerations that change quickly, but sustained acceleration, such as a vehicle's or centripetal acceleration, gives wrong angles.
- **The gyroscope alone is not enough.** Integrating rotation rate gives the angle turned. But a 0.5 °/s zero offset adds up to 30° in one minute (our own calculation). That is why Android requires online bias calibration and fusion uses the accelerometer as the long-term reference.
- **Each manufacturer can change the rules.** The default tolerances are replaced in the device configuration. If there is a "device orientation" sensor, the algorithm belongs to the manufacturer. Current Android code can also ask a rotation-resolver service for confirmation, with a default maximum wait of 700 ms. Apple does not publish its algorithm: iOS thresholds are unverified.
- **The app has the last word.** An app can fix its orientation. The rotation proposal then exists, but the screen does not rotate.

## Practical consequences

- **The rotation delay is deliberate.** While you move the phone, the sensor sees accelerations and the algorithm waits. Between the filter and the 500 ms waits, a turn made while moving takes around half a second or more to apply (our own estimate from those constants).
- **A timid turn is not enough.** From portrait you must pass 67.5° for Android to switch to landscape. Tilting the phone 45° leaves the screen as it was, on purpose.
- **Touching the screen holds rotation back.** The algorithm does not propose a rotation while you touch the screen or for 500 ms afterwards. That way it does not rotate halfway through a gesture.
- **The same sensor does much more.** The BMI270 has motion, stillness and step detectors on the chip itself. The accelerometer can stay on all the time with a current of a few hundred microamps or less.
- **For designers.** Sensor accuracy is not the bottleneck: a 1° error does not matter against 45° of hysteresis. The hard part is separating gravity from hand movement, and that is solved with time and rules, not with a better sensor.

## Frequently asked questions

### Does the phone use the compass to rotate the screen?

No. The compass, the magnetometer, measures the Earth's magnetic field and is used to find north. To rotate the screen it is enough to know where the ground is, and gravity gives that. Android even defines a "game" rotation vector that combines accelerometer and gyroscope without the compass.

### How do the accelerometer and the gyroscope differ?

The accelerometer measures linear forces, including that of the springs holding the mass up against gravity: it gives an absolute reference for "down", but one that is noisy with any movement. The gyroscope measures rotation rate: it tracks fast turns well, but does not know where the ground is, and its error builds up over time. They are combined because their weaknesses complement each other.

### Why doesn't the phone rotate if I lay it flat and spin it on the table?

Because gravity is perpendicular to the screen and does not change when the phone turns in that plane. The accelerometer reads the same in every position. Android detects it as "flat" and keeps the last orientation.

### Is it the same sensor that counts steps?

Usually, yes. The step counter and the motion detector process the signal of the same accelerometer in a different way. Instead of the average direction of gravity, they look for the repeating pattern each step leaves.

## Sources

- Android Open Source Project. `WindowOrientationListener.java` (auto-rotation algorithm, classes `AccelSensorJudge` and `OrientationSensorJudge`), `frameworks/base` source code, main branch. <https://github.com/aosp-mirror/platform_frameworks_base/blob/main/services/core/java/com/android/server/wm/WindowOrientationListener.java>
- Android Open Source Project. `tools/orientationplot/README.txt` (orientation debugging tool). <https://android.googlesource.com/platform/frameworks/base/+/068bde6/tools/orientationplot/README.txt>
- Android Open Source Project. "Sensor types". <https://source.android.com/devices/sensors/sensor-types>
- Apple. "Getting processed device-motion data", Core Motion documentation. <https://developer.apple.com/documentation/coremotion/getting-processed-device-motion-data>
- Analog Devices. *AN-1057: Using an Accelerometer for Inclination Sensing*. Application note. <https://www.analog.com/en/resources/app-notes/an-1057.html>
- Analog Devices. *ADXL345: 3-Axis, ±2 g/±4 g/±8 g/±16 g Digital Accelerometer*, datasheet ("Theory of Operation"). <https://www.analog.com/media/en/knowledge-bundles/adxl345.md>
- J. Geen and D. Krakauer. "New iMEMS® Angular-Rate-Sensing Gyroscope". *Analog Dialogue*, vol. 37, no. 1, 2003. <https://www.analog.com/en/resources/analog-dialogue/articles/imems-angular-rate-sensing-gyroscope.html>
- Bosch Sensortec. *BMI270: 6-axis smart, low-power Inertial Measurement Unit*, datasheet BST-BMI270-DS000. <https://cdn.sparkfun.com/assets/5/c/0/0/d/bst-bmi270-ds000.pdf> · Product page: <https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/>
- C. Wang, F. Chen, Y. Wang *et al.* "Micromachined Accelerometers with Sub-µg/√Hz Noise Floor: A Review". *Sensors*, vol. 20, no. 14, 4054, 2020. DOI: [10.3390/s20144054](https://doi.org/10.3390/s20144054). <https://pmc.ncbi.nlm.nih.gov/articles/PMC7411979>
