---
type: Device
title: Raspberry Pi 5
description: "A 64-bit Linux single-board computer: the field kit's default brain (the room's always-on copy, Reticulum, Bonjour), powered from USB-C."
tags: [status:draft, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
category: single-board-computer
ram_gb: [4, 8]
ports: {ethernet_1g: 1, usb3: 2, usb2: 2}
power: {input: usb-c-pd, recommended: "5 V / 5 A (27 W)", idle_w: "~2.7-3.0 headless", load_w: "~8.8 full CPU; ~16 with SSD and heavy work"}
os: Raspberry Pi OS Lite (64-bit)
confidence: reviewed
sources: [raspberry-tips-power-2026, ameridroid-psu, melopero-psu]
checked: 2026-10-17
used_in: [field-kit-room-a, field-kit-room-c, field-kit-room-d]
---

# Raspberry Pi 5

- **On an ordinary power bank it runs**, but unless the bank offers 5 V / 5 A
  (most do not), it limits its USB ports to 600 mA in total: enough for an ESP32
  radio bridge, not for a USB hard drive.
- **It draws about 1.7 W even when shut down**: unplug it to stop the drain.
- **Storage**: the brain writes the room's document and journal all day; use an
  A2-rated microSD from a known brand, or better an SSD.
- Plenty for 40 members: the room host's work is small.
