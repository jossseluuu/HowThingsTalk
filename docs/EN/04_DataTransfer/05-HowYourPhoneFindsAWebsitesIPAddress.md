---
title: "How does your phone find a website's IP address from its name?"
section: "04_DataTransfer"
language: "en"
status: "published"
order: 5
depth: "intermediate"
summary: "Your phone does not know websites' IP addresses: it asks a DNS resolver. If the resolver has no stored answer, it walks down the name tree from the root by following referrals (root, then .org, then the domain's own server). Every answer is kept for as long as its TTL allows, so almost every query is answered from a cache in one short round trip."
prerequisites:
  - "What an IP address and a port are"
  - "The difference between TCP and UDP (articles 04·01 and 04·04)"
translation: "../../ES/04_TransferenciaDeDatos/05-ComoEncuentraElMovilLaIPDeUnaWeb.md"
---

# How does your phone find a website's IP address from its name?

## Question and framing

You type `www.example.org` into the browser. To open a connection, the phone needs an IP address, not a name. Nobody has handed it a list of the IP addresses of every website in the world. Even so, the connection usually starts within a fraction of a second. Where does the phone get that address?

This article explains the Domain Name System (DNS): who asks whom, how the name tree is walked, and why caching means it almost never has to be walked in full.

- **Depth:** intermediate. There are a few message fields, sizes in bytes and timers.
- **Prerequisites:** knowing what an IP address and a port are. It helps to know the difference between TCP and UDP, covered in [How does TCP deliver data in order when packets arrive out of order?](01-HowTCPDeliversDataInOrder.md) and [Why does HTTP/3 leave TCP behind and run over UDP?](04-WhyHTTP3LeavesTCPAndRunsOverUDP.md).
- **Out of scope:** what an observer can see of your queries and how they are encrypted, which is covered in [What can your internet provider see of what you do, even when the site uses HTTPS?](../11_PrivacyAndFootprint/02-WhatYourISPSeesDespiteHTTPS.md). DNSSEC signatures, domain registration and server configuration are not covered either. DNS services are not compared.

## Short answer

Your phone asks a single resolver, and that resolver walks down the name tree from the root by following referrals, but it keeps every answer for its TTL, so it nearly always answers from memory in one round trip.

### 60-second summary

Internet names form a tree. The root is at the top. Below it are the top-level domains, such as `.org` or `.es`. Below each of those are the domains people register, such as `example.org`. No server knows the whole tree. Each one knows its own piece and who it delegated the rest to.

Your phone does not walk that tree. Its operating system has a minimal client, the *stub resolver*, which sends the question to a **recursive resolver**. That is usually run by the mobile operator, the router or a public service. The phone receives its address when it joins the network.

If the resolver lacks the answer, it starts at the root. The root does not know the IP of `www.example.org`, but it knows which servers handle `.org`. That partial answer is called a **referral**. The `.org` servers in turn refer to the servers for `example.org`. Those are the **authoritative** servers: they hold the data and answer with the IP.

Every answer carries a **TTL**: the number of seconds it may be kept. The resolver keeps everything, referrals included. The next person who asks about any `.org` name skips the root. Anyone who asks for `www.example.org` before the TTL runs out gets the IP without the resolver going out to look for it.

Queries normally travel in a single UDP datagram to port 53. If the answer does not fit, the query is repeated over TCP.

## Mental model

Picture the information desk of a huge library. You ask for one particular book. The person at the desk does not know every book by heart. They check the general floor plan first, which tells them which floor holds the section. On that floor, a sign tells them which shelf holds the subject. On the shelf they find the book and give you its exact location. They write everything down in a notebook. If someone asks tomorrow for another book on that floor, they skip the floor plan.

The desk is the recursive resolver. The floor plan is the root. The floor sign is the top-level domain. The shelf is the authoritative server. The notebook is the cache.

The analogy breaks in two places. First, in the library the person at the desk decides how long a note stays valid. In DNS, the source of the data decides: every answer carries its own TTL, and the resolver must throw it away when it expires. Second, the floor plan is not in one place. The root is thousands of identical copies spread around the world, and the question reaches a nearby one.

## Technical mechanism

### 1. What happens in the system

Starting point: the phone has just been switched on and the resolver has nothing stored about `example.org`.

