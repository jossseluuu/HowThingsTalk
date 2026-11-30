---
title: "How does a phone's touchscreen know exactly where you are touching it?"
section: "07_AudioAndPeripherals"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "Under a phone's glass there is a grid of transparent electrodes laid out in rows and columns. Each crossing forms a tiny capacitor. The controller drives each row with a signal and measures how much charge reaches each column. A nearby finger diverts part of the electric field into your body, so less charge reaches that crossing. By comparing several neighbouring crossings, the controller works out the point far more finely than the electrode spacing of about 4 mm."
prerequisites:
  - "What a capacitor is: two conductors separated by an insulator that store charge"
  - "What signal-to-noise ratio means (covered in article 00·02)"
translation: "../../ES/07_AudioYPerifericos/04-ComoSabeLaPantallaDondeLaTocas.md"
---

# How does a phone's touchscreen know exactly where you are touching it?

## Question and framing

You rest a finger on glass almost a millimetre thick. You press no button and deform nothing. Even so, the phone knows which keyboard key you hit, though it is only a few millimetres wide. What exactly does it detect, and how does it turn that into a point?

This article explains projected capacitive touch, the kind used in almost every phone today. It covers the electrode grid, what changes when a finger comes close, how that change is measured and how the position is computed. It ends with the cases where it fails: gloves, water, noisy chargers.

- **Depth:** intermediate. There is one simple formula and a few of our own calculations with round numbers.
- **Prerequisites:** knowing what a capacitor is and what signal-to-noise ratio means. The article [What decides how many bits per second a radio signal can carry?](../00_Foundations/02-WhatSetsTheSpeedOfARadioLink.md) explains the second idea. The article [How does a phone microphone turn sound into numbers?](02-HowAPhoneMicrophoneTurnsSoundIntoNumbers.md) also uses a capacitor as a sensor and helps, but it is not essential.
- **Out of scope:** older resistive screens, active styluses with their own electronics, pressure sensing, under-display fingerprint readers and comparisons between commercial models.

## Short answer

The screen is a grid of transparent capacitors. Your finger, electrically connected to your body, steals a fraction of a picofarad from the crossings beneath it, and the controller pins down the exact point by comparing how much each neighbouring crossing has lost.

### 60-second summary

Under the glass there are two layers of transparent tracks made of indium tin oxide (ITO). One layer runs in rows and the other in columns. Where they cross, they form a small capacitor.

The controller drives the rows with an alternating signal of a few volts, at hundreds of kilohertz. On the columns it measures how much charge arrives at each crossing.

When you bring a finger close, part of the electric field that went from row to column ends up on your skin. Your body carries it to ground. Less charge reaches the crossing. The change is tiny: often no more than 0.2 pF.

The finger covers several crossings at once. Each loses more or less depending on how close it is to the centre of the finger. With a weighted average of those losses, the controller computes the position with a resolution far finer than the electrode spacing, which is around 4 mm.

Because every crossing is measured separately, the screen can tell ten fingers apart without mixing them up.

## Mental model

Picture an irrigated field laid out as a grid. Each row has a pipe with sprinklers. Next to each sprinkler sits a bucket, and all the buckets in a column drain into the same channel. The operator opens one pipe at a time and measures how much water reaches each channel. That way he knows how much water each bucket gets.

If you hold your hand over a crossing, you intercept part of the spray. The bucket at that crossing gets less water. The neighbouring buckets, which your hand only grazes, get slightly less. By comparing buckets, the operator knows where your hand is more precisely than the sprinkler spacing.

**Where the analogy breaks.** No substance travels from row to column. What links them is an electric field, and what gets measured is charge. Nor does the finger "block" the field the way a hand blocks water: it attracts the field and diverts it to ground through your body. That is why it matters how well you are coupled to ground. A plastic hand would intercept nothing. A finger not attached to a body would steal far less signal.

## Technical mechanism

