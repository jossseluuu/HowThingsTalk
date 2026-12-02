---
title: "How does a passkey sign you in without the website storing any secret?"
section: "10_SecurityAndCryptography"
language: "en"
status: "published"
order: 4
depth: "intermediate"
summary: "When you create a passkey, your device generates a key pair just for that website and hands it the public key. To sign in, the site sends a random challenge and the device signs it with the private key, after you unlock it with your fingerprint, face or PIN. The signature includes the site's name, so it is useless on a fake site, and the site only stores public keys, which cannot be used to sign in."
prerequisites:
  - "What a digital signature with a public and a private key is (article 10/02)"
  - "What a hash function is, at a general level"
translation: "../../ES/10_SeguridadYCriptografia/04-ComoIniciaSesionUnaPasskeySinContrasena.md"
---

# How does a passkey sign you in without the website storing any secret?

## Question and framing

You open a website, choose "sign in with a passkey", touch the sensor and you are in. You typed nothing. The site asked for no password and no code. This article explains what just happened: what your device stores, what the site stores, what travels between them, and why that exchange is worthless to a fake site or to anyone who steals the server's database.

It covers the Web Authentication (WebAuthn) mechanism, the W3C standard browsers use, and the essentials of CTAP, the FIDO Alliance protocol for talking to an external authenticator. It explains registration, sign-in, how each credential is bound to one site, and how passkeys sync between devices. It does not cover setting up any website, app or password manager. Nor does it describe attacks on specific services.

The depth is intermediate. You need the idea of a digital signature: a private key signs and the matching public key verifies. The [article on certificates](02-HowYourPhoneKnowsAWebsiteIsGenuine.md) explains it. The [article on authenticator apps](03-HowAuthenticatorAppsGenerateCodes.md) is useful for comparison, but not required.

## Short answer

Your device holds a private key that works for one website only and never leaves your control; the site stores the public key and, at every sign-in, asks you to sign a fresh challenge that includes its own name, so the signature is valid nowhere else and at no other time.

### 60-second summary

A passkey is a cryptographic key pair. It is created on your phone, your computer or a security key when you register with a website. The private key stays on the device. The public key goes to the site, which stores it with your account.

To sign in, the site generates a random number, the challenge, and sends it to you. The browser adds the page's exact origin, for example `https://example.com`. The device asks for your fingerprint, face or PIN. That check is local: the site never receives your fingerprint. If you pass, the device signs the challenge together with a hash of the site's name.

The site checks the signature with the public key it stored. It also checks that the challenge is the one it sent and that the name is its own. If everything matches, you are in.

A fake site on another domain gets nothing. The browser does not offer it the real site's passkey. Even if it obtained a signature, its fake name would be inside, and the real site would reject it. And anyone who steals the server's database only walks away with public keys.

## Mental model

Picture a wax seal with your emblem. When you register, you leave the website a mould that can only recognise your seal's mark. Each time you want to get in, the site hands you a sheet with a number it has never used before. You stamp it and hand it back. The site compares the mark with its mould. A sheet stamped yesterday is useless to anyone, because today's number is different.

The analogy breaks in three places. First, a real mould could be used to cast a copy of the seal. A public key cannot: deriving the private key from it is infeasible with current algorithms. That is why the site can keep the "mould" without guarding it as a secret. Second, a real seal stamps any sheet you hold up to it. Here, the sheet has the site's name printed on it, and your browser writes that name, not the site. If the name does not match, the device does not even bring out the seal. Third, you do not have one seal but a different one for every site. So two sites cannot tell that their users are the same person by comparing seals.

## Technical mechanism

### 1. What happens in the system

Three parts are involved. The **relying party** is the website and its server. The **client** is the browser or the operating system. The **authenticator** is whatever holds the keys: the phone's secure chip, a password manager, or a USB or NFC security key.

**Registration (once per site and device).**

1. The server generates a random challenge and, through the page, calls `navigator.credentials.create()`. It gives the site identifier (RP ID), the account details and the algorithms it accepts.
2. The browser checks that the RP ID is valid for the page's origin. It builds `clientDataJSON` with type `webauthn.create`, the challenge and the origin.
3. The authenticator asks for your fingerprint, face or PIN. It generates a new key pair, just for that RP ID, and stores the private key.
4. It returns a credential ID and the public key, inside a structure called *authenticator data*.
5. The server checks the challenge and the origin. It stores the credential ID, the public key and the signature counter in your account (WebAuthn Level 3, section 7.1).

