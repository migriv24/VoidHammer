---
type: Research
title: Hardware for 30 to 50 devices
description: "The deep dive on the range Void Hormiga's client sits in: what actually limits 30-50 phones on a carried Wi-Fi (airtime, multicast, legacy clients, placement, power; not bandwidth), the traffic a Void application makes at that size, the configuration rules that follow, four complete builds compared (three travel routers; upstream OpenWrt boards; one tri-band Wi-Fi 7 router; a ceiling access point on battery), power for a day, and how to load-test 50 devices without 50 phones."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Hardware for 30 to 50 devices

The Room tier of [the field kit](/guides/field-kit/choosing.md), looked at
closely, because it is the size Void Hormiga's client needs and the size where
choices start to matter: one travel router is no longer comfortable, and
venue-class gear is not yet needed.

> **Confidence.** Researched, not measured. Vendor figures are marked as such.
> The four builds below are candidates for the first real kit, and its
> measurements (watts, clients, runtime) will decide between them.

## What actually limits 30–50 devices

**Not bandwidth.** The traffic a Void application makes is small (below).
Even a modest Wi-Fi 6 access point moves a few hundred megabits a second in
practice. What runs out first is everything else:

1. **Airtime.** Every device on a channel takes turns on one shared medium.
   Forty phones on one radio contend forty ways, and each turn has overhead.
   Published design guidance plans **25–30 active clients per radio**
   (NetSpot's event guide); Meraki calls more than 30 per access point "high
   density". Vendor figures (70+, 120+, 250+) count how many can *associate*.
2. **Multicast at the slowest rate.** Broadcast and multicast frames go out at
   the network's lowest "basic" rate, so one Bonjour announcement on 2.4 GHz at
   1 Mbps costs the airtime of a large unicast frame. Forty iPhones chatter
   Bonjour. OpenWrt converts multicast to unicast on wireless by default
   (per-client, at each client's real rate), and raising the basic rate
   (dropping the legacy 802.11b rates) shortens what is left, at a small cost in
   range.
3. **Old devices on the same channel.** OFDMA, Wi-Fi 6's main tool for many
   clients, only helps Wi-Fi 6 clients; when a Wi-Fi 4 or 5 device talks, the
   access point falls back to ordinary OFDM for it (Purple's density guide). A
   kit cannot choose its members' phones; it can give the oldest ones their own
   band.
4. **Bodies and placement.** Forty people absorb 5 GHz well. An access point at
   waist height in a crowd serves a fraction of the room; the same unit above
   head height serves all of it.
5. **Power.** The units that handle density best draw the most, and the kit runs
   on batteries all day.

## The traffic a Void application makes at 40

Arithmetic, for planning:

| traffic | at 40 members | per second |
|---|---|---|
| commits (dispatched commands, through the brain) | a few per person per minute, a few hundred bytes each | negligible |
| presence, coalesced by the brain (one batch per member per tick) | 40 batches of ~39 entries × ~50 bytes, once a second | ~80 KB/s total |
| presence, **not** coalesced (one message per sender per recipient) | 40 × 39 messages | ~150 KB/s, and 1,560 frames a second |
| photos, **pushed** to everyone | 10 photos a minute × 3 MB × 39 recipients | **~160 Mbps** |
| photos, **thumbnails pushed, originals fetched when opened** | 10 × 30 KB × 39, plus the originals people open | a few Mbps |

Two software rules fall out, both Void Maiz's to build
(`VoidMaiz:/concepts/field-network.md`): **the brain coalesces presence**, and
**files go as thumbnails, with the original fetched on demand** (Palabra's
cautious fetch already has the "known but not fetched" state for this). With
both, 40 members are a light load. Without the second, a burst of photos is
the one thing that can saturate a room.

## Configuration rules for 30–50

These go into the [setup guide](/guides/field-kit/setup.md):

- **Two networks, by band.** `fieldkit` on 5 GHz (and 6 GHz where the units
  have it) for phones; `fieldkit-iot` on 2.4 GHz for ESP32-class devices (Void
  Buzz's) and the rare phone that has nothing else. Simpler and more predictable
  than steering one name between bands. Phones that can only use 2.4 GHz are
  now rare.
- **Channels: 40 MHz on 5 GHz, 20 MHz on 2.4 GHz**, each unit on its own
  non-overlapping channel. Narrow channels mean more of them, and less
  contention.
- **Drop the legacy rates** (no 802.11b; a basic rate of 12 Mbps or more), and
  keep multicast-to-unicast on (OpenWrt's default for wireless). Do not combine
  it with IGMP snooping without testing: users report Bonjour breaking.
- **Roaming between units**: enable 802.11r (fast transition) on the phones'
  network; 802.11k/v and `usteer` are optional, need OpenWrt's full `wpad`
  build, and owners report mixed results (iPhones are "opinionated" about which
  unit they stay on). Placing units so each covers its half well matters more.
- **Lift the access points above head height**: a collapsible light stand or a
  clamp per unit.

## Four builds

All four have the same brain (a Raspberry Pi 5, or a mini PC; below), the same
two networks, and the same configuration rules. They differ in the radios.

### A. Three travel routers (the default)

- **Units:** 3 × [GL.iNet Slate 7](/devices/gl-inet-slate-7.md) (Wi-Fi 7,
  dual-band, 1 GB RAM, USB-C PD 5/9/12 V, up to 18 W per CNX Software), daisy
  chained by cable (a unit in access-point mode bridges its two ports).
  A [Beryl AX](/devices/gl-inet-beryl-ax.md) can stand in for one of them.
- **Capacity:** three 5 GHz radios at ~25 active each: **~50–75** devices, so
  50 with headroom. Two units cover 30–40.
- **Strengths:** everything runs on USB-C PD from ordinary power banks; small,
  light, built to travel; GL.iNet's interface is approachable.
- **Weaknesses:** consumer 2×2 radios; vendor firmware based on an older
  OpenWrt; the client figures are vendor claims.

### B. Upstream OpenWrt boards

- **Units:** 2–3 × [OpenWrt One](/devices/openwrt-one.md) (the OpenWrt
  project's own hardware: MediaTek MT7981B, 1 GB RAM, **3×3 on 5 GHz**,
  2.5 GbE + 1 GbE, an M.2 NVMe slot, USB-C PD input, optional PoE; about $89
  with case at launch).
- **Capacity:** like A, with a stronger 5 GHz radio per unit.
- **Strengths:** upstream OpenWrt, so every setting in this page exists and
  stays maintained; with an NVMe drive, **one unit can host the brain**.
- **Weaknesses:** a board in a case rather than a travel product; sources
  disagree whether its PD input wants 12 V or 15 V (check the bank's output
  list); less hand-holding.

### C. One tri-band Wi-Fi 7 router

- **Unit:** 1 × [GL.iNet Flint 3](/devices/gl-inet-flint-3.md): 2.4 GHz,
  5 GHz and **6 GHz** radios in one box, 1 GB RAM, five 2.5 GbE ports, 12 V /
  4 A barrel input, under 25 W (vendor).
- **Capacity:** three radios. The 6 GHz band is empty of legacy devices and
  serves the newest phones (iPhone 15 Pro and later; the iPhone 16 family has
  Wi-Fi 7; recent Android flagships), which takes them off 5 GHz for everyone
  else.
- **Strengths:** one unit, one place, the most radio per watt.
- **Weaknesses:** a single point of failure and a single spot in the room;
  **12 V power** (a PD bank that offers 12 V plus a USB-C-to-barrel trigger
  cable, or a 12 V battery; many banks skip 12 V, going from 9 V straight to
  15 V); heavier; 6 GHz is not allowed in every country.

### D. A ceiling access point on battery

- **Units:** 1–2 × [TP-Link Omada EAP650](/devices/tp-link-eap650.md) (Wi-Fi 6,
  "250+ clients" per vendor, **accepts 12 V DC as well as PoE**, standalone
  mode without a controller) plus a [Beryl AX](/devices/gl-inet-beryl-ax.md) as
  the router (DHCP, DNS, the probe answers).
- **Capacity:** the most per unit; access points of this class are designed for
  rooms full of people.
- **Strengths:** built for density; mounts on a light stand; 12 V DC means no PoE
  injector.
- **Weaknesses:** two kinds of device to configure; without a controller, no
  coordinated roaming; 12 V power as in C; the least "backpack" of the four.

### Side by side

| | A: 3 travel routers | B: OpenWrt One ×2–3 | C: Flint 3 | D: EAP650 + router |
|---|---|---|---|---|
| radios serving phones | 3 × 5 GHz | 2–3 × 5 GHz (3×3) | 5 + 6 GHz | 1–2 × 5 GHz (pro) |
| power | USB-C PD, any bank | USB-C PD (12 or 15 V) | 12 V barrel | 12 V DC + USB-C |
| planned draw (with a Pi 5 brain) | ~35 W (3 × ~10 + 5) | ~25–30 W | ~20 W (15 + 5) | ~23 W (12 + 6 + 5) |
| units to place | 3 | 2–3 | 1 | 1–2 + 1 |
| single point of failure | no | no | yes | partly |
| ease of setup | easiest | most control | easy | most parts |
| fits | one backpack | one backpack | one backpack, heavier | backpack + stands |

Planned draws are vendor ceilings or estimates; the first kit's power meter
replaces them.

**Lean for the Hormiga client's 40:** **A with two units to start, the third
bought when the first test shows the need**, because it runs from the power
banks anyone has, has no single point of failure, and grows by the same unit.
**C** is the better radio per watt if most phones are recent and 6 GHz is legal
where they work. **B** is the long-term choice once the kit's configuration is
settled and someone wants it on upstream OpenWrt. **D** is for a client whose
rooms are hardest (concrete, crowds) and who will carry stands.

## The brain at 40

Either is enough for 40 members; the room host's work is small.

- [Raspberry Pi 5](/devices/raspberry-pi-5.md) (8 GB): ~3 W idle, ~9 W under
  full load; USB-C PD (5 V / 5 A for full USB current).
- [An N100 / N150 mini PC](/devices/n100-mini-pc.md): ~5–8 W idle at the wall
  for a well-behaved unit (some reach 14 W), x86, an SSD, more headroom for
  Reticulum, a desktop session host and logs; usually a 12 V or 19 V barrel.
- In build B, the brain can live on an OpenWrt One with an NVMe drive.

## Power for a day

Usable energy is about 85% of a bank's rating. For eight hours:

| build | planned draw | energy for 8 h | 99 Wh banks |
|---|---|---|---|
| A (3 units + Pi 5) | ~35 W | ~330 Wh | 4 (likely 3 once measured) |
| B (3 units + brain on one) | ~25 W | ~235 Wh | 3 |
| C (Flint 3 + Pi 5) | ~20 W | ~190 Wh | 2–3, **with 12 V output** |
| D (EAP650 + Beryl AX + Pi 5) | ~23 W | ~215 Wh | 3, one with 12 V |

**Airline rules** (the FAA baseline as summarised by airlines and retailers):
spare lithium batteries go in carry-on only; up to 100 Wh needs no approval;
101–160 Wh needs the airline's approval, at most two; over 160 Wh is not allowed
(airlines can be stricter). A kit of several 99 Wh banks flies; a 300 Wh power
station does not.

**12 V from a power bank:** a USB-C PD "trigger" cable asks the bank for 12 V
and ends in a barrel plug. It works only if the bank's PD outputs include 12 V
(check the list printed on it), at a current above the device's draw, with the
barrel's size and polarity matching (commonly 5.5 × 2.1 mm, centre positive).

## Testing 50 devices without 50 phones

Three layers, because each tests something different:

1. **Real behaviour: 4–6 real phones**, two iPhones and two Androids at least
   (the setup guide's at-home test). Only real phones show iOS's permission
   prompts, backgrounding and roaming habits.
2. **Radio load: a swarm of cheap Wi-Fi boards.** Twenty ESP32 boards, each
   associated to the kit and running a small loop (fetch a file from the brain,
   post a small message, repeat), are twenty real stations contending for
   airtime, taking DHCP leases and chattering. **ESP32-C5** boards are dual-band
   Wi-Fi 6, so they load the 5 GHz band phones use; older ESP32s load only
   2.4 GHz. Afterwards they are Void Buzz hardware. (An idea, not something
   anyone has built here yet.)
3. **Protocol load: simulated members.** A laptop runs 40 headless sessions of
   the application against the brain, to measure the sync and presence load
   without any radio at all.

The kit passes when the real phones still behave with the swarm and the
simulated members running.

## Sources

- NetSpot, *Wi-Fi deployment for high-density events* (25–30 per radio);
  Cisco Meraki, *High Density Wi-Fi Deployments*; Purple, *OFDMA in dense
  environments*.
- OpenWrt forum and openwrt-devel on `multicast_to_unicast` and basic rates;
  OpenWrt documentation, *Setting up usteer and band-steering*; libe.net on
  802.11r; Tao of Mac (2026) on indoor roaming with OpenWrt.
- GL.iNet product pages and CNX Software (Slate 7, Flint 3); ServeTheHome and
  GL.iNet (Beryl AX); linuxiac, Software Freedom Conservancy and androidpimp
  (OpenWrt One); TP-Link Omada (EAP650 specification, EAP power supply FAQ).
- Raspberry Pi power: raspberry.tips; N100 power: minipclab.com and LowEndTalk.
- USB-C PD trigger cables: zbotic.in guide and retail listings.
- DC-to-PoE injectors: Tycon Power and AIR802 listings.
- Airline battery rules: summaries by airlines and retailers of the FAA
  baseline (yourmileagemayvary.com, Anker, Amadeus).
- iPhone Wi-Fi: MacRumors and AppleInsider (iPhone 15 Pro: Wi-Fi 6E);
  Applesfera and others (iPhone 16 family: Wi-Fi 7).
