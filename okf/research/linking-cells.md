---
type: Research
title: Linking cells into one network
description: "What happens when a second router-and-brain is added and declared 'the same network': when phones roam on their own and when they do not, why capacity grows only with distinct channels (and how many there are), the four ways to connect cells (cable, a dedicated wireless bridge, a mesh, Reticulum between brains) with what each costs, choosing channels by graph colouring, one DHCP authority, and the line between one network and a federation of networks."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Linking cells into one network

The author's scenario: set up a router with a brain (a **cell**,
[cells](/concepts/cells.md)), then another, *"connect this router itself to
another router, and make a 'rule' … that these are connected and part of the
same network. Therefore expanding the flow of data and lessening any bandwidth
limitations … I can do this N amount of times."* And: *"a mobile device
shouldn't need to have to reconnect to a different wifi each time. Ideally this
is automatic and dependent on ping strength."*

> **Confidence.** Read, not measured. Sources at the end. The roaming threshold
> in particular is from one translation of Apple's guide; verify on real phones.

## 1. Roaming is automatic if the cells look like one network

A phone moves between access points by itself when they advertise **the same
network name, the same security and the same password**. It never asks the user
to reconnect: from the phone's side it is one network with several radios.

- **The phone decides when.** Apple's deployment guide says its devices pick
  when to roam from signal strength and the access points available on the same
  network; one version of the guide puts the trigger at about −70 dBm. Phones
  are "sticky": they hold a weak access point longer than an engineer would like.
- **Three standards make roaming fast and well-chosen**, and Apple supports all
  three (iPhone 5s onward): **802.11k** gives the phone a list of nearby access
  points so it scans three channels instead of all of them; **802.11v** lets
  the network suggest a better one; **802.11r** (fast transition) makes the
  switch take tens of milliseconds instead of a full reconnection. Android
  support varies by maker; 802.11r alone is reported to work well with nearly
  all devices.
- **Mesh protocols do not roam phones.** batman-adv or 802.11s move frames
  between routers; which router a phone uses is still the phone's choice
  (OpenWrt forum). Roaming is configured on the access points, not the mesh.

So "automatic, based on signal" is real, and it is the phone's job; the cells'
job is to make every access point look like the same network and to tell the
phone about its neighbours.

## 2. Capacity grows only with distinct channels

Two access points **on the same channel within earshot share one channel's
airtime**: adding the second adds coverage, not capacity. Capacity grows when
each cell is on a channel the others are not using (frequency reuse), so the
number of channels is the real limit in one room:

| band | non-overlapping channels (US) | notes |
|---|---|---|
| 2.4 GHz | **3** at 20 MHz (1, 6, 11) | keep for ESP32-class devices |
| 5 GHz, no radar rules | **4** at 40 MHz (36/40, 44/48, 149/153, 157/161); 8 at 20 MHz | always available |
| 5 GHz, with DFS | **12** at 40 MHz in total | DFS channels must listen for radar and can force an access point to jump channels |
| 6 GHz (Wi-Fi 6E/7) | many more, where the country allows it | only newer phones use it |

Rules of thumb that follow:

- **Up to 4 cells in one room**: one non-radar 40 MHz channel each. Easy.
- **5 to 8 cells in one room**: 20 MHz channels (half the speed per phone,
  twice the channels), DFS channels where the routers support them, and lower
  transmit power so each cell's footprint shrinks.
- **Beyond that in one room**: 6 GHz for the phones that have it, or the room
  is past what more routers can fix (venue-class equipment with central radio
  management).
- **Cells in different rooms** reuse the same channels freely when walls
  separate them; that is where "N cells" scales without limit.

Measure, do not assume: Void Chisme's wireless checks (channel utilisation,
co-channel interference) are what tell a kit whether a new cell added capacity
or only noise.

## 3. Four ways to connect cells, with what each costs

