---
title: "How does a receiver fix bits that arrive wrong without asking for them again?"
section: "00_Foundations"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "The sender adds redundancy bits computed from the data. Those bits force valid words to differ from one another in several places. If noise flips a few bits, the receiver looks for the nearest valid word and undoes the error. 5G, WiFi, QR codes and flash memory all use this idea, with codes much larger than Hamming's classic example."
prerequisites:
  - "What a bit is, and the XOR operation (addition without carry)"
  - "Signal-to-noise ratio and the Shannon limit (article 00·02)"
translation: "../../ES/00_Fundamentos/04-ComoCorrigeElReceptorLosBitsQueLleganMal.md"
---

# How does a receiver fix bits that arrive wrong without asking for them again?

## Question and framing

No radio link is perfect. Thermal noise and signal fades flip some bits along the way: a 0 arrives as a 1, or the other way round. Even so, a phone downloads files without errors and a smudged QR code still scans. The question is how. How does the receiver know which bits are wrong, and what they should have been, if nobody tells it?

This article explains the idea behind error-correcting codes, known as forward error correction (FEC). It starts with Hamming's 1950 code, which fits on one page. It then shows how the same idea scales up to the LDPC and polar codes in 5G and WiFi, to the Reed-Solomon codes in QR codes, and to flash memory.

- **Depth:** intermediate. There are bit additions (XOR) and a table, but no proofs.
- **Prerequisites:** knowing what a bit is. It helps to have read [What decides how many bits per second a radio signal can carry?](02-WhatSetsTheSpeedOfARadioLink.md), which introduces the code rate and the Shannon limit.
- **Out of scope:** finite-field algebra, step-by-step decoding algorithms, retransmission with combining (HARQ), encryption and compression.

## Short answer

The sender adds computed bits that make valid words very different from one another; if noise flips a few bits, the received word is still closer to the original than to any other, and the receiver recovers it.

### 60-second summary

An error-correcting code takes k data bits and sends n bits, with n larger than k. The n − k extra bits are not copies: they are computed from the data with fixed rules. The fraction k/n is the code rate.

Those rules mean that only a few combinations of n bits are valid. On top of that, any two valid words differ in several bits. That minimum number of differences is called the minimum distance.

When a word arrives, the receiver checks the rules. If any of them fails, it knows there is an error. If the minimum distance is 3, a single flipped bit leaves the word closer to the original than to any other. The receiver flips that bit back and is done.

Real systems use blocks of thousands of bits. 5G uses LDPC codes for data and polar codes for control. WiFi uses LDPC. QR codes use Reed-Solomon and tolerate up to 30% damage at the highest level. With large blocks, the best codes come within hundredths of a decibel of the Shannon limit.

## Mental model

Picture a solved sudoku that someone reads out to you over a bad phone line. Some digit arrives wrong. There is no need to call back. Each digit belongs to a row, a column and a box, and each of those must contain 1 to 9 with no repeats. If one digit breaks a row and a column at the same time, you know where the mistake is. The other digits in that row tell you what the correct one was.

The sudoku rules are the redundancy bits. Each data bit takes part in several checks. An error breaks a specific pattern of checks, and that pattern points to its position.

**Where the analogy breaks down.** In a sudoku you see every digit clearly, even the wrong one. A radio receiver does not see bits; it sees a noisy voltage. What it has is a probability: "this looks like a 1, fairly confidently". Modern decoders work with those probabilities, not with certain digits. Also, a sudoku has a single solution. A code can get it wrong: with too many errors, the received word may land closer to another valid word, and the receiver "corrects" towards the wrong one.

## Technical mechanism

### 1. What happens in the system

A block of data goes through six steps:

1. **The sender adds a CRC.** This is a checksum that only detects errors; it does not correct them. It is used at the end to tell whether correction worked.
2. **The encoder adds redundancy.** It turns k bits into n bits following the code's rules.
3. **The bits are shuffled.** An interleaver reorders the bits in a known way. A burst of consecutive errors (a signal fade, for example) then becomes scattered single errors across the block.
4. **The channel adds noise.** Some bits arrive uncertain and others flipped.
5. **The receiver decodes.** It estimates each bit with a confidence level and uses the code's rules to find the most likely valid word.
6. **The receiver checks the CRC.** If it matches, the data is delivered. If not, the block is treated as lost and retransmission takes over. In cellular networks, that retransmission combines new redundancy with what was received before (see [How does a cell tower share its capacity?](../02_CellularNetworks/01-HowACellTowerSharesItsCapacity.md)).

Correction happens in step 5 with no message going back. That is why it is called "forward" error correction.

### 2. What each component does

**Parity.** This is the simplest building block. A parity bit is the XOR of a group of bits: 1 if the group has an odd number of ones and 0 if it is even. If one bit in the group flips, the parity no longer matches. A single parity bit detects an error but cannot say where it is.

**The Hamming (7,4) code.** Richard Hamming published it in 1950. He worked with relay computers that halted on any fault, and he reported roughly one failure per two to three million relay operations (Hamming, 1950, introduction). His idea was to use several overlapping parities.

In the 7-bit version there are 4 data bits and 3 parity bits. The parities sit at positions 1, 2 and 4. Each one covers the positions whose binary number has a 1 in its place:

```text
Position:      1    2    3    4    5    6    7
Content:       p1   p2   d1   p4   d2   d3   d4
p1 covers:     1         3         5         7
p2 covers:          2    3              6    7
p4 covers:                    4    5    6    7
```

On reception, the decoder repeats the three checks. Each one gives 0 if it matches and 1 if it fails. Read as a binary number (p4 p2 p1), they give the position of the wrong bit. If they give 000, there is no detectable error (Hamming, 1950, section 3).

An example with data 1011:

```text
Data:             d1=1  d2=0  d3=1  d4=1
p1 = d1⊕d2⊕d4 = 0     p2 = d1⊕d3⊕d4 = 1     p4 = d2⊕d3⊕d4 = 0
Word sent:        0 1 1 0 0 1 1
Noise at pos. 5:  0 1 1 0 1 1 1
Checks:           c1 = 1   c2 = 0   c4 = 1   →  101 in binary = 5
Correction:       bit 5 is flipped  →  0 1 1 0 0 1 1
```

**Minimum distance.** Hamming described a code's power with a single number: the minimum number of bits separating two valid words. With distance 2, one error is detected. With distance 3, one is corrected. With distance 4, one is corrected and two are detected (Hamming, 1950, section 5). In general, a code with distance d corrects up to ⌊(d − 1)/2⌋ errors per word.

**Soft decisions.** The demodulator does not have to decide "0" or "1". It can output a number that measures confidence, called a log-likelihood ratio (LLR). A strongly positive value means "almost certainly a 0". A value near zero means "I don't know". The decoder gets more information this way. 5G LDPC decoders work with these soft values (Sy, 2025, section II-D).

**LDPC codes.** Robert Gallager described them in his 1960 doctoral thesis at MIT. They are parity codes, like Hamming's, but with thousands of checks. Each check covers only a few bits, and each bit takes part in few checks: hence "low density". The decoder works in rounds. Each check tells its bits what it "believes" they should be. Each bit combines those messages with its own LLR. After several rounds, the block usually converges to a valid word.

**Polar codes.** 5G uses them for control information, which travels in short blocks (3GPP TS 38.212, tables 5.3-1 and 5.3-2). They are built so that some positions in the block turn out very reliable and others very unreliable. Data goes in the reliable positions and the rest are fixed to known values (Sy, 2025, section III).

**Reed-Solomon codes.** They do not work on single bits but on multi-bit symbols. In a QR code each symbol is an 8-bit byte. That is why they cope well with bursts: a smudge that ruins 8 consecutive bits damages a single symbol. Denso Wave, the creator of the QR code, notes they are also used in music CDs (Denso Wave, "Error correction feature").

### 3. Key parameters

**How much the simplest code helps.** Scenario: each bit arrives wrong with probability p, independently. Blocks of 4 data bits are compared.