### 1. What happens in the system

In each scan, repeated about a hundred times per second, the controller does this:

1. **It drives a row.** It applies an alternating signal to a row electrode (transmitter, TX). Some controllers drive several rows at once with different phases and separate the contributions mathematically afterwards. This gains signal without lengthening the scan.
2. **It measures every column.** Each column electrode (receiver, RX) has its own measurement channel. It integrates the charge that arrives through the crossing with the active row.
3. **It repeats for every row.** At the end it has a map with one number per crossing.
4. **It subtracts the baseline.** It compares each number with the value that crossing had with nothing on it. The baseline is updated slowly to follow temperature and ageing.
5. **It looks for areas with a drop.** A group of neighbouring crossings above a threshold is a possible finger.
6. **It computes the centre of each area.** It uses a weighted average of the drops in the group's crossings.
7. **It tracks each finger over time.** It matches each point with the one from the previous scan and sends the coordinates to the operating system.

### 2. What each component does

**The cover glass.** This is what you touch. In phones it is typically 0.55, 0.75 or 1.1 mm thick. The electric field has to pass through it to reach the finger. The thinner the glass and the higher its dielectric constant, the more signal the controller gets. A plastic such as PMMA would have to be half as thick as glass to perform the same.

**The ITO electrodes.** Indium tin oxide conducts electricity and is almost transparent. It is laid down as chains of diamonds: the diamonds of a row join at their tips and the column diamonds fill the gaps. The diamonds measure 4 to 8 mm. That shape maximises the edge between row and column, which is where the finger can divert the field. At the edges of the screen, fine metal traces carry the signals to the controller.

**The crossing as a capacitor.** The row and the column are separated by an insulator. The charge that passes from one to the other depends on their mutual capacitance. That is why this technique is called mutual capacitance sensing.

**The finger and the body.** This is the heart of the mechanism. The finger does two things at once. On one hand, it acts as a third conductor that could couple the row to the column slightly more. On the other, it opens a path to ground: from the electrode to the finger through the glass, from the finger to the rest of the body and from the body to ground. That path takes away part of the charge that would have reached the column. With a real finger the second effect wins. The net result is that the capacitance measured at the crossing **goes down**.

Microchip's application note AN2934 models this with three capacitors in series: finger-to-electrode (Ct), body (Ch, 100 to 200 pF in an adult) and body-to-ground (Cg). In series, the smallest one dominates. In a small battery-powered device, Cg can drop to about 1 pF.

**The controller.** It is a mixed-signal chip. It generates the row drive, has one measurement channel per column, converts the charge into numbers and runs the firmware that filters noise and computes positions.

### 3. Key parameters

| Parameter | Typical value | Context and source |
|---|---|---|
| Change caused by a finger | often ≤ 0.2 pF | Full signal of a touch. Klein, Cypress, 2013 |
| Target measurement resolution | 2 fF (0.002 pF) | One hundredth of that signal. Klein, 2013 |
| Drive voltage | 2-3 V typical; up to 10 V with a booster | Going from about 2.7 V to 10 V quadruples the signal-to-noise ratio. Klein, 2013 |
| Drive frequency | hundreds of kHz; 350 kHz in one example | Controller limit in the Infineon AN200156 example |
| Electrode spacing | about 4-5 mm; 4.3 mm by default | 4-8 mm diamonds (Barrett and Omote); default value in AN200156 |
| Glass thickness | 0.55 / 0.75 / 1.1 mm | Phones. Barrett and Omote |
| Finger-to-ground coupling | 1-3 pF | Klein, 2013 |
| Target signal-to-noise ratio | ≥ 10 (peak to peak) | Tuning recommendation in AN200156 |
| Interval between scans | 9 ms by default | About 111 Hz, our calculation from the AN200156 value |

