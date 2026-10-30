---
type: Guide
title: Set up a field kit (Room tier)
description: "Two travel routers, a Raspberry Pi 5 brain and three power banks, configured so 26-60 Apple and Android devices share one Wi-Fi with no internet and reach the brain. Step by step, each step with what you should see and what to do if you do not; then the at-home test, packing, and undo. Smaller kits skip the steps for units they do not have."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
kit: field-kit-room
diataxis: how-to
time: about 2 hours the first time, 2 minutes in the field after that
---

# Set up a field kit (Room tier)

## Goal

Every phone in the room joins one Wi-Fi network with no internet, and the Void
application on each one finds the brain and syncs through it.

## You will need

| qty | what | entry |
|---|---|---|
| 1 | travel router for AP 1 (Slate 7 class) | [choosing](/guides/field-kit/choosing.md) § access point |
| 1 | travel router for AP 2 (Beryl AX class) | same |
| 1 | Raspberry Pi 5 (4 or 8 GB) with a 64-bit OS on a good microSD or SSD | § brain |
| 3 | USB-C PD power banks, 99 Wh or less | § power |
| 1 | USB-C power meter | § power |
| 1 | short Cat6 cable (AP 1 → brain) | § cables |
| 1 | long Cat6 cable, about 10 m (AP 1 → AP 2) | § cables |
| 3 | USB-C cables rated for each load (an e-marked 5 A one for the Pi) | § cables |
| 2 | collapsible light stands or clamps, to lift each access point above head height | [30 to 50 devices](/research/thirty-to-fifty.md) |
| 1 | a printed card (step 0) | — |
| 2+2 | iPhones and Android phones for the test (borrowed is fine) | — |
| — | home internet and mains power, **for setup day only** | — |

A Pocket or Small kit uses only AP 1 (and the brain on it or on a laptop);
skip the AP 2 steps.

## Before you start

- **A firmware update can fail** (steps 1.1, 2.1): do it on mains power, never
  on a bank, and do not unplug during it.
- **Step 1.7 makes phones believe the kit has internet.** Do it only on a kit
  that will never have an internet uplink (Void Maiz's Q42).
- Menu names are GL.iNet's ("Advanced" opens OpenWrt's own LuCI); other
  OpenWrt routers have the same settings under other names.

## Step 0: plan names and numbers (on paper)

| id | do | you should see | if not |
|---|---|---|---|
| 0.1 | Choose two network names and a long random password: `fieldkit-hormiga` for phones (5 GHz) and `fieldkit-hormiga-iot` for 2.4 GHz devices. | Both written on the card. | — |
| 0.2 | Choose a private subnet that will not clash with home networks: `10.77.0.0/24` (avoid `192.168.0.x` and `192.168.1.x`). | AP 1 `10.77.0.1`, brain `10.77.0.2`, AP 2 `10.77.0.3` on the card. | — |
| 0.3 | Choose channels: AP 1 on 5 GHz 36 and 2.4 GHz 1; AP 2 on 5 GHz 149 (or 44) and 2.4 GHz 11. | Written on the card. | — |
| 0.4 | Make a Wi-Fi QR code for the **phones' network** from `WIFI:T:WPA;S:<name>;P:<password>;;` and print it on the card. | A phone camera pointed at it offers to join the network. | Look for a stray space or semicolon in the text. |

## Step 1: the main access point (AP 1)

