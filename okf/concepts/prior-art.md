---
type: Concept
title: Prior art for the dictionary
description: "Open-source and public projects that already catalogue hardware, write hardware tutorials, track part prices or flash devices, and what Void Hammer takes from each (and where each stops short of what the author asked for)."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Prior art for the dictionary

Nobody does all of what the author asked (a dictionary, tutorials in one
format, flashing, prices, bulk, offline, shared by a group). Many do one part
well. What each teaches:

| project | does | take | stops short |
|---|---|---|---|
| **OpenWrt Table of Hardware** | every router OpenWrt runs on, as per-device "data entry" wiki pages, compiled nightly into a JSON file and a CSV | **facts in fields, one page per device, machine-readable export** | flat fields cannot hold nested data (its own forum asks for structured radio details); one kind of hardware |
| **ESPHome device database, Tasmota templates** | community lists of smart-home devices with the config that flashes them | **"this device + this config = working"** as the unit of knowledge | one firmware each |
| **Adafruit Learn, SparkFun tutorials** | the best-written hardware guides on the web, page by page with photos | **guides that assume nothing and show every step**; parts lists that link to products | tied to one shop's catalogue; online only |
| **Meshtastic / RNode flashers, ESP Web Tools** | flash a known firmware onto a known board from a browser | **one button for the common case**, with the board chosen from a list | Web Serial is desktop Chromium (Android partial, iOS none) |
| **PlatformIO, Arduino board indexes** | registries of thousands of boards, toolchains and upload methods | **the board → toolchain → upload method mapping**, already maintained | developer tools, not learning material |
| **InvenTree** | open-source inventory: parts, suppliers, supplier price breaks, purchase orders, multi-currency | **supplier price ≠ what was paid; keep raw prices; price breaks as data** | a server application for a stockroom, not a field guide |
| **Octopart / Nexar** | prices and stock across distributors, by API | **where prices should come from** | commercial API, components rather than whole devices |
| **Kitspace** | open hardware projects with bills of materials and one-click ordering across vendors | **a kit is a BOM, and ordering a BOM across vendors is a feature** | projects, not a dictionary |
| **Hackster, Instructables** | community project write-ups | the breadth, and the warning: without one format, quality varies wildly | no structure |
| **Diátaxis** (documentation framework) and **Carroll's minimalism** (research) | how to write documentation people learn from | [the Hammer format](/concepts/format.md) is built on both | frameworks, not content |

## What only Hammer would do

- **Offline and shared**: the dictionary lives on the device and syncs within a
  group, like every Void application, so a team in the field has it with no
  internet (where the field kit is used, there is none).
- **Following a guide is logged**: a setup can be resumed, handed over and
  audited.
- **Flashing as a logged, gated effect**, with the old firmware kept.
- **Every fact and price says how sure it is and where it came from.**
- **Agents can use it the way people do** (headless): research prices, draft a
  device entry from a datasheet, check a guide against the dictionary, all as
  reviewable commands.
