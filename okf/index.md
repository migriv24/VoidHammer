---
type: Index
title: Void Hammer
description: "The front door: Void Hammer is a dictionary of hardware and a library of tutorials in one learnable format, with flashing, prices and bulk planning, and since 2026-10-17 the family's networking (moved from Void Maiz). Founded 2026-10-17. Code: the networking library (net/); the application is not built."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Void Hammer

**A dictionary of hardware and a library of tutorials, in one format, that you
can act on**: look a device up, follow a guide step by step next to it, flash
it, and plan what to buy and from whom. Founded 2026-10-17 on the author's call
(*"a massive dictionary of documentation, where we also go through and have our
own format for the documentation to make it easier to learn from"*), out of the
field-kit work for Void Hormiga's client.

> **Name.** Proposed as *Void Lightyear*; founded as **Void Hammer** ("it's all
> about hardware"), because "Lightyear" is an operating company's name and,
> beside Void Buzz, reads as Disney's Buzz Lightyear. The author can overrule
> (Q1). Code identifiers: `voidhammer`.

## Status

**Phase 0: concept, plus one library.** The family's **networking code moved
here from Void Maiz** on the founding day (`net/`: `voidhammer_reach` and
`voidhammer_net`), built from Void Maiz's CMake and verified against both of its
hosts ([networking](/concepts/networking.md)). The application itself is not built. OKF first, as in every Void project: the design
is written before the program. The first **content** exists already: the field
kit research and guides, moved here from Void Maiz on founding day.

## Concepts

- **[Networking](/concepts/networking.md)**: what moved from Void Maiz (reaching
  devices, the sync engine over Palabra), the new line between Hammer, Maiz,
  Palabra and Chisme, how no host's build changed (measured), Palabra consumed
  correctly, and phase 2. Moved with it: [LAN transport](/concepts/lan-transport.md),
  [radios](/concepts/radios.md), [the field network](/concepts/field-network.md).
- **[Cells](/concepts/cells.md)**: the author's scenario as a design. A router
  plus a brain (an old laptop or a Pi) that Hammer prepares; any device joins;
  password optional; mobile data kept where the phone allows; Void Chisme
  watching; cells linked by a rule into one network or a federation; what
  ESP32s add (sensors, iPhone doorbells, links, a small cell); phones helping.
- [Charter](/concepts/charter.md): what Void Hammer is (dictionary, guides in
  one format, guide sessions, flashing, prices), what it owns and what it
  borrows from the family, and the name.
- [The Hammer format](/concepts/format.md): how every entry and guide is
  written. Four kinds never mixed (Diátaxis); action-first steps with recovery
  built in (Carroll's minimalism research); facts in fields; every step says
  what you should see and what to do if you do not. An OKF profile.
- [Catalog, prices and bulk](/concepts/catalog.md): a price is a dated claim
  from a source; quantity breaks and currencies as given; official distributor
  APIs and people, never scraping; a kit's BOM priced across vendors.
- [Flashing](/concepts/flashing.md): an effect with its consequence said first,
  granted by a person; toolchain holidays (esptool, UF2, dfu-util, avrdude,
  router uploads); desktop first, since iOS gives apps no USB.
- [Family](/concepts/family.md): what Hammer shares with Void Hormiga (a lot),
  and why it shares it through Void Maiz rather than through Hormiga.
- [Prior art](/concepts/prior-art.md): OpenWrt's Table of Hardware, ESPHome and
  Tasmota databases, Adafruit Learn, ESP Web Tools, PlatformIO, InvenTree,
  Octopart, Kitspace: what each teaches and where each stops.

## Content

- **[The field kit](/guides/field-kit/index.md)**: carrying a Wi-Fi network
  with no internet so 40+ Apple and Android devices can work together off the
  grid. [Choosing a kit](/guides/field-kit/choosing.md) (tiers by device count:
  Pocket, Small, Room, Hall; Venue as design only) and
  [setting one up](/guides/field-kit/setup.md), the first guide written in the
  Hammer format.

## Devices

The first dictionary entries, in the Hammer format (facts in fields, each with
its source and confidence):
[GL.iNet Slate 7](/devices/gl-inet-slate-7.md) ·
[GL.iNet Beryl AX](/devices/gl-inet-beryl-ax.md) ·
[OpenWrt One](/devices/openwrt-one.md) ·
[GL.iNet Flint 3](/devices/gl-inet-flint-3.md) ·
[TP-Link Omada EAP650](/devices/tp-link-eap650.md) ·
[Raspberry Pi 5](/devices/raspberry-pi-5.md) ·
[N100 / N150 mini PC](/devices/n100-mini-pc.md) ·
[ESP32-C5](/devices/esp32-c5.md) ·
[old laptop as a brain](/devices/old-laptop.md).

## Research

- [Linking cells into one network](/research/linking-cells.md): roaming is the
  phone's and automatic when cells look like one network (Apple supports
  802.11k/v/r); capacity grows only with distinct channels (4 easy, ~8 with care
  in one room); cable or a dedicated bridge costs phones nothing, a mesh halves
  throughput per hop; channels by graph colouring; one network versus a federation.
- [Hardware for 30 to 50 devices](/research/thirty-to-fifty.md): what limits
  that range (airtime, multicast at the slowest rate, old phones, bodies,
  power; not bandwidth), the traffic a Void application makes at 40, the
  configuration rules, four builds compared (three travel routers; OpenWrt One
  boards; one tri-band Wi-Fi 7 router; a ceiling access point on 12 V), power
  for a day under airline rules, and testing with a swarm of Wi-Fi boards.

- [Off-grid collaboration between Apple and Android devices](/research/off-grid-collaboration.md):
  what Ditto, Briar, Reticulum, Meshtastic, Berty, Bridgefy and others do;
  recent academic work (Amigo at CCS 2025, the Bridgefy breaks, AWDL reverse
  engineering, local-first sync, delay-tolerant networking, LoRa measurements);
  phone add-ons and laptops over USB, judged; ideas from outside the obvious.

## Elsewhere

- [Log](/log.md) · [Developer questions](/developer_questions.md)
- The software side of the field kit is Void Maiz's:
  `VoidMaiz:/concepts/field-network.md` (plain-text cross-bundle reference;
  OKF links are bundle-root-relative).
