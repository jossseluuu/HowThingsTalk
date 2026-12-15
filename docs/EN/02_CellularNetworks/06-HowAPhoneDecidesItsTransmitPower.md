---
title: "How does a phone decide how much power to transmit to the cell tower, and why does it use more with poor coverage?"
section: "02_CellularNetworks"
language: "en"
status: "published"
order: 6
depth: "intermediate"
summary: "The phone works out its uplink power with a formula set by the standard: it starts from what the network wants to receive, adds a fraction of the path loss it measures itself, and applies the corrections the base station sends with each grant. Everything is capped at about 23 dBm (200 mW). With poor coverage the phone transmits near that ceiling, where the amplifier draws far more, and once it hits the cap the network can only give it fewer resource blocks or a slower modulation."
prerequisites:
  - "How a cell tower shares its capacity: scheduler, DCI, PUSCH, PUCCH and resource blocks (article 02·01)"
  - "How the power of the first contact, the preamble, is computed (article 02·04)"
  - "Decibels, dBm and path loss (articles 00·01 and 00·02)"
translation: "../../ES/02_RedesMoviles/06-ComoDecideElMovilConCuantaPotenciaTransmitir.md"
---

# How does a phone decide how much power to transmit to the cell tower, and why does it use more with poor coverage?

## Question and framing

When a phone sends data, the base station needs to receive it at just the right quality. If it arrives too weak, it cannot be decoded. If it arrives too strong, the phone wastes battery and disturbs neighbouring cells, which reuse the same frequencies. And a phone can be 50 m from the antenna or 5 km away. Between those two cases, path loss changes by tens of decibels.

The question is who decides the power of each uplink transmission, and by what rules. This is uplink power control. This article explains it with 3GPP's 5G NR standard, focusing on the uplink data channel, the PUSCH. 4G (LTE) uses a formula with the same structure (TS 36.213, clause 5.1.1.1).

