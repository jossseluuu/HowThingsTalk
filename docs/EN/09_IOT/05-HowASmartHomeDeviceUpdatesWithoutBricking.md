---
title: "How does a smart home device update its firmware without ending up useless if something fails halfway?"
section: "09_IOT"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "The device never writes the new version over the one it is running. It downloads the whole image into a separate area of its memory, checks that the signature belongs to its manufacturer and that the version number is higher, and only then reboots into it. The bootloader runs it on trial: if the new version does not confirm itself, the next reboot goes back to the previous one. A power cut at any point always leaves a valid version to boot from."
prerequisites:
  - "What Matter is and how a device joins your home (article 09·03)"
  - "What a digital signature and a certificate are (article 10·02)"
  - "What firmware and flash memory are (the essentials are explained in the article)"
translation: "../../ES/09_IOT/05-ComoSeActualizaUnAparatoDeCasaSinQuedarseInservible.md"
---

# How does a smart home device update its firmware without ending up useless if something fails halfway?

## Question and framing

A bulb, a smart plug or a door sensor runs a small program called firmware. The manufacturer fixes and improves it for years. The device has to replace it on its own, with no screen and nobody watching. And anything can happen halfway: a power cut, someone flipping the wall switch, a radio that loses its link. The question is how that program gets replaced without turning the device into an object that no longer boots.

This article follows the whole journey in a Matter device: who decides there is a new version, how it travels over the network, how it is checked for authenticity and how it is installed. As the example bootloader it uses MCUboot, an open project widely used on this kind of chip.

- **Depth:** intermediate. There are protocol messages, memory areas and a few calculations.
- **Prerequisites:** it helps to know how a device enters your Matter home, explained in [How does a Matter device join your home just by scanning its QR code?](03-HowAMatterDeviceJoinsYourHome.md). For digital signatures, see [How does your phone know a website is really who it claims to be?](../10_SecurityAndCryptography/02-HowYourPhoneKnowsAWebsiteIsGenuine.md). What flash is gets explained here as far as needed.
- **Out of scope:** phone or computer updates; each brand's proprietary systems outside Matter; Zigbee; and how a manufacturer publishes an update.

## Short answer

The device never overwrites the version it is running: it downloads the new one into a separate area, checks that its manufacturer signed it and that it is newer, boots it on trial and goes back to the previous one if the new version does not confirm that it works.

### 60-second summary

A Matter device regularly asks a device in the home, usually the smart speaker or hub, whether a new version exists. In Silicon Labs' examples it does so every 24 hours.

That device, the provider, looks in a public ledger run by the Connectivity Standards Alliance. There the manufacturer has recorded each version with its download address and the SHA-256 digest of the file. The provider downloads the file and passes it to the device over the home network, via WiFi or Thread.

The device stores the new version in a second area of its memory. The one it is running is left untouched. If the download is interrupted, nothing breaks: it keeps working on the usual version.

Once the download is complete, the provider gives permission to install and the device reboots. At boot, the bootloader checks the digest and the manufacturer's digital signature. If anything does not match, it does not run the image.

If everything matches, the new version boots, but on trial. The new version has to mark itself as good. If it does not, the bootloader goes back to the previous version on the next reboot. On top of that, only higher version numbers are accepted, so nobody can slip in an old version with known flaws.

## Mental model

Picture a kitchen that has to be renovated without leaving the family unable to cook. Instead of ripping out the old kitchen, the new one is built in full in the garage. An inspector checks that the units carry the manufacturer's seal. Only then are they swapped. For the first week the old kitchen stays in the garage. If the new one causes trouble, the old one goes back in.

The garage is the second memory area. The seal is the digital signature. The trial week is the trial boot that has to be confirmed.

**Where the analogy breaks.** A kitchen inspector judges whether the work is good. The bootloader judges nothing: it only checks that the file is exactly the one the manufacturer signed. A signed version with a programming bug passes the check just the same. Also, memory has no spare garage: the second area takes almost as much space as the program itself, and "swapping" is a sector-by-sector copy that can be interrupted halfway. The system is designed to resume that copy where it left off.

## Technical mechanism

### 1. What happens in the system

Matter calls this process over-the-air (OTA) software update. There are two roles. The device being updated is the *OTA Requestor*. The device that serves it the image is the *OTA Provider*, usually a hub or smart speaker (Nordic, *Matter OTA*). A Google hub, for instance, acts as a provider (Google Home Developers, *Overview of OTA*).