1. **The app asks for the name.** The browser calls the operating system to resolve `www.example.org`. The stub resolver checks its own cache first. There is nothing there.
2. **The stub asks the resolver.** It sends a query with the RD (*recursion desired*) bit set. That bit asks the server to do the whole walk itself (RFC 1035, Section 4.1.1). It asks for two record types at once: AAAA for the IPv6 address and A for the IPv4 one. RFC 8305 (Section 3) recommends sending the AAAA query first, immediately followed by the A query.
3. **The resolver asks the root.** It has the list of root servers preconfigured. With query name minimisation (RFC 9156) it does not send the full name, only what is needed: "who handles `org`?". The root replies with a referral: the names of the `.org` servers (NS records) and, to save extra lookups, their IP addresses (glue records).
4. **The resolver asks `.org`.** It asks about `example.org`. It receives another referral: the authoritative servers for `example.org` and their addresses.
5. **The resolver asks the authoritative server.** Now it asks for `www.example.org`, types AAAA and A. The authoritative server holds the data and replies with the addresses and the TTL of each record.
6. **The resolver stores and answers.** It caches both referrals and the final answer, each with its own TTL. It sends the answer to the phone with the RA (*recursion available*) bit set.
7. **The phone connects.** The stub also caches the answer. The browser tries to connect, preferring IPv6 if it has an address (explained in the FAQ).

If, five minutes later, another phone on the same operator asks for `www.example.org`, the resolver answers at step 6 without doing steps 3 to 5. If someone asks for `other.example.org`, it jumps straight to step 5, because it already knows the authoritative servers.

### 2. What each component does

**The stub resolver.** The part of the operating system that asks the questions. It cannot walk the tree. As RFC 1034 (Section 5.3.1) puts it, it moves that work to a server that supports recursive queries. It keeps a small cache of its own.

**The recursive resolver.** It does the real work. It receives a question and returns an answer or an error, never a referral (RFC 1034, Section 4.3.1). Its cache saves the most work, because all its clients share it. The phone learns its address from the network when it connects: over IPv4 through DHCP (option 6 in RFC 2132), over IPv6 in router advertisements (RFC 8106).

**The root servers.** The known starting point. There are 13 root server identities, named A to M, run by 12 independent organisations. Each identity has many copies sharing the same address (*anycast*), and the network routes each query to a nearby one. On 22 December 2026, root-servers.org counted 2060 operational instances. The root knows only one thing about each top-level domain: which servers handle it.

**The top-level domain (TLD) servers.** They handle `.org`, `.es`, `.com` and the rest. They do not know websites' IP addresses either. They know which authoritative servers each domain registered under them uses.

**The authoritative servers.** They hold a domain's zone: its names, its addresses and the TTL of each record. They are the source of the data. The domain owner decides what they publish.

**The DNS message.** All these questions use the same format (RFC 1035, Section 4.1). A 12-byte header holds a 16-bit identifier, some control bits (QR to tell a query from a response, RD, RA, TC) and four counters. The question follows and, in a response, the records.

**Checking the answer.** The resolver only accepts a response if it matches its query: the same question, the same identifier, the address it asked and the port it asked from (RFC 5452, Section 3). The identifier and source port must be unpredictable (Section 9.2). That makes it very hard for someone who cannot see the query to slip in a fake answer. With a 16-bit identifier and about 64,512 possible ports, they would have to guess one combination among billions blindly.

### 3. Key parameters

| Parameter | Value | Source |
|---|---|---|
| Port | 53, over UDP and TCP | RFC 1035, Section 4.2 |
| Maximum classic UDP message size | 512 bytes, not counting IP and UDP headers | RFC 1035, Sections 2.3.4 and 4.2.1 |
| Recommended maximum today with EDNS(0) | 1400 bytes per datagram | RFC 9715, recommendations R3 and R5 |
| If the answer does not fit | It is truncated, the TC bit is set and the client retries over TCP | RFC 1035, Section 4.2.1; RFC 7766, Section 5 |
| TCP support | Mandatory in every general-purpose implementation | RFC 7766, Section 5 |
| Length of one label (`www`, `example`) | 63 bytes at most | RFC 1035, Section 2.3.4 |
| Length of a full name | 255 bytes at most | RFC 1035, Section 2.3.4 |
| Query identifier | 16 bits, random | RFC 1035, Section 4.1.1; RFC 5452, Section 9.2 |
| TTL of each record | 32-bit integer, in seconds; 0 means "do not cache" | RFC 1035, Section 2.3.4; RFC 1034, Section 3.6 |
| TTL of a negative answer (the name does not exist) | The lower of the SOA record's TTL and its MINIMUM field. One to three hours works well; more than a day causes problems | RFC 2308, Section 5 |
| Wait before using IPv4 alone if the AAAA answer is late | 50 ms | RFC 8305, Section 3 |
| Delay between connection attempts to different addresses | 250 ms by default | RFC 8305, Section 5 |
| Expired answer as a last resort | Served with a 30 s TTL if the authoritative server does not reply; kept for 1 to 3 days at most | RFC 8767, Sections 4 and 5 |

