---
type: Concept
title: Catalog, prices and bulk
description: "Vendors, offers and prices as Void Hammer models them: a price is a dated claim from a source, never 'the price'; quantity breaks and currencies kept as given; prices from official distributor APIs and from people, never scraped; and a kit's bill of materials priced across vendors at a quantity. What lives in OKF (slow, authored knowledge) and what lives in the state document (fast, observed market data)."
tags: [status:planned, audience:all, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

# Catalog, prices and bulk

## Two kinds of knowledge, two homes

| | changes | written by | home |
|---|---|---|---|
| **what a thing is**, and how to use it (devices, firmware, guides) | slowly | people, reviewed | **OKF bundles** ([format](/concepts/format.md)) |
| **what it costs, where, today** (offers, prices, stock) | daily | APIs and people, observed | **the state document** (runes, through the dispatcher) |
| **what I own** (inventory: units, serial numbers, what each is flashed with) | when I act | me | the state document, private by default |

A device entry never contains a price, because prices age in weeks and the
entry should not.

## A price is a claim

Like a location fix in Void Maiz (a position *with a radius*), a price in Void
Hammer is never "the price". It is an **observation**:

- **what**: the device (by dictionary id) and the vendor's own part or SKU;
- **how much**: amount, currency, and the **quantity breaks** as the vendor
  gave them (1+, 10+, 100+);
- **when**: the date observed;
- **from where**: the source (a distributor API, a person, a receipt) and a
  link;
- **conditions** that change the real cost: shipping, minimum order, tax
  included or not, stock at the time.

Old observations are kept, not overwritten, so a price history exists for free
(the log already keeps it). An Allomone rule can mark an observation as stale
(`when age_days > 30 -> stale 1`) in every view at once.

Currency is converted only for display, with the rate's date shown; the stored
amount stays in the vendor's currency. InvenTree, the open-source inventory
system, keeps raw supplier prices the same way and separates a supplier's price
breaks from what was actually paid; Hammer follows that split.

## Where prices come from

- **Official distributor APIs**, with the user's own key: Nexar (Octopart's
  data, GraphQL; a free evaluation tier around 100 matched parts, per Nexar),
  and the DigiKey and Mouser APIs. They return quantity breaks and stock.
- **People**: a price seen in a shop, a receipt, a quote for 50 units. Entered
  as an observation with its source.
- **Shared catalogs**: a group syncing its catalog (Palabra) shares
  observations, each still attributed to who saw it.
- **Not scraping.** Marketplaces' terms forbid it and their pages change
  weekly. A link to the listing is enough for the person to look.

## Bulk and kits

A `Kit` in the dictionary is a bill of materials: devices and quantities, plus
the guides that set it up (the field kit's Room tier is the first). Pricing a
kit at a quantity ("eight Room kits") is:

1. multiply out the parts;
2. for each part, take the observations that are fresh enough and apply the
   right quantity break;
3. choose vendors, counting shipping and minimum orders, preferring fewer
   vendors when the saving is small;
4. show the total **with the age and source of every number in it**.

Step 3 is a small optimisation problem (Kitspace and Octopart's BOM tools solve
versions of it); the first version picks the cheapest fresh offer per part and
says so. Who chose which vendor is a command in the log, like any other choice.

## Privacy

Inventory and purchase history are personal or organizational data. They are
private by default and never leave the device unless the user shares them, the
same rule Void Maiz's networking enforces for every application.
