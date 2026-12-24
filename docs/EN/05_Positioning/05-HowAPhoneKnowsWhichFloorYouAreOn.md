---
title: "How does a phone know which floor of a building you are on?"
section: "05_Positioning"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "Air has weight: going up one floor of about 3 m lowers the pressure by about 36 Pa. A phone's barometer detects changes of a few pascals, so it notices when you go up or down. To know its absolute height it also needs a nearby, recent reference pressure, because the weather and the sensor itself shift the reading by tens of pascals. And turning a height into a floor number requires knowing the building."
prerequisites:
  - "How GPS computes a position (article 05·01)"
  - "How a phone locates itself without GPS (article 05·02)"
translation: "../../ES/05_Geolocalizacion/05-ComoSabeElMovilEnQuePlantaEstas.md"
---

# How does a phone know which floor of a building you are on?

## Question and framing

On a map, your phone places you on the floor plan to within a few metres. But inside a ten-storey building, the horizontal position is not enough. The question is how the phone works out the third coordinate: how high you are and, if possible, which floor you are on.

This article explains the phone's barometer, the physics linking pressure and height, and why an external reference is needed to go from "I went up 6 m" to "you are at 42 m". It also covers what the cellular positioning standard defines and what US emergency-call rules require. It does not cover how indoor maps are drawn or horizontal positioning inside buildings.

It helps to have read how GPS computes a position ([article 05·01](01-HowGPSComputesYourPosition.md)) and how a phone locates itself with WiFi and cell towers ([article 05·02](02-HowYourPhoneFindsItselfWithoutGPS.md)). The depth is intermediate. There is one simple physical relation, explained step by step. Our own arithmetic is marked "calculated".

## Short answer

The phone measures air pressure with a tiny barometer, which drops by about 12 Pa for every metre it climbs, and compares it with a nearby reference pressure to turn it into a height; the floor number comes afterwards, by matching that height against data about the building.

### 60-second summary

Air has weight. The higher you are, the less air sits above you and the lower the pressure. Near sea level, pressure falls by about 12 Pa per metre. A 3 m floor means about 36 Pa.

Phone barometers are 2 × 2 mm chips. One designed for phones, the Bosch BMP390, measures relative changes to ±3 Pa, about ±25 cm. That is enough to notice you went up one floor in the lift.

The problem is the absolute value. Pressure also changes with the weather, over hours. And each sensor has its own offset: the same chip allows ±50 Pa of absolute error, about ±4 m. If the phone only knows its own reading, it cannot tell "I am on floor 8" from "there is a storm today".

The fix is a reference. A nearby station publishes its pressure at a known height. The phone, or a server, subtracts the two and gets the height difference. The 4G and 5G positioning standard already defines how to send that reference to the phone.

Even so, the result is a height in metres, not a floor. Knowing the floor requires knowing the height of the building's ground level and of each storey.

## Mental model

Think of a stack of blankets on a bed. The bottom blanket carries the weight of all the others. The top one carries none. If someone could measure how much weight sits on them, they would know which blanket they are in.

The atmosphere is that stack. Each metre of air is a blanket weighing about 12 Pa near the ground. The barometer measures the weight above it.

The analogy breaks in two places. First, blankets stay the same, but air does not. A low-pressure system is like someone removing blankets from the whole stack at once: your reading drops even if you do not move. That is why you have to compare against someone standing still at a known height. Second, air is compressible. The lower layers are squeezed tighter and weigh more per metre than the upper ones. At 1,000 m altitude, a metre no longer weighs 12 Pa but about 10.9 Pa (calculated).

## Technical mechanism

### 1. What happens in the system

The phone uses pressure in two different ways.

**Relative mode: did I go up or down?** The phone reads the barometer periodically. If pressure drops by 36 Pa in 20 seconds, you almost certainly went up a floor. The weather changes pressure much more slowly, over hours. The accelerometers help tell a lift (a brief acceleration, then stillness) from stairs (steps). This mode needs no external reference, but it only gives changes, not absolute height.

**Absolute mode: how high am I?** This mode follows five steps:

1. **Measurement.** The barometer outputs air pressure in pascals, uncorrected.
2. **Reference.** An external source provides the pressure at a point of known height, nearby and recent. It can be a weather station or a network of fixed sensors.
3. **Difference.** The two pressures are subtracted. Using the relation for the atmosphere, that difference becomes metres of height.
4. **Calibration.** The phone sensor's own offset, which can be tens of pascals, is corrected.
5. **Height and floor.** The result is a height above a reference surface. If the building is known, it is translated into a floor.

