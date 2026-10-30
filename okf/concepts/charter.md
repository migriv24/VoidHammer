---
type: Concept
title: Charter
description: "What Void Hammer is: a dictionary of hardware (devices, firmware, tools, vendors, prices) and a library of tutorials in one learnable format, plus the means to act on them: follow a guide step by step, flash a device, plan a purchase. What it owns, what it borrows from the family, and the name."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Charter

**The author, 2026-10-17:** *"a new void application that's purely like a
dictionary for how to set up hardware for other devices, and easily flash code
on them. Like esp32s and such, but other devices as well. An application that
also keeps track of pricing for those devices, and which vendors to purchase
from. Potentially taking into account bulk purchases … This project essentially
acts as a massive tutorial and collection of tutorials for specific hardware and
stuff. A massive dictionary of documentation, where we also go through and have
our own format for the documentation to make it easier to learn from."*

It was born from a concrete need: the field kit for Void Hormiga's client
(routers, a brain, batteries, radios), which needed buying advice, setup steps
and flashing, none of which belonged in a UI library.

## What Void Hammer is

Five things, in the order they will exist:

1. **A dictionary.** One entry per thing a person might buy or flash: a board,
   a router, a radio, a phone add-on, a firmware, a flashing tool. Facts in
   fields (chip, radios, power, ports, what it can run), not prose.
2. **A library of guides, in one format.** Every guide is written the same way
   ([the Hammer format](/concepts/format.md)): what you will need (linked to the
   dictionary), steps that each say what you should see and what to do if you
   do not, a check at the end, and how to undo. Learning from the tenth guide
   is easier than the first because they all look alike.
3. **Following a guide is a session.** A person working through a guide checks
   steps off, and each check is a command in the log (the family's founding
   commitment: every gesture is a command). A half-finished setup can be
   resumed, handed to someone else, or reviewed afterwards.
4. **Flashing.** Putting firmware onto a device from the app: an ESP32, an
   RP2040, a LoRa radio, a router. Flashing can brick a device, so it is an
   **effect**, never done without a person's say-so
   ([flashing](/concepts/flashing.md)).
5. **Prices and vendors.** Where to buy each thing, at what price, when, and in
   what quantity breaks; and for a kit's bill of materials, what the whole thing
   costs from which vendors at a given quantity ([catalog](/concepts/catalog.md)).

## What it owns, and what it borrows

| it owns | it borrows |
|---|---|
| the dictionary's vocabulary (device, firmware, tool, vendor, offer, kit) | the model: **Void Core** (runes, mantles, the dispatcher, the log) |
| the Hammer format for guides | the documentation substrate: **OKF** and Void Core's OKF engine (`holidays/okf`: parse, validate, query, produce), viewed in **FaultSack** |
| guide sessions | the UI on every device: **Void Maiz** (desktop, Android, iOS from one App) |
| flashing as effects; the toolchain holidays | sharing a catalog with a group: **Void Palabra**, through Void Maiz's networking |
| prices as dated claims; bulk planning | rules that colour and flag (a price that went stale, a part out of stock): **Void Allomone** |

**It does not own** the networking a kit provides (Void Maiz), how a release is
built (Void Mago), or anything about Void Buzz's entities (it can document
their hardware, never define it).

## The boundary with Void Hormiga

Both are record-heavy applications on the same stack; they share a lot and
should share it **through Void Maiz**, not through each other.
[Family](/concepts/family.md) has the analysis.

## The name

The author proposed **Void Lightyear**, or **Void Hammer** if that was a
problem. "Lightyear" is the name of an operating Dutch company, and in a family
that already has **Void Buzz**, "Void Lightyear" reads as Disney's Buzz
Lightyear: the risk is association with a famous character, more than any one
registration (no legal advice was taken). So the project is **Void Hammer**
("it's all about hardware"); code identifiers `voidhammer`. The author can
overrule (Q1).

## First milestone

The first content is already written: the field kit research and the two kit
guides, moved here from Void Maiz on founding day. The first code is the
dictionary and guide viewer as a Void Maiz portable App, so the setup guide can
be followed on a phone next to the router it is about.
