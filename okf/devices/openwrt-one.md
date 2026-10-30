---
type: Device
title: OpenWrt One
description: "The OpenWrt project's own router board (Banana Pi), running upstream OpenWrt: 1 GB RAM, a 3x3 5 GHz radio, an NVMe slot, USB-C PD or PoE power. The build-B access point of a field kit, and able to host the brain."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: router-board
wifi: {standard: wifi6, chipset: MT7976C, streams: {2.4: "2x2", 5: "3x3"}}
soc: MediaTek MT7981B (Filogic 820) dual-core Cortex-A53 1.3 GHz
ram_mb: 1024
storage: {spi_nand_mb: 256, m2_nvme: "2242/2230, PCIe gen2 x1"}
ports: {ethernet_2g5: 1, ethernet_1g: 1, usb2: 1, usb_c_console: 1}
power: {input: usb-c-pd, voltage: "12 V or 15 V (sources disagree)", poe: "optional 802.3af/at module"}
price_usd_launch: {with_case: 89, board_only: 68.42}
firmware: upstream OpenWrt
confidence: reviewed
sources: [linuxiac, sfconservancy, androidpimp, techpowerup-forum]
checked: 2026-10-17
used_in: [field-kit-room-b]
---

# OpenWrt One

- **Upstream OpenWrt**: every OpenWrt setting a dense kit wants (multicast
  handling, basic rates, `usteer`, 802.11r, the probe answers) is there and
  maintained, with no vendor layer.
- **3×3 on 5 GHz**, where travel routers are 2×2: more headroom on the band the
  phones use.
- **The brain can live here**: 1 GB RAM plus an NVMe drive in the M.2 slot.
- **Check the power bank before buying**: one source says 12 V USB-PD, a spec
  sheet says 15 V. The bank must offer the right one.
- A board in a case, not a travel product: no folding antennas, less
  hand-holding in the interface.
- Launch prices are dated (2024–2025); retailers vary.
