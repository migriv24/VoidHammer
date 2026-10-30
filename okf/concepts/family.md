---
type: Concept
title: Family, and what Void Hammer shares with Void Hormiga
description: "Where Void Hammer sits among the Void projects, and the author's question answered: does it share a lot with Void Hormiga? Yes, and it should share it through Void Maiz rather than through Hormiga; Hammer is the second client that would justify lifting Hormiga's record views into the library."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Family

The author asked: *"honestly this seems like it would need to share a lot of
functionality as hormiga? Unsure."* Yes, a lot, and the question is **through
what**.

## What the two have in common

| need | Void Hormiga | Void Hammer |
|---|---|---|
| typed records, many of them | contacts, events, places, documents | devices, vendors, offers, inventory |
| lists, filters, a detail screen, editing fields | the Data section | the dictionary |
| documents written from records | the Builder (newsletters, websites) | guides and kit sheets |
| a phone front-end | yes (`src/phone/`) | yes (follow a guide next to the device) |
| a group sharing one dataset | sealed LAN sessions, Reticulum | a shared catalog |
| rules that colour and flag | Allomone | Allomone (stale prices, out of stock) |
| effects that reach the world | publishing | flashing |
| headless use by an agent | yes | yes (an agent researching prices, drafting guides) |

## Through Void Maiz, not through Hormiga

Building Hammer on Hormiga would make a dictionary depend on an outreach
organization's application, and every change to Hormiga a risk to Hammer. The
family's rule answers it instead: **when a second application needs what one
application built, it climbs into the library.** Void Maiz has done this every
time (the navigation bar, the touch gate, tag suggestions, networking).

So Hammer is built **on Void Maiz** like Hormiga is, and is the second client
that can justify lifting from Hormiga into Void Maiz:

- **a record list and detail view** over typed runes, with filters (Hormiga's
  Data section, generalized);
- **CSV and JSON import** of records;
- the **console** (already leaning yes in Void Maiz, Q39, on two other hosts'
  evidence);
- possibly a **document-from-records** renderer, if Hammer's kit sheets and
  Hormiga's Builder turn out to be the same need.

The rung is climbed when Hammer has code that needs it, not before: two real
uses, not one use and a guess.

## The rest of the family

| project | Void Hammer's relationship |
|---|---|
| **Void Core** | the model; and its OKF engine is Hammer's documentation substrate |
| **Void Maiz** | the UI on every device, networking, headless, portable App; keeps the field network's *software* design and points here for hardware |
| **Void Palabra** | shared catalogs between devices |
| **Void Allomone** | rules over the catalog |
| **FaultSack** | the OKF viewer; Hammer's bundles open there unchanged |
| **Void Mago** | builds and releases software; Hammer puts firmware onto devices. Firmware built by Mago and flashed by Hammer is a natural pairing, not an overlap |
| **Void Hormiga** | shares through Void Maiz (above); its client is Hammer's first real kit |
| **Void Buzz** | Hammer documents Buzz's hardware (Flowers, Buzzes, radio bridges) and flashes it; it never defines Buzz's entities |
