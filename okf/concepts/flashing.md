---
type: Concept
title: Flashing
description: "Putting firmware on a device from Void Hammer: an effect with a stated consequence, never automatic, granted by a person; the toolchain holidays (esptool, picotool, UF2 copy, dfu-util, avrdude, router web uploads); what each platform can do (a desktop everything, Android some, iOS nothing over USB); and the first targets."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Flashing

## An effect, with its consequence said first

The family already has the right rule (Void Maiz's headless design): an
**effect** is the one thing an agent can do that `revert` cannot undo, so
effects are refused by default and granted per run. Flashing is the clearest
effect there is: it overwrites a device, and a wrong image or an interrupted
write can brick it.

So in Void Hammer:

- flashing is declared as an effect op with its consequence in words
  (`flash`: *"replaces the firmware on the connected device; the old firmware
  is gone unless it was backed up"*);
- a **person** starts it; an agent may prepare it (pick the image, check the
  device) but the effect is refused for an agent unless a person granted it for
  that run;
- every flash is a logged command: which device (by its USB id and, after,
  its chip id), which image, from where, with which digest, and the result;
- where the tool can, Hammer **reads the existing firmware back first** and
  keeps it, so "undo" exists.

## Toolchain holidays

Each family of devices is flashed by its maker's tool. Hammer does not
reimplement them; each is a holiday (an external domain with a seam), as the
OKF engine is for documentation:

| devices | tool | how |
|---|---|---|
| ESP32 family, ESP8266 | **esptool** (Espressif) | serial over USB; also in browsers through Web Serial (ESP Web Tools) |
| RP2040 / RP2350 boards | **UF2** copy, or **picotool** | the board appears as a USB drive; copy the file |
| nRF52 boards (many LoRa radios) | UF2 bootloader, or nrfutil | the same idea |
| STM32 | **dfu-util**, or the vendor's programmer | USB DFU |
| AVR (classic Arduino) | **avrdude** | serial |
| OpenWrt routers | the router's own web upload (`sysupgrade`) | a guide, not a tool: Hammer walks the person through it |
| Raspberry Pi and other SBCs | an image written to a card (Raspberry Pi Imager) | a guide, plus the image's digest |
| RNode, Meshtastic | their own flashers (`rnodeconf`, the Meshtastic web flasher) | wrapped where they have a command line, linked where they are web-only |

## What each platform can do

| | desktop | Android | iOS |
|---|---|---|---|
| USB serial, DFU, mass storage | yes | **partly**: USB host exists; Chrome is gaining Web Serial (Bluetooth first, wired later) | **no**: apps get no USB serial |
| over the air (Wi-Fi, BLE OTA) | yes | yes | yes |
| run the vendor tools | yes (processes) | no | no (iOS has no processes) |

So **flashing is a desktop feature** in the first versions, and the phone is
where a guide is followed: the phone sits next to the device, showing the
steps; the laptop does the write. Over-the-air updates of devices that already
run Hammer-known firmware can come to phones later.

## First targets

Chosen by what the field kit needs:

1. **ESP32-S3** (the radio bridge): esptool.
2. **An RNode-compatible LoRa board** (kit-to-kit): `rnodeconf`.
3. **OpenWrt routers**: a guide (firmware update, the kit's settings), no tool.
4. **Raspberry Pi 5** (the brain): an image and a guide.

## Safety, said in every flashing guide

- Know how to get the device back to its bootloader before flashing.
- Do not unplug during a write; on a laptop, be on mains or a full battery.
- A LoRa radio must be flashed and configured for the **frequency band legal
  where it will be used**; Hammer asks for the region before it offers an image.
