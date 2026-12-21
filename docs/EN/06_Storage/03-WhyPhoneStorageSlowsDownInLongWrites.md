---
title: "Why does phone storage write very fast at the start of a long copy and then slow down?"
section: "06_Storage"
language: "en"
status: "published"
order: 3
depth: "intermediate"
summary: "A phone's flash memory stores three bits per cell, and writing that way is slow because each cell has to land in one of eight very narrow levels. To make writes feel fast, part of the cells work storing a single bit, which programs several times faster. That SLC buffer, called WriteBooster in UFS, absorbs the start of the copy. Once it fills up, data goes straight to the three-bit mode and speed drops. Later, while idle, the controller rewrites what it put in the buffer in TLC mode to win the space back."
prerequisites:
  - "Flash cells, pages and blocks, and pulse programming (article 06·01)"
  - "What a cache is"
translation: "../../ES/06_Almacenamiento/03-PorQueLaMemoriaDelMovilSeFrenaEnCopiasLargas.md"
---

# Why does phone storage write very fast at the start of a long copy and then slow down?

## Question and framing

You copy a folder of videos from your computer to your phone, or the phone downloads a large update. For the first few seconds the transfer flies. Then, with nothing visible changing, the speed drops to a fraction. This article asks why: what happens inside the phone's storage that makes it write much faster at the start of a long copy than at the end?

The path starts at the cell: why storing three bits in it takes much longer than storing one. It then explains the one-bit write buffer, which the UFS standard used in phones calls WriteBooster, and what happens when it fills up and when it is emptied. It is not a guide to speeding up your phone and does not compare models. It also leaves out read speed and the cable or network, which may be the bottleneck before the storage is.

The depth is intermediate. It helps to have read [article 06·01](01-WhatHappensInFlashWhenYouDeleteAPhoto.md), which explains what a flash cell is, how it is programmed with pulses, and why flash writes by pages and erases by blocks. For the operating system's RAM cache, which also plays a part, see [article 06·02](02-HowFileSystemsSurviveSuddenPowerLoss.md).

## Short answer

The storage first writes into cells set up to hold a single bit, which program several times faster than three-bit cells; once that buffer runs out, the rest of the copy has to be written in the slow three-bit mode.

### 60-second summary

Almost all the storage in a current phone is TLC: each cell holds 3 bits, so it must tell apart 8 charge levels. Placing a cell in one of eight narrow levels takes many small pulses, each followed by a check. That is why programming in TLC takes on the order of milliseconds per page. The same cells used with a single bit only need two levels, far apart. They program with a few large pulses, in a fraction of that time.

The controller exploits that difference. It sets aside an area and uses it in one-bit mode (pseudo-SLC) as a write buffer. While there is room in that buffer, the copy runs at SLC speed. Once it fills, new data goes straight to TLC and speed drops. For a 128 GB UFS 3.1 device, the manufacturer states 950 MB/s sequential write with WriteBooster and 200 MB/s as the typical value.

The buffer is not free. When the phone is idle, the controller reads back what it stored in SLC mode and rewrites it in TLC, to free the buffer without losing capacity. Every piece of data is written twice, which spends more of the flash's cycles.

## Mental model

Picture a post office during the Christmas rush. Incoming parcels are first dropped on a large table by the door, unsorted. Dropping a parcel there takes a second. Putting it on its exact shelf, in one pigeonhole among thousands, takes much longer. While there is room on the table, the queue moves fast. Once the table is full, every new parcel has to go straight to its pigeonhole and the queue slows down. At night, with the office closed, the staff clear the table and shelve everything.

The analogy breaks in two places. First, the table and the shelves are not different furniture: they are the same cells used in two ways. A cell holding one "fast" bit takes the place of one that could hold three. Second, sorting at night damages nothing in a post office. In flash, emptying the buffer means programming the data again into other cells, and every program and erase wears the memory a little.

## Technical mechanism

### 1. What happens in the system

A long copy to the phone's storage goes through five phases:

1. **The write request arrives.** The operating system sends the data to the UFS storage as logical blocks. The first ones may sit briefly in the operating system's RAM cache, as explained in [article 06·02](02-HowFileSystemsSurviveSuddenPowerLoss.md).
2. **The controller writes them into the SLC buffer.** If WriteBooster is on and buffer space is left, the controller programs the data into cells set to one-bit mode. JEDEC describes it as "a SLC non-volatile cache that amplifies write speed" (UFS 3.1 announcement). Because it is non-volatile, the data is already safe there even if power is lost.
3. **The buffer runs out.** The buffer has a finite capacity. Once it is full, new data is written directly to the user area, which is TLC, and write performance drops (KIOXIA, WriteBooster tech brief).
4. **The controller empties the buffer while idle.** When the host allows it, the controller reads what it stored in SLC mode, programs it into TLC and erases the buffer blocks. The Linux kernel documentation states that, with flushing enabled, the device performs it when the command queue is empty. It can also be allowed during the link's hibernate state.
5. **The buffer is available again.** The next burst of writes is fast again. While the flush is running, new writes may be slower (KIOXIA).

### 2. What each component does

**The cell and its levels.** A flash cell stores charge, and that charge sets its threshold voltage. To store *n* bits, the cell must fall into one of 2ⁿ voltage windows: 2 in SLC, 4 in MLC and 8 in TLC (Cai et al., section 3.1). The total voltage range does not grow with the bits. So each window is narrower and the margins between windows shrink (Cai et al., section 1).

**Programming by pulses (ISPP).** The cell is programmed with short high-voltage pulses. After each pulse, it is checked to see whether it has reached its level. The process repeats until it does (Cai et al., section 3.4). Programming can only raise the threshold voltage. If a pulse overshoots, the cell is left holding the wrong value. So the narrower the target window, the smaller the pulses must be and the more of them are needed (Grupp et al., section 2).

**Programming TLC in several passes.** In TLC, programming happens in stages. First one bit is written with very large pulses. Then a "foggy" pass with smaller pulses moves the cells into temporary states. Finally, a "fine" pass with the smallest pulses sets their final level and tightens the distributions. Between stages, the data is held in reserved SLC buffers, because TLC's narrow windows are more error-prone (Cai et al., section 3.4).

**Pseudo-SLC mode.** The same TLC cells can be used to store a single bit. Only two windows are needed, far apart, reached with a few large pulses. This mode also improves each cell's cycle endurance and retention, at the cost of capacity (KIOXIA, WriteBooster tech brief). One gigabyte stored in one-bit mode occupies the cells that would hold three gigabytes in TLC. That figure is this article's own arithmetic, from 1 bit versus 3 bits per cell.

**WriteBooster in UFS.** UFS is JEDEC's standard for the embedded storage in phones. Version 3.1 (JESD220E, January 2020) introduced Write Booster, and UFS 4.0 keeps it (KIOXIA). Before that, in UFS 2.1 and 3.0, the host had no way to temporarily enable or disable a pSLC write buffer. The standard defines:

- **Enabling.** The host turns the buffer on or off with a flag (`fWriteBoosterEn`).
- **Buffer type.** A buffer dedicated to one logical unit, or a single shared buffer (Linux kernel documentation, `wb_type`).
- **Where the space comes from.** Either the buffer reduces user capacity, or it is set to "preserve user space" mode, which shares space with user data (`wb_sup_red_type`). Kingston's datasheet notes that this second mode reduces the buffer's lifetime. KIOXIA's FAQ explains that consolidating into TLC means usable capacity is not permanently reduced.
- **Flushing.** The host authorizes flushing while idle (`fWriteBoosterBufferFlushEn`) and during link hibernate (`fWriteBoosterBufferFlushDuringHibernate`).
- **Status information.** The device reports how much free buffer is left (`wb_avail_buf`) and how much of its lifetime has been used, in 10% steps (`wb_life_time_est`).

**The controller and its FTL.** The firmware decides which data goes into the buffer and when to empty it. It also spreads wear across blocks. None of these policies are fixed by the standard, and manufacturers do not publish them in detail.

### 3. Key parameters

| Parameter | Value | Scenario and source |
|---|---|---|
| Voltage windows per cell | 2 / 4 / 8 | SLC / MLC / TLC (Cai et al., 3.1) |
| SLC program time | 50 to 200 µs | ranges compiled from earlier studies (Ren et al., 4.3) |
| TLC program time | 0.8 to 2 ms | same |
| QLC program time | 2 to 3 ms | same |
| Increase per extra bit per cell | ×4 in write latency | 72 to 25 nm chips measured in 2012 (Grupp et al., introduction) |
| Sequential write with WriteBooster | 520 / 950 / 1150 MB/s | UFS 3.1, 64 / 128 / 256 GB, 2 lanes HS-Gear 4 (Kingston datasheet) |
| Sequential write, typical value | 100 / 200 / 390 MB/s | same devices and conditions (Kingston datasheet) |
| Sequential read | 820 / 1650 / 1750 MB/s | identical in both tables (Kingston datasheet) |
| Buffer size | example: 0400h units = 4 GB | example value from the Linux kernel documentation, not a typical size |
| Write with prior idle time | ~1090 MB/s sustained | 500 GB PC SSD with a ~65 GB buffer (Yang et al., preprint) |