1. **Ask.** The device periodically sends the provider a `QueryImage` command. It includes its manufacturer identifier (Vendor ID), its product identifier (Product ID), its current version and the download methods it supports (Project CHIP, `OTAProvider.xml`). In production, the device gets the provider's address from the controller and asks every 24 hours (Silicon Labs, *OTA Software Update*).
2. **Look up.** The provider checks the Connectivity Standards Alliance ledger, the *Distributed Compliance Ledger* (DCL), for a newer version of that product. The manufacturer can also publish it through a specific ecosystem's console (Google Home Developers, *Overview of OTA*).
3. **Reply.** The provider answers with `QueryImageResponse`. It can say there is an update, that it is busy or that there is nothing (Project CHIP, `OTAProvider.xml`). If there is one, the reply includes the image address, the version number and a token (`UpdateToken`) that identifies this update.
4. **Download.** The provider fetches the image from the manufacturer's server over HTTP and passes it to the device with BDX (*Bulk Data Exchange*), a Matter transfer protocol based on TFTP. The download runs in the background (Nordic, *Matter OTA*). The device writes what it receives into a memory area separate from the one it executes.
5. **Ask for permission.** With the full image in hand, the device sends `ApplyUpdateRequest`. The provider replies with one of three actions: proceed, wait or discontinue (Project CHIP, `OTAProvider.xml`). That permission can depend on user approval, or the user can delegate it to the provider (Nordic, *Matter OTA*).
6. **Reboot and install.** The device reboots. The bootloader checks the new image and installs it (Nordic, *Matter OTA*).
7. **Confirm.** The new version boots on trial, runs its checks and marks itself as good. It then sends `NotifyUpdateApplied` to the provider with its new version number (Project CHIP, `OTAProvider.xml`; Nordic, *Testing and confirming application updates*).

### 2. What each component does

**The Alliance ledger (DCL).** For each version of a model, the manufacturer can record the image address (`otaURL`), its size, its digest (`otaChecksum`) and the digest algorithm. The algorithm is given as a number from the IANA registry; 1 is SHA-256. If the address, the digest or the algorithm is given, all three must be. The ledger also records which versions the image can be applied to (`minApplicableSoftwareVersion` and `maxApplicableSoftwareVersion`). An entry's version number cannot be changed afterwards (CSA, *DCL transactions*). So any provider can check that the downloaded file is the one the manufacturer registered.

**The image header.** A Matter OTA file starts with a fixed identifier, its total size, the header size and a TLV-encoded header. The header carries, among other data, the version, the Vendor ID and the Product ID. Then comes the payload, the firmware itself (Nordic, *Matter OTA*). The provider uses the header to validate the image before sending it.

**The manufacturer's signature.** The manufacturer signs the payload and the device must validate that signature before applying it. Google attributes this to section 11.19.4.2 of the specification and notes that its console does not perform this check on the manufacturer's behalf (Google Home Developers, *Overview of OTA*). The signature is therefore checked by the device itself, using the public key it carries. The provider only carries the file.

**BDX.** This is the protocol that moves the bytes. It is based on TFTP, imposes no file format and allows arbitrary metadata (Nordic, *Matter OTA*). Addresses look like `bdx://<node-id>/<file>`, where the node is the provider itself (matter.js, *QueryImageResponse*). Synchronous mode is mandatory. Asynchronous mode and direct HTTPS are optional (Project CHIP, `OTAProvider.xml`).

**The two memory areas.** MCUboot splits flash into a primary slot, the one that runs, and a secondary slot, which receives the candidate image. It can also use an auxiliary swap area (*scratch*) (MCUboot, *Boot Loader design*). On some chips the secondary slot lives in external flash: Nordic stores the downloaded image there (Nordic, *Matter OTA*). Silicon Labs, in its example binaries, reserves a 548,864-byte slot for it and warns that it must not overlap the running program or the data memory (Silicon Labs, *OTA Software Update*).

**The bootloader.** It is the first thing that runs after a reset and decides which code boots (RFC 9019). MCUboot checks the candidate image: a magic number, its metadata table and a matching SHA-256 digest. Then it verifies the signature, which can be 2048- or 3072-bit RSA, 224- or 256-bit ECDSA, or Ed25519 (MCUboot, *Boot Loader design*). Silicon Labs uses a different bootloader, the Gecko Bootloader, which authenticates the signed image in the same way (Silicon Labs, *OTA Software Update*).

**The trial boot.** The new image is marked as pending in test mode. After the reset, MCUboot validates it and boots it, but as temporary. The application runs its own checks, such as connectivity, sensors and configuration. If all is well, it confirms itself with a call (`boot_write_img_confirmed()`). If it is never confirmed, MCUboot reverts to the last confirmed image on the next reset (Nordic, *Testing and confirming application updates*). At the end of each slot there is a record, the *image trailer*, with an image-confirmed flag (*image-ok*) (MCUboot, *Boot Loader design*).