- **Depth:** intermediate. There is one formula in decibels and several worked numbers.
- **Prerequisites:** the scheduler, the DCI control message, the PUSCH and PUCCH channels and resource blocks, from [How does a cell tower share its capacity among all the connected phones at once?](01-HowACellTowerSharesItsCapacity.md). The power of the first contact is explained in [How does a phone manage to talk for the first time to a cell tower that doesn't know it yet?](04-HowAPhoneFirstTalksToACellTower.md). It helps to know what dBm and path loss are, from [Why does a higher-frequency radio signal reach a shorter distance?](../00_Foundations/01-WhyHigherFrequenciesReachLess.md).
- **Out of scope:** downlink power control, sharing power across several carriers or between 4G and 5G at once, beamforming at millimetre-wave frequencies, and legal exposure limits in detail.

## Short answer

The phone sets its power with a formula from the standard: what the network wants to receive, plus part of the path loss it measures itself, plus the corrections the tower sends with each grant, all under a ceiling of about 23 dBm; with poor coverage it lives at that ceiling, which is exactly where the amplifier draws the most.

### 60-second summary

The network publishes a target: the power at which it wants to receive each resource block. The phone measures how weak the tower's signal reaches it and works out how much is lost along the way. From that it computes how much to transmit. If it is given more resource blocks, it transmits more, because it spreads the power over more frequencies.

That calculation is open loop: the phone does it alone, without knowing how it is really being received. So the base station measures what it receives and sends small corrections of a few decibels. They ride inside the same messages that grant permission to transmit. That is the closed loop.

There is a ceiling. A typical phone can transmit at most 23 dBm, about 200 mW. Far from the tower, the formula asks for more than is available. The phone then reports that it has no headroom left. The network responds with fewer resource blocks or a more robust modulation: the phone sends less data per slot.

Near the ceiling, the radio power amplifier is the part of the modem that draws the most. That is why poor coverage shows up in battery life.

## Mental model

Picture yourself on the phone with someone in a noisy room. You set your voice by how far away they seem: if they sound faint, you assume they are far and speak up. That is the open loop. On top of that, the other person keeps telling you "louder" or "don't shout". That is the closed loop. And your voice has a maximum: once you are shouting, the only option left is to speak more slowly so they can follow.

**Where the analogy breaks.** In a conversation, the listener wants to hear you as well as possible. The base station does not: it wants to hear you just enough. Anything extra is interference for phones in neighbouring cells. That is why the standard lets the phone compensate only part of the path loss. And here the corrections are not free-form: they are commands of −1, 0, +1 or +3 dB that arrive with each transmission grant.

## Technical mechanism

### 1. What happens in the system

1. **The network configures the parameters.** Through radio resource control (RRC) signalling, the network sets the power target, the path loss compensation factor and which signal the phone should use to measure the loss (TS 38.213, clause 7.1.1).
2. **The phone estimates the path loss.** It subtracts the power it measures on a downlink reference signal from the power at which the cell says it transmits that signal (TS 38.213, clause 7.1.1).
3. **An uplink grant arrives.** The DCI says which resource blocks to use, with which modulation, and carries a power correction field, the TPC command (TS 38.213, clause 7.1.1).
4. **The phone computes the power** with the formula in the next section and transmits.
5. **The base station measures what it receives** and decides the next TPC command. How it decides is not set by the standard: it is each vendor's design.
6. **The phone reports its power headroom.** When the path loss changes a lot, or periodically, it sends a power headroom report (PHR). With it, the network knows how many more resource blocks it could give (TS 38.321, clause 5.4.6).

The uplink control channel (PUCCH) and the sounding reference signals (SRS) have their own loops, with the same logic and different parameters (TS 38.213, clauses 7.2 and 7.3).

### 2. What each component does

**The formula.** PUSCH power in transmission occasion *i* is, in dBm (TS 38.213, clause 7.1.1, simplified for one carrier):

```text
P_PUSCH(i) = min{ P_CMAX ,  P_O_PUSCH + 10·log10(2^μ · M_RB(i)) + α·PL + Δ_TF(i) + f(i) }
```

- **P_CMAX:** the maximum the phone configures for itself on that carrier. It depends on its power class and on several permitted reductions (TS 38.101-1, clauses 6.2.1 and 6.2.4).
- **P_O_PUSCH:** the network's target. It is the sum of a cell-wide part and a part specific to each phone (TS 38.213, clause 7.1.1).
- **10·log10(2^μ · M_RB):** the bandwidth term. M_RB is the number of resource blocks granted and μ sets the subcarrier spacing (15·2^μ kHz). Doubling the blocks adds 3 dB: the power per block stays the same.
- **α·PL:** path loss compensation. PL is the estimated loss in dB. α is a factor between 0 and 1.
- **Δ_TF:** an optional correction based on the number of bits per resource. If the network enables it, a denser modulation asks for a bit more power. It is 0 when not enabled or with several MIMO layers (TS 38.213, clause 7.1.1).
- **f(i):** the closed-loop state, built from the TPC commands.

**Estimating the path loss.** The standard defines it as (TS 38.213, clause 7.1.1):

```text
PL = referenceSignalPower − higher-layer filtered RSRP     [dB]
```

referenceSignalPower is the power at which the cell says it transmits its synchronization block (ss-PBCH-BlockPower). The phone measures the received power (RSRP) and filters it over time so it does not react to every fluctuation. It is the same idea as for the random access preamble, but now repeated on every transmission.

**The factor α: fractional compensation.** α can be 0, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9 or 1 (TS 38.331, Alpha element; TS 36.213, clause 5.1.1.1 for LTE). With α = 1, every decibel of loss is offset by one more decibel of power. All phones arrive equally strong, as long as they stay below the ceiling. With α < 1, a distant phone compensates only part of it. It arrives weaker and is given a slower modulation, but it transmits less and disturbs neighbouring cells less. The operator chooses that balance between cell-edge throughput and the interference it creates.

**TPC commands.** The DCI's TPC field takes four values. Their meaning depends on whether the network has configured accumulated or absolute mode (TS 38.213, Table 7.1.1-1):

| TPC field | Accumulated mode | Absolute mode |
|---|---|---|
| 0 | −1 dB | −4 dB |
| 1 | 0 dB | −1 dB |
| 2 | +1 dB | +1 dB |
| 3 | +3 dB | +4 dB |

- **Accumulated mode** (the default): f(i) is a running sum. Each command adds to the previous ones.
- **Absolute mode:** each command sets f(i) directly, with no memory.

Commands arrive in the DCI that grants the PUSCH. The network can also send them to a group of phones at once, in a DCI format 2_2 marked with a shared identifier (TPC-PUSCH-RNTI) (TS 38.213, clause 7.1.1).

**The loop's limits.** If the phone is already at its maximum power, positive commands are not accumulated. If it is at its minimum, negative ones are not either (TS 38.213, clause 7.1.1). That keeps the loop state from running away when the power can no longer move. When the network reconfigures the target or the factor α, the phone resets the accumulation to 0 (TS 38.213, clause 7.1.1).

**Power headroom (PHR).** Type 1 headroom is how far the calculation is from the ceiling (TS 38.213, clause 7.7.1):

```text
PH = P_CMAX − { P_O_PUSCH + 10·log10(2^μ · M_RB) + α·PL + Δ_TF + f(i) }     [dB]
```

Positive headroom means the phone has power to spare. Negative headroom means the formula asks for more than it can deliver. The report uses a 6-bit field with 64 levels. Their mapping to dB is in TS 38.133 (TS 38.321, clause 6.1.3.8). It is sent, among other cases, when the path loss has changed by more than a network-set threshold (phr-Tx-PowerFactorChange), when a periodic timer expires, or when the power-management backoff changes (TS 38.321, clause 5.4.6).

**The ceiling, P_CMAX.** Power class 3, used by almost all phones, is 23 dBm. The tolerance is ±2 dB in bands such as n1, and +2/−3 dB in n78 (3.5 GHz). Power class 2, at 26 dBm, exists in bands such as n78 (TS 38.101-1, Table 6.2.1-1). Below that maximum, the standard allows reductions:

- **MPR:** a reduction based on the modulation and where the blocks sit in the channel. With dense modulations or blocks at the channel edge, the amplifier distorts more and must back off. For class 3 it reaches 6.5 dB with CP-OFDM and 256QAM at the channel edge (TS 38.101-1, Table 6.2.2-1).
- **P-MPR:** a power-management reduction. It is used, for example, to meet electromagnetic energy absorption requirements when the phone detects it is close to the body (TS 38.101-1, clause 6.2.4).

### 3. Key parameters

**The range.** The required minimum output power is −40 dBm in 5 to 20 MHz channels, rising to −33 dBm in a 100 MHz channel (TS 38.101-1, Table 6.3.1-1). With a 23 dBm maximum, the phone spans more than 60 dB: a factor of more than a million between its minimum and its maximum (own calculation).

**An open-loop example.** Illustrative values, not from a specific operator. Target P_O_PUSCH = −80 dBm, α = 0.8, 10 resource blocks, μ = 0 (10·log10(10) = 10 dB), Δ_TF = 0 and f = 0. Class 3, with P_CMAX = 23 dBm:

```text
path loss PL   calculation                     transmits    arrives at the tower
 80 dB         −80 + 10 + 0.8·80  = −6 dBm     −6 dBm       −86 dBm
100 dB         −80 + 10 + 0.8·100 = 10 dBm     10 dBm       −90 dBm
120 dB         −80 + 10 + 0.8·120 = 26 dBm     23 dBm       −97 dBm  (ceiling)
```

Between the first and second cases, the loss rises by 20 dB and the transmitted power by 16 dB. The other 4 dB show up at the tower: the phone arrives weaker. That is what α = 0.8 does. In linear terms, −6 dBm is 0.25 mW, 10 dBm is 10 mW and 23 dBm is about 200 mW. From the first case to the third, the phone transmits about 800 times more (own calculation).

**The same example with headroom.** In the third case, PH = 23 − 26 = −3 dB. The phone is power-limited. If the network grants 5 blocks instead of 10, the bandwidth term drops to 10·log10(5) ≈ 7 dB. The calculation comes to 23 dBm, right at the ceiling, with 0 dB headroom. With half the blocks, the phone can concentrate its power and arrive at the quality the network asks for. In exchange, it sends less data per slot (own calculation).

**A closed-loop example.** If the tower receives the phone 3 dB below what it wants, it can send a "+3 dB" command in accumulated mode. If it then overshoots by 1 dB, it sends "−1 dB". f(i) ends up at +2 dB. If the phone is already at 23 dBm, a new "+3 dB" command does not change f(i).

**The energy cost.** A study from Aalborg University measured three commercial LTE phones in 2013. In its model, above about 10 dBm the power amplifier becomes the dominant consumer in the modem. Above about 15.6 dBm, the fitted curve rises by roughly 0.1 W for each additional dB (Lauridsen, Noël and Mogensen, 2013). These figures belong to those devices and that year: current amplifiers may behave differently. The shape of the curve, flat at low power and very steep near the maximum, is what matters here.

### 4. Diagram or flow

```text
 Phone                                                             Base station (gNB)
   │ ◄── RRC: target P_O, factor α, reference signal, TPC mode ────────│
   │                                                                    │
   │ measures RSRP of the reference signal                              │
   │ PL = announced power − filtered RSRP                               │
   │                                                                    │
   │ ◄── DCI: uplink grant (M_RB blocks, modulation, TPC) ─────────────│
   │ f(i) = f(i−1) + δ_TPC      (positives not added if already at maximum)
   │ P = min( P_CMAX , P_O + 10·log10(2^μ·M_RB) + α·PL + Δ_TF + f(i) )
   │                                                                    │
   │ ── PUSCH at power P ──────────────────────────────────────────────►│ measures received quality
   │                                                                    │ decides the next TPC
   │ PL changed by more than the threshold, or timer expired?            │ (vendor algorithm)
   │ ── PHR: headroom = P_CMAX − calculation ──────────────────────────►│
   │                                                                    │ headroom < 0 → fewer blocks
   │                                                                    │ or more robust modulation
```

## Limits, exceptions, and real-world cases

- **The path loss estimate is imperfect.** The phone measures the downlink and assumes the uplink loses the same. If uplink and downlink use different frequencies, fast fading is not the same on both. That is why the measurement is filtered and the closed loop corrects the rest.
- **The closed loop is slow compared with fading.** Commands move in steps of 1 dB or 3 dB, and only arrive when there is a DCI. They follow slow changes, such as a building's shadow. Fast changes, over a few centimetres, are absorbed by coding and retransmissions.
- **At the cell edge, the uplink rules.** The base station can transmit with far more power than a 200 mW phone. So it is common for the phone to still hear the downlink well when its uplink is already power-limited. That imbalance is one of the reasons for power headroom reporting and for coverage-enhancement modes.
- **The ceiling is not always 23 dBm.** MPR and P-MPR reductions can lower it by several decibels depending on modulation, block position or proximity to the body. When each vendor applies P-MPR is not public: it remains **unverified**.
- **Several carriers at once.** If the phone transmits on 4G and 5G at once, or on several carriers, the total ceiling is shared among them under separate rules (TS 38.213, clauses 7.5 and 7.6). That sharing is outside this article.
- **The closed-loop algorithm is not in the standard.** The standard sets the command format and how the phone applies it. What target quality the base station aims for, and how often it corrects, depends on the vendor and the operator.

## Practical consequences

- **Why the battery drains faster with poor coverage.** With more loss, the phone transmits more power on every transmission. Near the ceiling, each extra decibel costs far more energy than at low power. And once out of headroom it gets fewer blocks or a slower modulation. The same file takes longer to upload, with the amplifier on for longer.
- **Why the uplink suffers before the downlink.** With a weak signal, a download can still go reasonably well while a photo upload crawls. The tower has power to spare; the phone does not.
- **Why a phone near the tower spends almost nothing on transmitting.** In the example, at 80 dB of loss the phone transmits 0.25 mW. At that level, the amplifier is a small share of total consumption.
- **For network designers, α is a lever.** A low α protects neighbouring cells and users near the centre. A high α favours cell-edge users. Neither is free.

## Frequently asked questions

### Is this the same as the random access preamble power?

No, but they are related. The preamble uses only open loop with stepwise ramping: if there is no answer, it retries with more power. The PUSCH adds the factor α, the bandwidth term and closed-loop commands. After random access, the closed loop starts from a value that accounts for the ramp-up the preamble needed (TS 38.213, clause 7.1.1). The preamble is explained in [How does a phone manage to talk for the first time to a cell tower that doesn't know it yet?](04-HowAPhoneFirstTalksToACellTower.md).

### Do the signal bars measure this?

Not directly. The bars usually reflect downlink measurements, such as RSRP. Power control is about the uplink. They are related, because the phone uses the downlink to estimate path loss. But how each vendor turns those measurements into bars is not set by 3GPP.

### Is this the same as rate adaptation?

No. Rate adaptation picks the modulation and coding for a given signal quality. Power control adjusts that quality. On the uplink they work together: once power hits the ceiling, the network can only keep adjusting modulation and the number of blocks. The equivalent idea in WiFi is explained in [How does WiFi decide how fast to send each frame?](../01_WiFiNetworks/04-HowWiFiPicksItsTransmitRate.md).

### Can the phone go above 23 dBm if the signal is very bad?

Not beyond its power class. A class 3 phone has its ceiling at 23 dBm, within the standard's tolerance. Some devices are class 2 in certain bands, at 26 dBm (TS 38.101-1, Table 6.2.1-1). No network command can push it above its P_CMAX.

## Sources

- ETSI / 3GPP. *TS 38.213: NR; Physical layer procedures for control* (V16.14.0, Rel-16). Clauses 7.1.1, 7.2, 7.3, 7.5, 7.6 and 7.7.1: PUSCH power formula, path loss estimate, TPC command table, loop limits and reset, DCI format 2_2 and type 1 power headroom. <https://www.etsi.org/deliver/etsi_ts/138200_138299/138213/16.14.00_60/ts_138213v161400p.pdf>
- ETSI / 3GPP. *TS 38.101-1: NR; User Equipment (UE) radio transmission and reception; Part 1: Range 1 Standalone* (V16.13.0, Rel-16). Tables 6.2.1-1, 6.2.2-1 and 6.3.1-1 and clause 6.2.4: power classes, MPR, minimum output power and P-MPR definition. <https://www.etsi.org/deliver/etsi_ts/138100_138199/13810101/16.13.00_60/ts_13810101v161300p.pdf>
- ETSI / 3GPP. *TS 38.321: NR; Medium Access Control (MAC) protocol specification* (V16.8.0, Rel-16). Clauses 5.4.6 and 6.1.3.8: power headroom report triggers and report format. <https://www.etsi.org/deliver/etsi_ts/138300_138399/138321/16.08.00_60/ts_138321v160800p.pdf>
- 3GPP. *TS 38.331: NR; Radio Resource Control (RRC) protocol specification* (Rel-17). Clause 6.3.2, Alpha element: possible values of the compensation factor. Text consulted in a copy of the standard: <https://itecspec.com/spec/3gpp-38-331-6-3-2-radio-resource-control-information-elements>
- ETSI / 3GPP. *TS 36.213: Evolved Universal Terrestrial Radio Access (E-UTRA); Physical layer procedures* (V15.13.0, Rel-15). Clause 5.1.1.1: LTE PUSCH power formula and α values. <https://etsi.org/deliver/etsi_TS/136200_136299/136213/15.13.00_60/ts_136213v151300p.pdf>
- M. Lauridsen, L. Noël and P. Mogensen. "Empirical LTE Smartphone Power Model with DRX Operation for System Level Simulations". *IEEE 78th Vehicular Technology Conference (VTC Fall)*, 2013. Power consumption measurements of three LTE phones as a function of transmit power. <https://vbn.aau.dk/files/194890384/UEpowerModel2013.pdf>
