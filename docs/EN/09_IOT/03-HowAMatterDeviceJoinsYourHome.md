---
title: "How does a Matter device join your home just by scanning its QR code?"
section: "09_IOT"
language: "en"
status: "published"
order: 3
depth: "intermediate"
summary: "A Matter device's QR code holds an 8-digit secret. Your phone uses it to open an encrypted channel with the device without ever sending that code, checks with certificates that the device is a certified product, and hands it a certificate of its own for your home plus the key to your network. From then on the device identifies itself with that certificate and the QR code plays no further part."
prerequisites:
  - "How two devices agree on a secret key over an open channel (article 10·01)"
  - "What a certificate and a chain of trust are (article 10·02)"
translation: "../../ES/09_IOT/03-ComoSeUneUnAparatoMatterATuCasa.md"
---

# How does a Matter device join your home just by scanning its QR code?

## Question and framing

You take a smart plug out of its box. It has a sticker with a QR code. You scan it with your phone and, half a minute later, the plug is on your network, shows up in the app and responds to your commands. You never typed your WiFi password anywhere. Nobody created an account for the plug. The question is what happens in that half minute, and why a printed code is enough to do it securely.

This article explains how a Matter device is added, a process called *commissioning*. It covers what the QR code carries, how the first encrypted connection is set up, how the device is checked for authenticity, and which credentials it receives.

- **Depth:** intermediate. There are bit fields, a message sequence and some cryptography, explained as far as needed.
- **Prerequisites:** it helps to know how two devices agree on a key over a channel everyone can hear, covered in [How do two devices agree on a secret key over a channel anyone can listen to?](../10_SecurityAndCryptography/01-HowTwoDevicesAgreeOnASecretKey.md). Also what a certificate chain is, in [How does your phone know a website is really who it claims to be?](../10_SecurityAndCryptography/02-HowYourPhoneKnowsAWebsiteIsGenuine.md). Why local control needs all this is told in [Why does a smart bulb go through a distant server to turn on from the same room?](01-WhySmartBulbsGoThroughTheCloud.md).
- **Out of scope:** how messages are routed inside a Thread network (see [How does a message hop from device to device in a home Thread network, and what happens if you unplug one?](02-HowMessagesHopThroughAThreadMesh.md)), the Matter data model, remote access through the cloud, and brand comparisons.
- **Reference version:** the figures come from the Matter 1.0 specification (2022). Later versions add features; whether any of these figures has changed has not been checked here.

## Short answer

The QR code carries an 8-digit secret that your phone uses to negotiate a key with the device without ever sending that code, and over that encrypted channel it checks the device's factory certificates and hands it a certificate for your home plus the key to your network; from then on the device identifies itself with that certificate and the QR code is no longer used.

### 60-second summary

The QR code holds 88 bits: vendor and product identifiers, a 12-bit number that tells this device apart from others nearby, and a 27-bit code that is 8 digits long in decimal.

A freshly powered device advertises itself over Bluetooth Low Energy, or over the network if it is wired or already on WiFi. Your phone looks for the advertisement carrying the same 12-bit number it read from the QR code.

Then they run a protocol called PASE. Both sides prove they know the code and derive a session key from it. The code never travels over the air, not even encrypted. An eavesdropper cannot test guesses on their own computer from what they overhear.

Over that encrypted channel, the phone asks the device for its factory certificate and has it sign a random number. That proves it is a certified product from that vendor. Next the device generates a key pair of its own. The phone gives it a certificate for that key, issued for your home, which Matter calls a *fabric*. If needed, it also passes along the WiFi or Thread network key.

The device joins the network, the phone finds it, and they open a new session, this time authenticated with certificates. One last message closes the process. If anything fails before that, a timer undoes every change.

## Mental model

Imagine hiring a concierge for your building. The agency sends you, in a separate envelope, a code word that only you and the candidate know. When they arrive, neither of you says the word out loud. You do an exercise with it that only works if you both know it, and that is useless to anyone listening behind the door.

Once you are sure this is the person from the envelope, you ask for their professional ID, signed by the concierges' guild. You ask them to sign, in front of you, a sentence you have just made up, to check that the ID is theirs. Then you give them a building access card in their name and tell them where the service door is. From that day on they come in with the card. The word in the envelope is no longer used.