Two caveats about the table. Kingston's datasheet does not say under what conditions the "typical value" is measured. Reading it as writing without the buffer is this article's interpretation: read speed is identical in both tables and only write speed changes. The program-time ranges come from a literature review that does not state which chip generation they refer to.

These numbers allow an estimate of how long the fast part lasts. With a 4 GB buffer at 950 MB/s, the buffer fills in about 4 s. From then on, writing would fall towards 200 MB/s. This is this article's own calculation using the kernel's example size, not a measurement of any specific phone.

### 4. Diagram or flow

Path of the data:

```text
App / system      RAM cache           UFS controller (FTL)             NAND cells
     │ write           │                       │                             │
     │────────────────>│ dirty pages           │                             │
     │                 │──────────────────────>│ free buffer left?           │
     │                 │                       │   yes ─> program 1 bit ────>│ pSLC area (fast)
     │                 │                       │   no ──> program 3 bits ───>│ TLC area (slow)
     │                 │                       │                             │
     │                 │      ... command queue empty or link in hibernate ...
     │                 │                       │ flush: read pSLC ──────────>│
     │                 │                       │        program TLC ────────>│ TLC area
     │                 │                       │        erase blocks ───────>│ buffer free again
```

Write speed over a long copy (qualitative shape, figures from Kingston's 128 GB datasheet):

```text
MB/s
 950 ┤████████████
     │            █
     │             █
 200 ┤              ██████████████████████████████
     │
   0 ┼────────────┬───────────────────────────────> data written
                  SLC buffer full
```

## Limits, exceptions, and real-world cases

**Buffer size varies.** The standard fixes how the buffer is configured and queried, not its size. Each manufacturer and each capacity picks its own. In the mode that shares space with user data, the buffer lives in cells that could otherwise be occupied. That the available buffer shrinks when storage is nearly full is plausible given this design, but it is unverified in the sources consulted.

**What is flushed while idle gets written again.** Every piece of data that goes through the buffer is programmed twice: once in SLC and once in TLC. KIOXIA warns that WriteBooster increases the write amplification factor and recommends enabling it only when high bandwidth is needed. In simulations of a hybrid SSD under daily use, Yang and colleagues obtained write amplification above 1.9.

**Idle time matters.** If the phone is never idle, the buffer is not emptied and the next burst starts in slow mode. On the 500 GB SSD that Yang and colleagues measured, a continuous sequential write slowed down after about 65 GB. With pauses between bursts, it held around 1090 MB/s beyond that figure.

**Not every slowdown is the buffer.** The operating system's RAM cache absorbs the first data before it reaches storage, which also makes the start look faster. Storage can cut its performance because of temperature: UFS 3.1 added a notification to tell the host about that throttling (JEDEC). And the cable, the source computer or the network may be slower than the storage itself.

**The buffer wears too.** Buffer cells receive many more cycles than the rest. That is why the standard includes a separate lifetime indicator for the buffer, in 10% steps.

**QLC makes it worse.** With 4 bits per cell there are 16 levels, and programming is slower still: 2 to 3 ms according to the cited review. The more bits per cell, the bigger the gap between speed with the buffer and without it.

## Practical consequences

For the person using the phone, the advertised write speed mostly describes bursts. Recording high-resolution video for a long time, installing a game of many gigabytes or copying a whole folder are cases where the buffer can run out. From then on, TLC-mode speed is what counts.

Leaving the phone idle between large copies gives the controller time to empty the buffer. The next burst starts fast again.

For the person designing the device, the buffer is a trade-off between three things. More buffer gives longer bursts at high speed. But it also takes cells that could hold three times as much data, and it adds writes that wear the flash. That is why the standard lets the host decide when to enable it and when to allow flushing.

## Frequently asked questions

### Is this the same as the operating system's RAM cache?

No. The RAM cache is volatile memory next to the processor: if the phone crashes, whatever was there is lost. The SLC buffer is inside the flash itself and is non-volatile. Data written to it is already stored, just not yet in its final three-bit format.

### Why not build all storage in SLC mode, if it is faster?

Because the same cells would hold a third of the data. A 256 GB TLC chip used entirely in one-bit mode would store about 85 GB (rough figure, this article's own arithmetic). The industry chose density and uses SLC mode only as a buffer.

### Does WriteBooster wear out the storage sooner?

Somewhat, yes, because each piece of data is written twice. Cells in SLC mode withstand more cycles than in TLC mode (KIOXIA), and the standard tracks buffer wear separately. The overall effect depends on how much data goes through the buffer and on the manufacturer's policy, which is not published.

### Is this the same as thermal throttling?

No. Running out of buffer is a capacity issue: there is no fast space left. Thermal throttling is decided by the controller to avoid overheating, and it can happen with the buffer half empty. Both can coincide during a long copy.

## Sources

- [JEDEC — Publishes Update to Universal Flash Storage (UFS) Standard (30 January 2020)](https://www.businesswire.com/news/home/20200130005626/en/JEDEC-Publishes-Update-Universal-Flash-Storage-UFS). JESD220E (UFS 3.1) announcement: Write Booster as a non-volatile SLC cache, performance throttling notification for temperature, and Host Performance Booster.
- [The Linux Kernel — ABI: sysfs-driver-ufs](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-driver-ufs). WriteBooster attributes: enabling (`wb_on`), dedicated or shared buffer (`wb_type`), user space reduction or "preserve user space" (`wb_sup_red_type`), free buffer (`wb_avail_buf`), flushing when the queue is empty and during hibernate, lifetime in 10% steps, and the example 0400h = 4 GB (`wb_buf_alloc_units`).
- [KIOXIA — WriteBooster Feature Tech Brief](https://kioxia.com/content/dam/kioxia/en-us/business/memory/mlc-nand/asset/KIOXIA_WriteBooster_Feature_Tech_Brief.pdf). pSLC buffer in a TLC device, overflow to the TLC area with a performance drop, enable and flush flags, higher write amplification, and over 1 GB/s with WriteBooster.
- [KIOXIA — UFS FAQ](https://kioxia.com/content/dam/kioxia/en-us/business/memory/mlc-nand/asset/KIOXIA_UFS_FAQ.pdf). Temporary writing at 1 bit per cell instead of 3, and consolidation into TLC while idle with no permanent loss of capacity.
- [Kingston — UFS 3.1 UFSnnn-CY14-02N01, datasheet v1.0 (2025)](https://www.mouser.com/datasheet/2/1389/Kingston_03_06_2025_UFSnnn_CY14_02N01_v1_0-3572225.pdf). Section 2.2: "Write Booster value" and "Typical value" sequential speeds for 64, 128 and 256 GB on 2 lanes HS-Gear 4; note on "preserve user space" mode and buffer lifetime.
- [Cai, Y., Ghose, S., Haratsch, E. F., Luo, Y., Mutlu, O. — Error Characterization, Mitigation, and Recovery in Flash-Memory-Based Solid-State Drives. Proceedings of the IEEE, 2017](https://arxiv.org/abs/1706.08642). SLC/MLC/TLC voltage windows (section 3.1), ISPP, two-step and foggy-fine programming with SLC buffers (3.4), shrinking margins (1).
- [Grupp, L. M., Davis, J. D., Swanson, S. — The Bleak Future of NAND Flash Memory. USENIX FAST, 2012](https://static.usenix.org/events/fast12/tech/full_papers/Grupp.pdf). Each extra bit per cell multiplies write latency by 4 (introduction), and narrow distributions lengthen programming (section 2).
- [Ren et al. — Device-Level Optimization Techniques for Solid-State Drives: A Survey. arXiv:2507.10573](https://arxiv.org/abs/2507.10573). SLC, MLC, TLC and QLC program-time ranges compiled from earlier studies (section 4.3). Preprint review.
- [Yang, X., Zheng, J., Gao, C. — In-place Switch: Reprogramming based SLC Cache Design for Hybrid 3D SSDs. arXiv:2409.14360](https://arxiv.org/abs/2409.14360). Slowdown after ~65 GB on a 500 GB SSD, ~1090 MB/s with pauses, and write amplification above 1.9 in simulation. Preprint.