| backhaul | how | cost to the phones' airtime | distance | verdict |
|---|---|---|---|---|
| **Ethernet cable** | a cable between the routers (one LAN port each) | **none** | ~100 m per cable | **the default**: fastest, simplest, and it never competes with phones |
| **Dedicated wireless bridge** | a pair of point-to-point 5 GHz radios (TP-Link CPE510 class: vendor "300 Mbps, several km"; NanoStation class: ~150 Mbps real) between the cells | none (separate radios, aimed at each other) | tens of metres to kilometres, line of sight | **when a cable cannot reach**: across a field, between buildings |
| **Mesh over the routers' own radio** | 802.11s, batman-adv or GL.iNet's mesh | **high**: a single-radio mesh roughly **halves throughput every hop**, because the same radio relays and serves | room to room | convenience, not capacity; acceptable for one hop; a tri-band router with a band reserved for backhaul avoids most of the cost |
| **Reticulum between brains** | the brains sync over anything (LoRa, a bridge, the internet) | none | anything | **not one network**: two networks whose *documents* stay in sync (§5) |

batman-adv versus 802.11s, if a mesh is used: batman-adv behaves like an
Ethernet switch across the routers and carries VLANs; 802.11s is lighter and
built into Wi-Fi; published head-to-head measurements are old (2011–2013) and
inconclusive. GL.iNet's own mesh (up to eight nodes, three hops recommended)
is the easiest on their routers.

## 4. What "the same network" needs, beyond the radio

- **One subnet, one DHCP authority.** Every cell's router is in access-point
  mode except one, or every brain serves a **disjoint slice** of the address
  pool (split-scope DHCP), so the network survives any one cell leaving.
- **One mobility domain** for 802.11r: every access point shares the domain and
  key.
- **One name for the brain service**: Bonjour finds whichever brain is nearest;
  the brains are replicas of the same work and sync each other (Palabra), so a
  phone may talk to any of them.
- **One channel plan**, computed rather than typed: choosing channels so that
  cells that hear each other differ is **graph colouring** (each cell a vertex,
  "hears each other" an edge, channels the colours). Commercial controllers do
  exactly this from what each access point hears (Fortinet's patents); the
  research literature has better heuristics than the common greedy one (the
  Vertex Merge algorithm against DSatur; Riihijärvi, Petrova and Mähönen). The
  brains have what they need to do it: each router can report which others it
  hears and how loudly.

## 5. One network, or a federation

Two different things are both called "linking", and the rule must say which:

| | **one network** | **a federation** |
|---|---|---|
| when | cells close enough to cable or bridge (a building, a field) | cells far apart, or only sometimes connected |
| phones | roam between cells without noticing | stay on their own cell's network |
| what is shared | the radio network itself (one subnet) | the **work**: brains sync documents over Reticulum when they can reach each other |
| capacity | adds when channels differ | each network has its own; nothing is shared but data |
| failure | a cut cable splits it; split-scope DHCP keeps both halves working | the normal state; merging resumes on contact |

A federation is what Void Palabra was built for (a lattice merge that needs no
order), and phones or whole kits carrying work between them is free.

## 6. How many cells, then

Within one room: as many as there are distinct channels (4 easily, about 8 with
care, more with 6 GHz). Across rooms and buildings: as many as there are rooms,
cabled or bridged. Across distance: a federation of any size. The limits that
would appear around a few hundred devices on one network (broadcast and
multicast load in one subnet) are the point where a network becomes two
federated ones.

## Sources

- Apple, *Platform Deployment*: Wi-Fi roaming support in Apple devices
  (support.apple.com/102002 and the deployment guide dep98f116c0f); the −70 dBm
  figure appears in the Swedish edition.
- Cisco, real-time traffic over WLAN design guide; Cisco white paper on 802.11r.
- OpenWrt documentation, *Setting up usteer and band-steering*; OpenWrt forum
  threads on mesh11sd, 802.11k/v and batman-adv; qquack.org (batman-adv guide);
  libe.net (802.11r).
- Throughput per mesh hop: Cisco and Aruba community threads; Dr. Dobb's,
  *Maximizing performance of a wireless mesh*; US patents on multi-hop backhaul.
- batman-adv vs 802.11s: B.A.T.M.A.N. mailing list (2013); TU Darmstadt review (2011).
- 5 GHz channel plans: AccessAgility, networklessons.com, Purple, EnGenius.
- Channel assignment: Fortinet patents US 9743418 and US 9992737; Riihijärvi,
  Petrova, Mähönen (Ad Hoc & Sensor Wireless Networks); IEICE 2012 (OSA-enabled
  WLANs); the Vertex Merge Algorithm (core.ac.uk).
- Point-to-point bridges: TP-Link CPE510 and Ubiquiti NanoStation listings
  (vendor figures).
- GL.iNet mesh page (eight nodes, three hops).