### 3. Key parameters

**Matter messages and fields.** From the data model of the OTA provider cluster (Project CHIP, `OTAProvider.xml`; matter.js, *QueryImageResponse*):

| Element | Values |
|---|---|
| `QueryImageResponse` status | 0 update available · 1 busy · 2 not available · 3 download protocol not supported |
| `ApplyUpdateResponse` action | 0 proceed · 1 wait at least the given time · 2 discontinue |
| Download methods | Synchronous BDX (mandatory) · asynchronous BDX · HTTPS · vendor-specific |
| `DelayedActionTime` | Minimum wait in seconds before asking again or downloading |
| Image address | Up to 256 characters |
| `UpdateToken` | 8 to 32 bytes |

**The version rule.** The device can only move to a higher version number. If several newer ones exist, it takes the highest, skipping those in between (Google Home Developers, *Overview of OTA*). In Silicon Labs' examples, the new image must have a higher version than the running one (Silicon Labs, *OTA Software Update*).

**The memory cost.** The secondary slot has to hold a whole image. In practice, the device needs flash for the running program and for another one of similar size. That is the price of never overwriting the good version.

**How long it takes, at least.** Thread transmits at 250 kbit/s in the 2.4 GHz band (Nordic, *nRF52840 Product Specification*). A file filling Silicon Labs' 548,864-byte slot is 4.39 million bits. With the whole channel to itself and no headers or acknowledgements, it would take 17.6 s. That is only a calculated lower bound. The real duration is considerably longer because of headers, acknowledgements, sharing the channel with other devices and hops between routers; its real order of magnitude is not verified in the cited sources. Over WiFi the rate is much higher and the download shorter.

**Recovering from cuts during the swap.** MCUboot stores the swap status, sector by sector, at the end of the slots. If the device loses power halfway, it reads that status on the next boot and resumes the swap where it stopped (MCUboot, *Boot Loader design*).

### 4. Diagram or flow

```text
 MANUFACTURER      DCL LEDGER            PROVIDER (hub)             DEVICE (Requestor)
 SERVER            (version, URL,                                  flash: [A: v1 running]
                    SHA-256)                                              [B: empty     ]
                                               ◄──── QueryImage (VID, PID, v1) ─────
                        ◄── v2 exists? ─────
                        ─── yes: URL+digest►
     ◄──── HTTP GET ──────────────────────────
     ───── image v2 ─────────────────────────► checks digest and header
                                               ───── QueryImageResponse (avail, v2) ►
                                               ═════ BDX: blocks of v2 ════════════► writes into B
                                                                                   (A still running)
                                               ◄──── ApplyUpdateRequest ────────────
                                               ───── ApplyUpdateResponse: proceed ──►
                                                                                   reboot
                                                                                     │
                                                                     BOOTLOADER ◄────┘
                                                              B digest and signature valid?
                                                                no  ──► boots A (v1)
                                                                yes ──► boots v2 ON TRIAL
                                                                         │
                                                              does v2 confirm itself?
                                                                yes ──► v2 becomes permanent
                                                                no  ──► next reboot: back to v1
                                               ◄──── NotifyUpdateApplied (v2) ──────
```

What happens if power goes out at each stage:

```text
 During the download        → B is half written; A intact. The device boots v1.
 During the swap            → the sector-by-sector status lets it resume.
 With v2 just booted        → v2 is not yet confirmed; on the next reboot, v1.
 With v2 confirmed          → v2 is now the good version.
```

## Limits, exceptions, and real-world cases

- **A signature does not guarantee the program works.** It only guarantees it is the one the manufacturer signed. If the signed version has a bug its own checks do not catch, it will confirm itself anyway. Automatic rollback only protects against failures the new version detects or that stop it from confirming.
- **Hanging is not the same as rebooting.** The return to the previous version happens "on the next reset". If the new version locks up without rebooting, something has to trigger that reset, usually the chip's watchdog timer. The cited sources do not detail this point; it depends on each device's design.
- **Not every mode can go back.** MCUboot can be configured to overwrite directly, without swapping. It is simpler, but that mode does not support reverting (MCUboot, *Boot Loader design*; Nordic, *Testing and confirming application updates*).
- **There is no undo button on the network side.** Google's platform does not allow withdrawing a version or rolling back. To revert, the manufacturer has to publish the old firmware under a higher version number (Google Home Developers, *Overview of OTA*).
- **Protection against old versions is a requirement.** The IETF firmware update architecture requires that an old manifest and firmware, even if valid, cannot trick the device into installing them (RFC 9019). Matter's "higher versions only" rule answers that.
- **A battery device takes longer.** A sleepy sensor only listens now and then, as explained in [How does a smart home sensor last for years on a coin cell while staying connected to the network?](04-HowSmartHomeSensorsLastYearsOnABattery.md). Receiving hundreds of kilobytes forces it to wake up far more than usual. How long that takes and how much battery it uses is not verified in the cited sources.