**Every sign-in.**

1. The server generates another challenge and calls `navigator.credentials.get()`.
2. The browser works out the allowed RP ID and builds `clientDataJSON` with type `webauthn.get`, the challenge and the origin.
3. The authenticator looks for credentials for that RP ID. It discards those of any other site (section 6.3.3).
4. It asks for your fingerprint, face or PIN, and signs.
5. The server verifies the response step by step (section 7.2) and, if everything is correct, opens the session.

### 2. What each component does

**The site identifier (RP ID).** It is a domain name. By default, the page origin's domain. The site may choose a shorter one, but only if it is a registrable suffix of its domain. For `https://login.example.com:1337`, `login.example.com` and `example.com` are valid, but `com` and `m.login.example.com` are not (section 4). The origin must use HTTPS, except on `localhost`. The browser enforces this check, not the page. A site on `examp1e.com` cannot request credentials for `example.com`.

**The key pair.** The authenticator generates it at registration, one per site and account. The site picks from the algorithms it accepts, using identifiers from the IANA COSE registry. If it lists none, ES256 (`-7`, ECDSA on the P-256 curve with SHA-256) and RS256 (`-257`, RSA with SHA-256) are used (section 5.1.3). In a device-bound passkey, the private key never leaves the device. In a synced one, it leaves encrypted towards your other devices, as described below.

**The credential ID.** An opaque string of up to 1023 bytes (section 4). It lets the server find the right public key. It is not signed. If someone tampers with it, the server looks up a key that does not match and the signature fails (section 13.1).

**`clientDataJSON`.** The browser builds it. It contains the operation type, the challenge and the page's real origin, plus two fields for embedded pages, `crossOrigin` and `topOrigin` (section 5.1.3). Because the browser fills it in, a fake site cannot write the real site's origin into it.

**The *authenticator data*.** The authenticator builds it (section 6.1):

- `rpIdHash`: 32 bytes, the SHA-256 of the RP ID.
- `flags`: 1 byte of indicators. Bit 0, **UP**: the user was present. Bit 2, **UV**: the user was verified by fingerprint, face or PIN. Bit 3, **BE**: the credential can be copied to other devices. Bit 4, **BS**: the credential is currently copied. Bit 6, **AT**: new credential data is included. Bit 7, **ED**: extensions are included.
- `signCount`: 4 bytes, a signature counter.
- At registration, also the credential data: an authenticator model identifier (AAGUID, 16 bytes), the credential ID length (2 bytes), the credential ID itself and the public key (section 6.5.1).

Without credential data or extensions, it is always 37 bytes long.

**The signature.** At sign-in, the authenticator signs the concatenation of `authenticatorData` and the SHA-256 of `clientDataJSON` (section 6.3.3). The signature covers, all at once, the site's name (inside `rpIdHash`), the challenge and the origin (inside `clientDataJSON`), and the flags. Changing a single bit of any of them invalidates the signature.

**The verifying server.** In roughly this order, it checks that the type is `webauthn.get`, that the challenge matches the one it sent, and that the origin is the expected one. Next it checks that `rpIdHash` is the SHA-256 of its RP ID, that UP is set and, if it requires it, that UV is set too. Finally, it verifies the signature with the stored public key and checks the counter (section 7.2). The standard requires origin validation even though the authenticator already filters by site. It is a second barrier in case a faulty authenticator fails to apply that filter properly (section 13.4.9).

**Local verification.** The fingerprint, face or PIN only unlocks the private key inside the device. The server only receives the UV bit inside the signed data. Biometric data is not revealed to the site (section 14.3). NIST requires a multi-factor cryptographic authenticator to request and verify that local factor at every use (SP 800-63B-4, section 3.1.7.1).

### 3. Key parameters

