---
type: Research
title: Off-grid collaboration between Apple and Android devices
description: "The research behind the field kit (2026-10-17): what open-source and commercial projects do for phones with no internet, what recent academic work says, whether phone add-ons or a laptop over USB are worth it, and ideas from outside the obvious. Conclusions first, evidence after, sources at the end."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Off-grid collaboration between Apple and Android devices

Written for Void Hormiga's client (40+ mixed Apple and Android devices in one
room, off the grid, on the move), and kept general. The design it led to lives
in Void Maiz (`VoidMaiz:/concepts/field-network.md`: how the software uses a
carried network); the hardware it led to lives here
([choosing a kit](/guides/field-kit/choosing.md), [setting one up](/guides/field-kit/setup.md)).

> **Confidence.** Read, not measured. Every claim cites its source; vendor
> numbers are marked as vendor numbers. Nothing here has been tried on hardware.

## Conclusions

1. **Between an iPhone and an Android phone, the only fast link is a shared
   Wi-Fi network.** Each platform's peer-to-peer Wi-Fi only finds its own kind;
   Bluetooth LE crosses but carries about 20 KB/s. So a group off the grid
   carries a Wi-Fi network (the field kit).
2. **Through one always-on host, not phone to phone.** Every project that tried
   to make phones mesh with each other met two walls: iOS will not keep an app
   networking in the background, and phone meshes collapse under realistic
   crowds. A star around a carried "brain" avoids both.
3. **iOS is the constraint everything bends around.** Briar does not ship on iOS
   and Sideband's iOS build is still a beta, for the same reason. Design for:
   sync while the app is in front, catch up from the brain when it returns.
4. **Security has to be earned, not claimed.** The best-known mesh messenger was
   broken twice in print. The kit's sessions must not be described as stronger
   than they are.
5. **Add-ons per phone are worth it only when people spread out** (LoRa
   companion radios, kilometres, text and positions only). In one room: no.
6. **A laptop is a fine brain and a poor router** (Windows' hotspot stops at 8
   devices by default).
7. **The cheapest wins are not radios**: a Wi-Fi QR code both platforms' cameras
   understand, a brain that holds messages for whoever is away, and phones that
   carry a group's work to the next group without anyone deciding to.

## 1. What other projects do

| project | what it is | iPhone ↔ Android | what to learn |
|---|---|---|---|
| **Ditto** (commercial SDK) | offline sync between devices | uses LAN or BLE across platforms; AWDL only finds Apple, Wi-Fi Aware only Android | **the clearest statement of the cross-platform limit**: without a LAN, BLE is the only common link, about 20 KB per second |
| **Briar** (open source) | messenger over Bluetooth, Wi-Fi, Tor | Android only | *"Apple does not allow long-lived network connections in the background which are needed for P2P messaging"*: iOS's background rule decides architectures |
| **Reticulum / Sideband / RNode** (open source) | encrypted networking over any medium; LoRa radios | Sideband for iOS is a TestFlight beta; third-party iOS clients connect by **TCP to an `rnsd`** or Bluetooth to an RNode | the iOS pattern that works is "connect to a known always-on node", which is the kit's brain |
| **Meshtastic** (open source) | LoRa mesh; ESP32/nRF52 radios; phones attach over BLE | both platforms, through the radio | phone + pocket radio is a proven shape for spread-out groups; real throughput is small, and empirical studies at scale are few (see §2) |
| **Berty** (open source) | messenger, libp2p, BLE + mDNS | both | built its own BLE transport for libp2p, starting on iOS because Apple's APIs were easier; BLE needs no pairing |
| **Bridgefy** (commercial) | BLE mesh messenger, marketed for protests | both | **broken in 2021, broken again in 2022 after adopting Signal's protocol**; marketing outran the threat model |
| **goTenna Pro, Beartooth** (commercial) | phone add-on mesh radios | both | the add-on market exists and is priced for institutions (goTenna Pro launched at $499 in 2017) |
| **Automerge** (open source) | local-first sync engine (CRDTs) | n/a | sync servers that relay rather than own data are the current research direction, and are what the brain is |
| **OpenWrt** (open source) | the operating system on most hackable routers | n/a | the kit's routers are OpenWrt so they can be configured as a kit needs (client isolation off, probe answers, packages) |

