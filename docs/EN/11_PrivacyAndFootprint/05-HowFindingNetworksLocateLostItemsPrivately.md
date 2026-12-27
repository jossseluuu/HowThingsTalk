---
title: "How do strangers' phones find your lost item without anyone else learning where it is?"
section: "11_PrivacyAndFootprint"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "A tracker or a lost phone broadcasts over Bluetooth a public key that changes every so often. Any nearby phone on the network encrypts its own position with that key and uploads it to the server, indexed by a hash of the key. Only the owner, who holds the private key all the others derive from, can work out which hashes to ask for and decrypt the reports. The server stores data it cannot read. The limits lie in the metadata and in the trade-off with detecting trackers used to follow someone."
prerequisites:
  - "Public-key cryptography and elliptic-curve key exchange (article 10·01)"
  - "Rotating identifiers to prevent tracking (article 11·01)"
  - "What a Bluetooth Low Energy advertisement is"
translation: "../../ES/11_PrivacidadYHuella/05-ComoSeEncuentraUnObjetoPerdidoSinRevelarDondeEsta.md"
---

# How do strangers' phones find your lost item without anyone else learning where it is?

## Question and framing

You leave your keys, with a tracker on them, in a café. The tracker has no GPS and no internet connection. Even so, hours later the app shows you on a map where they are. That position was sent by some stranger's phone that walked past. This article asks how that works without turning into a surveillance system. How can a stranger's phone report where your item is without knowing whose it is? And how can the server store that report without being able to read it?

The article explains the design of crowd-sourced finding networks. The best-documented case is offline finding in Apple's Find My network, which Apple describes in its security guide and which a team at TU Darmstadt analysed in detail. It also draws on Google's Find Hub network and on the IETF draft on unwanted location trackers (DULT), which Apple and Google back for compatible accessories. It is not a how-to guide and does not compare products. It does not explain how to defeat these protections.

The depth is intermediate. It helps to know what a public and private key pair is, and how two devices agree on a secret using elliptic curves, as explained in [article 10·01](../10_SecurityAndCryptography/01-HowTwoDevicesAgreeOnASecretKey.md). The idea of changing an identifier so it cannot be followed appears in [article 11·01](01-WhyPhonesRandomizeTheirMACAddress.md), applied to the WiFi MAC address.

## Short answer

The item broadcasts a public key that changes often; nearby phones encrypt their position with it, and only the owner, who can recompute all those keys, knows which reports to ask for and how to decrypt them.

### 60-second summary

When the item is set up, the owner's phone generates an elliptic-curve key pair and a secret. From these comes a chain of derived keys, one per time interval. The item broadcasts the current interval's public key over Bluetooth. On Apple devices, that key changes roughly every 15 minutes.

A phone on the network that picks up the broadcast does not know whose item it is. All it has is a public key. It uses that key to encrypt its own position and uploads the result to the server. As the report's label it uses a SHA-256 hash of that key.

The owner knows the original private key and the secret. They can recompute every key from the last few days, together with its hash and its private key. They ask the server for the reports under those hashes and decrypt them on their own phone. The server holds reports it cannot decrypt and labels it cannot link to each other.

Privacy has a price. If the key changes very often, nearby phones also cannot detect that someone else's tracker is travelling with you. That is why the IETF draft has a tracker that is away from its owner change identifier only once every 24 hours, and play a sound.

## Mental model

Imagine leaving a stack of envelopes in the café, each with an open padlock. Each envelope has a number written on it. Whoever finds your keys puts a note with the place and time into an envelope, snaps the padlock shut and drops it in a public mailbox. The mailbox sorts envelopes by their number. You hold the only key that opens those padlocks, and a list of the numbers you care about. You stop by the mailbox, collect the envelopes on your list and open them at home. The postman has seen sealed envelopes with numbers that mean nothing to him.

The analogy breaks in three places. First, there is no stack of envelopes: the "padlock" is a public key the item broadcasts by radio, and anyone can seal as many envelopes with it as they like. Second, the envelope number is not arbitrary. It is a cryptographic hash of the key itself, and number and padlock change together every few minutes following a rule only you can reproduce. Third, the mailbox is not as blind as a postman. It knows when envelopes arrive, from which connection, and which account asks for which numbers. That metadata is the weak point of the design.