| Scheme | Bits sent | Rate | Block error with p = 10⁻³ | Block error with p = 10⁻² |
|---|---|---|---|---|
| No code | 4 | 1 | 4.0 × 10⁻³ | 3.9 × 10⁻² |
| Repeat each bit 3 times | 12 | 1/3 | 1.2 × 10⁻⁵ | 1.2 × 10⁻³ (approx.) |
| Hamming (7,4) | 7 | 4/7 | 2.1 × 10⁻⁵ | 2.0 × 10⁻³ |

Own calculation using the binomial distribution. The Hamming block fails if there are 2 or more errors among its 7 bits. With p = 10⁻³, Hamming cuts block errors by about 190 times and spends only 3 extra bits. Triple repetition achieves something similar but spends 8.

The table assumes the same p with and without a code. On a real link this is not the case: at the same power, sending more bits leaves less energy per bit, so p goes up. That is why engineers measure "coding gain" in decibels, comparing at equal energy per information bit.

**The codes in today's devices.**

| System | Code | Size | Rates | Source |
|---|---|---|---|---|
| 5G NR, data | LDPC, base graph 1 | Up to 8448 data bits per block | 1/3 to 8/9 | TS 38.212, 5.2.2; Sy, II-C |
| 5G NR, short data or low rate | LDPC, base graph 2 | Up to 3840 data bits per block | 1/5 to 2/3 | TS 38.212, 5.2.2; Sy, II-C |
| 5G NR, control | Polar | Up to 512 bits (downlink) and 1024 (uplink) | Variable | TS 38.212, 5.3; Sy, III-C |
| WiFi (IEEE 802.11) | LDPC | Codewords of 648, 1296 and 1944 bits | 1/2, 2/3, 3/4, 5/6 | IEEE 802.11-24/1992r2 |
| QR code | Reed-Solomon | 8-bit symbols | Levels L, M, Q, H | Denso Wave; Keyence |
| Flash memory (SSD, phone) | BCH or LDPC | Controller-dependent | Controller-dependent | Cai et al., 2017, 2.3 |

Some details from the table:

- **Base graph choice in 5G.** Base graph 2 is used if the block has at most 292 bits, if it has at most 3824 bits with rate ≤ 0.67, or if the rate is ≤ 0.25. Otherwise base graph 1 is used (TS 38.212, section 6.2.2).
- **Matrix size.** Base graph 1 is a 46 × 68 table that is "expanded" by a factor of up to 384 (Sy, II-C). The resulting parity-check matrix reaches 17,664 rows by 26,112 columns. Each row is a parity covering only a few bits.
- **CRC in 5G.** A transport block of more than 3824 bits carries a 24-bit CRC. A smaller one carries 16 bits (TS 38.212, section 6.2.1).
- **WiFi 8.** The IEEE 802.11bn draft adds a longer LDPC codeword of 3888 bits, with the same four rates (IEEE 802.11-24/1992r2). It is a draft and may change.
- **QR.** Levels L, M, Q and H recover approximately 7%, 15%, 25% and 30% of the code (Keyence). The percentage is counted over all symbols, including the correction ones (Denso Wave). Level M is the most common.

**How close you can get to the limit.** In 1948 Shannon proved that codes exist that work almost error-free below the channel capacity. He did not say how to build them. In 2001, Chung, Forney, Richardson and Urbanke designed a rate-1/2 LDPC code whose theoretical threshold lies 0.0045 dB from the Shannon limit. In simulation, with blocks of 10⁷ bits, they came within 0.04 dB at a bit error rate of 10⁻⁶ (Chung et al., 2001; Chung, 2000, abstract). Phone blocks are far shorter, so in practice they stay further away.

### 4. Diagram or flow