## Practical consequences

- **Unplugging halfway usually breaks nothing.** With this design, a cut during the download or the swap always leaves a bootable version. The worst expected case is repeating the download.
- **Updates arrive unannounced and unhurried.** With one query every 24 hours in Silicon Labs' examples, a new version can take a day to start downloading. A device that "hasn't updated yet" is usually a matter of schedule, not a fault.
- **The home hub is part of the mechanism.** Without an OTA provider in the Matter home, the device has nobody to ask through this path.
- **The designer pays in memory.** Reserving a second area the size of the program makes the chip more expensive or requires external flash.
- **The manufacturer's signing key is critical.** Whoever holds it can produce firmware the devices will accept. Guarding it is the foundation of the whole fleet's security.

## Frequently asked questions

### Can the hub modify the firmware along the way?

Not without it being noticed. The hub only carries the file. The device checks the manufacturer's signature with the public key it carries. An altered file fails that check, even if it comes from a provider in your own home.

### Is this the same as a phone update?

The underlying idea is the same: a signed image, a separate area and the ability to go back. The scale and who starts it are different. In Matter, the device asks a device in the home and the image travels over the local network, sometimes over Thread at 250 kbit/s.

### If the image is encrypted, is a signature still needed?

Yes. They are different guarantees. Encryption stops the content from being read; the signature guarantees who made it and that it has not changed. The IETF architecture requires authenticity and integrity and leaves confidentiality optional (RFC 9019).

### Why can't it go back to an older version if I like the new one less?

Because accepting old versions would open the door to reinstalling one with known security flaws. Automatic rollback exists only during the trial boot, before the new version confirms itself.

## Sources

- Project CHIP (Connectivity Standards Alliance). Matter data model: `data_model/clusters/OTAProvider.xml`. Commands, fields, statuses, actions and download methods of the OTA provider cluster. <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/45f409065c18c6de2451f157bcc99350446967ee/data_model/clusters/OTAProvider.xml>
- matter.js. *QueryImageResponse* (Matter Specification v1.3, Core, § 11.20.6.5.2). Unit of `DelayedActionTime` and format of `bdx://` addresses. <https://matter-js.github.io/docs/interfaces/_project_chip_matter_js.cluster.OtaSoftwareUpdateProvider.QueryImageResponse.html>
- Nordic Semiconductor. *nRF Connect SDK Matter add-on*: "Matter OTA". Roles, flow, image format, BDX and use of MCUboot and external flash. <https://nrfconnectdocs.nordicsemi.com/addons/ncs-matter/latest/matter/overview/dfu.html>
- Nordic Semiconductor. *nRF Connect SDK*: "Testing and confirming application updates". Trial boot, confirmation and rollback. <https://nrfconnectdocs.nordicsemi.com/ncs/latest/nrf/app_dev/bootloaders_dfu/mcuboot_nsib/bootloader_dfu_testing_confirming.html>
- Google Home Developers. *Overview of OTA*. Higher-version rule, signature validated by the device and no rollback on the platform. <https://developers.home.google.com/matter/ota>
- Silicon Labs. *Matter OTA Software Update* (Matter 2.9.0). Query every 24 hours, signed image, higher version and storage slot size. <https://docs.silabs.com/matter/2.9.0/matter-ota/02-ota-software-update>
- Connectivity Standards Alliance. *Distributed Compliance Ledger*: "Transactions" (`ADD_MODEL_VERSION`, `EDIT_MODEL_VERSION`). OTA fields of each version and which ones can be edited. <https://github.com/zigbee-alliance/distributed-compliance-ledger/blob/master/docs/transactions.md>
- MCUboot. *Boot Loader* (design document). Slots, image trailer, swap types, power-loss recovery and signature algorithms. <https://review.trustedfirmware.org/plugins/gitiles/mirror/mcuboot/+/f99a4c790a6b4f508938f36e811c80ae1f25c2a3/docs/design.md>
- IETF. *RFC 9019: A Firmware Update Architecture for Internet of Things* (April 2021). Manifest, verification before installing, power failures and protection against old versions. <https://www.rfc-editor.org/rfc/rfc9019.html>
- Nordic Semiconductor. *nRF52840 Product Specification*: key features. 250 kbit/s IEEE 802.15.4 data rate. <https://docs.nordicsemi.com/r/bundle/ps_nrf52840/page/keyfeatures_html5.html>
