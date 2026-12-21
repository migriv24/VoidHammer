---
type: Log
title: Log
description: The running history of Void Hammer, newest last.
tags: [status:current, audience:dev, confidence:asserted]
timestamp: 2026-10-17T00:00:00Z
---

## 2026-10-17 — Founding

Founded by the author during a Void Maiz session, after a day of research into
running Void Hormiga for a client with 40+ Apple and Android devices off the
grid. The author: *"This is making me think we might need a new void
application that's purely like a dictionary for how to set up hardware for
other devices, and easily flash code on them … keeps track of pricing for those
devices, and which vendors to purchase from … bulk purchases … a massive
dictionary of documentation, where we also go through and have our own format
for the documentation."* And: *"The research we've been doing should kinda go
there now (though, maiz can keep research knowledge? Or at least a reference)."*

**Named Void Hammer** (the author's fallback) rather than Void Lightyear: an
operating company is called Lightyear, and beside Void Buzz the name reads as
Disney's Buzz Lightyear. Q1 lets the author overrule.

**Written:** the [charter](/concepts/charter.md), [the Hammer format](/concepts/format.md)
(Diátaxis's four kinds and Carroll's minimalism research, as an OKF profile),
[catalog, prices and bulk](/concepts/catalog.md), [flashing](/concepts/flashing.md),
[family](/concepts/family.md) (the Hormiga question: shared through Void Maiz),
[prior art](/concepts/prior-art.md), and the research report
[off-grid collaboration](/research/off-grid-collaboration.md).

**Moved in from Void Maiz:** the field kit's index, choosing and setup pages
(Void Maiz's `okf/hardware/`, written earlier the same day). The setup guide
was rewritten in the Hammer format as its first real example: goal, everything
needed with quantities, the risks up front, steps with ids that each say what
you should see and what to do if not, the at-home test, packing, undo. Void
Maiz keeps the software design (`VoidMaiz:/concepts/field-network.md`) and a
pointer here.

Nothing is built, bought or measured.

## 2026-10-17 (later) — Hardware for 30 to 50 devices; the first dictionary entries

The author: *"Let's rly look into like 30-50 devices range, and hardware that
could support that."* Written: [hardware for 30 to 50 devices](/research/thirty-to-fifty.md).
The finding that shapes everything: at that size **airtime runs out, not
bandwidth** (25–30 active clients per radio; multicast at the slowest basic
rate; legacy clients; bodies absorbing 5 GHz; battery power). The traffic a Void
application makes at 40 is light **if** the brain coalesces presence and files
go as thumbnails with originals fetched on demand; a burst of pushed photos is
the one thing that can saturate a room (both rules sent to Void Maiz's field
network page). Configuration rules: two networks by band, 40 MHz on 5 GHz,
legacy rates off, 802.11r, access points above head height. Four builds
compared; lean **A** (two Slate 7s, a third when the test shows the need).
Power for a day under the airline rules; 12 V gear from a PD bank needs a bank
that offers 12 V. Testing: real phones for behaviour, a swarm of ESP32-C5
boards for radio load (an idea, not built), simulated headless members for
protocol load.

**The first eight dictionary entries** (`devices/`), in the Hammer format:
Slate 7, Beryl AX, OpenWrt One, Flint 3, Omada EAP650, Raspberry Pi 5, N100/N150
mini PCs, ESP32-C5. The setup guide gained the two-network rule, steps 1.3b and
1.3c, light stands, and an optional load test (C.8).

## 2026-10-17 (later still) — Networking moves here from Void Maiz; cells

The author: *"we can begin having hammer be the networking stuff and remove it
from maiz, so that maiz becomes more pure. But be very careful with this. Be sure
things are using palabra correctly as well. Make sure that maiz maintains the
functionality it had before."* Before that, the author's ideal scenario: a router
plus an old laptop or a Pi, set up by Hammer, any device joining, cells linked
by a rule, ESP32s helping, Void Chisme watching.

**The move** ([networking](/concepts/networking.md)): six headers, seven sources
and five tests from Void Maiz into `net/` (`voidhammer_reach`, `voidhammer_net`),
with their `maiz::` names, Void Maiz's old headers forwarding and its old
targets kept as aliases. Baselines taken first: Void Maiz 26/26; Interaction
Combinators builds and its duo selftest passes; Void Hormiga builds and passes
55/56 (the known `reduce_conformance`). After the move: Void Maiz 26/26 (the five
networking tests built from here); Interaction Combinators' desktop selftest all
ok and its Android library linked from Hammer's; Void Hormiga's **first attempt
failed** (`hormiga_sync` links only `voidmaiz_lan` and the alias did not export
Void Maiz's include folder), fixed, and rebuilt (numbers in Void Maiz's log).
Palabra checked against its embedding contract (one cJSON, byte-identical
across Maiz, Palabra and Core; added once; Reticulum's MSVC switch respected).
Pages moved too: [LAN transport](/concepts/lan-transport.md),
[radios](/concepts/radios.md), [field network](/concepts/field-network.md).
Questions moved: Void Maiz's Q38, Q41, Q42 are Q7–Q9 here (Q9 revised for
phones that keep mobile data); Q10 (rename to `hammer::`) and Q11 (who owns the
cell plan) opened.

**Cells** ([cells](/concepts/cells.md), [linking cells](/research/linking-cells.md),
[old laptop](/devices/old-laptop.md)): the scenario designed step by step. The
research findings that decide it: roaming is automatic and the phone's when
cells share name, security and password (Apple supports 802.11k/v/r);
capacity grows only with distinct channels; cable or a dedicated bridge costs
phones nothing while a single-radio mesh roughly halves throughput per hop;
channels are a graph-colouring problem; "linking" means either one network or a
federation of networks syncing their work; on Android mobile data coexists, on
iPhone mostly (so two modes, Q9). Messages: Void Chisme (the cell plan and the
sensor, Q11), Void Palabra (its consumer moved), Interaction Combinators and
Void Hormiga (nothing to change).

## 2026-11-02 — A manifest, a license, and a public repository

Void Maiz's `main` carried the networking move today, so `voidmaiz/lan.hpp`
forwards to `voidhammer/lan.hpp` on every machine and Void Hormiga **requires**
Hammer (it was optional). With no `void.json`, `mago stage voidhormiga` refused
("requires voidhammer, which has no manifest"). With no remote, no machine but
one could build Hormiga, so its CI and its Linux and macOS release runners were
red. Hormiga 0.2.4 is held on both.

On the author's call, in a session shared with Void Mago:

- **`void.json`**: `kind: "runtime"` at 0.1.0 (the application is not built),
  requiring Void Maiz and Void Palabra, both static. The Maiz edge records that
  `net/` is built from Maiz's CMake. Maiz must not name Hammer back, because
  that would be a cycle. Nothing vendored: the cJSON is Maiz's.
- **`LICENSE`**: MIT, the family's text.
- **Published** at https://github.com/migriv24/VoidHammer (public, `main`, no
  tag), the URL Hormiga's manifest and workflows already used.

`mago doctor` is clean for Hammer, and `mago plan voidhormiga` resolves with
Hammer compiled in. No code changed.

## 2026-12-20 — "A splice did not round-trip": the cause was in Palabra

Reported from Void Hormiga, whose author allowed work here the same day: once
a Hormiga station edited its own copy (it now publishes how reliable it is), a
member's merge with it showed `values` conflicts on one empty facet of the
member's newest rune, `Network::splice_merged` warned *"a splice did not
round-trip"*, and in one run the rune arrived with no name.

- **Found by tracing `observe_local`** (a temporary trace, removed): what the
  check recorded was the receiving replica's own null for a facet of a rune
  whose atoms had arrived in two batches. Palabra's flatten shows such a field
  as null, and its `observe` wrote that null as an edit. Fixed in Void Palabra
  (its log, 2026-12-20). The round-trip check did its job: the cause was
  not here.
- **`net_smoke`, one new case:** a station edits a mantle of its own (a
  profile, six measure runes, weighted links) while a member adds a rune,
  with and without a shared history, over a document big enough to span many
  frames. It passed before the Palabra fix as well: this harness's pump does
  not split a rune across batches. It stays as the station-shaped regression
  case.
- **New: `Network::starting_history()`**, the history a host hands a
  joiner with the copy: the replica's document as it is shared
  (`vps::exportable`, so a private rune never leaves in it), after observing
  the host's latest edits. Hormiga handed over a file the network layer never
  read, so a joiner's history started empty and a card the host deleted
  between the copy and the first sync came back (Hormiga's discussion,
  2026-12-20). A host merges it into the joiner's new replica.
  `net_smoke`'s station case now has a seeded variant: the founder holds a
  private note when the history is taken (it is not in it), and deletes a
  card before the first meeting; the card stays deleted on both. Additive:
  no existing call changed.
- **Verified per rule 10**, after both changes: Void Maiz built and its tests
  run, Interaction Combinators built and its duo selftest run, Void
  Hormiga's suite run (see their logs).

## The radio's beacon (2026-12-20)

Void Hormiga's author asked for a plaza of *"who is arround me"* over
Bluetooth, people seen without connecting. The radio carried bytes only on a
connection, and a ten-byte tag in the advertisement that was the room's, not
the application's to change by the half second. So a beacon, additive:

- **`RadioPlatform::beacon(RadioKind, bytes)`**, defaulting to false, and
  `RadioEvent::Type::beacon` (appended after `error`, so no existing value
  moved). `kBeaconBytes = 13`: what fits beside a 128-bit service UUID in a
  legacy scan response. Le only; Wi-Fi Direct is refused.
- **Android** (`MaizRadio.java`, in Void Maiz, which still carries the Java;
  its own log says so): a non-connectable legacy `AdvertisingSet` (API 26+)
  under a second service UUID, its own scan with a filter on that UUID, reports
  throttled to one per address per 250 ms, the bytes as the event's bytes and
  the advertiser's tx level in the detail. Reached through
  `MaizActivity.maizRadioBeacon`; an older activity reads as no beacon.
- **The loopback radio** sends beacons as UDP datagrams on 127.0.0.1 every
  250 ms with a fixed strength, so three processes on one computer stand in a
  square (Hormiga's `plaza_near_e2e.sh`).
- **`radio_smoke`**, a beacon block: two loopback radios cross binary bytes
  whole, each with its configured strength; replacing truncates to 13; Wi-Fi
  Direct is refused; stopping stops.
- **Not tried on two phones.** The Java compiles in Hormiga's APK build; what a
  real phone reports is for the author's testing after the release.
- **Verified per rule 10**: Void Maiz built and its tests run, Interaction
  Combinators built and its duo selftest run, Void Hormiga's suite run (their
  logs).