The word in the envelope is the QR code. The exercise is PASE. The professional ID is the factory certificate. The access card is your fabric's certificate. The service door is the network credentials.

**Where the analogy breaks down.** A concierge's ID says something about the person. The factory certificate only says that the device is a certified model from a specific vendor. It does not say its software is good or secure. Also, the building card is issued by your own phone or controller, not by a central office. And the word in the envelope never expires: it is printed on the sticker and works again if the device is factory reset.

## Technical mechanism

### 1. What happens in the system

The specification lays commissioning out in 15 steps (Matter 1.0, section 5.5). Grouped:

1. **Discovery.** The device announces that it is ready to be commissioned. The phone, acting as the *commissioner*, finds it (section 5.4).
2. **Encrypted channel from the code (PASE).** Both sides derive session keys from the QR code's secret (section 4.13.1).
3. **Safety net.** When PASE finishes, the device arms a 60 s fail-safe timer on its own. The commissioner extends it with the `ArmFailSafe` command (section 5.5, steps 3 and 4).
4. **Basic data.** The commissioner reads vendor, product and device type, and sets regulatory data such as the country (Google, *Commissioning*).
5. **Attestation.** The commissioner checks that the device is a certified Matter product (section 5.5, step 6; chapter 6).
6. **Fabric credentials.** The device generates a key pair and sends a certificate signing request (CSR). The commissioner obtains an operational certificate (NOC) and installs it with `AddTrustedRootCertificate` and `AddNOC` (steps 7 to 9).
7. **Network.** For a WiFi or Thread device, the commissioner passes the credentials with `AddOrUpdateWiFiNetwork` or `AddOrUpdateThreadNetwork` and asks it to join with `ConnectNetwork` (steps 11 and 12).
8. **Finding it again.** The commissioner looks for the device on the network with DNS-SD and opens a CASE session with it, authenticated with certificates (steps 13 and 14).
9. **Close.** The commissioner sends `CommissioningComplete`. Commissioning ends and the timer is disarmed (step 15).

### 2. What each component does

**The QR code.** It starts with the prefix `MT:` followed by the data in base-38 encoding (section 5.1.3). The fields are as follows (Matter SDK, `SetupPayload.h`):

| Field | Bits | Purpose |
|---|---|---|
| Version | 3 | Code format |
| Vendor ID | 16 | Manufacturer |
| Product ID | 16 | Model |
| Commissioning flow | 2 | Whether powering on is enough or something else is needed |
| Discovery capabilities | 8 | Whether it advertises over BLE, over WiFi (its own access point) or over the IP network |
| Discriminator | 12 | Tells this device apart from others advertising at the same time |
| Setup passcode | 27 | The shared secret |
| Padding | 4 | Fills out the 11 bytes |

That is 88 bits in total, 11 bytes. In base 38 they become 19 characters after the prefix, as in Silicon Labs' example `MT:Y.K9042C00KA0648G00`.

**The manual code.** This is the alternative to the QR code for typing in: 11 or 21 decimal digits. The last one is a check digit computed with the Verhoeff algorithm, which catches typing mistakes (section 5.1.4). The short version carries the setup passcode but only 4 of the discriminator's 12 bits (Matter SDK, `SetupPayload.h`).

**The setup passcode.** It is a 27-bit integer between 00000001 and 99999998 (section 5.1.1.6). Trivial values are banned: the eight repeated digits such as 11111111, plus 12345678 and 87654321 (section 5.1.7.1). It must not be derived from public data such as the serial number or the manufacturing date (section 5.1.7). That leaves about 100 million values, roughly 26.6 bits of entropy.

**The BLE advertisement.** The device broadcasts service data under the 16-bit identifier 0xFFF6, assigned to Matter by the Bluetooth SIG. Inside are the 12-bit discriminator and, optionally, the Vendor ID and Product ID (section 5.4.2.5.6). The phone compares the discriminator with the one in the QR code to know which nearby device to address. Matter uses BLE only as a transport for commissioning (section 4.17).

