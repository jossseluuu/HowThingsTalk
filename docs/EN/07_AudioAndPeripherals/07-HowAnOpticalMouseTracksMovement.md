---
title: "How does an optical mouse know how far and which way you moved it?"
section: "07_AudioAndPeripherals"
language: "en"
status: "published"
order: 7
depth: "intermediate"
summary: "Under the mouse is a tiny camera with a few hundred pixels that photographs the desk thousands of times per second, lit from the side by an LED or a laser. A processor inside the same chip compares each image with the previous one and looks for the shift that lines them up best. That shift, added up frame after frame, becomes X and Y counts that the mouse sends to the computer over USB several hundred or thousand times per second."
prerequisites:
  - "What a digital image is: a grid of pixels, each with a brightness number"
  - "That one inch is 25.4 mm"
  - "The idea of sampling something at regular intervals"
translation: "../../ES/07_AudioYPerifericos/07-ComoSabeElRatonOpticoCuantoLoHasMovido.md"
---

# How does an optical mouse know how far and which way you moved it?

## Question and framing

You move the mouse two centimetres to the right and the pointer crosses half the screen. You lift it, put it back in the middle of the mouse pad, and the pointer stays still. Slide it over glass and it stops responding. What exactly does the mouse measure to know how far and in which direction it has moved?

This article explains the optical navigation sensor that mice have used since the late 1990s. It covers how the sensor lights the surface, how it compares successive images, which figures limit it, and how the result reaches the computer. It uses the public datasheets of sensors from Agilent, Avago and PixArt as examples, together with the patents that describe the method.

- **Depth:** intermediate. There are datasheet figures, the idea of correlating images, and a few simple calculations of our own.
- **Prerequisites:** what a digital image is and the idea of sampling. The article [How does a phone know which way you have turned it, so it can rotate the screen?](06-HowAPhoneKnowsWhenToRotateTheScreen.md) helps explain why an acceleration sensor would not work here.
- **Out of scope:** ball mice, the pointer acceleration applied by the operating system, the radio in wireless mice, and comparisons between commercial models.

## Short answer

The mouse carries a camera with very few pixels that photographs the desk thousands of times per second, plus a processor that, in each image, finds how far the texture has slid since the previous one; the sum of those slides is the movement it sends to the computer.

### 60-second summary

Under the mouse, an LED or a laser lights the desk at an almost horizontal angle. That grazing light makes every fibre, pore or bump cast a shadow. A lens images a patch of desk only about a millimetre across onto an image sensor of 18 × 18 or 30 × 30 pixels.

Depending on the model, the chip takes between 1,500 and 12,000 images per second. At that rate, the desk moves only a few pixels from one image to the next. A signal processor inside the same chip overlays the new image on the reference image at several trial positions. It keeps the one that leaves the fewest differences. That position is the displacement.

The chip accumulates those displacements in two counters, X and Y, measured in "counts". Resolution is given in counts per inch (cpi): at 400 cpi, each count is 63.5 µm of travel. A microcontroller reads the counters and sends them to the computer as a USB mouse report. The computer asks for one every 8 ms for a low-speed USB mouse, and as often as every 1 ms for a full-speed one.

The mouse never knows where it is. It only knows how far it has moved since last time. That is why lifting it does not move the pointer, and why smooth glass, with no texture to follow, leaves it blind.

## Mental model

Picture yourself on a train with a hole in the floor. Through the hole you see a coin-sized patch of sleepers and gravel. You close your eyes, open them a moment later and compare what you see with what you remember. If the stone that was in the centre is now a little to the left, you know the train has moved that far. Adding up all those small jumps tells you how far you have travelled, even though you do not know which station you are at.

The comparison only works if you look often. If you wait too long before opening your eyes again, the stone has already left the hole and there is nothing to compare. If the floor were smooth glass, there would be no stone to recognise.

**Where the analogy breaks down.** You recognise a particular stone. The chip recognises nothing: it compares two grids of brightness numbers and computes, for each trial shift, how similar they are. It also does not see texture the way you do. It lights it from the side to turn micron-scale roughness into shadows. Above all, it does not look every few seconds but every 83 µs in the fastest sensors.

## Technical mechanism

### 1. What happens in the system

This is how an optical navigation sensor works, according to the HP and Agilent patents and the datasheets of their sensors:

1. **Illumination.** An LED (red or infrared) or a VCSEL-type laser lights the desk. In LED designs, the light arrives at a grazing angle of about 5° to 20° to the surface.
2. **Imaging.** A lens images the surface onto an array of photodetectors. The lens-to-desk distance is fixed by the mouse base: 2.4 mm in the ADNS-2610, with ±0.2 mm depth of field.
3. **Capture.** The chip integrates light over an exposure time it adjusts by itself and digitises each pixel. Each complete image is a "frame".
4. **Comparison.** The processor shifts the new frame against a reference frame at several trial positions. At each one it computes a measure of similarity between the overlapping areas.
5. **Decision.** The position with the best similarity is that frame's displacement. The shape of the "bowl" of similarity values around the best one allows refinement below one pixel.
6. **Accumulation.** The displacement, converted into counts, is added to two registers: Delta_X and Delta_Y. Reading them resets them to zero.
7. **Reporting.** A microcontroller reads the registers over a serial bus and packs them into a USB, PS/2 or radio report. The computer collects that report at fixed intervals.

### 2. What each component does

**The light source.** Grazing light is the key to LED designs. Patent US 6,433,780 ("Seeing eye mouse", Agilent) explains that light arriving at 5° to 20° creates highlights and shadows from the surface's micro-texture. It cites features between 5 and 500 µm: paper fibres, the weave of a mouse pad or the pores of wood. The ADNS-2610 uses a red 639 nm LED. Laser sensors such as the ADNS-9800 use an infrared VCSEL at 832 to 865 nm, invisible to the eye and Class 1 for eye safety. The datasheet of the ADNS-7530, another laser sensor in the same family, sets the Class 1 limit at 716 µW of emitted power.

**Laser speckle.** Coherent laser light bouncing off a rough surface forms a random intensity distribution called speckle. Patent US 7,737,948 (Silicon Light Machines) describes it as a pattern of bright and dark spots that shifts when the device moves. That pattern is one more texture to follow, on top of the shadows.

**The pixel array.** It is a very low-resolution image sensor. The ADNS-2610 has 324 pixels (18 × 18) and the ADNS-9800 has 900. The Agilent patent mentions 16 × 16 to 24 × 24 detectors, 45 µm square on a 60 µm grid, with 6 to 8 bits per pixel. Few pixels means little data to compare: that is what makes thousands of frames per second possible at low power.

**The digital signal processor (DSP).** It sits on the same chip. For each trial position, it sums the squared brightness differences between overlapping pixels. The smaller the sum, the closer the match. In the simplest version it tries nine positions: no shift and one pixel in each of the eight neighbouring directions. A variant tries 25, up to two pixels in each direction.

**Prediction.** The same patent describes a trick to go faster. The chip shifts the reference in advance by the last measured movement. If the mouse moves at a steady speed, the next frame lands close to the "no shift" position of the search. That way the small nine-position search is enough even when the mouse moves several pixels per frame.

**A reference that is not replaced every frame.** The reference frame is not swapped at every step. It is kept as long as it overlaps the new one enough: in a 16 × 16 array, up to about three to five pixels of displacement, according to the patent. Comparing several frames against the same reference stops the small rounding errors of each step from adding up.

**Surface quality.** The chip reports how many usable features it sees in a register called SQUAL. In the ADNS-2610, the number of features is SQUAL × 2. With nothing under the sensor, the value is "nearly equal to zero". If the similarity bowl comes out flat, with no clear minimum, the patent says the mouse is in the air or the surface has no features. The chip then stops reporting motion.

**The microcontroller and USB.** The sensor does not speak USB. A microcontroller reads Delta_X and Delta_Y over a four-wire serial port and turns them into a mouse report. The USB HID specification defines a minimal "boot" format: one byte for the buttons, then one byte each for the relative X and Y displacement, from −127 to +127. A mouse may declare wider fields in its descriptor. The computer requests the report over an interrupt pipe at a fixed interval.

### 3. Key parameters

**Three example sensors** (public datasheets):

| Parameter | ADNS-2610 (LED) | ADNS-7530 (laser) | ADNS-9800 (laser) |
|---|---|---|---|
| Light source | red LED, 639 nm | VCSEL, 832-865 nm | VCSEL, 832-865 nm |
| Pixels per frame | 324 (18 × 18) | 676 (26 × 26, inferred from the datasheet) | 900 |
| Frames per second | 1,500 | not given as a single figure | up to 12,000 |
| Resolution | 400 cpi | 400 to 2,000 cpi | 200 to 8,200 cpi, in steps of about 200 |
| Maximum speed | 12 in/s (30 cm/s) | 30 in/s (76 cm/s) | 150 in/s (3.81 m/s) |
| Maximum acceleration | 0.25 g | 8 g | 30 g |
| Motion registers | 8 bits | 12 bits | 16 bits |
| Lift detection | ±0.2 mm depth of field | exposure threshold | 1 to 5 mm |