A rough calculation shows what the cache does. Assume a resolver 10 ms round trip from the phone. Assume each server in the tree is 30 ms from the resolver. These figures are an example, not a measurement. With an empty cache, resolution costs 10 + 30 + 30 + 30 = 100 ms. With the answer in the resolver's cache, it costs 10 ms. With the answer in the phone's own cache, almost nothing. Nearly all the time in a cold resolution goes into round trips, not computation.

### 4. Diagram or flow

```text
Phone                 Recursive resolver          Root        .org        Authoritative
(stub)                (shared cache)                                      for example.org
  │                          │                     │            │                │
  │── AAAA and A? www.example.org (RD=1) ──►       │            │                │
  │                          │── who handles org? ►│            │                │
  │                          │◄── referral: .org NS + IPs ──────│                │
  │                          │── who handles example.org? ─────►│                │
  │                          │◄── referral: example.org NS + IPs ────────────────│
  │                          │── AAAA and A? www.example.org ───────────────────►│
  │                          │◄── answer: addresses + TTL ───────────────────────│
  │                          │   [caches all three answers, each with its TTL]
  │◄── answer (RA=1) ────────│
  │   [caches the answer]
  ▼
connects to the IPv6 address (or to IPv4 if IPv6 fails)

Second query for www.example.org before the TTL expires:
  │── AAAA and A? ──►│ (cache)
  │◄── answer ───────│      one round trip, the tree is not touched
```

## Limits, exceptions, and real-world cases

**An address change does not reach everyone at once.** If a domain owner changes their website's IP, each resolver keeps handing out the old one until the TTL it stored expires. That is why people say DNS "takes time to propagate". In fact nothing propagates: each cache forgets the old data at its own pace. Anyone planning a change usually lowers the TTL a few days beforehand, so caches forget sooner.

**The absence of a name is cached too.** If you ask for a name that has not been created yet, the negative answer is also cached (RFC 2308). If the name is created a minute later, that resolver keeps saying it does not exist until the negative TTL expires.

**Two resolvers can give different answers, and both are correct.** Many large websites serve their content from many data centres. Their authoritative server can reply with a different IP depending on where the asking resolver is. To refine this, some resolvers add part of the client's address to the query (the EDNS Client Subnet option, RFC 7871). That is why a distant resolver can send the phone to a server that is worse placed.

**Large answers complicate transport.** An answer with many addresses or signatures can exceed the size of one datagram. If the IP packet is fragmented, it is lost more easily and is easier to tamper with. RFC 9715 recommends staying within 1400 bytes per datagram and discarding fragmented answers. When the answer does not fit, it is truncated and the client retries over TCP, paying the cost of opening a connection.

**If the authoritative server goes down, the cache buys some time.** With RFC 8767, a resolver can keep serving an expired answer if it cannot reach the authoritative servers. It serves it with a short TTL of 30 s, and only as a last resort. This is optional, and each resolver decides whether to do it.

**The system trusts the resolver.** The phone accepts whatever its resolver tells it. The identifier and port checks make it hard to inject answers from off the path, but they do not protect against a lying resolver or against someone on the path. DNSSEC signatures exist for that, and they are outside this article. Encrypting the query protects something else: who sees it along the way, not whether the answer is true.

**Query name minimisation is not everywhere.** RFC 9156 has been a standard since November 2021. How many resolvers apply it today is not measured in this article (unverified).

## Practical consequences

- **The first visit to a site can take a little longer.** If nobody using your resolver has visited it recently, part of the tree has to be walked. Later visits come from the cache.
- **The resolver matters for speed and for location.** A nearby resolver answers sooner. And websites that spread their content across regions pick the server based on what they know about the resolver.
- **"Server not found" does not always mean the website is down.** Resolution can fail, not the website. If the resolver does not reply, the browser has no IP to connect to.
- **Domain changes need planning.** The TTL is a trade-off: a high value saves queries and rides out outages; a low one allows fast changes.
- **For app designers.** Storing an IP forever is a bad idea, because the TTL exists so the data can change. Resolving on every request is unnecessary too: the system cache already does that work.