The calculation can run on the phone itself or on a network server. The positioning standard allows both.

### 2. What each component does

**The sensor.** It is a MEMS chip: a very thin membrane over a sealed cavity. Air pressure pushes on the membrane and bends it. The chip turns that deflection into an electrical signal and digitises it. The sensor used as the example in this article, the Bosch BMP390, measures 2.0 × 2.0 × 0.75 mm and draws about 3.2 µA on average at one reading per second. It can read up to 200 times per second.

**The physics: pressure and height.** The pressure at a point is the weight of the column of air above it. Climbing a small height Δh lowers the pressure by ρ·g·Δh. Here ρ is the air density and g is gravity. In the 1976 US Standard Atmosphere, at sea level, ρ = 1.225 kg/m³ and g = 9.80665 m/s². That gives about 12.0 Pa per metre, or 1 hPa every 8.3 m (calculated).

For large differences, density is not constant. The standard-atmosphere formula is used instead, which accounts for air getting colder and thinner with height. Android includes a function for this. Its documentation recommends subtracting two heights computed with the same standard pressure, 1013.25 hPa, when only the difference matters.

**Temperature.** Warm air is less dense. For the same pressure difference, the height difference is larger when it is warm. The effect is proportional to absolute temperature. A 10 °C error means a 3.5% error in height (calculated). Over a 3 m floor that is about 10 cm. Over 100 m it is already about 3.5 m. That is why the standard also allows sending the reference temperature.

**The reference.** The 4G and 5G positioning protocol (LPP, 3GPP TS 37.355) defines what the server can send to the phone:

- The reference pressure, in pascals. It is coded as a difference from 101,325 Pa, between −20,000 and +10,000 Pa.
- The temperature at that point, optionally.
- The area where the reference is valid: a rectangle of up to 128 × 128 km, with pressure gradients towards north and east, in Pa/km.
- The validity period, in 15-minute steps.
- The rate at which pressure is changing, in units of 10 Pa per hour.

The last two fields exist because the reference ages. The weather moves it while the phone is using it.

**The phone's report.** The phone sends its uncorrected pressure as a whole number of pascals between 30,000 and 115,000. It can add its uncertainty and confidence level. A later extension also lets it send the adjustment it applies itself. The standard defines three modes: the phone measures and the network computes; the phone computes with network help; or the phone computes on its own.

**Calibration.** This is the least standardised part. The FCC, the US telecoms regulator, records that installed sensors can be calibrated remotely using weather-station data. Each manufacturer's specific methods are not public and could not be verified for this article.

### 3. Key parameters

**How much is one floor.**

| Quantity | Value | Scenario |
|---|---|---|
| Pressure drop per metre | 12.0 Pa | Sea level, standard atmosphere (calculated) |
| Pressure drop per metre | 10.9 Pa | 1,000 m altitude, standard atmosphere (calculated) |
| One 3 m floor | about 36 Pa (0.36 hPa) | Sea level (calculated) |
| 1 hPa is equivalent to | about 8.3 m | Sea level (calculated) |

**What the sensor delivers.** Bosch BMP390 figures, converted to height at sea level (calculated):

| Parameter | Value | Height equivalent |
|---|---|---|
| Relative accuracy | ±3 Pa (700–1100 hPa, 25–40 °C) | ±25 cm |
| Absolute accuracy | ±50 Pa (300–1100 hPa, 0–65 °C) | about ±4.2 m |
| RMS noise | 0.02 Pa (slowest filter) | under 1 cm |
| Temperature drift | ±0.6 Pa/K | about 5 cm per degree |
| 12-month stability | ±16 Pa | about ±1.3 m |
| Shift after soldering | under ±80 Pa | up to about ±6.7 m |

Relative accuracy is enough to tell floors apart. Absolute accuracy is not. And the shift from soldering the chip onto the board alone is worth more than two floors.

**What is measured on real phones.** Two studies with phones from 2013 to 2015 show the scale of the problem:

- Xia and colleagues (2015) compared three phones with a reference barometer. The fixed offsets were +109, +164 and +325 Pa. That is about 9, 14 and 27 m (calculated). With reference barometers in the building, they got the floor right between 88% and 99% of the time, depending on the phone and the site.
- Muralidharan and colleagues (2014) measured an average difference of 120 Pa between two phones of the same model, about 10 m. A phone lying still drifted by the equivalent of 1.4 m in 15 minutes.