**PASE: the encrypted channel without sending the code.** PASE uses SPAKE2+, a password-authenticated key exchange (section 3.10; RFC 9383). It works like this:

1. From the code, the commissioner computes two numbers, w0 and w1, with PBKDF2. It uses a per-device salt of 16 to 32 bytes and between 1000 and 100,000 iterations (section 3.9).
2. The device does not store the code. It stores w0 and a value derived from w1, called L. The specification forbids it from storing w1 (section 3.10).
3. The messages are `PBKDFParamRequest`, `PBKDFParamResponse`, `Pake1`, `Pake2` and `Pake3`. The device sends the salt and iteration count if the commissioner does not already have them (section 4.13.1).
4. Each side sends a point on an elliptic curve (NIST P-256) blended with its share of the secret. Then each sends a confirmation that only someone who knows the code can compute.
5. If the confirmations match, both derive three values: one key for each direction and an *AttestationChallenge* that will be used in attestation (section 4.13.1).

Subsequent messages are encrypted with AES-CCM and 128-bit keys (section 3.6).

The idea is the same as in Diffie-Hellman key agreement, with one difference: the code goes into the calculation. An eavesdropper sees curve points but cannot check on their own computer whether a candidate code is right. To test a code they must take part in the protocol, and every failed attempt shows. The device leaves commissioning mode after 20 failed attempts (chapter 5).

**Attestation: checking the device is genuine.** Every device leaves the factory with a Device Attestation Certificate (DAC) and its private key, both unique to that device (chapter 6). The chain has three levels. The DAC is signed by an intermediate certificate for the product (PAI). The PAI is signed by a root certificate (PAA). Everything uses ECDSA with SHA-256 on the P-256 curve (chapter 6).

The commissioner generates a 32-byte random number and sends it. The device uses the DAC key to sign that number, some attestation data and the *AttestationChallenge* from the PASE session (chapter 6). Signing the session's value prevents a signature recorded on another connection from being replayed.

The data includes the *Certification Declaration*. It is a document signed by the Connectivity Standards Alliance (CSA) stating which Vendor ID, Product ID and device type were certified (chapter 6). The commissioner checks the chain up to a PAA in its trust store. The specification recommends that this store include at least the globally trusted PAAs, published in the CSA registry called the DCL (chapter 6; Silicon Labs, *Matter Commissioning*). If the PAA is not approved or a certificate is revoked, commissioning stops (section 5.5).

**The operational certificate (NOC).** The device generates a new key pair, separate from the factory one, and sends the public half in a CSR. The commissioner has your fabric's authority sign it. The NOC carries a Fabric ID and a Node ID, 64 bits each (chapter 6). The commissioner also installs your fabric's root certificate, so the device can recognize the other members (Google, *Commissioning*).

**The network credentials.** For WiFi, the network name and its password. For Thread, the network identifier, the network key and other parameters (Silicon Labs, *Matter Commissioning*). They travel over the already encrypted PASE session.

**CASE: the long-term session.** Once on the network, the commissioner finds the device with DNS-SD. WiFi devices use mDNS and Thread devices register through SRP (Google, *Commissioning*; Silicon Labs, *Matter Commissioning*). Then they open a CASE session. CASE follows the SIGMA design: both sides exchange ephemeral keys and NOC certificates, and sign to prove they hold the key behind their certificate. It takes two round trips (section 4.13.2). From here on, the device always talks to members of your fabric over CASE. PASE is used only during commissioning (section 4.13.1).

**The fail-safe timer.** While it is armed, commissioning changes are provisional. If it expires before `CommissioningComplete`, the device discards credentials and configuration and returns to its previous state (Google, *Commissioning*). That way an interrupted commissioning does not leave the device half set up.

### 3. Key parameters