## Frequently asked questions

### Is DNS the same as the web address (URL)?

No. A URL such as `https://www.example.org/photos` contains the protocol, the name and the path. DNS only translates the name, `www.example.org`, into IP addresses. The path `/photos` travels later inside the connection to the website, and DNS never sees it.

### If I encrypt DNS, does name resolution work differently?

No. Encrypted DNS (DNS over TLS, HTTPS or QUIC) protects the leg between the phone and its resolver. The resolver still walks the tree in the same way, with the same referrals and the same cache. What changes for privacy is explained in [What can your internet provider see of what you do, even when the site uses HTTPS?](../11_PrivacyAndFootprint/02-WhatYourISPSeesDespiteHTTPS.md).

### Why does the phone ask for two addresses, AAAA and A?

Because many websites have both an IPv6 address (AAAA record) and an IPv4 address (A record), and the phone cannot know in advance which will work better on its current network. RFC 8305 asks for both queries to be sent almost together. If the AAAA answer arrives more than 50 ms after the A answer, the phone can start connecting over IPv4 rather than wait.

### If the root goes down, does the internet go down?

Not immediately. The root is more than two thousand copies spread around the world, run by twelve organisations. Also, referrals to the top-level domains are cached, so resolvers rarely need to ask the root during normal operation.

## Sources

- [RFC 1034 — Domain Names: Concepts and Facilities, IETF (November 1987)](https://www.rfc-editor.org/rfc/rfc1034.html). TTL and caching (3.6), recursive service and referrals (4.3.1), stub resolver (5.3.1) and resolver algorithm (5.3.3).
- [RFC 1035 — Domain Names: Implementation and Specification, IETF (November 1987)](https://www.rfc-editor.org/rfc/rfc1035.html). Size limits (2.3.4), message format and QR, RD, RA and TC bits (4.1.1), transport and port 53 (4.2, 4.2.1).
- [RFC 2308 — Negative Caching of DNS Queries (DNS NCACHE), IETF (March 1998)](https://www.rfc-editor.org/rfc/rfc2308.html). NXDOMAIN and NODATA (1) and negative answer TTL (5).
- [RFC 5452 — Measures for Making DNS More Resilient against Forged Answers, IETF (January 2009)](https://www.rfc-editor.org/rfc/rfc5452.html). Conditions for accepting an answer (3) and random identifier and port (9.2).
- [RFC 7766 — DNS Transport over TCP - Implementation Requirements, IETF (March 2016)](https://www.rfc-editor.org/rfc/rfc7766.html). Mandatory TCP support (5).
- [RFC 7871 — Client Subnet in DNS Queries, IETF (May 2016)](https://www.rfc-editor.org/rfc/rfc7871.html). EDNS Client Subnet option.
- [RFC 8305 — Happy Eyeballs Version 2: Better Connectivity Using Concurrency, IETF (December 2017)](https://www.rfc-editor.org/rfc/rfc8305.html). AAAA and A queries and resolution delay (3) and connection attempt delay (5).
- [RFC 8767 — Serving Stale Data to Improve DNS Resiliency, IETF (March 2020)](https://www.rfc-editor.org/rfc/rfc8767.html). 30 s TTL for stale answers (4) and timers (5).
- [RFC 9156 — DNS Query Name Minimisation to Improve Privacy, IETF (November 2021)](https://www.rfc-editor.org/rfc/rfc9156.html). Query name minimisation.
- [RFC 9715 — IP Fragmentation Avoidance in DNS over UDP, IETF (January 2025)](https://www.rfc-editor.org/rfc/rfc9715.html). Recommended maximum of 1400 bytes and discarding fragmented answers (R3, R5, R6, Appendix A).
- [RFC 2132 — DHCP Options and BOOTP Vendor Extensions, IETF (March 1997)](https://www.rfc-editor.org/rfc/rfc2132.html). Option 6, domain name servers.
- [RFC 8106 — IPv6 Router Advertisement Options for DNS Configuration, IETF (March 2017)](https://www.rfc-editor.org/rfc/rfc8106.html). DNS servers advertised by the router.
- [Root Server Technical Operations Association — root-servers.org](https://root-servers.org/). Identities A to M, 12 operators and operational instances (2060 on 22 December 2026).
