---
type: Questions
title: Developer questions
description: "Open decisions for the author, each with a lean. Open: Q1 (the name; lean Void Hammer), Q2 (stack; lean C++ on Void Maiz as a portable App), Q3 (where content lives; lean OKF for knowledge, the state document for prices and inventory), Q4 (price sources; lean official APIs and people, no scraping), Q5 (first flashing targets; lean the field kit's), Q6 (contributions; lean bundles reviewed like code), Q7 (discovery; lean Bonjour + a known address, was Void Maiz Q38), Q8 (the room host; lean a library loop the app fills, was Void Maiz Q41), Q9 (internet probes; lean answer them only in off-grid mode, was Void Maiz Q42, revised), Q10 (rename the moved code to hammer::; lean after hosts move their includes), Q11 (who owns the cell plan; lean Chisme's plan, Hammer's rule and hardware)."
tags: [status:current, audience:dev, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

Open decisions, with leans so a non-answer has a sensible default.

# Open

- **Q1 — the name.** The author proposed *Void Lightyear*, with *Void Hammer*
  if that was a problem. **Lean: Void Hammer**, already used. "Lightyear" is an
  operating company's name, and in a family with Void Buzz it reads as Disney's
  Buzz Lightyear; the risk is association with a famous character. No legal
  advice was taken; a trademark search by someone qualified is the way to
  overrule this lean.

- **Q2 — the stack.** **Lean: C++20 on Void Core and Void Maiz, as a portable
  `maiz::App`**, like Void Hormiga. The phone matters from day one (a guide is
  followed next to the device it is about), and Void Maiz now runs one App on
  desktop, Android and iOS. Flashing is a desktop feature either way. The
  alternative, Python first (Void Buzz's MVP choice), would make the phone a
  second project.

- **Q3 — where the dictionary lives.** **Lean: both, by kind.** Authored
  knowledge (devices, firmware, guides, research) in OKF bundles, so Void Core's
  OKF engine validates it and FaultSack shows it; observed market data (offers,
  prices, stock) and personal inventory as runes in the state document, through
  the dispatcher, so they are logged and synced. See [catalog](/concepts/catalog.md).

- **Q4 — where prices come from.** **Lean: official distributor APIs with the
  user's own key (Nexar/Octopart, DigiKey, Mouser) and people's observations;
  never scraping** marketplaces (their terms forbid it, and their pages change
  weekly). A link to a listing is enough.

- **Q5 — the first devices Hammer flashes.** **Lean: the field kit's**: an
  ESP32-S3 (esptool), an RNode-compatible LoRa board (`rnodeconf`), and guides
  (not tools) for OpenWrt routers and the Raspberry Pi. See [flashing](/concepts/flashing.md).

- **Q6 — how the dictionary grows.** **Lean: entries are files in a bundle,
  reviewed like code** (a change is a commit; the OKF validator runs on it), and
  a group can also keep a private bundle that syncs between its own devices.
  A public, community-edited dictionary is a later question, with moderation to
  design first.

- **Q7 — how does a device find the brain without broadcast?** (Was Void
  Maiz's Q38, moved with networking on 2026-10-17.) iOS refuses UDP broadcast
  and multicast to apps without an entitlement Apple grants on request, and
  `LanSession` discovers by broadcast beacon. **Lean: a discovery seam with
  Bonjour (DNS-SD) and a known address** (the brain's fixed lease and DNS name);
  the beacon stays for desktop and Android rooms without a cell. Not built.

- **Q8 — the room host: who writes it?** (Was Void Maiz's Q41.) A brain holds
  the room's copy of the work; it must register the application's glyphs, so
  it cannot be one generic binary. **Lean: Hammer provides the room-host loop**
  (an always-on Session as the sync host, presence coalesced per member per tick,
  sleepers caught up, Bonjour advertised, thumbnails pushed and originals
  fetched on demand) **and each application provides its `HostApp`**. Until it
  exists, a laptop running the desktop application as host is the brain.

- **Q9 — does a cell answer the phones' internet probes?** (Was Void Maiz's
  Q42, **revised** by the author's wish that phones keep mobile data.) **Lean:
  two modes the person picks.** *Local-only* (members have mobile data): do not
  answer the probes, so phones keep cellular for the internet and use the cell
  for the work. *Off-grid* (nobody has mobile data): answer them, so phones stop
  nagging and stay connected. Never answer them with a real uplink. Either way
  the application binds its local connections to the Wi-Fi (Android) or
  requires the Wi-Fi interface (iOS). To be measured on real phones: one Apple
  developer thread reports iPhone local connections failing with cellular on
  when the Wi-Fi offers no default route.

- **Q10 — rename the moved code to `hammer::`?** The networking code moved on
  2026-10-17 with its `maiz::` names on purpose (a move, not a rename).
  **Lean: rename later**, with re-exports into `maiz::` as the Allomone
  extraction did, once Void Hormiga and Interaction Combinators include
  `voidhammer/*.hpp` and link `voidhammer_*` directly.

- **Q11 — who owns the cell plan?** Linking cells by a rule ([cells](/concepts/cells.md))
  needs a plan of cells and links, provisioned onto routers. Void Chisme already
  plans "the plan versus the network" and provisioning (its Q13). **Lean: the
  plan and provisioning are Chisme's; Hammer owns the rule's vocabulary (a cell,
  a link's kind and backhaul), the hardware, the brain image and adopting a
  router.** Asked of Chisme in a message.

# Decided

(none yet)