## 2. What recent academic work says

- **Phone meshes fail in realistic conditions.** *Amigo* (Inyangson et al., ACM
  CCS 2025) argues prior mesh messaging was evaluated in conditions that ignore
  link churn, spectrum contention and real crowd movement; simulated under
  realistic ones, earlier designs scale poorly, and thousands of participants
  remain an open problem. For a room of 40, this is the strongest argument for a
  star through infrastructure instead of a phone mesh.
- **Claims are not security.** *Mesh Messaging in Large-scale Protests: Breaking
  Bridgefy* (Albrecht, Blasco, Jensen, Mareková, CT-RSA 2021): tracking, no real
  authenticity or confidentiality, and one crafted message could take the network
  down. *Breaking Bridgefy, again: Adopting libsignal is not enough* (Albrecht,
  Eikenberg, Paterson, USENIX Security 2022): a famous protocol did not fix a
  weak composition. For Void: Reticulum's and Palabra's guarantees are what the
  kit offers; nothing more is to be claimed for it.
- **Apple's private link can be spoken by Linux, in principle.** *One Billion
  Apples' Secret Sauce* (Stute, Kreitschmann, Hollick, ACM MobiCom 2018) reverse
  engineered AWDL, and a companion demo had a Linux machine exchanging frames
  with iPhones over it. Fascinating, and not a foundation: undocumented,
  version-sensitive, and an app on the iPhone still could not use it for
  arbitrary sockets.
- **Local-first sync with untrusted relays.** Kleppmann's line of work
  (*Local-first software*, 2019; *Byzantine Eventual Consistency*, with Howard,
  2020; Automerge) treats every device as a full replica and a server as a relay
  that need not be trusted. The brain fits that description. If two groups that
  do not trust each other ever share a kit, Byzantine eventual consistency is
  the literature to read before building.
- **Store-carry-forward.** Delay-tolerant networking surveys (for example
  arXiv 1210.0965) and disaster studies (a 2026 Kathmandu earthquake simulation,
  arXiv 2603.10153) describe people carrying data between disconnected groups.
  Human carriers are less predictable than buses, and battery limits them. For
  Void this is free: a phone that synced with kit A merges into kit B, because
  the merge is a lattice.
- **LoRa numbers are small.** A widely cited LoRaWAN measurement (Calgary,
  IWQoS 2018) found one gateway serving about 105 devices sending 50 bytes an
  hour, at under 1 kbps of application throughput. Meshtastic-specific
  measurements at scale are mostly 2026 preprints and simulations of about 30
  nodes. LoRa is for alerts, positions and short text, never for syncing a
  document with photos.
- **Dense Wi-Fi is airtime, not association.** Design guides plan 25–30 active
  clients per radio (about 50 per dual-band access point) and narrow channels
  when dense (NetSpot; Cisco Meraki; Purple). Vendor "70+" and "120+" figures are
  association limits.

## 3. Phone add-ons: worth it?

| add-on | what it buys | cost per person | verdict |
|---|---|---|---|
| **USB-C Ethernet adapter** | a wired, fast, reliable link (iPhone 15/16 with iOS 17+ supports many adapters; Android supports most) | an adapter and a cable each | **only for fixed stations** (a desk tablet, a registration table). Not for people moving. |
| **LoRa companion radio** (Meshtastic or RNode style, over Bluetooth) | kilometres of range, no infrastructure | a board, a battery, charging, carrying | **worth it when people spread out**: alerts, positions, short text while the full sync waits for the kit. Not in one room. |
| **Commercial mesh radio** (goTenna Pro, Beartooth) | the same, finished and certified | institutional prices | only for a client that buys that way |
| **A Bluetooth-to-Wi-Fi pocket bridge** | nothing the kit does not do better | — | no |
| **A pocket battery** | phones that last the day the kit lasts | small | **yes**, the cheapest add-on of all |

## 4. A laptop over USB

- **As the brain: yes.** Today it is the only brain (the room-host software is
  not built; `VoidMaiz:/developer_questions.md` Q41), and the desktop
  application already hosts.