```text
SENDER
  data (k bits) ──► + CRC ──► ENCODER ──► n bits ──► INTERLEAVER ──► MODULATOR
                              (LDPC, polar,  │
                               Reed-Solomon) └─ code rate = k / n
                                                          │
                                                          ▼
                                               CHANNEL: noise, fades, bursts
                                                          │
                                                          ▼
RECEIVER
  DEMODULATOR ──► one LLR per bit ("almost surely 0" … "don't know" … "almost surely 1")
       │
       ▼
  DEINTERLEAVER ──► bursts end up spread out as single errors
       │
       ▼
  DECODER ──► rounds: checks ⇄ bits, until every parity is satisfied
       │
       ▼
  CRC correct? ── yes ──► data to the user
       │
       no ──► block lost ──► retransmission (outside the scope of this article)
```

## Limits, exceptions, and real-world cases

**No code fixes everything.** A distance-3 code corrects one error per word. With two errors, Hamming (7,4) usually "corrects" a third bit and outputs a valid but wrong word. That is why systems add a separate CRC: the code corrects and the CRC confirms.

**Bursts are the hard case.** Many codes are designed for scattered errors. A signal fade or a scratch on a disc produces many errors in a row. There are two defences: interleave the bits before sending them, or use symbol-based codes such as Reed-Solomon. Signal fades are explained in [Why does signal strength change so much when you move a phone a few centimetres?](03-WhySignalChangesOverAFewCentimetres.md).

**Redundancy costs capacity.** At rate 1/3, two out of every three bits sent are redundancy. That is why devices match the rate to channel quality: low rates with poor signal and rates close to 1 with good signal. This is the modulation and coding choice described in article 00·02.

**Decoding costs energy and time.** An LDPC decoder repeats rounds until every parity is satisfied or a maximum is reached. The number of rounds is not set by the standard but by each chip's design. More rounds correct more, but add delay and power draw.

**Short blocks sit further from the limit.** Chung and colleagues' figures use blocks of ten million bits. A 5G control message has tens or hundreds of bits. With so few bits, no code gets that close to Shannon. That is why 5G uses different codes for short and long blocks.

**In flash memory, noise grows with use.** Each program/erase cycle wears the cells and raises the raw error rate. The controller corrects with BCH or LDPC (Cai et al., 2017, section 2.3). When the code can no longer keep up, the page stops being reliable. Wear is covered in [What happens inside flash memory cells when you delete a photo?](../06_Storage/01-WhatHappensInFlashWhenYouDeleteAPhoto.md).

## Practical consequences

- **Coverage does not collapse over one bit.** With weak signal, the phone lowers the code rate and keeps working, more slowly. Without error-correcting codes, a slightly worse SNR would be enough to drop the link.
- **Retransmissions are the exception, not the rule.** Asking for a block again costs a round trip. Correcting at the receiver avoids most of those waits. TCP still has its own mechanism for packets that are lost entirely ([How does TCP deliver data in order?](../04_DataTransfer/01-HowTCPDeliversDataInOrder.md)).
- **A QR code with a logo in the middle still scans.** The logo covers part of the code, and Reed-Solomon correction rebuilds what is covered as long as the damage stays within the chosen level. A higher level tolerates more damage, but the QR code has to be larger for the same data (Denso Wave).
- **For link designers, the code is part of the budget.** Coding gain is worth several decibels of signal. That translates into more range, or less transmit power for the same reliability.

## Frequently asked questions

### Is this the same as a checksum or a CRC?

No. A CRC only detects that something changed. It does not say what or where. An error-correcting code adds enough redundancy to locate and undo the errors. Real systems use both: the code corrects and the CRC confirms the correction is good.

### Why not repeat each bit three times and take a vote?

It works, but it is wasteful. Triple repetition has rate 1/3 and corrects one error per 3 bits. Hamming (7,4) has rate 4/7 and corrects one error per 7 bits, with similar reliability in the table above. LDPC and polar codes go much further: high rates and large blocks that approach the Shannon limit.

### Is this the same as retransmission?

No. Retransmission (ARQ) asks the sender to send the block again. It needs a return channel and adds the delay of a round trip. Forward error correction acts only at the receiver. Cellular networks combine both: they correct what they can and ask for more redundancy for what they cannot.