- **Challenge length.** At least 16 bytes, generated on the server with enough entropy to make guessing infeasible (section 13.4.3). With 16 bytes there are 2¹²⁸ possible values.
- **Timeout.** The standard recommends 300,000 to 600,000 ms, with 300,000 ms (5 minutes) as the default (section 15.1). The browser may clamp the value the site asks for (section 5.1.3).
- **Size of the *authenticator data*.** 37 bytes for a sign-in without extensions: 32 + 1 + 4 (section 6.1).
- **Credential ID.** Up to 1023 bytes (section 4).
- **Signature counter.** 32-bit unsigned. If the server had stored a non-zero value and an equal or lower one arrives, a cloned authenticator may exist. The standard treats this as a signal, not as proof. An authenticator without a counter always sends 0 (section 6.1.1).
- **Assurance level.** NIST considers cryptographic authenticators that bind their output to the verifier's name to be phishing-resistant, and gives WebAuthn as the example (SP 800-63B-4, section 3.2.5). Keys that can be copied to other devices reach AAL2 at most. AAL3 requires non-exportable keys (section 3.2.13).

### 4. Diagram or flow

Example sign-in at `https://example.com` with RP ID `example.com`. The first 8 bytes of each SHA-256 were computed for this article. The flags byte corresponds to a synced passkey unlocked with a fingerprint.

```text
REGISTRATION (once)
Authenticator: generates (private, public) for "example.com" only
               stores the private key
Server:        stores in your account (credential ID, public key, counter)

SIGN-IN
Server ---- random challenge (>= 16 bytes) ----> Page at https://example.com
                                                   |
Browser:   RP ID = "example.com"  (valid suffix of the origin? yes)
           clientDataJSON = { type: "webauthn.get",
                              challenge: <challenge>,
                              origin: "https://example.com" }
                                                   |
Authenticator: any credentials for "example.com"? yes
               asks for fingerprint -> local verification OK
               authenticatorData (37 bytes):
                 rpIdHash  = SHA-256("example.com") = a3 79 a6 f6 ee af b9 a5 ...
                 flags     = 0x1D  (UP=1, UV=1, BE=1, BS=1)
                 signCount = 00 00 00 00
               signature = Sign(private, authenticatorData || SHA-256(clientDataJSON))
                                                   |
Server <--- credential ID, authenticatorData, clientDataJSON, signature
   1. type == "webauthn.get"                  yes?
   2. challenge == the one I sent             yes?
   3. origin == "https://example.com"         yes?
   4. rpIdHash == SHA-256("example.com")      yes?
   5. UP (and UV if I require it)             yes?
   6. signature valid with stored public key  yes?   -> session open

SAME ATTEMPT FROM A FAKE SITE AT https://examp1e.com
Browser:       allowed RP ID = "examp1e.com"; "example.com" is not a suffix -> rejected
Authenticator: SHA-256("examp1e.com") = 4f 3c c0 09 d5 c7 c0 0b ... -> no credentials
Result:        no signature to relay to the real site
```

## Limits, exceptions, and real-world cases

**Synced passkeys move the risk elsewhere.** A passkey can stay on a single device, such as a security key. It can also be copied to all your devices through a cloud service. The FIDO Alliance calls the first kind *device-bound* and the second *synced*. The BE flag says whether a credential can be synced and BS whether it is (WebAuthn, section 4). NIST requires keys held in the sync service to be stored only in encrypted form. Access to them must be protected with multi-factor authentication equivalent to AAL2 (SP 800-63B-4, Appendix B). Apple states that iCloud Keychain is end-to-end encrypted with keys the company does not know. With syncing, the security of all your passkeys also depends on the provider account.

**The counter loses value when syncing.** Keeping a consistent counter across several copies of the same key is hard. The standard allows always sending 0, and then the server cannot detect clones that way (section 6.1.1).

**Using your phone to sign in on another computer.** If the passkey is on your phone and you want to sign in from a computer, CTAP defines the hybrid transport (CTAP 2.2, section 11.5). The computer shows a QR code containing a 33-byte compressed P-256 public key and a 16-byte random secret. The phone scans it and sends a Bluetooth Low Energy advertisement. That advertisement proves the phone is physically nearby. Messages then travel through an internet tunnel service, over WebSocket, encrypted with AES-256-GCM after a Noise protocol handshake. The tunnel only relays encrypted data. The proximity requirement stops someone far away from getting you to scan their QR code and using your passkey on their computer.

**The browser and the device are the foundation of trust.** Phishing protection depends on the browser writing the real origin and enforcing the RP ID rule. If malware controls the browser on a compromised device, that guarantee is gone. A passkey also does not protect what happens after you sign in. The session is usually kept with a cookie, and whoever steals it does not need the passkey.

