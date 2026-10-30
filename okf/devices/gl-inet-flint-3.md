---
type: Device
title: GL.iNet Flint 3 (GL-BE9300)
description: "A tri-band Wi-Fi 7 router (2.4, 5 and 6 GHz) with 1 GB RAM and five 2.5 GbE ports, on 12 V barrel power: build C, one unit with three radios, at the cost of a single point of failure and 12 V."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: home-router
wifi: {standard: wifi7, bands: [2.4, 5, 6], peak_mbps: {2.4: 688, 5: 2882, 6: 5765}}
soc: Qualcomm quad-core 1.5 GHz
ram_mb: 1024
storage_gb: 8
ports: {ethernet_2g5: 5, usb3: 1}
power: {input: "DC5521 barrel, 12 V / 4 A", max_w: "<25 (vendor); 37.2 with USB load (CNX)"}
firmware: GL.iNet (OpenWrt-based)
confidence: vendor
sources: [gl-inet-gl-be9300-page, cnx-software-2025-06-10, techradar-review, mightygadget-review]
checked: 2026-10-17
used_in: [field-kit-room-c]
---

# GL.iNet Flint 3 (GL-BE9300)

- **The 6 GHz radio is the point**: a band with no legacy devices on it, for
  the newest phones (iPhone 15 Pro and later; the iPhone 16 family supports
  Wi-Fi 7; recent Android flagships), which frees 5 GHz for everyone else.
  6 GHz use is regulated per country; check before relying on it.
- **12 V barrel power**: from a PD power bank whose outputs include 12 V,
  through a USB-C-to-DC "trigger" cable (5.5 × 2.1 mm, centre positive, rated
  above 4 A), or from a 12 V battery. Many banks skip 12 V.
- **One unit, one place**: if it fails or sits in the wrong corner, the room
  has nothing. Pair it with a travel router as a spare.
- A home router in size and weight; it fits a backpack, heavier than build A.
- No client figure was found in vendor or review pages.