## Technical mechanism

### 1. What happens in the system

The process has five phases. It is described with Apple's details, which are the best documented.

1. **Setup.** When finding is enabled, the owner's device generates a key pair {d, P} on the P-224 elliptic curve and a 256-bit secret SK₀. A counter *i* starts at zero. Apple states that neither the key pair nor the secret is sent to Apple. They are synced between the owner's devices through iCloud Keychain, end-to-end encrypted (Apple security guide).
2. **Broadcast.** In each interval, the item computes a derived public key Pᵢ and broadcasts it over Bluetooth Low Energy. According to Apple, the key is replaced "approximately every 15 minutes". According to TU Darmstadt, an offline Apple device sends one advertisement every 2 s (Heinrich et al., section 6.2).
3. **Detection and encryption.** A device on the network picks up the advertisement and reads Pᵢ. It generates an ephemeral key pair, fresh for that advertisement. With it and Pᵢ it computes a shared secret by elliptic-curve Diffie-Hellman. From that secret it derives an AES key and encrypts its own position. This scheme is called ECIES (Heinrich et al., section 6.1).
4. **Upload.** The finding device uploads the encrypted report. The index is SHA-256(Pᵢ). Reports are batched before being sent. In the study, the median delay between creation and upload was about 26 minutes (Heinrich et al., section 6.3).
5. **Retrieval.** The owner's app recomputes the keys for the period it wants to query, derives the hashes SHA-256(Pᵢ) and requests them from the server. It decrypts each report with the matching private key dᵢ. If there are several reports, it combines their positions (Apple security guide). In the study, the server kept reports for seven days (Heinrich et al., section 6.4).

### 2. What each component does

**The key chain.** Everything depends on the owner being able to reproduce a sequence of keys that nobody else can link. In the TU Darmstadt analysis, the secret advances at each step through a key derivation function (KDF): SKᵢ = KDF(SKᵢ₋₁, "update"). Each SKᵢ yields two numbers, uᵢ and vᵢ. The interval's private key is dᵢ = d·uᵢ + vᵢ, and the public key is Pᵢ = dᵢ·G, where G is the curve's generator point (Heinrich et al., section 6.1). The KDF is ANSI X9.63 with SHA-256. Without SK₀ there is no way to get from one public key to the next. Apple sums it up this way: the derivation is designed so that the various Pᵢ cannot be linked to the same device.

**The Bluetooth advertisement.** A classic BLE advertisement is short. Apple explains that it chose the P-224 curve so the public key fits in a single advertisement. The key takes 28 bytes, the X coordinate of the point. The first 6 bytes are used as the advertisement's Bluetooth address, and the rest goes into the manufacturer data (Heinrich et al., table 2). So when the key changes, the radio address changes too. No fixed identifier is left to follow.

**The encrypted report.** In the format TU Darmstadt describes, each report takes 88 bytes:

| Field | Size |
|---|---|
| Timestamp (seconds since 1 January 2001) | 4 bytes |
| Confidence | 1 byte |
| Finder's ephemeral public key | 57 bytes |
| Encrypted position (latitude, longitude, accuracy, status) | 10 bytes |
| AES-GCM authentication tag | 16 bytes |

The timestamp and the ephemeral key are sent in the clear. The position is encrypted, and the tag prevents it from being altered unnoticed.

**The server.** It stores reports indexed by SHA-256(Pᵢ). It does not have dᵢ, so it cannot decrypt them. Apple puts it this way: "Apple never has the decryption key". Nor can it compute the next key from one it has seen, because it does not have SK₀.

**The finding device.** It does not know who owns the item and receives nothing in return. Apple states that it does not know who found the item or whose device was found, and that finder traffic carries no authentication information.

**The owner.** They are the only one who can turn the counter *i* into keys and hashes. That is why only they know what to ask for. Querying seven days with 15-minute keys takes 4 × 24 × 7 = 672 keys (Heinrich et al., section 10.1).

### 3. Key parameters