**Account recovery can be the weak link.** If you lose the only device holding a non-synced passkey, the private key is lost with it. The site will have to offer another way to recover the account. If that route is an email or an SMS, the account is only as secure as that route, not as the passkey.

**Not every site asks for verification.** UP only means someone touched the device. UV means a fingerprint, face or PIN was checked. The site decides whether to require UV. If it does not, the passkey acts as a single factor: something you have (section 7.2). NIST treats the authentication as single-factor when the flag shows the local factor was not used (SP 800-63B-4, section 3.1.7.2).

## Practical consequences

For the user, the key point is that there is nothing to type, and so nothing a fake page can ask you for. With a password or a code, the defence depends on you checking the address carefully. With a passkey, the browser does the check. It is worth knowing where each passkey lives, though. If it is synced, protect the provider account well. If it is on a single device, register a second passkey or a solid recovery route.

For anyone designing a service, the change runs deep. The database no longer holds reusable secrets: a leak of public keys does not let anyone sign in or try passwords on other sites. Four pieces become critical. Generating random, single-use challenges of at least 16 bytes. Checking the origin and the `rpIdHash`. Deciding whether to require UV. And designing account recovery that does not undo all of the above.

## Frequently asked questions

### Does the website receive my fingerprint or face?

No. The fingerprint, face or PIN is checked inside the device and only unlocks the private key. The site receives one bit, UV, saying that verification happened, and that bit sits inside the signed data (section 14.3).

### Is this the same as a code from an authenticator app?

No. With TOTP, the server and the phone store the same secret, and the code is valid on any site that receives it for a few seconds. With a passkey, the server only stores the public key and the signature carries the site's name. That is why NIST considers the passkey phishing-resistant and the typed code not.

### What happens if someone steals the website's database?

The attacker gets credential IDs and public keys. They cannot produce signatures with them, so they cannot sign in to your account. Nor can they reuse them on other sites, because each passkey is different for each site.

### Can two websites tell that I use the same phone?

Not from the passkeys. Each credential is bound to a single RP ID. Credential IDs and public keys from different sites cannot be correlated as belonging to the same person (section 14.2).

### What does "passkey" mean in the standards?

The FIDO Alliance defines it as a credential based on its standards, which you unlock the same way you unlock the device. In WebAuthn, the closest technical concept is the discoverable credential: one that can be used without the site first saying which credential it wants. That makes it possible to sign in without even typing a username (section 4).

## Sources

- [W3C — Web Authentication: An API for accessing Public Key Credentials, Level 3 (W3C Recommendation, 25 August 2026)](https://www.w3.org/TR/webauthn-3/). Terminology, RP ID and discoverable credentials (section 4), `clientDataJSON` and default algorithms (5.1.3), authenticator data and flags (6.1), signature counter (6.1.1), signing operation (6.3.3), attested credential data (6.5.1), registration (7.1), sign-in verification (7.2), unsigned credential ID (13.1), challenges (13.4.3), origin validation (13.4.9), cross-site privacy and biometric data (14.2 and 14.3) and timeouts (15.1). [Recommendation announcement](https://www.w3.org/news/2026/web-authentication-an-api-for-accessing-public-key-credentials-level-3-is-now-a-w3c-recommendation/).
- [FIDO Alliance — Client to Authenticator Protocol (CTAP) 2.2 (Proposed Standard, 14 July 2025)](https://fidoalliance.org/specs/fido-v2.2-ps-20250714/fido-client-to-authenticator-protocol-v2.2-ps-20250714.html). Hybrid transport: QR contents, BLE proximity advertisement, WebSocket tunnel and encryption after the Noise handshake (section 11.5).
- [FIDO Alliance — Passkeys](https://fidoalliance.org/passkeys/). Definition of a passkey and the difference between synced and device-bound passkeys.
- [NIST SP 800-63B-4 — Digital Identity Guidelines: Authentication and Authenticator Management (July 2025)](https://pages.nist.gov/800-63-4/sp800-63b/authenticators). Multi-factor cryptographic authenticators (sections 3.1.7.1 and 3.1.7.2), phishing resistance and verifier name binding (3.2.5) and key exportability (3.2.13). [Appendix B, syncable authenticators](https://pages.nist.gov/800-63-4/sp800-63b/syncable/).
- [Apple — About the security of passkeys (Apple Support)](https://support.apple.com/en-gb/102195). End-to-end encryption of iCloud Keychain and absence of a secret shared with the server.