**What is required.** In 2019 the FCC set a height requirement for emergency calls from phones indoors:

- Vertical error of ±3 m for 80% of calls, measured relative to the handset.
- In the top 25 market areas by 3 April 2021, and in the top 50 by 3 April 2023, for nationwide carriers.
- The value is delivered as height above the ellipsoid, in metres, not as a floor.

In earlier testing, NextNav's solution achieved 1.8 m for 80% of indoor fixes. Polaris's achieved 2.8 m after recalibrating the sensors.

**Compared with GPS.** The 2020 GPS performance standard observed vertical errors of 5 m or less 95% of the time, under open sky. Inside a building the signal arrives heavily weakened or not at all. That is why indoor height depends mostly on the barometer.

### 4. Diagram or flow

```text
 Reference station (known height)                Phone on floor 8
   pressure p_ref, temperature T_ref                barometer: p_phone
          │                                                │
          ▼                                                ▼
 Positioning server ── LPP ──►           uncompensated pressure (Pa)
   refPressure, refTemperature,              + uncertainty
   validity area, gradients,                        │
   period, rate of change (10 Pa/h)                 ▼
          │                               calibration correction
          └──────────────► subtract: Δp = p_ref − p_phone
                                    │
                                    ▼
                    Δh ≈ Δp / (ρ·g)   ≈ Δp / 12 Pa per metre
                    (full formula if Δh is large)
                                    │
                                    ▼
                 height in metres (what the FCC asks for: ±3 m, 80%)
                                    │
                     building data? (ground elevation, floor heights)
                         │ yes                       │ no
                         ▼                           ▼
                   floor number              height in metres only
```

## Limits, exceptions, and real-world cases

**The weather moves the reference.** Sea-level pressure changes as low- and high-pressure systems pass. A phone lying still can see its reading drift by the equivalent of more than a metre in a quarter of an hour. If the reference is an hour old, that drift goes straight into the computed height. The standard includes the validity period and the rate of change for exactly this reason.

**The building has its own pressure.** In a tall building heated in winter, warm indoor air tends to rise and leak out at the top. This is called the stack effect. It creates pressure differences between inside and outside. A technical digest from the National Research Council of Canada gives an extreme example: a 183 m building with a 55 °C difference between inside and outside. The total difference is about 500 Pa, with about 200 Pa across the entrance (converted from inches of water). Those 200 Pa are worth about 17 m of apparent height (calculated). Muralidharan and colleagues also observed that, in air-conditioned buildings, pressure varied within a single floor. Cases like these mean indoor pressure does not follow the outdoor atmosphere.

**The sensor drifts.** Mounting the chip on the board can already shift it by up to 80 Pa. Over time it drifts further. Without calibration, a phone can read the pressure of two or three floors higher or lower. Calibration needs comparing the sensor against something reliable: a nearby reference at a moment when the phone's height is well known, for example.

**Pockets, wind and hands.** The barometer measures the pressure right at the phone's vent. In the Xia study, accuracy fell from 99.4% with the phone in hand to about 95.5% in a pocket. Wind across the vent or a case covering it can also disturb the reading. That last point is not quantified in the sources consulted.

**There is no shortcut from metres to floors.** In 2019 the FCC concluded that floor identification was not technically feasible at that time. So it requires height in metres and only asks for the floor when the carrier has reliable information. Some buildings have their main entrance on floor 2, mezzanines or 5 m storeys. Without a model of the building, the same height can be two different floors.

**What each operating system does is not public.** How each phone combines barometer, GNSS, WiFi and accelerometers to estimate the floor is not openly documented. It could not be verified for this article.

## Practical consequences

In an emergency call from a tall building, height can spare rescuers a floor-by-floor search. That is why the FCC requires it in the US. The FCC itself notes that nearly all phones on the market appear to have a barometer already.

In a maps app, relative mode is the most robust. Knowing you went down two floors from the entrance requires no reference. If the map knows which floor the entrance is on, it can follow you without knowing your absolute height.

In a sports app, the barometer measures the elevation gain of a climb well. What it cannot give without a reference is the exact altitude of the summit, because the weather changes during the route. Each hectopascal the weather shifts is worth about 8 m of error (calculated).

For whoever designs the phone, the sensor costs little energy: a few microamps. The cost lies in the mechanical design. The chip needs contact with outside air through a vent protected from water and dust. And the manufacturer has to solve calibration, which is what separates a good height from a bad one.

## Frequently asked questions

### Why isn't GPS enough to know the height?