**How far the desk moves between frames.** At its maximum speed, the ADNS-2610 sees the desk move 0.2 mm per frame: 12 inches divided by 1,500 frames. At 400 cpi that is about 3 counts. The ADNS-9800 reaches about 0.32 mm per frame at 150 in/s and 12,000 frames per second (our own calculations). More frames per second allow faster movement without the texture leaving the field of view.

**What a count means.** At 400 cpi, one count is 63.5 µm. At 8,200 cpi it is about 3.1 µm (our own calculation: 25.4 mm divided by the cpi). The sensor does not have 3 µm pixels on the desk. That resolution comes from sub-pixel interpolation. The datasheets do not give the real error of each count.

**How often the computer asks for data.** The interval is set by the mouse descriptor and the bus speed. According to the Windows documentation, a low-speed USB mouse is polled every 8 ms (125 times per second). A full-speed one can request 1 ms (1,000 times per second). At high speed the minimum is one 125 µs microframe.

**Whether it fits in a report.** A mouse at 1,600 cpi moving at 1 m/s generates about 63,000 counts per second (our own calculation). With a report every 1 ms, that is 63 counts: it fits in a signed byte. With one every 8 ms, it is about 504, which does not fit the ±127 boot format. That is why sensors accumulate in 16-bit registers and fast mice declare wider fields.

**Power and rest modes.** The ADNS-2610 draws about 15 mA at 5 V while moving and goes to sleep after one second without motion. The ADNS-9800 has three rest modes that take a frame every 20, 100 and 500 ms. At rest, the sensor still glances at the desk now and then, only to know whether it should wake up.

### 4. Diagram or flow

```text
          LED or laser                 lens             18×18 to 30×30 px array
   grazing light (5°-20°) ──► desk ──► (2.4 mm) ──► frame n, every 83 µs to 667 µs
                               ▲
                   shadows of 5 to 500 µm roughness

   Nine-position search (trial shift of the new frame):

        ┌─────┬─────┬─────┐
        │ ↖   │  ↑  │  ↗  │       for each cell:
        ├─────┼─────┼─────┤         S = Σ (reference − new)²  over the overlap
        │  ←  │  ·  │  →  │       the cell with the smallest S wins
        ├─────┼─────┼─────┤       the shape of the surrounding bowl → fraction of a pixel
        │ ↙   │  ↓  │  ↘  │       flat bowl → "airborne" or no texture → no report
        └─────┴─────┴─────┘
             (centred on the prediction: the last measured movement)

   displacement ──► Delta_X, Delta_Y (accumulate) ──► microcontroller
                                                             │ reads and resets
                                                             ▼
                         HID report: [buttons][ΔX][ΔY]  ──► computer
                                                every 8 ms (low speed)
                                                or every 1 ms (full speed)
```

## Limits, exceptions, and real-world cases

- **Glass and mirrors.** Clear glass has no texture in the plane the lens focuses on. A mirror sends grazing light off to the opposite side, not into the lens. In both cases surface quality drops and the chip stops reporting. Patent US 5,644,139 proposes, for glossy surfaces, incoherent light arriving perpendicular to the surface. How much each commercial design improves on glass is not verified against primary sources.
- **Too fast.** If the desk moves further between two frames than the search covers, the similarity no longer has a clear minimum. The sensor loses track and the pointer stops or jumps. That is why datasheets give a maximum speed. A 12 in/s sensor is easy to exceed with a sharp flick. A 150 in/s one is almost impossible to exceed by hand.
- **Sudden acceleration.** Prediction assumes motion changes little between frames. A very abrupt start throws it off. The datasheets reflect this in the acceleration limit: 0.25 g for the ADNS-2610 and 30 g for the ADNS-9800.
- **Lifting the mouse.** As it rises, the image goes out of focus and the texture blurs. The ADNS-2610 only focuses well within ±0.2 mm. More recent sensors detect lift above a height of 1 to 5 mm and stop reporting. While the mouse is half-lifted, the pointer can jitter.
- **Repeating textures.** If the surface repeats the same pattern with a period equal to a trial shift, two positions match equally well. This follows from the comparison method. No manufacturer figures say when it happens (unverified).
- **Error accumulates.** The mouse only measures differences. Any small error in each frame adds up and is never corrected, because there is no absolute reference. For a pointer it does not matter: your eye and hand correct it all the time.
- **The first movement after rest.** In the ADNS-9800's deepest rest mode, the chip looks at the desk every 500 ms. The first movement can take up to that long to be detected (our own estimate from the datasheet).