Our own calculation gives a sense of the charge involved. With 0.2 pF and 2.5 V, the charge the finger diverts is Q = C × V = 0.2 pF × 2.5 V = 0.5 pC, that is, 500 femtocoulombs. That is on the order of three million electrons per cycle.

Another calculation of ours, with round numbers: a 70 × 150 mm screen with electrodes every 4.3 mm has about 16 columns and about 35 rows. With mutual capacitance that makes 16 × 35 = 560 crossings measured in every scan.

**Computing the position.** Suppose a finger lands across three columns spaced 4.3 mm apart. The measured drops are 40, 100 and 60 units. The centroid, in units of electrode spacing, is:

```text
x = (−1 × 40 + 0 × 100 + 1 × 60) / (40 + 100 + 60) = 20 / 200 = +0.1
```

The finger is 0.1 × 4.3 mm ≈ 0.43 mm to the right of the central column. The example is illustrative. Real controllers use 3 × 3 or 5 × 5 windows of crossings and extra corrections near the edges.

### 4. Diagram or flow

```text
          col 1      col 2      col 3        (RX: measure charge)
            │          │          │
row 1 ──────┼──────────┼──────────┼─────     (TX: driven)
            │          │          │
row 2 ──────┼─────────[X]─────────┼─────     [X] = crossing under the finger:
            │          │          │                 less charge arrives
row 3 ──────┼──────────┼──────────┼─────

Finger near [X]:

  TX (row 2) ──field──► RX (col 2)         no finger: full charge
        │
        └──► finger ──► body ──► ground     with finger: part of the charge
                                             is diverted; RX measures less

Drop map ──► threshold ──► groups ──► centroid ──► tracking ──► (x, y)
```

## Limits, exceptions, and real-world cases

**Self-capacitance and ghost fingers.** There is another technique: measuring each whole electrode against ground, with no crossings. It is called self-capacitance, and here the finger **increases** the measured capacitance. It is more sensitive and only needs rows + columns readings instead of rows × columns. Its problem is that it cannot tell which row goes with which column. Two fingers at (1, 1) and (3, 3) activate rows 1 and 3 and columns 1 and 3. That gives four candidates: the two real ones and two ghosts at (1, 3) and (3, 1). That is why self-capacitance alone cannot deliver full multi-touch. Current controllers combine it with mutual sensing for specific jobs: detecting a finger at low power, rejecting water, working with gloves or detecting a finger hovering above the screen.

**The phone lying on a table.** The path to ground runs through your body, and the phone itself also needs a reference. If you hold the phone, your hand ties it to you. If it lies on a wooden table and you touch it with one finger, the device is almost floating. Using the values in Microchip's example, Ct = 1 pF, Ch = 100 pF and Cg = 100 pF give a series capacitance of 0.98 pF. If Cg drops to 2 pF, the total falls to 0.66 pF: the touch signal shrinks by 33%.

**Noisy chargers.** A cheap charger can inject common-mode noise into the phone. The best stay at 1-3 V; poor ones reach 40 V peak. When you touch the screen, that noise enters through your finger in the same band the controller uses, between 100 and 500 kHz. The symptom is phantom touches or a jumping cursor. Controllers respond with filters and by moving the drive frequency to a quiet part of the spectrum.

**Noise from the display itself.** The touch electrodes sit a few tenths of a millimetre from the display, which handles 10-20 V signals. That noise reaches all columns almost equally at the same moment, so it can be subtracted by comparing columns. The touch scan can also be synchronised with the quiet moments of the display refresh.

**Water.** An isolated drop has no path to ground. Its effect on the crossings is not that of a finger, and it can confuse the mutual measurement. Combining the mutual measurement with self-capacitance data makes it possible to recognise and discard it to a large extent. Under running water or with the screen submerged, the system stops being reliable.

**Gloves.** A thick glove moves the finger away from the glass. The finger-to-electrode capacitor becomes small and, in series, the smallest one dominates. Some controllers have a higher-gain glove mode, tested with thicknesses of 1 and 4 mm. "Touchscreen" gloves have conductive thread in the fingertips.