| Parameter | Value | Scenario and source |
|---|---|---|
| Curve and size of the broadcast key | P-224, 28 bytes | Apple Find My (security guide; Heinrich et al., 6.2) |
| Initial secret | 256 bits | Apple Find My (security guide) |
| Key rotation | ~15 min | Apple Find My (security guide) |
| Rotation in "near-owner" mode | every 15 min | accessories under the DULT draft, section 3.5.1 |
| Rotation in "separated" mode | every 24 h | same |
| Switch to "separated" mode | >30 min away from the owner | same, section 3.4.4 |
| Advertising interval | 2 s | offline Apple device (Heinrich et al., 6.2) |
| Report size | 88 bytes | Apple Find My (Heinrich et al., 6.3) |
| Median upload delay | ~26 min | measured in 2020-2021 (Heinrich et al., 6.3) |
| Report retention | 7 days | same, 6.4 |
| Location error in a city | on the order of 10 m | a user's frequent places, 2021 (Heinrich et al., 7) |

The TU Darmstadt figures come from reverse engineering done in 2020-2021. Apple does not publish all of these values, and some may have changed. The advertising interval of tag-style trackers is unverified in the sources consulted.

### 4. Diagram or flow

```text
 Owner                Lost item               Nearby phone              Server
   │ generates d, SK0     │                         │                        │
   │─────────────────────>│ (at setup)              │                        │
   │                      │                         │                        │
   │                      │ BLE advert: Pi ────────>│                        │
   │                      │  (changes every ~15 min)│ ephemeral pair (e, E)  │
   │                      │                         │ ECDH(e, Pi) -> key     │
   │                      │                         │ AES-GCM(position)      │
   │                      │                         │── {SHA-256(Pi): ───────>│
   │                      │                         │    time, E, ciphertext}│ stores, cannot read
   │                      │                         │                        │
   │ recomputes di, Pi for the period               │                        │
   │── requests SHA-256(P1..Pn) ──────────────────────────────────────────────>│
   │<──────────────────────────────────────────────────── encrypted reports ──│
   │ ECDH(di, E) -> key -> decrypts position         │                        │
```

## Limits, exceptions, and real-world cases

**Metadata is not encrypted.** In 2021, TU Darmstadt found two design and implementation flaws. Uploads from finding devices included a device identifier in their headers. The owner's queries were authenticated with their account. With that, the server operator could link owners who request their devices' locations from the same place (Heinrich et al., section 9). The authors proposed dropping authentication on downloads. According to the paper's abstract, Apple partially addressed the issues. The current status is unverified in the sources consulted.

**The private key opens everything.** Anyone who obtains the initial private key and the secret can compute every key and download the available history. The authors found an implementation flaw that allowed unauthorised access to the last seven days of locations (Heinrich et al., abstract). That is why those keys only travel through the end-to-end encrypted keychain.

**Privacy versus physical safety.** A key that changes every 15 minutes protects the owner, but it also protects someone who hides a tracker in another person's bag. Nearby phones would see a new item every quarter of an hour and could not tell it is travelling with the victim. The DULT draft resolves the tension with two modes. Near the owner, the identifier changes every 15 minutes. After more than 30 minutes away from the owner, it switches to "separated" mode and changes only every 24 hours. That way, someone else's phone can see the same identifier moving with it for hours and raise an alert.

**Sound as a second defence.** In separated mode, after a random delay of 8 to 24 hours, the accessory enables its motion detector. If it moves, it plays a sound of at least 60 phon (DULT draft, section 3.13). A phone that is not the owner's can ask it to play a sound for 5 to 30 seconds. The algorithm phones use to decide that a tracker is following you is not standardised: in the draft consulted, the section on platform requirements is empty.

**No people, no position.** The system depends on someone passing by with a device on the network. In an empty place, no reports arrive. Also, the position is that of the phone that found the item, with that phone's accuracy, not the item's own. The distance between the two adds a little more uncertainty.

**Aggregation and limits at Google.** Google's network encrypts positions with a key only the owner can access, protected by their phone's PIN, pattern or password. By default, it waits until several Android devices have detected the item before showing a location, which makes it harder for a single phone to pinpoint a specific home. It also limits how many times one phone can report an item and how often the owner can request a location. Google does not publish those figures.