| Parameter | Value | Source |
|---|---|---|
| QR content size | 88 bits (11 bytes) | Matter SDK, `SetupPayload.h` |
| Setup passcode | 27 bits; 00000001 to 99999998, no trivial values | Matter 1.0, 5.1.1.6 and 5.1.7.1 |
| Discriminator | 12 bits | Matter 1.0, 5.1.1.5 |
| Manual code | 11 or 21 digits, with a Verhoeff check digit | Matter 1.0, 5.1.4 |
| PBKDF2 salt | 16 to 32 bytes, per device | Matter 1.0, 3.9 |
| PBKDF2 iterations | 1000 to 100,000 | Matter 1.0, 3.9 |
| Curve and signature | NIST P-256; ECDSA with SHA-256 | Matter 1.0, 3.10 and chapter 6 |
| Session encryption | AES-CCM, 128-bit key | Matter 1.0, 3.6 |
| Attestation random number | 32 bytes | Matter 1.0, chapter 6 |
| Advertising duration | At least 3 min, at most 15 min | Matter 1.0, 5.4.2.3 |
| BLE advertising interval | 20 to 60 ms for the first 30 s; then 150 to 1200 ms (recommended) | Matter 1.0, 5.4.2.5.3 |
| Failed PASE attempts | Leaves commissioning mode after 20 | Matter 1.0, chapter 5 |
| Initial fail-safe timer | 60 s after PASE, extendable | Matter 1.0, 5.5 |
| Fabric ID and Node ID | 64 bits each | Matter 1.0, chapter 6 |

With about 100 million codes and 20 attempts per window, a nearby attacker guessing at random succeeds with a probability of 2 in 10 million per window. That calculation assumes the device enforces the 20-attempt limit. See the limits below.

### 4. Diagram or flow

```text
 PHONE (commissioner)                         NEW DEVICE
        |                                            |
        |   reads the QR code: VID, PID,             |
        |   discriminator, 8-digit code              |
        |                                            |
        |<======= BLE advertisement 0xFFF6 ==========| discriminator, VID, PID
        |         (20-60 ms for the first 30 s)      |
        |                                            |
        |---- PBKDFParamRequest -------------------->|
        |<--- PBKDFParamResponse (salt, iterations) -|
        |---- Pake1 (point pA) --------------------->|
        |<--- Pake2 (point pB + confirmation cB) ----|
        |---- Pake3 (confirmation cA) -------------->|
        |        session keys + AttestationChallenge |
        |                                            |  fail-safe: 60 s
        |==== from here on, everything encrypted (AES-CCM)
        |---- ArmFailSafe ------------------------->|  extends the deadline
        |---- attestation request (32 bytes) ------>|
        |<--- DAC + PAI + signature + Cert. Decl. ---|
        |   verifies DAC -> PAI -> PAA (store / DCL) |
        |---- CSRRequest -------------------------->|  generates operational key
        |<--- CSR ----------------------------------|
        |---- AddTrustedRootCertificate + AddNOC -->|
        |---- AddOrUpdateWiFi/ThreadNetwork ------->|
        |---- ConnectNetwork ---------------------->|
        |                                            |  joins WiFi / Thread
        |~~~~ DNS-SD: looks for the device ~~~~~~~~~~|
        |<=== CASE (Sigma1, Sigma2, Sigma3) =========>|  NOC certificates
        |---- CommissioningComplete --------------->|  fail-safe disarmed
        |                                            |
   from now on: CASE only. The QR code plays no further part.
```

## Limits, exceptions, and real-world cases

- **The code is short on purpose.** Eight digits fit on a sticker and can be typed by hand. In exchange, security against someone guessing codes depends on the device limiting attempts. A 2025 academic analysis points to the code's low entropy, the fixed per-device salt and weak PBKDF2 parameters. It also found that one certified implementation did not enforce the failed-attempt limit. The issues were disclosed and patched (Duttagupta et al., IACR ePrint 2025/1268). It is a preprint: whether it has passed peer review has not been checked here.
- **The code never expires.** It is printed and fixed. After a factory reset, the same QR code works again. Someone with a photo of the sticker who is within Bluetooth range while the device is in commissioning mode could try to commission it before you do.
- **The commissioning window is short.** The device advertises for no more than 15 minutes and no less than 3 (section 5.4.2.3). Once that passes, commissioning mode has to be re-entered, often by power-cycling.
- **Attestation does not prove the device is secure.** It proves the hardware holds a vendor's key and that the model was certified. A certified device can still have software flaws.
- **Whether the commissioner checks the DCL online depends on the implementation.** The specification asks for a trust store with the global PAAs, but not how it is kept current. When each platform updates its store has not been checked here: **unverified**.
- **One device, several fabrics.** Adding the device to a second system does not use the QR code. An administrator that already controls it tells it, over CASE, to open a commissioning window. It picks a new random code and sends the device only its verifier, never the code. Then it shows that temporary code in its app for the second system to scan (section 5.6.3).
- **Thread requires BLE.** A Thread device fresh out of the box has no IP network to advertise on. That is why Thread devices must support BLE for commissioning (Silicon Labs, *Matter Commissioning*).
- **Not everything goes over BLE.** A device with a network cable advertises over DNS-SD with the `_matterc._udp` service. A WiFi device can bring up its own open access point, named along the lines of `MATTER-ddd-vvvv-pppp` (sections 5.3.1 and 5.4.2.6).