- **As the router: no, mostly.** Windows' built-in hotspot is limited to 8
  devices by default (an unofficial registry value reportedly raises it);
  macOS shares an internet connection rather than making a network without one;
  Linux can run a real access point (`hostapd`) on a USB adapter whose chipset
  supports AP mode, which is fine for a Small kit and not a substitute for real
  access points at 40.
- **With a radio on its USB port: yes.** An ESP32 or a LoRa board on USB is a
  standard Reticulum interface (an RNode over serial); the laptop becomes the
  kit's link to another kit.
- **Flashing those radios** happens from a laptop: browsers flash ESP32s
  through Web Serial (Chromium on the desktop; Chrome on Android is gaining it;
  Safari on iOS does not have it), and iOS gives apps no USB serial at all.

## 5. Outside the obvious

- **The Wi-Fi QR code.** `WIFI:T:WPA;S:<name>;P:<password>;;` printed on the
  kit's card is understood by the iPhone and Android cameras with no app. Forty
  people join in a minute. Already in the setup guide.
- **A room-wide join by sound.** ggwave (open source, MIT) sends 8–16 bytes per
  second through a speaker, audible or ultrasonic, with iOS and Android builds.
  Enough to hand every phone in a room a join code at once. Needs the microphone
  permission, and must be authenticated (anyone can play a sound).
- **One system sheet to join the kit** (iOS 18+): AccessorySetupKit lets an app
  discover a specific accessory and hand over its Wi-Fi with one Apple sheet, no
  typing, no extra prompts. The kit as a recognized accessory is a product-grade
  version of the QR card.
- **The brain as a post office.** Reticulum's LXMF has propagation nodes; the
  brain can be one: messages and files wait there for whoever is away.
- **Kits as data mules.** Two groups never need to be connected to share work: a
  phone or a whole kit carries the merged document from one to the other.
- **Coarse location for free.** Each access point knows which phones are on it:
  "which side of the room", with no GPS and no permission.
- **A status beacon.** The kit can advertise its battery and client count over
  Bluetooth LE, readable before anyone joins.
- **Sub-GHz Wi-Fi between kits.** Wi-Fi HaLow (802.11ah) sits between LoRa
  (kilobits, kilometres) and ordinary Wi-Fi (megabits, metres). Hardware is
  emerging; regulatory bands vary. To research before relying on it.
- **Sun.** A 10–20 W folding panel turns a one-day kit into a multi-day kit for
  the Pocket and Small tiers.

## Sources

- Ditto: *Transports Overview*; network deployment pages (docs.ditto.live).
- Briar FAQ (code.briarproject.org) and 2018 release note (briarproject.org).
- Reticulum Community Wiki quickstart; Reticulum discussion #307 (iOS);
  github.com/junomaluca/ReticulumMessenger; github.com/thatSFguy/reticulum-mobile-app;
  Reticulum manual (reticulum.network).
- Berty, *Berty, Libp2p and Bluetooth Low Energy* (berty.tech).
- Albrecht, Blasco, Jensen, Mareková, CT-RSA 2021 (eprint.iacr.org/2021/214);
  Albrecht, Eikenberg, Paterson, USENIX Security 2022.
- Inyangson et al., *Amigo*, ACM CCS 2025 (summary: IEEE Spectrum; corpus.lantern.io).
- Stute, Kreitschmann, Hollick, ACM MobiCom 2018 (arXiv 1808.03156) and the
  "Linux Goes Apple Picking" demo.
- Kleppmann et al., *Local-first software* (Onward! 2019); Kleppmann and Howard,
  *Byzantine Eventual Consistency* (2020); automerge.org; SRDS 2026 keynote.
- DTN surveys: arXiv 1210.0965; arXiv 2603.10153.
- LoRa: Ghaderi et al., IWQoS 2018 (Calgary); Meshtastic preprints arXiv
  2605.17063 and 2605.20379.
- NetSpot event-deployment guide; Cisco Meraki high-density guides; Purple
  high-density and captive-portal guides.
- goTenna Pro (TechCrunch 2017; everythingrf); Sacra market note on off-grid
  messaging.
- Plugable, Ethernet adapters and iPhone 15/16; Connectify and Microsoft Q&A on
  the Windows hotspot limit.
- ggwave (github.com/ggerganov/ggwave; Hackster.io).
- caniuse.com Web Serial; Chromium intent to ship (Web Serial over Bluetooth on
  Android).
