---
type: Device
title: ESP32-C5 development board
description: "Espressif's dual-band (2.4 and 5 GHz) Wi-Fi 6 microcontroller: the board for a load-testing swarm that loads the band phones use, and later a Void Buzz device. A chip-family entry; boards vary."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: microcontroller
wifi: {standard: wifi6, bands: [2.4, 5]}
also: [bluetooth-le, "802.15.4 (Thread/Zigbee)"]
flash_with: esptool
confidence: asserted
sources: []
checked: 2026-10-17
used_in: [field-kit-test-swarm]
---

# ESP32-C5 development board

- **Why this chip**: most ESP32s are 2.4 GHz only; the C5 also speaks 5 GHz,
  so a swarm of them contends on the band the kit's phones use
  ([30 to 50 devices](/research/thirty-to-fifty.md), testing).
- **A swarm, not a phone**: twenty boards are twenty real stations (DHCP,
  airtime, chatter), but they do not behave like iPhones. Real phones are still
  needed for the behaviour tests.
- **Afterwards**: the same boards are candidates for Void Buzz's Flowers and the
  kit's radio bridge.
- This entry's facts are asserted from general knowledge of the part, not yet
  sourced: verify the chip's bands and the chosen board's specifications before
  buying.