## Practical consequences

- **A mouse pad helps through its texture, not its colour.** What the sensor needs are features that cast shadows or speckle under its light. A surface with a fine, even texture gives a high and stable surface quality.
- **More cpi is not more precision.** Cpi says how many counts the mouse sends per inch. It does not say how wrong each one is. Raising it makes the same gesture move the pointer further.
- **Polling rate shows up as delay.** With a report every 8 ms, a movement can wait up to 8 ms before leaving for the computer. With one every 1 ms, up to 1 ms (our own calculation from the periods). For an office pointer the difference is barely noticeable. In a fast game it can matter.
- **Lifting the mouse to reposition it works by design.** With no texture in focus, the chip reports no movement. The pointer stays still and you can put the mouse down wherever you like.
- **Wireless mice live on rest modes.** A sensor taking thousands of images per second draws tens of milliamps. Sleeping after one still second and checking the desk only every few tenths of a second is what stretches battery life.
- **For designers.** The frame rate is the parameter that rules. It sets the maximum speed, the power draw and how much work the processor has. The cpi resolution is almost a scaling setting.

## Frequently asked questions

### Are DPI and CPI the same thing?

For mice they are used as synonyms. The correct term is cpi, counts per inch, because a mouse neither prints nor displays dots: it sends displacement counts. Sensor datasheets use cpi.

### What is the difference between an LED optical mouse and a laser mouse?

Both use the same method: photograph the surface and compare frames. The light changes. The LED creates shadows with grazing light. The laser, being coherent, also creates speckle that serves as texture too. The laser sensors in the datasheets cited are faster, but what sets the maximum speed is mainly the frame rate, not the type of light.

### Could a mouse measure its movement with an accelerometer, like a phone?

Not with the precision needed. An accelerometer measures acceleration, and getting to distance means integrating twice. Any small zero error then grows with the square of time. The article [How does a phone know which way you have turned it, so it can rotate the screen?](06-HowAPhoneKnowsWhenToRotateTheScreen.md) explains this problem for the gyroscope. An optical mouse measures distance directly against the desk.

### Does a laptop touchpad work the same way?

No. A touchpad does not look at any surface: it measures the finger's position with a grid of capacitive electrodes, just like a touchscreen. This is explained in [How does a phone's touchscreen know exactly where you are touching it?](04-HowATouchscreenKnowsWhereYouTouch.md).

## Sources

- G. B. Gordon, D. L. Knee, R. Badyal and J. T. Hartlove (Agilent Technologies). *Seeing eye mouse for a computer system*. US Patent 6,433,780 B1, granted 13 August 2002. <https://uspto.report/patent/grant/6433780>
- R. R. Allen, D. Beard, M. T. Smith and B. J. Tullis. *Navigation technique for detecting movement of navigation sensors relative to an object*. US Patent 5,644,139, granted 1 July 1997. <https://patents.google.com/patent/US5644139>
- B. A. Spurlock, J. I. Trisnadi, S. Sanders and C. B. Carlisle (Silicon Light Machines / Cypress Semiconductor). *Speckle navigation system*. US Patent 7,737,948 B2, granted 15 June 2010. <https://patents.google.com/patent/US7737948>
- Agilent Technologies / Avago. *ADNS-2610 Optical Mouse Sensor*, datasheet. <https://fab.cba.mit.edu/classes/863.09/people/labrune/files/camera/ADNS2610.pdf>
- Avago Technologies. *ADNS-7530 Integrated Molded Lead-Frame DIP Sensor*, datasheet. <https://www.mouser.com/datasheet/2/678/avagotechnologies_datasheet-15-1217178.pdf>
- Avago Technologies / PixArt Imaging. *ADNS-9800 Laser Gaming Sensor*, datasheet. <https://datasheets.ibselectronics.com/ADNS-9800-Avago-datasheet-10666463.pdf>
- USB Implementers Forum. *Device Class Definition for Human Interface Devices (HID)*, version 1.11 (Appendix B, "Boot Interface Descriptors"). <https://usb.org/node/1826> · PDF copy: <https://cscott.net/usb_dev/data/devclass/hid1_1.pdf>
- Microsoft. "USB_ENDPOINT_DESCRIPTOR structure (usbspec.h)", Windows driver documentation (polling periods by speed). <https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/usbspec/ns-usbspec-_usb_endpoint_descriptor>
