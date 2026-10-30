---
type: Concept
title: Cells
description: "The author's scenario as a design: a cell is one router and one brain (an old laptop or a Raspberry Pi) that Void Hammer turns into a network any device can join; cells link into one network or a federation by a rule; ESP32s help in their own ways; Void Chisme watches it. Step by step, with what is decided, what is researched, and what is open."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Cells

**The author, 2026-10-17**, the ideal scenario: buy a router, connect it to a
PC (a Raspberry Pi or an old laptop), download Void Hammer and configure it;
Hammer installs what the system needs (likely its own Linux on the old PC);
any device joins the Wi-Fi; name it, password optional; every device on it can
talk to every other (*"PC, iPhone, Samsung, heck maybe even an oculus quest"*);
phones keep mobile data for the internet if possible; monitoring tools (*"maybe
void chisme helps"*); a second cell linked to the first by a **rule**, N times;
other kinds of devices (ESP32s, a swarm) helping; phones roaming on their own.

A **cell** is one router (the radio) and one brain (the computer). Below, the
scenario in order.

## 1. The brain: an old laptop or a Raspberry Pi

Both work, and one Hammer image covers both (x86-64 and arm64).

| | old laptop | Raspberry Pi 5 |
|---|---|---|
| cost | often free, or cheap used | new board, plus case and storage |
| power | more (anecdotally ~3–15 W lid closed, often more) | ~3 W idle |
| **built-in battery** | **yes: a free UPS**; a cell survives a swapped power bank | no |
| screen and keyboard | **yes**: set up and watch the cell without another computer | no |
| Ethernet | often missing on thin models: a USB 3 gigabit adapter | yes |
| power from a bank | USB-C PD laptops: a ≥60 W PD bank; barrel laptops: a 20 V PD trigger cable with the right plug, if the bank offers 20 V | USB-C PD |
| weight | heavier | light |

What makes an old laptop a good brain: 64-bit, about 2015 or newer, a battery
that still holds a charge, Ethernet or USB 3, and ideally USB-C charging. Set
to stay awake with the lid closed (`HandleLidSwitch=ignore`), and kept where
air reaches it (laptops are designed to breathe with the lid open). The
dictionary entry is [old laptop as a brain](/devices/old-laptop.md).

## 2. Hammer prepares the brain

The author expects Hammer to *"automatically install drivers"* and probably its
own Linux. That is the right shape:

1. **On any computer**, Void Hammer writes a **Hammer brain image** to a USB
   stick (as Raspberry Pi Imager does): a minimal Debian-based Linux with the
   firmware packages most laptops' Wi-Fi and Ethernet need, plus everything a
   brain runs (below). For a Pi, the same image is written to its card.
2. **Booting the laptop from the stick installs it**, after a plain warning that
   the laptop's disk is erased. That is an **effect** with its consequence said
   first ([flashing](/concepts/flashing.md)'s rule); a person confirms it.
3. **On first boot** the brain finds the router on its Ethernet port, asks for
   the router's admin password once, and **adopts** it: configures it through
   OpenWrt's own interface (GL.iNet's firmware is OpenWrt-based and offers SSH),
   with the settings of the [setup guide](/guides/field-kit/setup.md) applied by
   the machine instead of by hand.
4. **The person names the network** and chooses whether to set a password.

What the brain runs: the application's room host (Void Maiz's Q41), Reticulum
(`rnsd`, transport on), Bonjour advertising, and **Void Chisme's sensor**
(`chismed`) watching the cell (§8).

## 3. A password, or not

The cell has no internet, but it is not empty: the work is on it. On an open
network anyone in range can join, and anything sent without encryption is
readable by them. Today's LAN session is unencrypted (it says so on screen);
Reticulum sessions are encrypted. So:

- **Recommended: a password** (printed as a QR code on the cell's card, so
  joining is still one scan).
- **Without a password**, prefer **Enhanced Open** (WPA3's OWE: encryption with
  no password) where every member's device supports it, and only Reticulum
  (encrypted) sessions on top. Device support for OWE varies and is to be
  verified before relying on it.

## 4. Any device, any kind

Everything on the cell is on one IP network, so an iPhone, a Samsung phone, a
Windows PC, a Mac and a Raspberry Pi reach each other the same way. A headset
like a Quest runs Android underneath and would use the Android build of a Void
application (the device can join any Wi-Fi; the application has to exist for
it). What matters is not the device's maker but that it runs the Void
application and can join Wi-Fi.

## 5. Mobile data at the same time (maybe)

The honest answer from the research: **on Android, yes; on iPhone, mostly.**

- **Android** keeps a Wi-Fi with no internet connected and sends internet
  traffic over mobile data. The application must bind its local connections to
  the Wi-Fi (`bindProcessToNetwork` or per socket); that is library work.
- **iPhone** detects a Wi-Fi without internet and may use cellular for the
  internet, sometimes after asking; an app can require the Wi-Fi interface for
  its local connections (Network framework). One Apple developer thread reports
  local connections failing when the Wi-Fi offers no default route and cellular
  is on; Apple's engineer called it a likely bug. To be tested on real iPhones.