**It does not measure pressure.** Pressing harder flattens the fingertip a little and increases the contact area, which changes the signal somewhat. But the technique does not measure force.

## Practical consequences

- **Passive styluses need a thick, conductive tip.** They have to imitate a finger: enough area over several crossings and an electrical connection to your hand. A thin plastic tip does nothing.
- **Screen protectors come at a cost.** They add thickness between finger and electrodes. A thin glass protector is barely noticeable. A thick one, or one made of a material with a low dielectric constant, reduces the signal.
- **A phantom touch while charging is usually the charger.** It is common-mode noise entering through your finger, not a faulty screen.
- **Accuracy is better in the centre than at the edges.** At the edge there are no crossings on one side to compute the centroid.
- **For the designer, everything is signal-to-noise ratio.** Thinner glass, higher drive voltage, syncing with the display and choosing the frequency well: every decision gains or loses margin on a signal of tenths of a picofarad.

## Frequently asked questions

### Is this the same as a resistive screen?

No. A resistive screen has two conductive sheets separated by a gap. When you press, they touch and the controller measures where. It needs pressure, works with any object and its top sheet is plastic. A capacitive screen needs no pressure, sits under rigid glass and only responds to conductive objects tied to something with capacitance to ground.

### Why doesn't it work with a fingernail?

A nail is keratin, an insulator. It offers no path to ground. If you touch with the side of it, the finger stays close to the glass and sometimes it does respond.

### How does the screen tell your cheek from your finger during a call?

A very large area of crossings activated at once does not look like a finger. The firmware recognises it as a cheek or as the phone in a pocket and ignores it. On top of that, the phone usually turns the screen off with the proximity sensor during calls.

### If the electrodes are 4 mm apart, how can I hit a smaller key?

Because a finger never activates just one crossing. The shape of the drop across several neighbouring crossings lets the controller interpolate the position with a resolution far finer than the electrode spacing. What limits practical accuracy is rather the size of the finger and how much of the screen it covers.

## Sources

- G. L. Barrett and R. Omote. "Projected Capacitive Touch Screens". *Information Display*, Society for Information Display. Copy distributed by Future Electronics. <https://media.futureelectronics.com/semiconductors/lcd-display-solutions/touch-screens/ProjectedCapacitiveTechnology.pdf>
- Microchip Technology. *AN2934: Capacitive Touch Sensor Design Guide*, section 1.1 "Self-Capacitance Measurement". <https://onlinedocs.microchip.com/oxy/GUID-A8A0085D-58D1-4E41-A07D-B93BFDE11AFE-en-US-4/GUID-057D7429-BF1E-4084-A4BA-296ABD29CE00.html>
- Microchip Technology. *AN2934: Capacitive Touch Sensor Design Guide*, section 2.1 "Mutual Capacitance Measurement". <https://onlinedocs.microchip.com/oxy/GUID-A8A0085D-58D1-4E41-A07D-B93BFDE11AFE-en-US-4/GUID-F186B556-F266-4585-830D-1CCE04045D0E.html>
- Infineon Technologies. *AN200156: CYAT6165X/8165X/8168X touchscreen controller, Tuning best practices*. Document 002-00156, Rev. *J, April 2024. <https://www.mouser.com/pdfDocs/Infineon-AN200156_CYAT6165X_8165X_8168X_touchscreen_controller_tuning_best_practices-ApplicationNotes-v11_00-EN.pdf>
- H. W. Klein. "Noise Immunity of Touchscreen Devices". Cypress Semiconductor, white paper, February 2013. <https://www.eenewseurope.com/download_whitepaper/25442>
- L. Du. "An Overview of Mobile Capacitive Touch Technologies Trends". arXiv:1612.08227, 2016. <https://arxiv.org/abs/1612.08227>