Because GPS is worse vertically than horizontally. All the satellites the phone sees are above the horizon, none below. That geometry leaves height less well resolved. Under open sky, GPS was observed with vertical errors of up to 5 m 95% of the time. Inside a building there is often no usable signal.

### Does the phone know which floor you are on in airplane mode?

It can know you went up or down, because relative mode needs no network. For absolute height it needs a recent reference. Offline, it can only use the last one it received, which loses validity over time.

### Is height above the ellipsoid the same as height above sea level?

No. The ellipsoid is a mathematical surface approximating the shape of the Earth. GPS gives height relative to it. Mean sea level follows gravity. The two surfaces do not coincide, and the gap varies from place to place. The FCC asks for height above the ellipsoid because it is the same reference GNSS uses.

## Sources

- [FCC — Wireless E911 Location Accuracy Requirements, Fifth Report and Order (FCC 19-124), Federal Register, 16 January 2020](https://www.govinfo.gov/content/pkg/FR-2020-01-16/html/2019-28483.htm). ±3 m requirement for 80% of indoor calls; 2021 and 2023 deadlines; height above ellipsoid instead of floor; NextNav (1.8 m) and Polaris (2.8 m after recalibration) results; remote calibration with weather stations; nearly all phones have a barometer.
- [3GPP TS 37.355 — LTE Positioning Protocol (LPP)](https://3gpp.org/dynareport/37355.htm). Clause 6.5.5, sensor-based positioning: uncompensated pressure from 30,000 to 115,000 Pa, uncertainty and adjustment; assistance data with reference pressure relative to 101,325 Pa, temperature, validity area up to 128 × 128 km with gradients, period in 15-minute steps and rate of change in 10 Pa/h.
- [3GPP TS 38.305 V19.3.0 — NG-RAN; Stage 2 functional specification of UE positioning in NG-RAN (2026)](https://www.3gpp.org/ftp/specs/PDF/2026-09/Rel-19/38_series/38305-j30.pdf). Clause 8.4, barometric pressure sensor positioning: reference pressure, reference point and temperature; UE-assisted, UE-based and standalone modes.
- [Bosch Sensortec — BMP390 product page](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp390/). Relative accuracy ±0.03 hPa (±25 cm), absolute ±0.50 hPa, 0.02 Pa noise, temperature coefficient ±0.6 Pa/K, ±0.16 hPa stability over 12 months, solder drift under ±0.8 hPa, 3.2 µA at 1 Hz, 2.0 × 2.0 × 0.75 mm package, up to 200 Hz.
- [NOAA, NASA and USAF — U.S. Standard Atmosphere, 1976 (NOAA-S/T-76-1562)](https://ntrs.nasa.gov/search.jsp?R=19770009539). Standard atmosphere: sea-level pressure, density, temperature and gravity, and the 6.5 K/km lapse rate, used for this article's calculations.
- [Android Developers — SensorManager](https://developer.android.com/reference/android/hardware/SensorManager). getAltitude function and the PRESSURE_STANDARD_ATMOSPHERE constant of 1013.25 hPa; recommendation to subtract two heights to get a difference.
- [H. Xia, X. Wang, Y. Qiao, J. Jian and Y. Chang, "Using Multiple Barometers to Detect the Floor Location of Smart Phones with Built-in Barometric Sensors for Indoor Positioning", Sensors 15(4), 7857–7877 (2015)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4431287/). Offsets of three phones against a reference barometer; floor accuracy by phone, site and carrying mode.
- [K. Muralidharan, A. J. Khan, A. Misra, R. K. Balan and S. Agarwal, "Barometric Phone Sensors – More Hype Than Hope!", ACM HotMobile 2014](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/hotmobile14b.pdf). 1.2 hPa difference between two phones of the same model; 1.4 m drift in 15 minutes with the phone still; pressure varying within a single floor in air-conditioned buildings; need for calibration infrastructure.
- [A. G. Wilson and G. T. Tamura, "Stack Effect and Building Design", Canadian Building Digest CBD-107, National Research Council Canada (1968)](https://web.mit.edu/parmstr/Public/NRCan/CanBldgDigests/cbd107_e.html). Stack effect: example of a 600 ft building with a 100 °F difference, about 2 inches of water in total and about 0.8 across the entrance.
- [GPS Standard Positioning Service (SPS) Performance Standard, 5th edition (2020)](https://www.gps.gov/technical/ps/2020-SPS-performance-standard.pdf). Observed accuracy of 5 m or less vertically 95% of the time (executive summary).