### Does it have anything to do with encryption?

No. Encryption hides the content from anyone without the key. Error correction protects the content from noise and hides nothing: the code's rules are public. In a phone, data is encrypted in higher layers and error correction is applied afterwards, at the physical layer.

## Sources

- R. W. Hamming. "Error Detecting and Error Correcting Codes". *The Bell System Technical Journal*, vol. 29, no. 2, pp. 147-160, April 1950. Motivation from relay computers (introduction), single-error-correcting code with parities at positions 1, 2 and 4 and the 7-bit example (section 3), geometrical model and minimum distance (section 5). Copy: <https://zoo.cs.yale.edu/classes/cs323/doc/Hamming.pdf> · Archive: <https://archive.org/details/bstj29-2-147>
- C. E. Shannon. "A Mathematical Theory of Communication". *The Bell System Technical Journal*, vol. 27, 1948. Coding theorem for noisy channels. Copy: <https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf>
- R. G. Gallager. *Low Density Parity Check Codes*. Doctoral thesis (Sc.D.), Massachusetts Institute of Technology, 1960. <https://dspace.mit.edu/handle/1721.1/11804>
- 3GPP. *TS 38.212: NR; Multiplexing and channel coding*, version 16.14.0 (ETSI TS 138 212). Maximum LDPC block size (section 5.2.2), codes per channel (section 5.3, tables 5.3-1 and 5.3-2), transport block CRC (section 6.2.1), base graph selection (section 6.2.2). <https://www.etsi.org/deliver/etsi_ts/138200_138299/138212/16.14.00_60/ts_138212v161400p.pdf>
- M. Sy. "Demystifying 5G Polar and LDPC Codes: A Comprehensive Review and Foundations". arXiv:2502.11053v2, 2025. Base graph dimensions, rates and lifting sizes (section II-C), belief-propagation decoding with soft values (section II-D), maximum polar code lengths (section III-C). <https://arxiv.org/html/2502.11053v2>
- IEEE 802.11 Working Group. *Doc. IEEE 802.11-24/1992r2: PDT PHY Longer LDPC Coding* (TGbn), November 2024. Existing LDPC lengths (648, 1296 and 1944 bits), rates 1/2, 2/3, 3/4 and 5/6, and the new 3888-bit length proposed for 802.11bn. <https://mentor.ieee.org/802.11/dcn/24/11-24-1992-02-00bn-pdt-phy-longer-ldpc-coding.docx>
- S.-Y. Chung, G. D. Forney Jr., T. Richardson, R. Urbanke. "On the design of low-density parity-check codes within 0.0045 dB of the Shannon limit". *IEEE Communications Letters*, vol. 5, no. 2, pp. 58-60, 2001. DOI: [10.1109/4234.905935](https://doi.org/10.1109/4234.905935). Record: <https://infoscience.epfl.ch/record/95797>
- S.-Y. Chung. *On the construction of some capacity-approaching coding schemes*. Doctoral thesis, MIT, 2000. Abstract with the 0.0045 dB threshold and the 0.04 dB simulation with 10⁷-bit blocks and a 10⁻⁶ error rate. <https://dspace.mit.edu/handle/1721.1/8981>
- Denso Wave. "Error correction feature". Use of Reed-Solomon in QR codes, percentages over total codewords, level M as the most common, and use in music CDs. <https://www.qrcode.com/en/about/error_correction.html>
- Keyence. "What is a QR code?". Table of error correction levels L (7%), M (15%), Q (25%) and H (30%). <https://www.keyence.com/ss/products/auto_id/codereader/basic_2d/qr.jsp>
- Y. Cai, S. Ghose, E. F. Haratsch, Y. Luo, O. Mutlu. "Error Characterization, Mitigation, and Recovery in Flash-Memory-Based Solid-State Drives". *Proceedings of the IEEE*, vol. 105, no. 9, 2017 (arXiv:1706.08642). BCH and LDPC codes in flash controllers (section 2.3). <https://arxiv.org/pdf/1706.08642>