| id | do | you should see | if not |
|---|---|---|---|
| 1.1 | Power AP 1 from the wall, join its default Wi-Fi, open its admin page, set an admin password, and **update the firmware**. | The latest version reported. | No internet to update from: plug its WAN port into the home router for this step only. |
| 1.2 | Set the LAN address to `10.77.0.1`, DHCP pool `10.77.0.100`–`10.77.0.250`. | The admin page moves to `10.77.0.1` (reconnect). | Your laptop kept its old address: rejoin the Wi-Fi. |
| 1.3 | Wi-Fi: the phones' network on **5 GHz** (40 MHz wide) and the `-iot` network on **2.4 GHz** (20 MHz), each on its planned channel, WPA2/WPA3 mixed, the same password. | Two networks, one per band. | A phone that sees only the `-iot` network is 2.4 GHz-only: let it join that one. ESP32-class devices use 2.4 GHz only. |
| 1.3b | **Drop the legacy rates**: no 802.11b, basic rate 12 Mbps or more. Leave multicast-to-unicast on (OpenWrt's default on wireless); do not turn on IGMP snooping without testing Bonjour. | Bonjour still finds the brain (3.3). | If Bonjour stops working, undo the last change. |
| 1.3c | On the phones' network, enable **802.11r (fast transition)**. | — | If a phone cannot join afterwards, turn it off: some older devices dislike it. |
| 1.4 | **Turn client isolation off** ("AP isolation", "guest mode"). | Off on both bands. | No such setting means it is off. |
| 1.5 | Add the unused **WAN port to the LAN bridge** (there is no internet to plug into). | Two LAN ports: one for the brain, one for AP 2. | If the firmware will not, use a small USB-powered switch. |
| 1.6 | Give the brain a fixed lease (MAC from 3.2 → `10.77.0.2`) and a DNS record `brain.kit.lan` → `10.77.0.2`. | Both listed under DHCP / DNS. | — |
| 1.7 | **Off-grid kits only:** make the router's DNS answer `captive.apple.com` and `connectivitycheck.gstatic.com` with `10.77.0.1`, and serve `/hotspot-detect.html` (a page containing `Success`) and `/generate_204` (an empty 204). | A phone on the kit stops saying "No Internet". | iPhones remember the old result: forget the network and rejoin. |
| 1.8 | Turn off VPN, cloud and remote management, and any internet "connection check". | Nothing on the status page waits for the internet. | — |

## Step 2: the second access point (AP 2)

| id | do | you should see | if not |
|---|---|---|---|
| 2.1 | Update its firmware and set an admin password (as 1.1). | The latest version. | As 1.1. |
| 2.2 | Set **Access Point mode** (GL.iNet: Network → Network Mode → Access Point). | Its DHCP is off. | — |
| 2.3 | Address `10.77.0.3`, gateway and DNS `10.77.0.1`. | — | — |
| 2.4 | **The same two network names and password**, its own channels from 0.3, the settings of 1.3b and 1.3c, client isolation off. | — | A different name or password makes phones treat it as another network. |
| 2.5 | Cable AP 2 to AP 1's second LAN port; place the two at opposite sides of the room, **above head height** (a crowd absorbs 5 GHz). A third unit chains from AP 2's free port. | A phone near AP 2 gets an address from `10.77.0.100` up. | Check the cable, and that AP 2 is in Access Point mode. |

## Step 3: the brain

| id | do | you should see | if not |
|---|---|---|---|
| 3.1 | Write **Raspberry Pi OS Lite (64-bit)** with SSH enabled; boot the Pi plugged into AP 1. | It appears in AP 1's client list. | Check the cable and the Pi's power (its 5 V / 5 A supply on setup day). |
| 3.2 | Put the Pi's MAC address into 1.6's fixed lease; reboot it. | It has `10.77.0.2`. | Renew its lease or reboot again. |
| 3.3 | Install `avahi-daemon` and publish a `_voidmaiz._tcp` service on the application's port. | Another device on the kit sees the service (`avahi-browse -a`, or a Bonjour browser app). | The service file's port or type is mistyped. |
| 3.4 | Install Reticulum (`pip install rns`); enable transport and a **TCP server interface** on port 4242; start `rnsd`. | `rnstatus` lists the TCP interface as up. | Check the config file's indentation. |
| 3.5 | **The room's copy of the work.** Until Void Maiz's room-host mode exists (its Q41), a laptop running the desktop application as session host is the brain for the work: give it the fixed address and the DNS name instead. | The application on a phone finds the host. | See step 4. |

## Step 4: the phones

| id | do | you should see | if not |
|---|---|---|---|
| 4.1 | Scan the card's QR code. | The phone joins the kit's network. | Type the name and password from the card. |
| 4.2 | iPhone: open the application. | It asks once for **Local Network** access: allow it. | Settings → Privacy & Security → Local Network → turn the application on. |
| 4.3 | Android with mobile data: open the application. | It syncs over the kit. | Works only with mobile data off: step 1.7 is missing. |
| 4.4 | Keep the application in front for the first sync. | The shared work appears. | iPhones suspend backgrounded apps within seconds: bring it to the front. |

## Check: the at-home test

On batteries, with **two iPhones and two Android phones**. Write the
measurements into [choosing](/guides/field-kit/choosing.md): the first kit is a
measurement as much as a test.

| id | do | you should see |
|---|---|---|
| C.1 | Unplug the wall. Put the power meter on each unit's cable. | Idle watts, then watts with every phone syncing. Write both down. |
| C.2 | Every phone joins from the QR code. | Each iPhone asked for Local Network once. |
| C.3 | Make a change on an iPhone. | It appears on both Android phones, and the reverse. |
| C.4 | Lock one iPhone for five minutes while others make changes; unlock it. | It catches up with nobody doing anything. |
| C.5 | Walk a phone from AP 1's side to AP 2's while it syncs. | Sync continues. |
| C.6 | Walk the edges of the space. | You know where the signal fails. Mark it. |
| C.7 | Run on batteries, one phone syncing now and then, until a bank empties. | The real runtime. Write it down. |
| C.8 | **Optional, for 30+ devices**: repeat C.3–C.5 with load (a swarm of Wi-Fi boards and simulated members; [30 to 50 devices](/research/thirty-to-fifty.md) § testing). | The real phones still behave. |

Anything that fails here would fail in the field with nobody able to fix it.

## Packing

- **Air, not padding**: travel routers run hot (Beryl AX owners report 60–66 °C
  on the case at idle). Mesh or outer pocket; never sealed inside padding while
  running.
- **One bank per unit**, labelled; spares charged, in another pocket.
- Cables pre-plugged; the long cable coiled with AP 2.
- The card in a sleeve outside.
- **In the field**: power AP 1, power the brain, carry AP 2 to the far side and
  power it, hold up the card. Two minutes.

## If something does not connect

| symptom | likely cause | step |
|---|---|---|
| phones join but see nobody | client isolation on | 1.4, 2.4 |
| iPhones see nobody, Androids do | Local Network refused | 4.2 |
| an Android works only with mobile data off | traffic over mobile data | 1.7 |
| phones keep leaving the Wi-Fi | "no internet" | 1.7 |
| the brain is not found by name | lease or DNS record | 1.6, 3.2 |
| fails near AP 2 only | cable, or different name or password | 2.4, 2.5 |
| slow with many phones | channels too wide or shared | 0.3, 1.3 |
| a unit reboots under load | the bank cannot hold the peak draw | C.1; a bank with a higher PD rating |
| ESP32 devices cannot join | 2.4 GHz off, or WPA3 only | 1.3 |

## Undo

- **Routers**: factory reset (the reset button held about 10 s, or the admin
  page's reset) undoes everything above.
- **Brain**: rewrite the card or SSD.
- **Phones**: forget the network. The application keeps its own copy of the
  work; nothing is lost by leaving the kit.
