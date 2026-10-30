---
type: Device
title: GL.iNet Slate 7 (GL-BE3600)
description: "A Wi-Fi 7 dual-band travel router with 1 GB RAM and USB-C PD power: the default access point of a field kit, and able to host a small brain."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: travel-router
wifi: {standard: wifi7, bands: [2.4, 5], peak_mbps: {2.4: 688, 5: 2882}}
soc: Qualcomm quad-core 1.1 GHz (likely IPQ5302, per CNX)
ram_mb: 1024
storage_mb: 512
ports: {ethernet_2g5: 2, usb3: 1}
power: {input: usb-c-pd, profiles: [5V3A, 9V3A, 12V2.5A], max_w: 18}
size_mm: [130, 91, 34]
weight_g: 295
clients_claimed: 120
firmware: GL.iNet (OpenWrt-based); GL.iNet mesh from firmware 4.10
confidence: vendor
sources: [cnx-software-2025-03-04, gl-inet-gl-be3600-page, newegg-listing]
checked: 2026-10-17
used_in: [field-kit-small, field-kit-room-a]
---

# GL.iNet Slate 7 (GL-BE3600)

The field kit's default access point ([30 to 50 devices](/research/thirty-to-fifty.md),
build A).

- **Power from any PD bank**: it accepts 5, 9 and 12 V, so almost any USB-C PD
  power bank runs it. 18 W is CNX Software's maximum figure, which includes
  what the USB port supplies; real draw without USB load should be lower
  (measure).
- **"120+ clients"** is a reported association figure, not a planning number.
  Plan about 25 active phones on its 5 GHz radio.
- **1 GB RAM** is enough to host a small brain on the router itself (Pocket and
  Small kits).
- **Two Ethernet ports**: as the main unit, its WAN port joins the LAN (there
  is no internet), giving one port for the brain and one for the next unit; in
  access-point mode it bridges both, so units daisy chain.
- Mesh: GL.iNet's own mesh (firmware 4.10+) lists it; cable is still better
  for airtime.