**It is a draft.** The DULT protocol is an IETF draft (version 01, October 2026), not a finished standard. Its values may change before it is published as an RFC.

## Practical consequences

For someone who loses something, the position on the map arrives with a delay. It is the last time a phone on the network passed nearby and uploaded a report, not live tracking. In the study, the median of that delay was about 26 minutes.

For someone who lends their phone to the network, the cost is small but real. Their device listens for advertisements, encrypts its position and uploads it in batches. It does not know whose item it found, and the owner receives a position and a time, not who sent it.

For the owner, the security of the system is the security of their account and their keychain. Anyone who gets the keys sees the location history of the last few days.

For someone designing a tracker, the rotation interval is not a detail. Changing the identifier very quickly protects the owner and hides the stalker. Changing it slowly makes detection easier and exposes the owner a little more. That is why the DULT draft ties the rotation rate to whether the item is near its owner or not.

## Frequently asked questions

### Does the tracker have GPS?

No. A tracker of this kind only sends Bluetooth advertisements. The position comes from the phone that detects it, using its own GNSS, WiFi or cellular positioning.

### Can the manufacturer see where my item is?

According to the published design, it cannot read the position, because it is encrypted with a key only the owner holds. It does see metadata, such as when reports arrive and which account requests them. The TU Darmstadt study showed that this metadata was enough, in theory, to link owners located in the same place.

### Is this the same as WiFi MAC address randomisation?

They share the idea of changing identifier so you cannot be followed, as [article 11·01](01-WhyPhonesRandomizeTheirMACAddress.md) explains. The difference is that here the identifier is a useful public key. Anyone can encrypt with it, and only the owner can walk the full sequence of identifiers.

### Does the owner know who found their item?

No. A report contains the time, a confidence value, the ephemeral public key and the encrypted position. The ephemeral key is generated fresh for each advertisement, so it cannot be used to recognise the same device in another report either.

## Sources

- [Apple — Platform Security Guide: Find My, offline finding](https://support.apple.com/guide/security/sec6cbc80fd0/web). P-224 key pair and 256-bit secret generated on the device and never sent to Apple, sync through iCloud Keychain, rotation roughly every 15 minutes, key that fits in a single Bluetooth advertisement, unlinkable keys and unauthenticated finder traffic.
- [Apple — Platform Security Guide: locating missing devices](https://support.apple.com/guide/security/sece994d0126/web). ECIES encryption of the position with the broadcast key, SHA-256 index of the public key, key reconstruction by the owner and the sentence "Apple never has the decryption key".
- [Heinrich, A., Stute, M., Kornhuber, T., Hollick, M. — Who Can Find My Devices? Security and Privacy of Apple's Crowd-Sourced Bluetooth Location Tracking System. Proceedings on Privacy Enhancing Technologies, 2021(3)](https://petsymposium.org/popets/2021/popets-2021-0045.php) ([arXiv version](https://arxiv.org/abs/2103.02282)). Key derivation (6.1), advertisement format and 2 s between advertisements (6.2), 88-byte report and upload delay (6.3), seven-day retention (6.4), accuracy (7), location correlation attack (9) and 672 keys per week (10.1).
- [IETF — Detecting Unwanted Location Trackers Accessory Protocol, draft-ietf-dult-accessory-protocol-01 (October 2026)](https://datatracker.ietf.org/doc/draft-ietf-dult-accessory-protocol). "Near-owner" and "separated" modes, rotation every 15 minutes or every 24 hours, switch to separated mode after 30 minutes, motion detector after 8 to 24 hours and a sound of at least 60 phon for 5 to 30 seconds. Work in progress.
- [Google — How Find Hub protects your data](https://support.google.com/android/answer/14796936). Encryption of positions with a key tied to the screen lock, participation settings and aggregation of detections from several devices.
- [Google Security Blog — Find My Device network: security and privacy protections (8 April 2024)](https://security.googleblog.com/2024/04/find-my-device-network-security-privacy-protections.html). End-to-end encryption, default aggregation, limits on reports and queries, and unknown tracker alerts based on the IETF draft.