## Practical consequences

- **Keep the sticker or the box.** After a reset you need the same code. Without it, the device cannot be commissioned again.
- **Do not post the QR code.** A photo of the device with the sticker visible gives the code away. The risk is small outside commissioning mode, but the sticker cannot be changed.
- **The WiFi password does not travel over the air in the clear.** It goes from the commissioner to the device inside the PASE session, already encrypted. What the device's firmware does with it afterwards is a separate question.
- **A failed commissioning leaves nothing behind.** The timer undoes the changes. That is why simply trying again usually works.
- **For the device designer,** the challenge is manufacturing millions of units with a different code, a different salt and a different DAC in each, without the code being derivable from the serial number.

## Frequently asked questions

### Does the QR code contain my WiFi password?

No. The vendor prints the QR code and knows nothing about your network. It contains product identifiers, the discriminator and the setup passcode. Your phone sends the WiFi password later, inside the encrypted channel.

### Is this the same as pairing a device over Bluetooth?

No. Bluetooth pairing sets up a relationship between two devices to talk over Bluetooth. Matter uses BLE only as a temporary cable during commissioning. Security comes from PASE and Matter's certificates. Once done, the device talks over WiFi, Thread or Ethernet.

### If someone records the whole radio exchange, can they extract the code?

Not from the recording. SPAKE2+ is designed so that what travels over the air does not let anyone test codes offline. To test a code you must take part in the protocol with the device, and every failed attempt counts.

### Why are there two sessions, PASE and CASE?

Because they answer different questions. PASE says "we both know this code". It is used once, while the device still has no identity in your home. CASE says "we both hold certificates from this fabric". It is used from then on and does not depend on a code someone might have photographed.

## Sources

- Connectivity Standards Alliance. *Matter Specification, Version 1.0: Core Specification*, document 22-27349 (2022). Sections 3.6, 3.9, 3.10, 4.13, 4.17, 5.1, 5.3, 5.4, 5.5, 5.6 and chapter 6. Public copy consulted: <https://cdn.sparkfun.com/assets/home_page_posts/6/2/4/6/Matter-1.0-Core-Specification.pdf>
- Project CHIP (Matter SDK). `src/setup_payload/SetupPayload.h`. <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/d92034510438baf1d94d47458e97ef3f6a5ce634/src/setup_payload/SetupPayload.h>
- Project CHIP (Matter SDK). *SPAKE2+ Python Tool* (`scripts/tools/spake2p`). <https://pigweed.googlesource.com/third_party/github/project-chip/connectedhomeip/+/HEAD/scripts/tools/spake2p>
- Google Home Developers. *Matter Primer*: "Commissioning". <https://developers.home.google.com/matter/primer/commissioning>
- Silicon Labs. *Matter Commissioning* (Matter 2.7.0). <https://docs.silabs.com/matter/2.7.0/matter-overview-guides/matter-commissioning>
- Taubert and Wood. *RFC 9383: SPAKE2+, an Augmented Password-Authenticated Key Exchange (PAKE) Protocol* (September 2023). <https://www.rfc-editor.org/rfc/rfc9383.html>
- Duttagupta, Kolozyan, Nicolas, Preneel and Singelée. *What's the Matter? An In-Depth Security Analysis of the Matter Protocol*. IACR Cryptology ePrint Archive, 2025/1268. <https://eprint.iacr.org/2025/1268>
