---
type: Device
title: GL.iNet Beryl AX (GL-MT3000)
description: "A small Wi-Fi 6 travel router on 5 V USB-C: a Pocket kit's whole network, or a second or third access point in a larger kit. Too little RAM to host a brain comfortably."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: travel-router
wifi: {standard: wifi6, bands: [2.4, 5]}
soc: MediaTek MT7981B dual-core 1.3 GHz
ram_mb: 256
storage_mb: {nor: 128, nand: 256}
ports: {ethernet_2g5: 1, ethernet_1g: 1, usb3: 1}
power: {input: usb-c, profiles: [5V3A], max_w: "<8 (vendor listing); 5 (GL.iNet blog)"}
size_mm: [120, 83, 34]
weight_g: 200
clients_claimed: 70
firmware: GL.iNet, based on OpenWrt 21.02 (kernel 5.4)
confidence: vendor
sources: [gl-inet-store, servethehome-review, gl-inet-blog, gl-inet-forum-temps]
checked: 2026-10-17
used_in: [field-kit-pocket, field-kit-room-a, field-kit-room-d]
---

# GL.iNet Beryl AX (GL-MT3000)

- **Runs on 5 V / 3 A**, so any USB-C bank powers it: the lowest-power unit
  here (vendor: under 8 W; GL.iNet's blog: 5 W).
- **Runs hot**: owners report 60–66 °C on the case at idle, and one forum
  thread reports freezes under heavy Wi-Fi load. Give it air in a bag; watch
  for this under a crowd.
- **256 MB RAM**: fine as an access point or a Pocket kit's router; tight for a
  brain.
- "70+ devices" is a vendor association figure. Plan about 25 active phones.
- Its firmware is based on an older OpenWrt (21.02); GL.iNet recommends keeping
  it updated.