- **So a cell has two modes**, and the person picks:
  - **local-only** (members have mobile data): the cell does *not* pretend to be
    the internet; phones keep cellular for the internet and the cell for the work;
  - **off-grid** (nobody has mobile data): the cell answers the phones' internet
    probes so they stop nagging and stay connected (Q9).
  - A third mode follows for free: **uplink**, if a brain ever has real internet
    (a tethered phone, a satellite terminal), the cell is an ordinary router.

## 6. Linking cells by a rule

The heart of the scenario, researched in depth in
[linking cells](/research/linking-cells.md). In short:

- **The rule** is a link between two cells in the network plan, with two things
  said: **what kind** (*one network*: phones roam between them; or a
  *federation*: separate networks whose work stays in sync) and **what carries
  it** (a cable, a point-to-point wireless bridge, a mesh, Reticulum).
- **The plan is a Void Core document**, so linking is a command
  (`link cell-a cell-b --relation one-network --backhaul cable`), logged,
  undoable, visible to every brain, and merged by Palabra like any other
  document. Void Chisme already plans to keep "the plan" beside the observed
  network and provision it onto equipment; the cell plan is that plan.
- **When two cells become one network**, the brains carry it out: same name,
  password and 802.11r mobility domain on both; channels chosen by graph
  colouring from what each router hears; one DHCP authority or split address
  pools; one Bonjour service name that finds the nearest brain; brains syncing
  each other. Phones then roam on their own, by signal, with no reconnecting.
- **Capacity grows only with distinct channels.** In one room that means about
  4 cells easily and about 8 with care (narrower channels, radar-shared
  channels, lower power), more with 6 GHz; across rooms, without limit.
- **The backhaul decides how much is gained.** A cable or a dedicated bridge
  costs the phones nothing; a mesh over the routers' own radio roughly halves
  throughput per hop, so it extends coverage rather than capacity.

## 7. Other devices in the mix: what ESP32s can do

An ESP32 cannot add capacity for phones (its access point takes 15 stations, on
2.4 GHz, at modest speed). It can do things a router cannot:

| use | how | why it helps |
|---|---|---|
| **a small cell for small devices** | an ESP32 access point for sensors and Void Buzz devices | keeps them off the phones' radios |
| **sensors for the monitor** | ESP32s in promiscuous mode around the space, reporting how busy each channel is and how strong each cell sounds | Void Chisme gets a map of where the air is crowded, which no single router sees |
| **doorbells for iPhones** | each ESP32 a Bluetooth LE peripheral that up to ~9 phones stay connected to; when the brain has news it rings | **a backgrounded iPhone is suspended on Wi-Fi, but an app connected to a BLE peripheral in the background can be woken by it** (CoreBluetooth's background mode), so it wakes and syncs. Five boards for forty phones. An idea to test, not a promise |
| **a fallback link** | a phone that walked out of Wi-Fi reaches the nearest ESP32 over Bluetooth LE | slow, but not nothing; works between iPhone and Android |
| **links between far cells** | ESP-NOW, or LoRa on an RNode-compatible board | a federation's thin channel when nothing else reaches |
| **load testing** | a swarm of ESP32-C5s as Wi-Fi clients | [30 to 50 devices](/research/thirty-to-fifty.md) § testing |
| **zones** | Bluetooth beacons by area | "which part of the room" for Hormiga's map and Void Buzz |

A cell plus a swarm is a cell with senses and a doorbell, not a faster cell.

## 8. Watching it: Void Chisme

Void Chisme is the family's network analysis and management library, with an
always-on sensor (`chismed`) and an OpenWrt adapter in its plan. On a brain it
is the cell's monitor: clients per access point, channel utilisation (under 50%
fine, over 70% slow for everyone, its wireless page says), retries, signal,
co-channel interference between cells, alerts that are raised once and resolved
by a person, and "the plan versus the network". Hammer installs it on the
brain; Chisme owns what it measures and how. A message asks them.

## 9. Phones helping themselves

Between an iPhone and an Android phone, only Bluetooth LE crosses without a
cell, so phones cannot form their own fast network. They can still help:

- **roam on their own** between cells of one network (§6);
- **carry work between a federation's cells** (a phone that synced in one merges
  into the next);
- **report how the network feels from where they stand** (latency to the brain
  on every device; signal strength on Android), so the monitor sees weak spots
  from the people's side;
- **relay over Bluetooth LE** when a phone is out of Wi-Fi range (slow, last
  resort).

## Ownership

- **Void Hammer**: the cell as a product: buying, the brain image, adopting the
  router, the cell plan and linking, the radios and transports (moved here from
  Void Maiz on 2026-10-17: [networking](/concepts/networking.md)).
- **Void Chisme**: watching and managing the running network.
- **Void Palabra**: what crosses: sync, merge, Reticulum.
- **Void Maiz**: what networking looks like in an application (presence, marks,
  the session panels) and the application shell.
- **The application**: who may join, and what may leave the device.
